# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-19-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (308)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_hardware_samsung_slsi-linaro_graphics]** libhwc2.1: Read vsync period from fb in legacy mode *(ID: [522510](https://review.lineageos.org/c/522510))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: dwc3: support 64 bit DMA in platform driver *(ID: [428753](https://review.lineageos.org/c/428753))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: Fix compile error due to type mismatch *(ID: [428898](https://review.lineageos.org/c/428898))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: dont call usb_composite_setup_continue when not streaming *(ID: [428897](https://review.lineageos.org/c/428897))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: add trace of enqueued and completed requests *(ID: [428896](https://review.lineageos.org/c/428896))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: set nbuffers to minimum STREAMING_MIN_BUFFERS in uvc_queue_setup *(ID: [428895](https://review.lineageos.org/c/428895))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: set req_length based on payload by nreqs instead of req_size *(ID: [428894](https://review.lineageos.org/c/428894))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: set req_size and n_requests based on the frame interval *(ID: [428893](https://review.lineageos.org/c/428893))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: add g_parm and s_parm for frame interval *(ID: [428892](https://review.lineageos.org/c/428892))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: rework to enqueue in pump worker from encoded queue *(ID: [428891](https://review.lineageos.org/c/428891))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: only enqueue zero length requests in potential underrun *(ID: [428890](https://review.lineageos.org/c/428890))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: wake pump everytime we update the free list *(ID: [428889](https://review.lineageos.org/c/428889))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: rework complete handler *(ID: [428888](https://review.lineageos.org/c/428888))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: refactor the check for a valid buffer in the pump worker *(ID: [428887](https://review.lineageos.org/c/428887))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: drop unnecessary check for always set req *(ID: [428886](https://review.lineageos.org/c/428886))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: queue pump work in uvcg_video_enable() *(ID: [428885](https://review.lineageos.org/c/428885))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: Remove nested locking *(ID: [428731](https://review.lineageos.org/c/428731))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: Fix use are free during STREAMOFF *(ID: [428730](https://review.lineageos.org/c/428730))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb:gadget:uvc Do not use worker thread to pump isoc usb requests *(ID: [428729](https://review.lineageos.org/c/428729))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: Fix use-after-free for inflight usb_requests *(ID: [428728](https://review.lineageos.org/c/428728))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: move video disable logic to its own function *(ID: [428727](https://review.lineageos.org/c/428727))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: Allocate uvc_requests one at a time *(ID: [428726](https://review.lineageos.org/c/428726))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: prevent use of disabled endpoint *(ID: [428725](https://review.lineageos.org/c/428725))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: uvc: Add missing initialization of ssp config descriptor *(ID: [428724](https://review.lineageos.org/c/428724))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: unconditionally allocate hs/ss descriptor in bind operation *(ID: [428723](https://review.lineageos.org/c/428723))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: f_uvc: change endpoint allocation in uvc_function_bind() *(ID: [428722](https://review.lineageos.org/c/428722))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: function: Remove unused declarations *(ID: [428721](https://review.lineageos.org/c/428721))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: clean up comments and styling in video_pump *(ID: [428720](https://review.lineageos.org/c/428720))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: queue empty isoc requests if no video buffer is available *(ID: [428719](https://review.lineageos.org/c/428719))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: fix missing mutex_unlock() if kstrtou8() fails *(ID: [428718](https://review.lineageos.org/c/428718))*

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
