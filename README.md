# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-16-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (483)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_packages_apps_Settings]** Settings: fix negative System size on large-storage devices *(ID: [502702](https://review.lineageos.org/c/502702))*
- **[LineageOS/android_hardware_motorola]** face: Add the HIDL face adapter for older Motorola  devices *(ID: [521973](https://review.lineageos.org/c/521973))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_camera]** camera: exynos3830: Add GC5035 sensor and fix SR846 front facing *(ID: [519949](https://review.lineageos.org/c/519949))*
- **[LineageOS/android_hardware_qcom-caf_common]** qcom: Add lahaina612 support *(ID: [521978](https://review.lineageos.org/c/521978))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_graphics]** libhwc2.1: exynos2100: Adapt display setup to DRM *(ID: [521984](https://review.lineageos.org/c/521984))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_graphics]** libhwc2.1: exynos2100: Use DRM interface for virtual display when available *(ID: [521983](https://review.lineageos.org/c/521983))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_camera]** camera: N23: exynos3830: Add 4HA/SR846 front info *(ID: [515965](https://review.lineageos.org/c/515965))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_camera]** camera: N23: exynos3830: Add GC5035 sensor info *(ID: [515964](https://review.lineageos.org/c/515964))*
- **[LineageOS/android_packages_apps_Launcher3]** Launcher3: Allow defaulting to fixed landscape mode *(ID: [520302](https://review.lineageos.org/c/520302))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: reject direct access to nullable PTR_TO_BUF pointers *(ID: [521970](https://review.lineageos.org/c/521970))*
- **[LineageOS/android_hardware_motorola]** face: Add bring-up tools and debug switches *(ID: [521976](https://review.lineageos.org/c/521976))*
- **[LineageOS/android_hardware_motorola]** sepolicy: qti: Add rules for Motorola face HALs *(ID: [521975](https://review.lineageos.org/c/521975))*
- **[LineageOS/android_hardware_motorola]** face: Add an ArcSoft based AIDL face HAL *(ID: [521974](https://review.lineageos.org/c/521974))*
- **[LineageOS/android_hardware_motorola]** packages: Add MbnOverride to select modem carrier config per SIM *(ID: [514838](https://review.lineageos.org/c/514838))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: Fix offset calculation error in __copy_map_value and zero_map_value *(ID: [521969](https://review.lineageos.org/c/521969))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: Fix memory leaks in __check_func_call *(ID: [521968](https://review.lineageos.org/c/521968))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: Add explicit cast to 'void *' for __BPF_DISPATCHER_UPDATE() *(ID: [521967](https://review.lineageos.org/c/521967))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: Convert BPF_DISPATCHER to use static_call() (not ftrace) *(ID: [521966](https://review.lineageos.org/c/521966))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: Revert ("Fix dispatcher patchable function entry to 5 bytes nop") *(ID: [521965](https://review.lineageos.org/c/521965))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf, verifier: Fix memory leak in array reallocation for stack state *(ID: [521964](https://review.lineageos.org/c/521964))*
- **[LineageOS/android_kernel_qcom_sm8250]** BACKPORT: net: remove SOCK_SUPPORT_ZC from sockmap *(ID: [521963](https://review.lineageos.org/c/521963))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: Use __llist_del_all() whenever possbile during memory draining *(ID: [521962](https://review.lineageos.org/c/521962))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: Wait for busy refill_work when destroying bpf memory allocator *(ID: [521961](https://review.lineageos.org/c/521961))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: Fix dispatcher patchable function entry to 5 bytes nop *(ID: [521960](https://review.lineageos.org/c/521960))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: prevent decl_tag from being referenced in func_proto *(ID: [521959](https://review.lineageos.org/c/521959))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: Fix sample_flags for bpf_perf_event_output *(ID: [521958](https://review.lineageos.org/c/521958))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: Allow bpf_user_ringbuf_drain() callbacks to return 1 *(ID: [521957](https://review.lineageos.org/c/521957))*
- **[LineageOS/android_kernel_qcom_sm8250]** BACKPORT: treewide: use get_random_u32() when possible *(ID: [521956](https://review.lineageos.org/c/521956))*
- **[LineageOS/android_kernel_qcom_sm8250]** UPSTREAM: bpf: cgroup_iter: support cgroup1 using cgroup fd *(ID: [521955](https://review.lineageos.org/c/521955))*
- **[LineageOS/android_kernel_qcom_sm8250]** BACKPORT: cgroup: add cgroup_v1v2_get_from_[fd/file]() *(ID: [521954](https://review.lineageos.org/c/521954))*

</details>

## 📱 Línea Motorola Activa (9)

<details>
<summary><b>Click para desplegar cambios Motorola</b></summary>

- **[LineageOS/android_hardware_motorola]** face: Add the HIDL face adapter for older Motorola  devices *(ID: [521973](https://review.lineageos.org/c/521973))*
- **[LineageOS/android_device_motorola_sm8550-common]** sm8550-common: Add the Face3D libs and libQ6MSFR_manager_stub *(ID: [521981](https://review.lineageos.org/c/521981))*
- **[LineageOS/android_device_motorola_sm8550-common]** sm8550-common: Ship Motorola face unlock *(ID: [507961](https://review.lineageos.org/c/507961))*
- **[LineageOS/android_device_motorola_rtwo]** rtwo: Pin the ArcSoft FaceID SDK from MotoFaceUnlockArcSoft *(ID: [521980](https://review.lineageos.org/c/521980))*
- **[LineageOS/android_device_motorola_rtwo]** rtwo: Drop the Face3D libs now that sm8550-common provides them *(ID: [521979](https://review.lineageos.org/c/521979))*
- **[LineageOS/android_hardware_motorola]** face: Add bring-up tools and debug switches *(ID: [521976](https://review.lineageos.org/c/521976))*
- **[LineageOS/android_hardware_motorola]** sepolicy: qti: Add rules for Motorola face HALs *(ID: [521975](https://review.lineageos.org/c/521975))*
- **[LineageOS/android_hardware_motorola]** face: Add an ArcSoft based AIDL face HAL *(ID: [521974](https://review.lineageos.org/c/521974))*
- **[LineageOS/android_hardware_motorola]** packages: Add MbnOverride to select modem carrier config per SIM *(ID: [514838](https://review.lineageos.org/c/514838))*

</details>

---
*Generado automáticamente por Ra Pulse*
