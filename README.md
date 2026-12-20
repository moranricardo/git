# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-20-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (233)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_packages_apps_Launcher3]** fixup! Launcher3: Use home screen label style in app drawer only mode *(ID: [522878](https://review.lineageos.org/c/522878))*
- **[LineageOS/android_packages_apps_Launcher3]** Launcher3: Fix side margin on landscape devices without a cutout *(ID: [522874](https://review.lineageos.org/c/522874))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_config]** config: exynos2100: clean up unused configs *(ID: [523240](https://review.lineageos.org/c/523240))*
- **[LineageOS/android_kernel_xiaomi_sm6125]** input: touchscreen: focaltech_touch_f9s: Enable pinctrl support *(ID: [523258](https://review.lineageos.org/c/523258))*
- **[LineageOS/android_hardware_mainline_common]** mainline/common: interfaces/audio/mainline: Probe HDMI PCM on connection *(ID: [523252](https://review.lineageos.org/c/523252))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: send isoc frames as full requests again *(ID: [523274](https://review.lineageos.org/c/523274))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: use vmalloc videobuf2 buffers *(ID: [523273](https://review.lineageos.org/c/523273))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: clear the sg fields of zero length requests *(ID: [523272](https://review.lineageos.org/c/523272))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: size isoc requests per frame at encode time *(ID: [523271](https://review.lineageos.org/c/523271))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: do not hold req_lock across usb_ep_queue() *(ID: [522869](https://review.lineageos.org/c/522869))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: do not end a frame early after a missed isoc interval *(ID: [522863](https://review.lineageos.org/c/522863))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: clamp SEND_RESPONSE length to the response buffer *(ID: [522861](https://review.lineageos.org/c/522861))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: fix the scatter gather buffer setup *(ID: [522859](https://review.lineageos.org/c/522859))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: fix the STREAMON state and its failure paths *(ID: [522857](https://review.lineageos.org/c/522857))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: fix request lifetime and refused requests *(ID: [522853](https://review.lineageos.org/c/522853))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: do not read the frame number in the payload header *(ID: [522852](https://review.lineageos.org/c/522852))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: fix the bind error path and the unbind teardown *(ID: [522851](https://review.lineageos.org/c/522851))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: uvc: fix NULL pointer dereference during unbind race *(ID: [522850](https://review.lineageos.org/c/522850))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: fix issues in the format enumeration code *(ID: [522847](https://review.lineageos.org/c/522847))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: handle the Qualcomm frame-based format *(ID: [522846](https://review.lineageos.org/c/522846))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: uvc: configfs: ensure guid to be valid before set *(ID: [522845](https://review.lineageos.org/c/522845))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: uvc: Fix ERR_PTR dereference in uvc_v4l2.c *(ID: [522844](https://review.lineageos.org/c/522844))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: Fix compile error due to type mismatch *(ID: [428898](https://review.lineageos.org/c/428898))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: dont call usb_composite_setup_continue when not streaming *(ID: [428897](https://review.lineageos.org/c/428897))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: add trace of enqueued and completed requests *(ID: [428896](https://review.lineageos.org/c/428896))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: set nbuffers to minimum STREAMING_MIN_BUFFERS in uvc_queue_setup *(ID: [428895](https://review.lineageos.org/c/428895))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: set req_length based on payload by nreqs instead of req_size *(ID: [428894](https://review.lineageos.org/c/428894))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: set req_size and n_requests based on the frame interval *(ID: [428893](https://review.lineageos.org/c/428893))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: add g_parm and s_parm for frame interval *(ID: [428892](https://review.lineageos.org/c/428892))*
- **[LineageOS/android_kernel_qcom_sm8350]** FROMGIT: usb: gadget: uvc: rework to enqueue in pump worker from encoded queue *(ID: [428891](https://review.lineageos.org/c/428891))*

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
