---
layout: blog
title: "在主线 Linux 6.16 上将 Ubuntu Touch 24.04 移植到 LG Nexus 5"
---

# 在主线 Linux 6.16 上将 Ubuntu Touch 24.04 移植到 LG Nexus 5 (hammerhead)
## 嵌套 Mir 合成器、硬件 IOMMU、GPU 加速与子系统适配

*作者：Herman Semenoff ([@GermanAizek](https://github.com/GermanAizek))*  
*日期：2026年12月*  
*语言：[English](ubuntu-touch-nexus5-mainline-en.html) | [Русский](ubuntu-touch-nexus5-mainline-ru.html) | **中文 (简体)***

[← 返回博客](index.html) | [主页](/)

> **状态提示：** 该移植版本目前**非常粗糙、处于早期实验阶段，尚未准备好用于日常使用**。在当前已知的界面问题中，**调用屏幕键盘 (OSK) 时屏幕会变黑**。

---

## 1. 引言与目标

**LG Nexus 5 (hammerhead)** 搭载高通骁龙 800（**MSM8974**）SoC，出厂预装基于 3.4 厂商内核的 Android 4.4。传统的 Halium 9.0 移植依赖冻结的下游内核与 `libhybris` 闭源翻译层，而在 **主线 Linux 6.16.12 内核** 上结合开源 Mesa Freedreno（`adreno`）与主线 DRM/KMS（`msm_mdp`）运行 **Ubuntu Touch 24.04**，可以彻底摆脱图形闭源驱动，并启用现代 AppArmor、Waydroid 与上游内核特性。

本文从工程实践角度详细记录了在主线 Linux 6.16.12 上为 LG Nexus 5 适配 Ubuntu Touch 24.04 的完整过程：包括排查嵌套 Mir 合成器超时、在设备树中实现硬件 IOMMU、修复黑屏与 Wi-Fi 卡死问题、恢复电源管理，以及移植 Venus 视频编解码器、Broadcom 蓝牙与高通 `remoteproc` 调制解调器子系统。

### 目标硬件规格
- **设备：** LG Nexus 5 (D820 / D821，代号 `hammerhead`)
- **SoC：** Qualcomm Snapdragon 800 (MSM8974，四核 Krait 400 @ 2.26 GHz)
- **GPU：** Adreno 330（主线 `msm` DRM + Mesa `freedreno`）
- **内存：** 2 GB LPDDR3
- **存储：** 16 GB / 32 GB eMMC
- **Wi-Fi / 蓝牙：** Broadcom BCM4339（SDIO Wi-Fi `brcmfmac` + UART 蓝牙 `hci_uart_bcm`）
- **内核：** 主线 Linux 6.16.12（使用 `LLVM=1` / Clang 22 编译）
- **系统：** Ubuntu Touch 24.04 (Noble)

---

## 2. 嵌套 Mir 合成器与硬件 IOMMU (`qcom-msm8974.dtsi`)

### 2.1 问题现象：`QMirServer - Mir failed to start`
Ubuntu Touch 的显示栈由 `lightdm` 启动 `lomiri-system-compositor` (LSC)，并在其中托管嵌套的 `lomiri --mode=greeter` 会话。即使在 `/usr/bin/lomiri-greeter-wrapper` 中配置了 `EGL_PLATFORM=mesa` 和 `LIBGL_DRIVERS_PATH=/usr/lib/arm-linux-gnueabihf/dri`，嵌套的 `lomiri` 仍会在 10 秒后超时退出：

```text
ERROR: QMirServer - Mir failed to start
```

### 2.2 根本原因：缺少硬件 IOMMU 导致回退到 VRAM Carveout
在没有硬件 IOMMU 的情况下，`msm` DRM 驱动会回退到静态 VRAM carveout 模式：

```text
no IOMMU, fallback to VRAM carveout!
```

在此模式下，`lomiri-system-compositor` 与 `mir1-client-platform-mesa5` 无法跨进程共享 PRIME DMA-BUF 缓冲区，因为离散的物理内存页无法映射到连续的 GPU/MDP 虚拟地址空间。

`arch/arm/boot/dts/qcom/qcom-msm8974.dtsi` 中缺少 `gpu_iommu` 和 `mdp_iommu` 节点，同时 `drivers/iommu/arm/arm-smmu/qcom_iommu.c` 也缺少 MSM8974 专属的 BFB 寄存器序列和 SID 映射。

### 2.3 修复方案：设备树与 `qcom_iommu.c`
在 `arch/arm/boot/dts/qcom/qcom-msm8974.dtsi` 中添加 `gpu_iommu`（`0xfdb10000`）和 `mdp_iommu`（`0xfd928000`）：

```dts
gpu_iommu: iommu@fdb10000 {
	compatible = "qcom,msm8974-gpu-iommu";
	reg = <0xfdb10000 0x2600>;
	#address-cells = <1>;
	#size-cells = <1>;
	#iommu-cells = <1>;
	ranges = <0 0xfdb18000 0x2000>;

	clocks = <&mmcc OXILICX_AHB_CLK>,
		 <&mmcc OXILICX_AXI_CLK>,
		 <&mmcc OXILI_GFX3D_CLK>;
	clock-names = "iface", "bus", "tbu";
	power-domains = <&mmcc OXILICX_GDSC>;

	/* GFX3D_USER */
	iommu-ctx@0 {
		compatible = "qcom,msm-iommu-v1-ns";
		reg = <0x0 0x1000>;
		interrupts = <GIC_SPI 241 IRQ_TYPE_LEVEL_HIGH>;
	};

	/* GFX3D_PRIV */
	iommu-ctx@1000 {
		compatible = "qcom,msm-iommu-v1-ns";
		reg = <0x1000 0x1000>;
		interrupts = <GIC_SPI 241 IRQ_TYPE_LEVEL_HIGH>;
	};
};

mdp_iommu: iommu@fd928000 {
	compatible = "qcom,msm8974-mdp-iommu";
	reg = <0xfd928000 0x2600>;
	#address-cells = <1>;
	#size-cells = <1>;
	#iommu-cells = <1>;
	ranges = <0 0xfd930000 0x1000>;

	clocks = <&mmcc MDSS_AHB_CLK>,
		 <&mmcc MDSS_AXI_CLK>;
	clock-names = "iface", "bus";
	power-domains = <&mmcc MDSS_GDSC>;
	qcom,iommu-secure-id = <1>;

	/* MDP_0 */
	iommu-ctx@0 {
		compatible = "qcom,msm-iommu-v1-ns";
		reg = <0x0 0x1000>;
		interrupts = <GIC_SPI 47 IRQ_TYPE_LEVEL_HIGH>;
	};
};
```

在 `drivers/iommu/arm/arm-smmu/qcom_iommu.c` 中配置 `ARM_V7S` 页表格式、`no_stall = true`、`no_afe = true`、`ctx_restore = true` 以及 GPU SID 映射（`GFX3D_USER` -> `sid 0`、`GFX3D_PRIV` -> `sid 1`）：

```c
static const struct qcom_iommu_sid msm8974_gpu_sids[] = {
	{ .cbndx = 0, .sid = 0 },	/* GFX3D_USER */
	{ .cbndx = 1, .sid = 1 },	/* GFX3D_PRIV */
};

static const struct qcom_iommu_cfg msm8974_gpu_cfg = {
	.no_stall = true,
	.fmt = ARM_V7S,
	.no_afe = true,
	.ctx_restore = true,
	.bfb = msm8974_gpu_bfb,
	.num_bfb = ARRAY_SIZE(msm8974_gpu_bfb),
	.sids = msm8974_gpu_sids,
	.num_sids = ARRAY_SIZE(msm8974_gpu_sids),
};
```

启用硬件 IOMMU 后，`lomiri-system-compositor` 与嵌套 `lomiri --mode=greeter` 之间的 PRIME 缓冲区共享立即恢复正常。

---

## 3. 界面启动：黑屏、背光与电源键

进入桌面环境后，陆续出现了若干显示与电源管理回归问题：

1. **启动应用或屏幕键盘 (OSK) 时黑屏：** 启动任意系统应用（如拨号器）或调出屏幕键盘会导致屏幕完全黑屏。在所有会话组件中强制启用 Mesa 硬件加速（`EGL_PLATFORM=mesa`、`freedreno` DRI）后，黑屏问题彻底解决。
2. **亮度调节：** 手动亮度滑块最初无效，在将背光 sysfs 节点（`lcd-backlight`）与权限正确接入 Ubuntu Touch 电源/显示栈后恢复正常。
3. **电源键休眠与唤醒：** 最初按下电源键无法锁屏或熄屏，随后的一次修改又导致屏幕常黑且无法唤醒。通过调试 `pm8941` 电源键输入事件路由以及 `repowerd` 与 `lomiri-system-compositor` 的熄屏流程，恢复了正常的休眠与唤醒。
4. **Systemd 服务与 AppArmor：** 取消了对 Ubuntu Touch 24.04 关键服务的屏蔽并逐一修复其根本原因。在内核命令行中启用了 AppArmor（`apparmor=1 security=apparmor`），并验证了用于 Waydroid 的 `/dev/binder` 设备节点。

---

## 4. Wi-Fi 启用与系统卡死修复 (`brcmfmac`)

在 Broadcom BCM4339 SDIO 芯片（`sdhc_2`）上启用 Wi-Fi 最初存在两个问题：扫描不到无线接入点，且开启 Wi-Fi 后整个系统严重卡顿。在 `qcom-msm8974-lge-nexus5-hammerhead.dts` 中对齐 `sdhc_2` 设备树属性：

```dts
&sdhc_2 {
	status = "okay";

	max-frequency = <100000000>;
	vmmc-supply = <&vreg_wlan>;
	vqmmc-supply = <&pm8941_s3>;
	non-removable;

	pinctrl-names = "default", "sleep";
	pinctrl-0 = <&sdc2_on>;
	pinctrl-1 = <&sdc2_off>;

	bcrmf@1 {
		compatible = "brcm,bcm4339-fmac", "brcm,bcm4329-fmac";
		reg = <1>;
		brcm,drive-strength = <10>;
	};
};
```

配合匹配的 BCM4339 固件与 NVRAM，`wlan0` 扫描恢复正常，系统卡死现象彻底消除。

---

## 5. 主线外设子系统移植 (Linux 6.16.12)

### 5.1 Venus 硬件视频编解码器 (`qcom-venus`)
1. **Kconfig 与平台数据：** 将 `drivers/media/platform/qcom/venus/Kconfig` 的依赖从 `ARM64` 扩展为 `(ARM || ARM64)` 并启用 `CONFIG_VIDEO_QCOM_VENUS=y`，在 `core.c` 中添加 `msm8974_freq_table` 与 `msm8974_res`。
2. **资源冲突修复 (`-EBUSY`)：** 由于 `venus`（`0xfdc00000`）与 `venus_iommu`（`0xfdc84000`）地址范围重叠，将 `devm_platform_ioremap_resource()` 替换为 `devm_ioremap()`。
3. **1 MB IOVA 预留 (`UC_REGION`)：** 在 `hfi_venus.c`（`venus_interface_queues_init()`）中于 `ifaceq_table` 之前通过 `dmam_alloc_coherent(SZ_1M)` 预留 1 MB IOVA 区域，解决了 `invalid setting for UC_REGION`，实现 `venus_boot_core: ctrl_status=0x1 da=0x00100000 ret=0`。
4. **设备树与固件：** 在 `qcom-msm8974.dtsi` 中添加 `venus: video-codec@fdc00000`，在 `qcom-msm8974-lge-nexus5-hammerhead.dts` 中启用 `&venus`，并通过 `CONFIG_EXTRA_FIRMWARE` 内置 `venus.mdt` 及 `venus.b00`–`venus.b04`。
5. **IOMMU 排查：** `venus_boot()` 与 `venus_boot_core()` 均已成功，但 `hfi_core_init()` 超时（`-110`）。检查 `qcom_iommu.c` 发现 `qcom_iommu_ctx_probe()` 仅识别 `"qcom,msm-iommu-v2-sec"`，而 `qcom-msm8974.dtsi` 中 `VENUS_FW` 使用的是 `"qcom,msm-iommu-v1-sec"`。

### 5.2 蓝牙 (`hci_uart_bcm`)
1. 将 `BCM4339_003.001.009.0079.0339.hcd` 复制为 `firmware/brcm/BCM4335C0.hcd` 并通过 `CONFIG_EXTRA_FIRMWARE` 内置。
2. 在 `qcom-msm8974-lge-nexus5-hammerhead.dts` 中配置蓝牙节点：

```dts
compatible = "brcm,bcm4335a0";
vddio-supply = <&pm8941_s3>;
host-wakeup-gpios = <&tlmm 42 GPIO_ACTIVE_LOW>;
device-wakeup-gpios = <&tlmm 62 GPIO_ACTIVE_LOW>;
shutdown-gpios = <&tlmm 41 GPIO_ACTIVE_HIGH>;
```

3. 在 `drivers/bluetooth/hci_bcm.c` 中为 `"brcm,bcm4335a0"` 绑定 `bcm43438_device_data`（`drive_rts_on_open = true`）。启动时 `hci0` 成功加载固件并识别为 `BCM4339 37.4MHz Google Nexus5-0079 build 0339`（BD Address `43:39:00:07:1F:AC`）。

### 5.3 蜂窝网络、基带 (`remoteproc`) 与 `ofono`
1. 启用 `CONFIG_REMOTEPROC=y`、`CONFIG_QCOM_Q6V5_MSS=y`、`CONFIG_QCOM_Q6V5_ADSP=y`、`CONFIG_QCOM_Q6V5_PAS=y`、`CONFIG_QRTR=y`、`CONFIG_QRTR_SMD=y`、`CONFIG_QRTR_TUN=y`、`CONFIG_RPMSG_QCOM_SMD=y` 和 `CONFIG_RPMSG_CHAR=y`。
2. 将 `mba.*`、`modem.*` 和 `adsp.*` 放入 `/lib/firmware/`，通过 `/sys/class/remoteproc/remoteproc{0,1}/state` 启动后均进入 `running` 状态。
3. 创建 `/etc/systemd/system/ofono.service.d/zz-mainline.conf` 覆盖 `lxc-android-config.conf`：

```ini
[Unit]
Wants=
After=

[Service]
EnvironmentFile=
ExecStart=
ExecStart=/usr/sbin/ofonod -n
```

### 5.4 传感器、电池、音频与外设
- **已验证正常工作：** `max17048` 电量计、`apds9930` 距离与环境光传感器、`mpu6515` 加速度计与陀螺仪、`ak8963` 磁力计、`bmp280` 气压计、`pwm-vibrator`、`rtc0`、`Synaptics PLG218` 触摸屏以及 USB RNDIS、ADB 和 MTP。
- **已在内核/设备树中配置：** `CONFIG_SND_SOC_QDSP6=y` 音频、`CONFIG_VIDEO_QCOM_CAMSS=y` 相机、`CONFIG_NFC_NCI_I2C=y` NFC 以及 `CONFIG_LEDS_LM3642=y` 闪光灯。

---

## 6. 总结

只要为嵌套 Mir 合成器正确配置硬件 IOMMU（`gpu_iommu`、`mdp_iommu`）和 Mesa `freedreno`，在 LG Nexus 5 上运行基于主线 Linux 6.16.12 的 Ubuntu Touch 24.04 是完全可行的。目前图形界面、触控、Wi-Fi、传感器、电池、AppArmor 以及 `remoteproc` 基带/ADSP 启动均已就绪，剩下的最后里程碑是完成 Venus HFI 初始化、蓝牙 `hci0` 重新打开与休眠极性修复，以及 `ofono` 与 QMI/QRTR 的集成。
