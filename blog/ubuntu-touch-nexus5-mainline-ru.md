---
layout: blog
title: "Портирование Ubuntu Touch 24.04 на LG Nexus 5 на mainline-ядре Linux 6.16"
---

# Портирование Ubuntu Touch 24.04 на LG Nexus 5 (hammerhead) на mainline-ядре Linux 6.16
## Вложенный композитор Mir, аппаратный IOMMU, GPU-ускорение и запуск подсистем

*Автор: Герман Семёнов ([@GermanAizek](https://github.com/GermanAizek))*  
*Дата: Декабрь 2026*  
*Язык: [English](ubuntu-touch-nexus5-mainline-en.html) | **Русский** | [中文 (简体)](ubuntu-touch-nexus5-mainline-zh.html)*

[← Назад к блогу](index.html) | [Главная страница](/)

> **Предупреждение о статусе:** Порт **очень сырой, экспериментальный и не готов к повседневному использованию**. В частности, среди нерешённых проблем интерфейса сохраняется баг: **экран чернеет при вызове экранной клавиатуры (OSK)**.

---

## 1. Введение и постановка задачи

**LG Nexus 5 (hammerhead)** на базе SoC Qualcomm Snapdragon 800 (**MSM8974**) изначально поставлялся с Android 4.4 и вендорным ядром 3.4. Классические порты Halium 9.0 опираются на устаревшие downstream-ядра и прослойку `libhybris` для загрузки проприетарных графических библиотек Android. Запуск **Ubuntu Touch 24.04** на **mainline-ядре Linux 6.16.12** с открытым стеком Mesa Freedreno (`adreno`) и DRM/KMS (`msm_mdp`) позволяет полностью отказаться от графических блобов и получить современный AppArmor, Waydroid и актуальную кодовую базу ядра.

В этой научно-технической статье подробно разобран процесс портирования Ubuntu Touch 24.04 на LG Nexus 5 на mainline-ядре Linux 6.16.12: от диагностики таймаутов вложенного композитора Mir и реализации аппаратного IOMMU в Device Tree до устранения чёрных экранов, зависаний Wi-Fi, проблем с питанием и портирования видеокодека Venus, Bluetooth и модема через `remoteproc`.

### Характеристики целевого устройства
- **Устройство:** LG Nexus 5 (D820 / D821, кодовое имя `hammerhead`)
- **SoC:** Qualcomm Snapdragon 800 (MSM8974, 4 ядра Krait 400 @ 2.26 ГГц)
- **GPU:** Adreno 330 (mainline `msm` DRM + Mesa `freedreno`)
- **ОЗУ:** 2 ГБ LPDDR3
- **Накопитель:** 16 ГБ / 32 ГБ eMMC
- **Wi-Fi / Bluetooth:** Broadcom BCM4339 (SDIO Wi-Fi `brcmfmac` + UART Bluetooth `hci_uart_bcm`)
- **Ядро:** Mainline Linux 6.16.12 (сборка с `LLVM=1` / Clang 22)
- **ОС:** Ubuntu Touch 24.04 (Noble)

---

## 2. Вложенный композитор Mir и аппаратный IOMMU (`qcom-msm8974.dtsi`)

### 2.1 Проблема: `QMirServer - Mir failed to start`
Графический стек Ubuntu Touch использует `lightdm` для запуска `lomiri-system-compositor` (LSC), внутри которого стартует вложенная сессия `lomiri --mode=greeter`. Даже при заданных `EGL_PLATFORM=mesa` и `LIBGL_DRIVERS_PATH=/usr/lib/arm-linux-gnueabihf/dri` в `/usr/bin/lomiri-greeter-wrapper` вложенный `lomiri` стабильно завершался по 10-секундному таймауту:

```text
ERROR: QMirServer - Mir failed to start
```

### 2.2 Причина: переход в режим VRAM carveout без аппаратного IOMMU
Когда драйвер `msm` DRM инициализируется без подключённого аппаратного IOMMU, в логах ядра фиксируется переход на статический буфер:

```text
no IOMMU, fallback to VRAM carveout!
```

В режиме VRAM carveout процессы `lomiri-system-compositor` и `mir1-client-platform-mesa5` не могут обмениваться файловыми дескрипторами PRIME DMA-BUF, поскольку разрозненные физические страницы памяти невозможно отобразить в единое виртуальное адресное пространство GPU и MDP.

В `arch/arm/boot/dts/qcom/qcom-msm8974.dtsi` отсутствовали узлы `gpu_iommu` и `mdp_iommu`, а в `drivers/iommu/arm/arm-smmu/qcom_iommu.c` не было таблиц BFB-регистров и привязок SID для MSM8974.

### 2.3 Реализация: Device Tree и `qcom_iommu.c`
В `arch/arm/boot/dts/qcom/qcom-msm8974.dtsi` были добавлены узлы `gpu_iommu` (`0xfdb10000`) и `mdp_iommu` (`0xfd928000`):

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

В `drivers/iommu/arm/arm-smmu/qcom_iommu.c` настроены таблицы страниц `ARM_V7S`, флаги `no_stall = true`, `no_afe = true`, `ctx_restore = true` и привязка SID для GPU (`GFX3D_USER` -> `sid 0`, `GFX3D_PRIV` -> `sid 1`):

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

После активации аппаратного IOMMU обмен PRIME-буферами между `lomiri-system-compositor` и вложенным `lomiri --mode=greeter` заработал штатно.

---

## 3. Запуск интерфейса: чёрный экран, подсветка и кнопка питания

После входа в графическую оболочку проявился ряд критических проблем с выводом изображения и управлением питанием:

1. **Чёрный экран при запуске приложений и экранной клавиатуры (OSK):** запуск любого системного приложения (например, номеронабирателя) или вызов экранной клавиатуры приводил к полностью чёрному экрану. Причиной оказалось неполное аппаратное ускорение у вложенных клиентов Mir без `lomiri-direct`. Принудительное включение аппаратного ускорения Mesa (`EGL_PLATFORM=mesa`, `freedreno` DRI) во всех компонентах сессии полностью устранило проблему.
2. **Регулировка яркости:** ползунок ручной яркости не влиял на подсветку экрана до корректной настройки sysfs-узла подсветки (`lcd-backlight`) и прав доступа в стеке `repowerd`.
3. **Кнопка блокировки и сон:** нажатие кнопки питания изначально не переводило экран в спящий режим и не блокировало устройство, а одна из промежуточных правок приводила к постоянному чёрному экрану без пробуждения. Отладка событий ввода `pm8941` и цепочки гашения экрана в `repowerd` и `lomiri-system-compositor` восстановила корректный сон и пробуждение.
4. **Демоны systemd и AppArmor:** замаскированные сервисы Ubuntu Touch 24.04 были размаскированы, а причины их сбоев устранены. В параметры ядра добавлена поддержка AppArmor (`apparmor=1 security=apparmor`), а наличие `/dev/binder` подтверждено для работы Waydroid.

---

## 4. Запуск Wi-Fi и устранение зависаний системы (`brcmfmac`)

Включение Wi-Fi на чипе Broadcom BCM4339 (`sdhc_2`) первоначально вызывало две проблемы:
- Точки доступа не обнаруживались при сканировании.
- При включённом Wi-Fi вся система начинала сильно зависать.

Анализ `sdhc_2` и `brcmfmac` выявил проблемы с тактированием SDIO, питанием и силой тока драйвера линий. Приведение узла `sdhc_2` в `qcom-msm8974-lge-nexus5-hammerhead.dts`:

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

В сочетании с корректными файлами прошивки и NVRAM для BCM4339 это стабилизировало сканирование `wlan0` и полностью убрало фризы системы.

---

## 5. Портирование периферийных подсистем (Linux 6.16.12)

### 5.1 Аппаратный видеокодек Venus (`qcom-venus`)
Для запуска `/dev/video*` на MSM8974 выполнены следующие шаги:

1. **Kconfig и данные платформы (`drivers/media/platform/qcom/venus/core.c`):** зависимость `ARM64` в `Kconfig` расширена до `(ARM || ARM64)`, включён `CONFIG_VIDEO_QCOM_VENUS=y`, добавлены `msm8974_freq_table` и `msm8974_res` (`fwname = "venus.mdt"`, тактовые сигналы `core`, `iface`, `bus`, `ocmem`).
2. **Устранение конфликта ресурсов (`-EBUSY`):** поскольку диапазон `venus` (`0xfdc00000`, размер `0xff000`) перекрывается с `venus_iommu` (`0xfdc84000`), вызов `devm_platform_ioremap_resource()` возвращал `-EBUSY`. Замена на `devm_ioremap()` устранила конфликт.
3. **Резервирование 1 МБ IOVA (`UC_REGION`):** в `drivers/media/platform/qcom/venus/hfi_venus.c` (`venus_interface_queues_init()`) перед `ifaceq_table` выделен 1 МБ когерентной DMA-памяти (`dmam_alloc_coherent(SZ_1M)`), что устранило ошибку `invalid setting for UC_REGION` и дало `venus_boot_core: ctrl_status=0x1 da=0x00100000 ret=0`.
4. **Device Tree и прошивка:** в `qcom-msm8974.dtsi` добавлен узел `venus: video-codec@fdc00000` (`GIC_SPI 44`, `VENUS0_*`, `iommus = <&venus_iommu 0>`, `memory-region = <&venus_region>`), в `qcom-msm8974-lge-nexus5-hammerhead.dts` включён `&venus`, а `venus.mdt` и `venus.b00`–`venus.b04` встроены через `CONFIG_EXTRA_FIRMWARE`.
5. **Диагностика IOMMU:** этапы `venus_boot()` (`qcom_scm_pas_auth_and_reset`) и `venus_boot_core()` проходят успешно, но `hfi_core_init()` завершается по таймауту (`-110`). Анализ `drivers/iommu/arm/arm-smmu/qcom_iommu.c` показал, что `qcom_iommu_ctx_probe()` проверяет только `"qcom,msm-iommu-v2-sec"`, тогда как в `qcom-msm8974.dtsi` для `VENUS_FW` указано `"qcom,msm-iommu-v1-sec"`.

### 5.2 Bluetooth (`hci_uart_bcm`)
Контроллер BCM4339 подключён по UART (`serial0-0`) и требует загрузки `.hcd`-прошивки:

1. Файл `BCM4339_003.001.009.0079.0339.hcd` скопирован в `firmware/brcm/BCM4335C0.hcd` и встроен в ядро через `CONFIG_EXTRA_FIRMWARE`.
2. В `qcom-msm8974-lge-nexus5-hammerhead.dts` настроен узел Bluetooth:

```dts
compatible = "brcm,bcm4335a0";
vddio-supply = <&pm8941_s3>;
host-wakeup-gpios = <&tlmm 42 GPIO_ACTIVE_LOW>;
device-wakeup-gpios = <&tlmm 62 GPIO_ACTIVE_LOW>;
shutdown-gpios = <&tlmm 41 GPIO_ACTIVE_HIGH>;
```

3. В `drivers/bluetooth/hci_bcm.c` к `"brcm,bcm4335a0"` привязана структура `bcm43438_device_data` (`drive_rts_on_open = true`).

При загрузке `hci0` успешно загружает `brcm/BCM4335C0.hcd`, определяется как `BCM4339 37.4MHz Google Nexus5-0079 build 0339` и получает адрес `43:39:00:07:1F:AC`.

### 5.3 Сотовая связь, модем (`remoteproc`) и `ofono`
Для запуска модема Qualcomm MPSS и ADSP без Android `libhybris` RIL:

1. Включены `CONFIG_REMOTEPROC=y`, `CONFIG_QCOM_Q6V5_MSS=y`, `CONFIG_QCOM_Q6V5_ADSP=y`, `CONFIG_QCOM_Q6V5_PAS=y`, `CONFIG_QRTR=y`, `CONFIG_QRTR_SMD=y`, `CONFIG_QRTR_TUN=y`, `CONFIG_RPMSG_QCOM_SMD=y` и `CONFIG_RPMSG_CHAR=y`.
2. Файлы `mba.*`, `modem.*` и `adsp.*` размещены в `/lib/firmware/`. Запись `start` в `/sys/class/remoteproc/remoteproc0/state` (`mpss`) и `remoteproc1/state` (`adsp`) переводит оба процессора в состояние `running`.
3. Создан drop-in `/etc/systemd/system/ofono.service.d/zz-mainline.conf`, переопределяющий `lxc-android-config.conf` для запуска `ofonod` без Android RIL binder:

```ini
[Unit]
Wants=
After=

[Service]
EnvironmentFile=
ExecStart=
ExecStart=/usr/sbin/ofonod -n
```

### 5.4 Датчики, батарея, звук и периферия
- **Проверены в работе:** контроллер батареи `max17048` (`/sys/class/power_supply/battery`), датчик приближения и освещённости `apds9930`, акселерометр и гироскоп `mpu6515`, магнитометр `ak8963`, барометр `bmp280`, `pwm-vibrator`, `rtc0`, сенсорный экран `Synaptics PLG218`, а также USB RNDIS, ADB и MTP.
- **Настроены в ядре и DTS:** включены `CONFIG_SND_SOC=y`, `CONFIG_SND_SOC_QCOM=y`, `CONFIG_SND_SOC_QDSP6=y` для звука, `CONFIG_MEDIA_CAMERA_SUPPORT=y`, `CONFIG_VIDEO_QCOM_CAMSS=y` и `&cci` для камеры, `CONFIG_NFC_NCI_I2C=y` для NFC Broadcom BCM20793M и `CONFIG_LEDS_LM3642=y` для вспышки и фонарика.

---

## 6. Заключение

Запуск Ubuntu Touch 24.04 на LG Nexus 5 с mainline-ядром Linux 6.16.12 полностью работоспособен при условии корректной настройки аппаратного IOMMU (`gpu_iommu`, `mdp_iommu`) и Mesa `freedreno` для вложенного композитора Mir. Графический интерфейс, тачскрин, Wi-Fi, датчики, батарея, AppArmor и запуск модема/ADSP через `remoteproc` уже работают, а финальными шагами к полноценному ежедневному использованию остаются завершение инициализации Venus HFI, повторное открытие `hci0` в Bluetooth и интеграция `ofono` с QMI/QRTR.
