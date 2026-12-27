# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-27-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (152)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_kernel_ayn_qcs8550-devicetrees]** qcom: kalama: Force enable CDSP *(ID: [522489](https://review.lineageos.org/c/522489))*
- **[LineageOS/android_device_lineage_atv]** atv: Fix end of files *(ID: [524419](https://review.lineageos.org/c/524419))*
- **[LineageOS/android_kernel_qcom_sm8250]** BACKPORT: FROMGIT: binder: frozen notification *(ID: [524122](https://review.lineageos.org/c/524122))*
- **[LineageOS/android_kernel_qcom_sm8250]** BACKPORT: binder: Create safe versions of binder log files *(ID: [524135](https://review.lineageos.org/c/524135))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: binder: Refactor binder_node print synchronization *(ID: [524134](https://review.lineageos.org/c/524134))*
- **[LineageOS/android_kernel_qcom_sm8250]** ANDROID: binder: fix minimum node priority comparison *(ID: [524133](https://review.lineageos.org/c/524133))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: binder: Return EFAULT if we fail BINDER_ENABLE_ONEWAY_SPAM_DETECTION *(ID: [524132](https://review.lineageos.org/c/524132))*
- **[LineageOS/android_kernel_qcom_sm8250]** BACKPORT: FROMGIT: binder: add delivered_freeze to debugfs output *(ID: [524131](https://review.lineageos.org/c/524131))*
- **[LineageOS/android_kernel_qcom_sm8250]** BACKPORT: FROMGIT: binder: fix memleak of proc->delivered_freeze *(ID: [524130](https://review.lineageos.org/c/524130))*
- **[LineageOS/android_kernel_qcom_sm8250]** FROMGIT: binder: allow freeze notification for dead nodes *(ID: [524129](https://review.lineageos.org/c/524129))*
- **[LineageOS/android_kernel_qcom_sm8250]** FROMGIT: binder: fix BINDER_WORK_CLEAR_FREEZE_NOTIFICATION debug logs *(ID: [524128](https://review.lineageos.org/c/524128))*
- **[LineageOS/android_kernel_qcom_sm8250]** FROMGIT: binder: fix BINDER_WORK_FROZEN_BINDER debug logs *(ID: [524127](https://review.lineageos.org/c/524127))*
- **[LineageOS/android_kernel_qcom_sm8250]** BACKPORT: FROMGIT: binder: fix freeze UAF in binder_release_work() *(ID: [524126](https://review.lineageos.org/c/524126))*
- **[LineageOS/android_kernel_qcom_sm8250]** FROMGIT: binder: fix OOB in binder_add_freeze_work() *(ID: [524125](https://review.lineageos.org/c/524125))*
- **[LineageOS/android_kernel_qcom_sm8250]** FROMGIT: binder: fix node UAF in binder_add_freeze_work() *(ID: [524124](https://review.lineageos.org/c/524124))*
- **[LineageOS/android_kernel_qcom_sm8250]** BACKPORT: FROMGIT: binder: frozen notification binder_features flag *(ID: [524123](https://review.lineageos.org/c/524123))*
- **[LineageOS/android_hardware_xiaomi]** vintf: Add aidl IMTService interface to FCM *(ID: [523634](https://review.lineageos.org/c/523634))*
- **[LineageOS/android_hardware_xiaomi]** vintf: Add aidl IFidoService interface to FCM *(ID: [523633](https://review.lineageos.org/c/523633))*
- **[LineageOS/android_packages_services_Car]** fixup! car_product: Remove dead and missing packages for EPPE *(ID: [524409](https://review.lineageos.org/c/524409))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_config]** config: wire up CSC HW scaler configuration *(ID: [523546](https://review.lineageos.org/c/523546))*
- **[LineageOS/android_kernel_xelex_mt6789]** gen4m: Skip the RX wakelock for MLD queries in suspend *(ID: [524004](https://review.lineageos.org/c/524004))*
- **[LineageOS/android_system_core]** init: Fix EVIOCSMASK failing with EINVAL on 64-bit *(ID: [523973](https://review.lineageos.org/c/523973))*
- **[LineageOS/android_hardware_oneplus]** BiometricsFingerprint: Include <mutex> *(ID: [524408](https://review.lineageos.org/c/524408))*
- **[LineageOS/android_kernel_zte_msm8996]** ARM: dts: ailsa_ii: Enable AVS version checking for Q6 DSP *(ID: [524407](https://review.lineageos.org/c/524407))*
- **[LineageOS/android_device_ayn_cq8725s-common]** cq8725s-common: Fix WFD blobs for Android 17 libgui ABI *(ID: [523952](https://review.lineageos.org/c/523952))*
- **[LineageOS/android_packages_apps_Launcher3]** Launcher3: Fix side margin on landscape devices without a cutout *(ID: [522874](https://review.lineageos.org/c/522874))*
- **[LineageOS/android_packages_apps_Launcher3]** fixup! Launcher3: Support recents blur in RecentsActivity *(ID: [520643](https://review.lineageos.org/c/520643))*
- **[LineageOS/android_packages_apps_Launcher3]** fixup! Launcher3: Implement auto open keyboard in drawer setting *(ID: [520642](https://review.lineageos.org/c/520642))*
- **[LineageOS/android_packages_apps_Launcher3]** fixup! Fix search bar UI in All Apps *(ID: [520641](https://review.lineageos.org/c/520641))*
- **[LineageOS/android_packages_apps_Launcher3]** Launcher3: Fix preview in landscape *(ID: [520313](https://review.lineageos.org/c/520313))*

</details>

## 📱 Línea Motorola Activa (61)

<details>
<summary><b>Click para desplegar cambios Motorola</b></summary>

- **[LineageOS/android_device_motorola_cebu]** cebu: audio: Route handset-mic to the bottom mic *(ID: [518620](https://review.lineageos.org/c/518620))*
- **[LineageOS/android_device_motorola_sm8550-common]** sm8550-common: Fix QCRIL seccomp policy on extraction *(ID: [524288](https://review.lineageos.org/c/524288))*
- **[LineageOS/android_device_motorola_sm8550-common]** sm8550-common: Enable 6 GHz SoftAP support *(ID: [524310](https://review.lineageos.org/c/524310))*
- **[LineageOS/android_device_motorola_rtwo]** rtwo: Add Rect compatibility dependency during blob extraction *(ID: [524289](https://review.lineageos.org/c/524289))*
- **[LineageOS/android_device_motorola_sm8550-common]** sm8550-common: Configure libsurface compatibility library *(ID: [524287](https://review.lineageos.org/c/524287))*
- **[LineageOS/android_device_motorola_sm8550-common]** sm8550-common: Include <mutex> explicitly *(ID: [524199](https://review.lineageos.org/c/524199))*
- **[LineageOS/android_device_motorola_rtwo]** rtwo: Frameworks: Tune low-lux auto-brightness curve and debounce *(ID: [506065](https://review.lineageos.org/c/506065))*
- **[LineageOS/android_device_motorola_rhodep]** rhodep: overlay: Commonize default refresh rate *(ID: [523750](https://review.lineageos.org/c/523750))*
- **[LineageOS/android_device_motorola_rhodep]** rhodep: overlay: Enable min & peak refresh rate toggle in Settings *(ID: [523749](https://review.lineageos.org/c/523749))*
- **[LineageOS/android_device_motorola_rhodep]** rhodep: Align audio props with stock *(ID: [523748](https://review.lineageos.org/c/523748))*
- **[LineageOS/android_device_motorola_rhodep]** rhodep: Rework SurfaceFlinger props *(ID: [523747](https://review.lineageos.org/c/523747))*
- **[LineageOS/android_device_motorola_milanf]** milanf: overlay: Commonize default refresh rate *(ID: [523746](https://review.lineageos.org/c/523746))*
- **[LineageOS/android_device_motorola_milanf]** milanf: overlay: Enable min & peak refresh rate toggle in Settings *(ID: [523745](https://review.lineageos.org/c/523745))*
- **[LineageOS/android_device_motorola_milanf]** milanf: Align audio props with stock *(ID: [523744](https://review.lineageos.org/c/523744))*
- **[LineageOS/android_device_motorola_milanf]** milanf: Rework SurfaceFlinger props *(ID: [523743](https://review.lineageos.org/c/523743))*
- **[LineageOS/android_device_motorola_miami]** miami: Add notification LED support *(ID: [523858](https://review.lineageos.org/c/523858))*
- **[LineageOS/android_device_motorola_miami]** miami: overlay: Commonize default refresh rate *(ID: [523742](https://review.lineageos.org/c/523742))*
- **[LineageOS/android_device_motorola_miami]** miami: overlay: Enable min & peak refresh rate toggle in Settings *(ID: [523741](https://review.lineageos.org/c/523741))*
- **[LineageOS/android_device_motorola_miami]** miami: Align audio props with stock *(ID: [523740](https://review.lineageos.org/c/523740))*
- **[LineageOS/android_device_motorola_miami]** miami: Rework SurfaceFlinger props *(ID: [523739](https://review.lineageos.org/c/523739))*
- **[LineageOS/android_device_motorola_sm6375-common]** sm6375-common: overlay: Commonize default refresh rate *(ID: [523759](https://review.lineageos.org/c/523759))*
- **[LineageOS/android_device_motorola_sm6375-common]** sm6375-common: overlay: Decommonize min & peak refresh rate toggles *(ID: [523758](https://review.lineageos.org/c/523758))*
- **[LineageOS/android_device_motorola_sm6375-common]** sm6375-common: Align audio props with stock *(ID: [523757](https://review.lineageos.org/c/523757))*
- **[LineageOS/android_device_motorola_sm6375-common]** sm6375-common: Rework SurfaceFlinger props *(ID: [523756](https://review.lineageos.org/c/523756))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: Enable fingerprint swipe gesture *(ID: [523859](https://review.lineageos.org/c/523859))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: overlay: Commonize default refresh rate *(ID: [523755](https://review.lineageos.org/c/523755))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: overlay: Enable min & peak refresh rate toggle in Settings *(ID: [523754](https://review.lineageos.org/c/523754))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: Update init scripts *(ID: [523753](https://review.lineageos.org/c/523753))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: Align audio props with stock *(ID: [523752](https://review.lineageos.org/c/523752))*
- **[LineageOS/android_device_motorola_ibiza]** ibiza: Rework SurfaceFlinger props *(ID: [523751](https://review.lineageos.org/c/523751))*

</details>

---
*Generado automáticamente por Ra Pulse*
