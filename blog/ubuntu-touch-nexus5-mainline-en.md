---
layout: blog
title: "Porting Ubuntu Touch 24.04 to LG Nexus 5 on Mainline Linux 6.16"
---

# Porting Ubuntu Touch 24.04 to LG Nexus 5 (hammerhead) on Mainline Linux 6.16
## Nested Mir Compositor, Hardware IOMMU, GPU Acceleration, and Subsystem Bring-Up

*Author: Herman Semenoff ([@GermanAizek](https://github.com/GermanAizek))*  
*Date: December 2026*  
*Language: **English** | [Русский](ubuntu-touch-nexus5-mainline-ru.html) | [中文 (简体)](ubuntu-touch-nexus5-mainline-zh.html)*

[← Back to Blog](index.html) | [Main Page](/)

> **Status Warning:** This port is **very raw, experimental, and not ready for daily use**. Among the remaining UI issues, **the screen turns black when the On-Screen Keyboard (OSK) is invoked**.

---

## 1. Introduction and Objective

The **LG Nexus 5 (hammerhead)**, built around the Qualcomm Snapdragon 800 (**MSM8974**) SoC, originally shipped with Android 4.4 on a frozen 3.4 vendor kernel. Conventional Halium 9.0 ports depend on downstream vendor kernels and `libhybris` translation layers to load proprietary Android userspace blobs. Running **Ubuntu Touch 24.04** on a **mainline Linux 6.16.12 kernel** with open-source Mesa Freedreno (`adreno`) and mainline DRM/KMS (`msm_mdp`) eliminates proprietary graphics blobs and enables modern AppArmor, Waydroid, and upstream kernel subsystems.

This technical article documents the end-to-end engineering process of bringing up Ubuntu Touch 24.04 on the LG Nexus 5 with mainline Linux 6.16.12: from diagnosing nested Mir compositor timeouts and implementing hardware IOMMU in Device Tree, to resolving black-screen regressions, Wi-Fi freezes, power management, and porting Venus video codec, Broadcom Bluetooth, and Qualcomm `remoteproc` modem subsystems.

### Target Hardware Specifications
- **Device:** LG Nexus 5 (D820 / D821, codename `hammerhead`)
- **SoC:** Qualcomm Snapdragon 800 (MSM8974, quad-core Krait 400 @ 2.26 GHz)
- **GPU:** Adreno 330 (mainline `msm` DRM + Mesa `freedreno`)
- **RAM:** 2 GB LPDDR3
- **Storage:** 16 GB / 32 GB eMMC
- **Wi-Fi / Bluetooth:** Broadcom BCM4339 (SDIO Wi-Fi `brcmfmac` + UART Bluetooth `hci_uart_bcm`)
- **Kernel:** Mainline Linux 6.16.12 (compiled with `LLVM=1` / Clang 22)
- **OS:** Ubuntu Touch 24.04 (Noble)

---

## 2. Nested Mir Compositor and Hardware IOMMU (`qcom-msm8974.dtsi`)

### 2.1 The Failure: `QMirServer - Mir failed to start`
Ubuntu Touch's display architecture uses `lightdm` to launch `lomiri-system-compositor` (LSC), which hosts a nested `lomiri --mode=greeter` session. Even with `EGL_PLATFORM=mesa` and `LIBGL_DRIVERS_PATH=/usr/lib/arm-linux-gnueabihf/dri` exported in `/usr/bin/lomiri-greeter-wrapper`, the nested `lomiri` process consistently terminated after a 10-second timeout:

```text
ERROR: QMirServer - Mir failed to start
```

### 2.2 Root Cause: VRAM Carveout Fallback Without Hardware IOMMU
When the `msm` DRM driver initializes without an attached hardware IOMMU, it logs:

```text
no IOMMU, fallback to VRAM carveout!
```

In VRAM carveout mode, `lomiri-system-compositor` and `mir1-client-platform-mesa5` cannot exchange PRIME DMA-BUF file descriptors across process boundaries because scatter-gather physical pages cannot be mapped into a contiguous GPU/MDP virtual address space.

In `arch/arm/boot/dts/qcom/qcom-msm8974.dtsi`, both `gpu_iommu` and `mdp_iommu` were absent, and `drivers/iommu/arm/arm-smmu/qcom_iommu.c` lacked MSM8974-specific BFB (Bus Functional Block) register sequences and Stream ID (SID) tables.

### 2.3 Implementation: Device Tree and `qcom_iommu.c`
We added `gpu_iommu` (`0xfdb10000`) and `mdp_iommu` (`0xfd928000`) to `arch/arm/boot/dts/qcom/qcom-msm8974.dtsi`:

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

In `drivers/iommu/arm/arm-smmu/qcom_iommu.c`, we configured `ARM_V7S` page tables, `no_stall = true`, `no_afe = true`, `ctx_restore = true`, and the GPU SID mapping (`GFX3D_USER` -> `sid 0`, `GFX3D_PRIV` -> `sid 1`):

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

With hardware IOMMU active, `lomiri-system-compositor` and nested `lomiri --mode=greeter` exchanged PRIME buffers cleanly and booted into the Ubuntu Touch shell.

---

## 3. UI Bring-Up: Black Screens, Backlight, and Power Button

Once the nested compositor booted, several display and power-management issues appeared:

1. **Black screen on system app launch and On-Screen Keyboard (OSK):** Launching any system application (for example, the dialer) or invoking the OSK caused the screen to turn black. Tracing the Mir client session showed that nested clients lacked consistent Mesa hardware acceleration (`EGL_PLATFORM=mesa` and `freedreno` DRI). Enforcing Mesa hardware acceleration across all session components eliminated the black-screen transitions.
2. **Backlight and brightness control:** Manual brightness sliders had no effect until the backlight sysfs node (`lcd-backlight`) and permissions were properly exposed to `repowerd` and the Ubuntu Touch display stack.
3. **Power button sleep and wake:** Pressing the power button initially failed to lock or suspend the display, and an intermediate change caused a permanent black screen where the power button could not wake the panel. Debugging `pm8941` power-key input routing and the `repowerd` / `lomiri-system-compositor` display blanking sequence restored reliable sleep and wake transitions.
4. **Systemd daemons and AppArmor:** Masked Ubuntu Touch 24.04 services were unmasked and their underlying failures fixed instead of leaving them disabled. AppArmor was enabled via the kernel command line (`apparmor=1 security=apparmor`), and `/dev/binder` was verified for Waydroid.

---

## 4. Wi-Fi Bring-Up and System Freeze Mitigation (`brcmfmac`)

Enabling Wi-Fi on the Broadcom BCM4339 SDIO chip (`sdhc_2`) initially caused two severe issues:
- Access points were not discovered during setup.
- Enabling Wi-Fi caused the entire system to freeze intermittently.

Inspection of `sdhc_2` and `brcmfmac` pointed to SDIO bus clocking, regulator supplies, and drive strength. Aligning the `sdhc_2` node in `qcom-msm8974-lge-nexus5-hammerhead.dts`:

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

Combined with the matching BCM4339 firmware and NVRAM, `wlan0` scanning stabilized and system-wide freezes disappeared.

---

## 5. Porting Mainline Subsystems (Linux 6.16.12)

### 5.1 Venus Hardware Video Codec (`qcom-venus`)
To enable `/dev/video*` hardware decode and encode on MSM8974:

1. **Kconfig and Platform Data (`drivers/media/platform/qcom/venus/core.c`):** Changed `ARM64` to `(ARM || ARM64)` in `Kconfig`, enabled `CONFIG_VIDEO_QCOM_VENUS=y`, and added `msm8974_freq_table` and `msm8974_res` (`fwname = "venus.mdt"`, clocks `core`, `iface`, `bus`, `ocmem`).
2. **Resource Overlap Fix (`-EBUSY`):** Because `venus` (`0xfdc00000`, size `0xff000`) overlaps `venus_iommu` (`0xfdc84000`), `devm_platform_ioremap_resource()` failed with `-EBUSY`. Replacing it with `devm_ioremap()` resolved the mapping conflict.
3. **1 MB IOVA Reservation (`UC_REGION`):** In `drivers/media/platform/qcom/venus/hfi_venus.c` (`venus_interface_queues_init()`), allocating a 1 MB coherent DMA region (`dmam_alloc_coherent(SZ_1M)`) before `ifaceq_table` fixed `invalid setting for UC_REGION`, yielding `venus_boot_core: ctrl_status=0x1 da=0x00100000 ret=0`.
4. **Device Tree and Firmware:** Added `venus: video-codec@fdc00000` (`GIC_SPI 44`, `VENUS0_*` clocks/GDSC, `iommus = <&venus_iommu 0>`, `memory-region = <&venus_region>`) in `qcom-msm8974.dtsi`, enabled `&venus` in `qcom-msm8974-lge-nexus5-hammerhead.dts`, and embedded `venus.mdt` and `venus.b00` through `venus.b04` via `CONFIG_EXTRA_FIRMWARE`.
5. **IOMMU Context Diagnosis:** Both `venus_boot()` (`qcom_scm_pas_auth_and_reset`) and `venus_boot_core()` succeed, while `hfi_core_init()` times out (`-110`). Inspection of `drivers/iommu/arm/arm-smmu/qcom_iommu.c` showed `qcom_iommu_ctx_probe()` checking only `"qcom,msm-iommu-v2-sec"`, whereas `qcom-msm8974.dtsi` defines `"qcom,msm-iommu-v1-sec"` for `VENUS_FW`.

### 5.2 Bluetooth (`hci_uart_bcm`)
The BCM4339 Bluetooth controller is attached over UART (`serial0-0`) and requires a Broadcom `.hcd` patch file:

1. Extracted `BCM4339_003.001.009.0079.0339.hcd` to `firmware/brcm/BCM4335C0.hcd` and embedded it via `CONFIG_EXTRA_FIRMWARE`.
2. Configured the Device Tree node in `qcom-msm8974-lge-nexus5-hammerhead.dts`:

```dts
compatible = "brcm,bcm4335a0";
vddio-supply = <&pm8941_s3>;
host-wakeup-gpios = <&tlmm 42 GPIO_ACTIVE_LOW>;
device-wakeup-gpios = <&tlmm 62 GPIO_ACTIVE_LOW>;
shutdown-gpios = <&tlmm 41 GPIO_ACTIVE_HIGH>;
```

3. Attached `bcm43438_device_data` (`drive_rts_on_open = true`) to `"brcm,bcm4335a0"` in `drivers/bluetooth/hci_bcm.c`.

At boot, `hci0` loads `brcm/BCM4335C0.hcd`, reports `BCM4339 37.4MHz Google Nexus5-0079 build 0339`, and exposes BD Address `43:39:00:07:1F:AC`.

### 5.3 Cellular, Modem (`remoteproc`), and `ofono`
To bring up the Qualcomm MPSS modem and ADSP without Android `libhybris` RIL:

1. Enabled `CONFIG_REMOTEPROC=y`, `CONFIG_QCOM_Q6V5_MSS=y`, `CONFIG_QCOM_Q6V5_ADSP=y`, `CONFIG_QCOM_Q6V5_PAS=y`, `CONFIG_QRTR=y`, `CONFIG_QRTR_SMD=y`, `CONFIG_QRTR_TUN=y`, `CONFIG_RPMSG_QCOM_SMD=y`, and `CONFIG_RPMSG_CHAR=y`.
2. Copied `mba.*`, `modem.*`, and `adsp.*` to `/lib/firmware/`. Triggering `start` on `/sys/class/remoteproc/remoteproc0/state` (`mpss`) and `remoteproc1/state` (`adsp`) transitions both to `running`.
3. Created `/etc/systemd/system/ofono.service.d/zz-mainline.conf` to override the legacy `lxc-android-config.conf` drop-in so `ofonod` runs natively without Android RIL binder dependencies:

```ini
[Unit]
Wants=
After=

[Service]
EnvironmentFile=
ExecStart=
ExecStart=/usr/sbin/ofonod -n
```

### 5.4 Sensors, Battery, Audio, and Peripherals
- **Verified Working:** `max17048` battery fuel gauge (`/sys/class/power_supply/battery`), `apds9930` proximity/ambient light sensor, `mpu6515` accelerometer/gyroscope, `ak8963` magnetometer, `bmp280` barometer, `pwm-vibrator`, `rtc0`, `Synaptics PLG218` touchscreen, and USB RNDIS/ADB/MTP.
- **Configured in Kernel/DTS:** Enabled `CONFIG_SND_SOC=y`, `CONFIG_SND_SOC_QCOM=y`, `CONFIG_SND_SOC_QDSP6=y` for audio, `CONFIG_MEDIA_CAMERA_SUPPORT=y`, `CONFIG_VIDEO_QCOM_CAMSS=y` with `&cci` for camera, `CONFIG_NFC_NCI_I2C=y` for Broadcom BCM20793M NFC, and `CONFIG_LEDS_LM3642=y` for torchlight/flash.

---

## 6. Conclusion

Running Ubuntu Touch 24.04 on the LG Nexus 5 with mainline Linux 6.16.12 is fully viable once hardware IOMMU (`gpu_iommu`, `mdp_iommu`) and Mesa `freedreno` are wired for nested Mir compositing. Core UI, touch, Wi-Fi, sensors, battery, AppArmor, and `remoteproc` modem/ADSP boot are operational, while Venus HFI initialization, Bluetooth `hci0` reopen/sleep polarity, and `ofono` QMI/QRTR integration remain the final steps toward a complete daily-driver mainline port.
