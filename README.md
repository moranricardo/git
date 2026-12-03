# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-03-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (254)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_kernel_amlogic_common_drivers]** dma-buf-heaps: secure: Size fresh legacy v2 handles to the frame *(ID: [516727](https://review.lineageos.org/c/516727))*
- **[LineageOS/android_system_bt]** Fix SDP server heap buffer overflow *(ID: [502444](https://review.lineageos.org/c/502444))*
- **[LineageOS/android_system_bt]** Fuzz: Fix overflow in SDP_addAttribute *(ID: [502443](https://review.lineageos.org/c/502443))*
- **[LineageOS/android_system_bt]** Fix an OOB bug in remove_sdp_record *(ID: [502442](https://review.lineageos.org/c/502442))*
- **[LineageOS/android_kernel_google_molly]** molly_defconfig: Disable athome BT remote splitter *(ID: [516739](https://review.lineageos.org/c/516739))*
- **[LineageOS/android_kernel_qcom_sm8150]** drm/msm/dp: Preserve extended DPCD link caps and reset DSC/FEC on modeset *(ID: [516703](https://review.lineageos.org/c/516703))*
- **[LineageOS/android_kernel_qcom_sm8150]** drm/msm/dp: Fix 10-bpc DSC link packing, TU, DTO, and PPS parameters *(ID: [516702](https://review.lineageos.org/c/516702))*
- **[LineageOS/android_kernel_qcom_sm8150]** drm/msm/dp: Enable widebus when DisplayPort DSC is active *(ID: [516701](https://review.lineageos.org/c/516701))*
- **[LineageOS/android_kernel_qcom_sm8150]** drm/msm/sde: Fix DSC_ENC target bpp 6.4 fixed-point encoding *(ID: [516700](https://review.lineageos.org/c/516700))*
- **[LineageOS/android_kernel_nvidia_kernel-nx]** input: joycon-serdev: ensure UART rumble stop packets are delivered *(ID: [516710](https://review.lineageos.org/c/516710))*
- **[LineageOS/android_kernel_daylight_mt6789]** rt9471: Continue probe if IRQ registration fails *(ID: [516023](https://review.lineageos.org/c/516023))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_exynos]** exynos: Add kernel-6.6-headers *(ID: [500403](https://review.lineageos.org/c/500403))*
- **[LineageOS/android_kernel_build_bazel_mgk_rules]** bazel_mgk_rules: Enforce KMI trim for all platforms *(ID: [516688](https://review.lineageos.org/c/516688))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** [ALPS09654558] kernel: kleaf: remove ethernet-related ko *(ID: [516687](https://review.lineageos.org/c/516687))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** [ALPS09654558] arm64: configs: mediatek: disable ethernet function *(ID: [516686](https://review.lineageos.org/c/516686))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** ANDROID: Export led_set_brightness_nosleep symbol to ABI *(ID: [516685](https://review.lineageos.org/c/516685))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** ANDROID: Drop dupplicated ABI symbols list *(ID: [516684](https://review.lineageos.org/c/516684))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** BUILD.bazel: Add extra KMI rules from mgk 6.12 *(ID: [516507](https://review.lineageos.org/c/516507))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** BUILD.bazel: Move bazel_mgk_rules to vendor/mediatek *(ID: [516201](https://review.lineageos.org/c/516201))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** BUILD.bazel: Remove vendor/mediatek from mtk_uapi_tarball genrule *(ID: [516196](https://review.lineageos.org/c/516196))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** kleaf: Define MediaTek external module path with EXT_MODULES_REPO_PATH *(ID: [516195](https://review.lineageos.org/c/516195))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** kleaf: Stop referrencing unwanted MediaTek external modules *(ID: [516194](https://review.lineageos.org/c/516194))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** kleaf: Don't hardcode path to kernel_device_modules-6.6 *(ID: [516193](https://review.lineageos.org/c/516193))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** kleaf: Get rid of @mgk_info *(ID: [516192](https://review.lineageos.org/c/516192))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** kleaf: Hardcode the GKI kernel path to common *(ID: [516191](https://review.lineageos.org/c/516191))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** treewide: Drop legacy bash build scripts and BSP leftovers *(ID: [516190](https://review.lineageos.org/c/516190))*
- **[LineageOS/android_kernel_motorola_sm8475-modules]** Reapply "msm: camera: common: Fix buffer validation check" *(ID: [516370](https://review.lineageos.org/c/516370))*
- **[LineageOS/android_kernel_qcom_sm8450]** Merge remote-tracking branch 'common/android12-5.10-lts' into HEAD *(ID: [516677](https://review.lineageos.org/c/516677))*
- **[LineageOS/android_kernel_qcom_sm8550]** Merge remote-tracking branch 'common/android13-5.15-lts' into HEAD *(ID: [516676](https://review.lineageos.org/c/516676))*
- **[LineageOS/android_hardware_oplus]** esim: Add a shim to restore the switch state on first boot *(ID: [515658](https://review.lineageos.org/c/515658))*

</details>

## 📱 Línea Motorola Activa (57)

<details>
<summary><b>Click para desplegar cambios Motorola</b></summary>

- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Tree restructuring *(ID: [516697](https://review.lineageos.org/c/516697))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Revert "symlink vendor/fsg to system_root" *(ID: [516725](https://review.lineageos.org/c/516725))*
- **[LineageOS/android_device_motorola_sm6475-common]** motorola: Add aidl fingerprint wrapper *(ID: [509499](https://review.lineageos.org/c/509499))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Add stylus driver deps in recovery *(ID: [509495](https://review.lineageos.org/c/509495))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Address charge only neverallows *(ID: [509493](https://review.lineageos.org/c/509493))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Drop QESDK *(ID: [516699](https://review.lineageos.org/c/516699))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Update qcom scripts from W1UQ36H.73-6 *(ID: [509456](https://review.lineageos.org/c/509456))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Drop unused capabilityconfigstore HAL *(ID: [516698](https://review.lineageos.org/c/516698))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Update audio configs for hal upgrade *(ID: [509471](https://review.lineageos.org/c/509471))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Load tipc module *(ID: [509497](https://review.lineageos.org/c/509497))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Don't explicitly set as an AB target *(ID: [516696](https://review.lineageos.org/c/516696))*
- **[LineageOS/android_device_motorola_sm6475-common]** sm6475-common: Drop PRODUCT_PACKAGES_DEBUG entry *(ID: [516695](https://review.lineageos.org/c/516695))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** [ALPS09654558] kernel: kleaf: remove ethernet-related ko *(ID: [516687](https://review.lineageos.org/c/516687))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** [ALPS09654558] arm64: configs: mediatek: disable ethernet function *(ID: [516686](https://review.lineageos.org/c/516686))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** ANDROID: Export led_set_brightness_nosleep symbol to ABI *(ID: [516685](https://review.lineageos.org/c/516685))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** ANDROID: Drop dupplicated ABI symbols list *(ID: [516684](https://review.lineageos.org/c/516684))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** BUILD.bazel: Add extra KMI rules from mgk 6.12 *(ID: [516507](https://review.lineageos.org/c/516507))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** BUILD.bazel: Move bazel_mgk_rules to vendor/mediatek *(ID: [516201](https://review.lineageos.org/c/516201))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** BUILD.bazel: Remove vendor/mediatek from mtk_uapi_tarball genrule *(ID: [516196](https://review.lineageos.org/c/516196))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** kleaf: Define MediaTek external module path with EXT_MODULES_REPO_PATH *(ID: [516195](https://review.lineageos.org/c/516195))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** kleaf: Stop referrencing unwanted MediaTek external modules *(ID: [516194](https://review.lineageos.org/c/516194))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** kleaf: Don't hardcode path to kernel_device_modules-6.6 *(ID: [516193](https://review.lineageos.org/c/516193))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** kleaf: Get rid of @mgk_info *(ID: [516192](https://review.lineageos.org/c/516192))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** kleaf: Hardcode the GKI kernel path to common *(ID: [516191](https://review.lineageos.org/c/516191))*
- **[LineageOS/android_kernel_motorola_lamu-modules]** treewide: Drop legacy bash build scripts and BSP leftovers *(ID: [516190](https://review.lineageos.org/c/516190))*
- **[LineageOS/android_kernel_motorola_sm8475-modules]** Reapply "msm: camera: common: Fix buffer validation check" *(ID: [516370](https://review.lineageos.org/c/516370))*
- **[LineageOS/android_hardware_motorola]** sepolicy: qti: Label panelBLExponent display node *(ID: [516629](https://review.lineageos.org/c/516629))*
- **[LineageOS/android_hardware_motorola]** sepolicy: qti: Make hal_sensors_default a graphics composer client *(ID: [516630](https://review.lineageos.org/c/516630))*
- **[LineageOS/android_kernel_motorola_sm8750-devicetrees]** display: Remove cmd mode from nt37706 60Hz timings *(ID: [516645](https://review.lineageos.org/c/516645))*
- **[LineageOS/android_kernel_motorola_sm8750-modules]** motorola: power: mmi_glink_charger: Implement show for force_charging_disable *(ID: [516627](https://review.lineageos.org/c/516627))*

</details>

---
*Generado automáticamente por Ra Pulse*
