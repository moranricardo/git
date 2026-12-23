# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-23-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (175)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_kernel_samsung_exynos850]** scsc: Defer forward beacon abort on resume to device_wq *(ID: [523803](https://review.lineageos.org/c/523803))*
- **[LineageOS/android_kernel_samsung_exynos9820]** drivers: mfc: Backport fake encoder source handling *(ID: [518695](https://review.lineageos.org/c/518695))*
- **[LineageOS/android_kernel_samsung_exynos9820]** drivers: mfc: Implement IOCTL for getting real-time priority *(ID: [518694](https://review.lineageos.org/c/518694))*
- **[LineageOS/android_kernel_samsung_exynos9820]** mfc: Add support for c2 *(ID: [512998](https://review.lineageos.org/c/512998))*
- **[LineageOS/android_kernel_samsung_exynos9820]** arm64: exynos9820*_defconfig: Enable CONFIG_SECURITYFS *(ID: [512634](https://review.lineageos.org/c/512634))*
- **[LineageOS/android_kernel_samsung_exynos9820]** mali: Disable duplicate __poll_t type definition *(ID: [512662](https://review.lineageos.org/c/512662))*
- **[LineageOS/android_kernel_samsung_exynos9820]** Merge remote-tracking branch 'phoenix/android-4.14-phoenix' into lineage-24.0 *(ID: [512406](https://review.lineageos.org/c/512406))*
- **[LineageOS/android_kernel_amlogic_common_drivers]** arm64: configs: Remove nicepool_defconfig *(ID: [522452](https://review.lineageos.org/c/522452))*
- **[LineageOS/android_device_essential_gem]** gem: overlay: Fixed status bar glitch for apps that access internal resource dimen *(ID: [518730](https://review.lineageos.org/c/518730))*
- **[LineageOS/android_device_fairphone_FP6]** FP6: rootdir: Fix camera access to OIS focus drift node *(ID: [523795](https://review.lineageos.org/c/523795))*
- **[LineageOS/android_kernel_fairphone_sm7635-devicetrees]** ARM: dts: msm: Set the default brightness for FP6 *(ID: [523794](https://review.lineageos.org/c/523794))*
- **[LineageOS/android_kernel_fairphone_sm7635-devicetrees]** ARM: dts: msm: Raise the brightness scale to 8191 for FP6 *(ID: [523793](https://review.lineageos.org/c/523793))*
- **[LineageOS/android_kernel_fairphone_sm7635-devicetrees]** ARM: dts: msm: Lower the maximum backlight level for FP6 *(ID: [523792](https://review.lineageos.org/c/523792))*
- **[LineageOS/android_kernel_fairphone_sm7635-devicetrees]** Revert "[FPS-3248][display] Fix the issue that AOD screen flickers and is more brighter[2/2]" *(ID: [523791](https://review.lineageos.org/c/523791))*
- **[LineageOS/android_kernel_fairphone_sm7635-modules]** disp: msm: sde: Revert stock's backlight curve mapping *(ID: [523790](https://review.lineageos.org/c/523790))*
- **[LineageOS/android_kernel_fairphone_sm7635-modules]** disp: msm: dsi: Add qcom,mdss-brightness-default-level property *(ID: [523789](https://review.lineageos.org/c/523789))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Use macros where possible *(ID: [522585](https://review.lineageos.org/c/522585))*
- **[LineageOS/android_device_oneplus_lexus]** fixup! lexus: Expose ultra high resolution camera sizes *(ID: [523778](https://review.lineageos.org/c/523778))*
- **[LineageOS/android_device_oneplus_lexus]** fixup! lexus: Ship camera media profiles for cliffs variants *(ID: [518795](https://review.lineageos.org/c/518795))*
- **[LineageOS/android_hardware_qcom_audio-ar]** core: Run the oplus record algorithm on fast record streams *(ID: [523772](https://review.lineageos.org/c/523772))*
- **[LineageOS/android_hardware_qcom_audio-ar]** core: Run the oplus record algorithm on PCM record streams *(ID: [523771](https://review.lineageos.org/c/523771))*
- **[LineageOS/android_hardware_qcom_audio-ar]** platform: Pass the screen rotation to the oplus PAL *(ID: [523770](https://review.lineageos.org/c/523770))*
- **[LineageOS/android_hardware_qcom_audio-ar]** core: Pass the audio mode and voice capture state to the oplus PAL *(ID: [523769](https://review.lineageos.org/c/523769))*
- **[LineageOS/android_vendor_qcom_opensource_arpal-lx]** pal: Fix the oplus default battery voltage *(ID: [523762](https://review.lineageos.org/c/523762))*
- **[LineageOS/android_kernel_motorola_sm6375]** input: touchscreen: ili9882_mmi: Rework gesture node *(ID: [520008](https://review.lineageos.org/c/520008))*
- **[LineageOS/android_kernel_motorola_sm6375]** input: touchscreen: ili9882_mmi: Disable dt-gesture sensor when using dt2w control *(ID: [520007](https://review.lineageos.org/c/520007))*
- **[LineageOS/android_kernel_motorola_sm6375]** input: touchscreen: ili9882_mmi: Remove unused state_mutex *(ID: [520006](https://review.lineageos.org/c/520006))*
- **[LineageOS/android_kernel_motorola_sm6375]** input: touchscreen: ili9882_mmi: Import double tap control from ilitek_v3_mmi *(ID: [520005](https://review.lineageos.org/c/520005))*
- **[LineageOS/android_kernel_motorola_sm6375]** arm64: dts: corfur: Drop touchscreen class entry names *(ID: [520004](https://review.lineageos.org/c/520004))*
- **[LineageOS/android_kernel_motorola_sm6375]** treewide: Setup inline build for corfur modules *(ID: [515376](https://review.lineageos.org/c/515376))*

</details>

## 📱 Línea Motorola Activa (93)

<details>
<summary><b>Click para desplegar cambios Motorola</b></summary>

- **[LineageOS/android_hardware_motorola]** sepolicy: Use macros where possible *(ID: [522585](https://review.lineageos.org/c/522585))*
- **[LineageOS/android_kernel_motorola_sm6375]** input: touchscreen: ili9882_mmi: Rework gesture node *(ID: [520008](https://review.lineageos.org/c/520008))*
- **[LineageOS/android_kernel_motorola_sm6375]** input: touchscreen: ili9882_mmi: Disable dt-gesture sensor when using dt2w control *(ID: [520007](https://review.lineageos.org/c/520007))*
- **[LineageOS/android_kernel_motorola_sm6375]** input: touchscreen: ili9882_mmi: Remove unused state_mutex *(ID: [520006](https://review.lineageos.org/c/520006))*
- **[LineageOS/android_kernel_motorola_sm6375]** input: touchscreen: ili9882_mmi: Import double tap control from ilitek_v3_mmi *(ID: [520005](https://review.lineageos.org/c/520005))*
- **[LineageOS/android_kernel_motorola_sm6375]** arm64: dts: corfur: Drop touchscreen class entry names *(ID: [520004](https://review.lineageos.org/c/520004))*
- **[LineageOS/android_kernel_motorola_sm6375]** treewide: Setup inline build for corfur modules *(ID: [515376](https://review.lineageos.org/c/515376))*
- **[LineageOS/android_kernel_motorola_sm6375]** fixup!: arm/dts: add pm7250b_qg PSY_IIO_SOH chan *(ID: [515375](https://review.lineageos.org/c/515375))*
- **[LineageOS/android_kernel_motorola_sm6375]** arm64: configs: corfur: Build moto kernel modules *(ID: [515374](https://review.lineageos.org/c/515374))*
- **[LineageOS/android_kernel_motorola_sm6375]** input: touchscreen: ili9882_mmi: Fix bad #elif *(ID: [515180](https://review.lineageos.org/c/515180))*
- **[LineageOS/android_kernel_motorola_sm6375]** arm64: configs: cypfq: Build moto kernel modules *(ID: [515179](https://review.lineageos.org/c/515179))*
- **[LineageOS/android_kernel_motorola_sm6375]** input: touchscreen: ili9882_mmi: Fix strict-prototypes error *(ID: [515178](https://review.lineageos.org/c/515178))*
- **[LineageOS/android_kernel_motorola_sm6375]** treewide: Setup inline build for cypfq modules *(ID: [515177](https://review.lineageos.org/c/515177))*
- **[LineageOS/android_device_motorola_sm6375-common]** sm6375-common: overlay: Commonize default refresh rate *(ID: [523759](https://review.lineageos.org/c/523759))*
- **[LineageOS/android_device_motorola_sm6375-common]** sm6375-common: overlay: Decommonize min & peak refresh rate toggles *(ID: [523758](https://review.lineageos.org/c/523758))*
- **[LineageOS/android_device_motorola_sm6375-common]** sm6375-common: Align audio props with stock *(ID: [523757](https://review.lineageos.org/c/523757))*
- **[LineageOS/android_device_motorola_sm6375-common]** sm6375-common: Rework SurfaceFlinger props *(ID: [523756](https://review.lineageos.org/c/523756))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: overlay: Commonize default refresh rate *(ID: [523755](https://review.lineageos.org/c/523755))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: overlay: Enable min & peak refresh rate toggle in Settings *(ID: [523754](https://review.lineageos.org/c/523754))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: Update init scripts *(ID: [523753](https://review.lineageos.org/c/523753))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: Align audio props with stock *(ID: [523752](https://review.lineageos.org/c/523752))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: Rework SurfaceFlinger props *(ID: [523751](https://review.lineageos.org/c/523751))*
- **[LineageOS/android_device_motorola_rhodep]** rhodep: overlay: Commonize default refresh rate *(ID: [523750](https://review.lineageos.org/c/523750))*
- **[LineageOS/android_device_motorola_rhodep]** rhodep: overlay: Enable min & peak refresh rate toggle in Settings *(ID: [523749](https://review.lineageos.org/c/523749))*
- **[LineageOS/android_device_motorola_rhodep]** rhodep: Align audio props with stock *(ID: [523748](https://review.lineageos.org/c/523748))*
- **[LineageOS/android_device_motorola_rhodep]** rhodep: Rework SurfaceFlinger props *(ID: [523747](https://review.lineageos.org/c/523747))*
- **[LineageOS/android_device_motorola_milanf]** milanf: overlay: Commonize default refresh rate *(ID: [523746](https://review.lineageos.org/c/523746))*
- **[LineageOS/android_device_motorola_milanf]** milanf: overlay: Enable min & peak refresh rate toggle in Settings *(ID: [523745](https://review.lineageos.org/c/523745))*
- **[LineageOS/android_device_motorola_milanf]** milanf: Align audio props with stock *(ID: [523744](https://review.lineageos.org/c/523744))*
- **[LineageOS/android_device_motorola_milanf]** milanf: Rework SurfaceFlinger props *(ID: [523743](https://review.lineageos.org/c/523743))*

</details>

---
*Generado automáticamente por Ra Pulse*
