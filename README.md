# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-17-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (261)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_tools_extract-utils]** extract_utils: fixups_blob: Escape the library name in replace_needed *(ID: [522291](https://review.lineageos.org/c/522291))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_graphics]** libhwc2.1: Fix M2M dst buffer stride alignment mismatch in ExynosMPP *(ID: [522290](https://review.lineageos.org/c/522290))*
- **[LineageOS/android_kernel_qcom_sm8450]** PM: hibernate: Use kmap_local_page() in copy_data_page() *(ID: [520639](https://review.lineageos.org/c/520639))*
- **[LineageOS/android_kernel_qcom_sm8450]** dwc3-msm-core: Perform runtime resume with dwc3 dev instead of mdwc *(ID: [520636](https://review.lineageos.org/c/520636))*
- **[LineageOS/android_kernel_qcom_sm8450]** usb: dwc3: dwc3-msm-core: MOVE perf_vote_enable in msm_suspend *(ID: [520634](https://review.lineageos.org/c/520634))*
- **[LineageOS/android_kernel_qcom_sm8450]** usb: dwc3-msm: Reset utmi sleep assert during resume *(ID: [520630](https://review.lineageos.org/c/520630))*
- **[LineageOS/android_kernel_qcom_sm8450]** usb: dwc3-msm: Enable pwr_evt_irq for wakeup after LPM is done *(ID: [520625](https://review.lineageos.org/c/520625))*
- **[LineageOS/android_kernel_qcom_sm8450]** ANDROID: rcu: Add a minimum time for marking boot as completed *(ID: [520615](https://review.lineageos.org/c/520615))*
- **[LineageOS/android_kernel_qcom_sm8450]** ANDROID: rcu: Disable lazy if call_rcu() called when GPs expedited *(ID: [520614](https://review.lineageos.org/c/520614))*
- **[LineageOS/android_kernel_qcom_sm8450]** BACKPORT: FROMGIT: rcu: Refactor code a bit in rcu_nocb_do_flush_bypass() *(ID: [520602](https://review.lineageos.org/c/520602))*
- **[LineageOS/android_kernel_qcom_sm8450]** BACKPORT: FROMGIT: rcu: Fix missing nocb gp wake on rcu_barrier() *(ID: [520599](https://review.lineageos.org/c/520599))*
- **[LineageOS/android_kernel_qcom_sm8450]** UPSTREAM: rcu/kvfree: Update KFREE_DRAIN_JIFFIES interval *(ID: [520598](https://review.lineageos.org/c/520598))*
- **[LineageOS/android_kernel_qcom_sm8450]** UPSTREAM: kvfree_rcu: Use kfree_rcu_monitor() instead of open-coded variant *(ID: [520594](https://review.lineageos.org/c/520594))*
- **[LineageOS/android_kernel_qcom_sm8450]** Revert "rcu/kvfree: Avoid freeing new kfree_rcu() memory after old grace period" *(ID: [520588](https://review.lineageos.org/c/520588))*
- **[LineageOS/android_kernel_qcom_sm8450]** mm: vmstat: use power efficient workingqueues *(ID: [520586](https://review.lineageos.org/c/520586))*
- **[LineageOS/android_kernel_qcom_sm8450]** mm: Disable watermark boosting by default *(ID: [520585](https://review.lineageos.org/c/520585))*
- **[LineageOS/android_kernel_qcom_sm8450]** PM / wakeup: Avoid excessive s2idle wake attempts in pm_system_wakeup() *(ID: [520581](https://review.lineageos.org/c/520581))*
- **[LineageOS/android_kernel_qcom_sm8450]** arm64: Align clear_page() to 16 bytes *(ID: [520579](https://review.lineageos.org/c/520579))*
- **[LineageOS/android_kernel_qcom_sm8450]** PM: sleep: Fix runtime PM based cpuidle support *(ID: [520578](https://review.lineageos.org/c/520578))*
- **[LineageOS/android_kernel_qcom_sm8450]** smcinvoke: silence meaningless warnings *(ID: [520575](https://review.lineageos.org/c/520575))*
- **[LineageOS/android_kernel_qcom_sm8450]** usb: dwc3: msm: Execute PM resume from resume work to get to RPM_ACTIVE *(ID: [520637](https://review.lineageos.org/c/520637))*
- **[LineageOS/android_kernel_qcom_sm8450]** usb: dwc3: dwc3-msm-core: Refactor power event IRQ handling/logic *(ID: [520633](https://review.lineageos.org/c/520633))*
- **[LineageOS/android_kernel_qcom_sm8450]** usb: dwc3: Use pwr_evt_irq to wakeup if dp/dm directly connected to GIC *(ID: [520626](https://review.lineageos.org/c/520626))*
- **[LineageOS/android_kernel_qcom_sm8450]** usb: dwc3-msm: Handle potential errors in dwc3_msm_resume *(ID: [520624](https://review.lineageos.org/c/520624))*
- **[LineageOS/android_kernel_qcom_sm8450]** msm: kgsl: Give hint to SMMU for skipping TLB ops during slumber *(ID: [520618](https://review.lineageos.org/c/520618))*
- **[LineageOS/android_kernel_qcom_sm8450]** remoteproc: allow changing firmware from a detached state *(ID: [520616](https://review.lineageos.org/c/520616))*
- **[LineageOS/android_kernel_qcom_sm8450]** Revert "Revert "rcu/kvfree: Avoid freeing new kfree_rcu() memory after old grace period"" *(ID: [520613](https://review.lineageos.org/c/520613))*
- **[LineageOS/android_kernel_qcom_sm8450]** FROMGIT: rcu: Do not disable gp stall detection in rcu_cpu_stall_reset() *(ID: [520612](https://review.lineageos.org/c/520612))*
- **[LineageOS/android_kernel_qcom_sm8450]** FROMLIST: net: Use call_rcu_flush() for dst_destroy_rcu *(ID: [520609](https://review.lineageos.org/c/520609))*
- **[LineageOS/android_kernel_qcom_sm8450]** FROMGIT: scsi/scsi_error: Use call_rcu_flush() instead of call_rcu() *(ID: [520606](https://review.lineageos.org/c/520606))*

</details>

## 📱 Línea Motorola Activa (224)

<details>
<summary><b>Click para desplegar cambios Motorola</b></summary>

- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Address remaining sched denials *(ID: [522214](https://review.lineageos.org/c/522214))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: init: Do not touch sys.usb.configfs *(ID: [522213](https://review.lineageos.org/c/522213))*
- **[LineageOS/android_hardware_motorola]** motorola: Add rfs_msm_mpss_readonly_fsg_symlink *(ID: [520722](https://review.lineageos.org/c/520722))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Label pmi632 mmi_battery node *(ID: [520723](https://review.lineageos.org/c/520723))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Label the laser node for 4.14 *(ID: [520724](https://review.lineageos.org/c/520724))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Label multiimgoem block device *(ID: [522211](https://review.lineageos.org/c/522211))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Allow dataservice to register factory HAL *(ID: [522210](https://review.lineageos.org/c/522210))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: overlay-lineage: Set config_deviceLightCapabilities to 232 *(ID: [522212](https://review.lineageos.org/c/522212))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Label pmi632 wakeup node *(ID: [521994](https://review.lineageos.org/c/521994))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: overlay: Disable 5Ghz SoftAP - it doesn't work on all devices *(ID: [520373](https://review.lineageos.org/c/520373))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: remove OMX *(ID: [519529](https://review.lineageos.org/c/519529))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Expose aux camera globally *(ID: [519528](https://review.lineageos.org/c/519528))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: overlay: Enable config_show_regulatory_info *(ID: [519520](https://review.lineageos.org/c/519520))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: overlay: Enable fingerprint swipe gesture *(ID: [519519](https://review.lineageos.org/c/519519))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Switch to AIDL camera HAL *(ID: [519517](https://review.lineageos.org/c/519517))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Build MotoActions *(ID: [519516](https://review.lineageos.org/c/519516))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Set `ro.mot.build.customerid` *(ID: [519515](https://review.lineageos.org/c/519515))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Let bootloader pass the `console` flag *(ID: [519514](https://review.lineageos.org/c/519514))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Create libcamera_shim *(ID: [519512](https://review.lineageos.org/c/519512))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: camera: Don't load libthermalclient *(ID: [519511](https://review.lineageos.org/c/519511))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Fix ELF check for libmot_gpu_mapper *(ID: [519509](https://review.lineageos.org/c/519509))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: powerhint: Add DT2W *(ID: [519508](https://review.lineageos.org/c/519508))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Clear LIBC_PRIVATE symbol versions for libmmcamera_faceproc *(ID: [519507](https://review.lineageos.org/c/519507))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Switch to lineage fork of displayservice HIDL *(ID: [519506](https://review.lineageos.org/c/519506))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: overlay-lineage: Disable blurs by default *(ID: [519505](https://review.lineageos.org/c/519505))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: overlay: Reduce blur radius *(ID: [519504](https://review.lineageos.org/c/519504))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: overlay: Disable high performance transitions *(ID: [519503](https://review.lineageos.org/c/519503))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: Enable blurs *(ID: [519502](https://review.lineageos.org/c/519502))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: gps: Avoid access of deprecated LocUnorderedSetMap entry *(ID: [519501](https://review.lineageos.org/c/519501))*
- **[LineageOS/android_device_motorola_sm6125-common]** sm6125-common: gps: Remove CleanSpec.mk *(ID: [519500](https://review.lineageos.org/c/519500))*

</details>

---
*Generado automáticamente por Ra Pulse*
