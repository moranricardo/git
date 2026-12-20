# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-20-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (285)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_hardware_samsung_slsi-linaro_config]** exynos2100: clean up unused configs *(ID: [523240](https://review.lineageos.org/c/523240))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_graphics]** libhwc2.1: Don't close the M2M acquire fence twice on failure *(ID: [520230](https://review.lineageos.org/c/520230))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_graphics]** libhwc2.1: exynos3830: Keep the scaler output buffers when idle *(ID: [520231](https://review.lineageos.org/c/520231))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: tracing: Make trace_marker{,_raw} stream-like *(ID: [523237](https://review.lineageos.org/c/523237))*
- **[LineageOS/android_vendor_lineage]** kernel: Fix copying modules to recovery *(ID: [514934](https://review.lineageos.org/c/514934))*
- **[LineageOS/android_vendor_lineage]** kernel: Fix kernel platform sanity checks *(ID: [514933](https://review.lineageos.org/c/514933))*
- **[LineageOS/android_vendor_lineage]** kernel: Fix prebuilt kernel in copy-files check *(ID: [515116](https://review.lineageos.org/c/515116))*
- **[LineageOS/android_packages_apps_Launcher3]** trust: Fix sorting of apps list *(ID: [523230](https://review.lineageos.org/c/523230))*
- **[LineageOS/android_vendor_qcom_opensource_audio-hal_st-hal]** st-hal: Fix dbg_trace_max_lab_reads duplicate *(ID: [518494](https://review.lineageos.org/c/518494))*
- **[LineageOS/android_hardware_qcom_audio]** hal: Fix multiple definition build errors *(ID: [518493](https://review.lineageos.org/c/518493))*
- **[LineageOS/android_kernel_ayn_cq8725s-devicetrees]** ARM: dts: qcom: update hysteresis for bcl mitigation thermal zones for sun and kera *(ID: [523080](https://review.lineageos.org/c/523080))*
- **[LineageOS/android_hardware_qcom_audio]** post_proc: Load the primary HAL via libhardware *(ID: [523226](https://review.lineageos.org/c/523226))*
- **[LineageOS/android_kernel_ayn_cq8725s-modules]** touch: Add Himax hxchipset touch driver *(ID: [516096](https://review.lineageos.org/c/516096))*
- **[LineageOS/android_device_retroidpocket_cq7790s-common]** cq7790s-common: Fix WFD blobs for Android 17 libgui ABI *(ID: [522802](https://review.lineageos.org/c/522802))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** camera: cam_isp: Remove premature aux fence pruning on ishtar *(ID: [523220](https://review.lineageos.org/c/523220))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** camera: cam_isp: Set bufdone_shift on VFE780 RDI and PDAF outputs *(ID: [523219](https://review.lineageos.org/c/523219))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** camera: cam_sensor: Stop clamping ishtar sensor pipeline delay to 1 *(ID: [523218](https://review.lineageos.org/c/523218))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** camera: cam_eeprom: Honor page and pageen delays during memory read *(ID: [523217](https://review.lineageos.org/c/523217))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** audio-kernel: Move kernel-internal cs35l41.h out of uapi *(ID: [523216](https://review.lineageos.org/c/523216))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** st: se-gpio: Import ST54SPI GPIO driver *(ID: [523215](https://review.lineageos.org/c/523215))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** st: nfc: Add securemsm symvers dependency *(ID: [523214](https://review.lineageos.org/c/523214))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** NFC: driver: Update to reach the 130-20230407-23W14p0 patch level *(ID: [523213](https://review.lineageos.org/c/523213))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** st: nfc: Import ST54K NFC driver *(ID: [523212](https://review.lineageos.org/c/523212))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** camera-kernel: cam_ois: Fix struct cam_ois_opcode ABI layout *(ID: [523211](https://review.lineageos.org/c/523211))*
- **[LineageOS/android_kernel_qcom_msm8998]** BACKPORT: arm64: compat: Update compat syscalls *(ID: [523176](https://review.lineageos.org/c/523176))*
- **[LineageOS/android_kernel_qcom_msm8998]** generic syscalls: Wire up statx syscall *(ID: [523175](https://review.lineageos.org/c/523175))*
- **[LineageOS/android_kernel_qcom_msm8998]** BACKPORT: arch: add pidfd and io_uring syscalls everywhere *(ID: [523174](https://review.lineageos.org/c/523174))*
- **[LineageOS/android_kernel_qcom_msm8998]** sdfat: Lower kernel version check for `sdfat_getattr` from 4.11 to 4.4 *(ID: [523178](https://review.lineageos.org/c/523178))*
- **[LineageOS/android_kernel_qcom_msm8998]** statx: Add a system call to make enhanced file info available *(ID: [523173](https://review.lineageos.org/c/523173))*
- **[LineageOS/android_kernel_xiaomi_sm8550-modules]** qcom: camera: Add ishtar support from sheng-u-oss *(ID: [523210](https://review.lineageos.org/c/523210))*

</details>

## 📱 Línea Motorola Activa (83)

<details>
<summary><b>Click para desplegar cambios Motorola</b></summary>

- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: modules: Load new qcom_pdr_msg *(ID: [522786](https://review.lineageos.org/c/522786))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Build MotoActions *(ID: [519516](https://review.lineageos.org/c/519516))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Use legacy libion implementation *(ID: [519462](https://review.lineageos.org/c/519462))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Pull updates from W1VAS36.62-22-16-1-20 *(ID: [522794](https://review.lineageos.org/c/522794))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Remove moto charger *(ID: [522793](https://review.lineageos.org/c/522793))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Build kernel with bazel *(ID: [522792](https://review.lineageos.org/c/522792))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: libtinyxml2-v34 -> libtinyxml2-v36 *(ID: [522791](https://review.lineageos.org/c/522791))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: fingerprint: Disable HBM when the operation completes *(ID: [522790](https://review.lineageos.org/c/522790))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: fingerprint: Let the framework send display touches *(ID: [522789](https://review.lineageos.org/c/522789))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Set scsi_mod.scan=sync *(ID: [522788](https://review.lineageos.org/c/522788))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Decommonize device-specific modules from lists *(ID: [522787](https://review.lineageos.org/c/522787))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Do not force HWC copy for virtual displays *(ID: [522785](https://review.lineageos.org/c/522785))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Enable bluetooth.profile.hid.device.enabled *(ID: [522784](https://review.lineageos.org/c/522784))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: fstab: Drop AVB keys *(ID: [522783](https://review.lineageos.org/c/522783))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Drop BOARD_MOVE_GSI_AVB_KEYS_TO_VENDOR_BOOT *(ID: [522782](https://review.lineageos.org/c/522782))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Rename MotoNrEnabler to MotoExtTelephony *(ID: [522781](https://review.lineageos.org/c/522781))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Revert "symlink vendor/fsg to system_root" *(ID: [516725](https://review.lineageos.org/c/516725))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Add aidl fingerprint wrapper *(ID: [509499](https://review.lineageos.org/c/509499))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Build QTI vibrator HAL *(ID: [509496](https://review.lineageos.org/c/509496))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Import qcom perf boosts into powerhint.json *(ID: [509494](https://review.lineageos.org/c/509494))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Address charge only neverallows *(ID: [509493](https://review.lineageos.org/c/509493))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Let all possible soundfx modules be built from sources *(ID: [509492](https://review.lineageos.org/c/509492))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Selective property updates *(ID: [509491](https://review.lineageos.org/c/509491))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Kang bluetooth blobs from pdx257 *(ID: [509490](https://review.lineageos.org/c/509490))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Build libaudioaidlcommon.vendor *(ID: [509489](https://review.lineageos.org/c/509489))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Undo audio aidl entanglement *(ID: [509488](https://review.lineageos.org/c/509488))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Shim prebuilt libaudioserviceexampleimpl *(ID: [509487](https://review.lineageos.org/c/509487))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Enable IHalAdapterVendorExtension (IHAVE) *(ID: [509486](https://review.lineageos.org/c/509486))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Depend on android.hardware.graphics.common-V7 *(ID: [509485](https://review.lineageos.org/c/509485))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Remove libqtigefar from dependency check *(ID: [509484](https://review.lineageos.org/c/509484))*

</details>

---
*Generado automáticamente por Ra Pulse*
