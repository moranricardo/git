# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-19-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (327)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_hardware_samsung_slsi-linaro_graphics]** libhwc2.1: Read vsync period from fb in legacy mode *(ID: [522510](https://review.lineageos.org/c/522510))*
- **[LineageOS/android_kernel_ayn_cq8725s-devicetrees]** ARM: dts: qcom: update hysteresis for bcl mitigation thermal zones for sun and kera *(ID: [523080](https://review.lineageos.org/c/523080))*
- **[LineageOS/android_frameworks_av]** libstagefright: Fix memory leak due to lock timeout *(ID: [522804](https://review.lineageos.org/c/522804))*
- **[LineageOS/android_packages_apps_Launcher3]** fixup! Launcher3: Use home screen label style in app drawer only mode *(ID: [522878](https://review.lineageos.org/c/522878))*
- **[LineageOS/android_packages_apps_Launcher3]** Launcher3: Fix side margin on landscape devices without a cutout *(ID: [522874](https://review.lineageos.org/c/522874))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: uvc: add scatter gather support *(ID: [522806](https://review.lineageos.org/c/522806))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: do not hold req_lock across usb_ep_queue() *(ID: [522869](https://review.lineageos.org/c/522869))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: do not end a frame early after a missed isoc interval *(ID: [522863](https://review.lineageos.org/c/522863))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: clamp SEND_RESPONSE length to the response buffer *(ID: [522861](https://review.lineageos.org/c/522861))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: fix the bind error path and the workqueue teardown *(ID: [522860](https://review.lineageos.org/c/522860))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: fix the scatter gather buffer setup *(ID: [522859](https://review.lineageos.org/c/522859))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: fix the STREAMON state and its failure paths *(ID: [522857](https://review.lineageos.org/c/522857))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: return the last buffer of a request the pump frees *(ID: [522855](https://review.lineageos.org/c/522855))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: keep streaming when the endpoint refuses requests *(ID: [522854](https://review.lineageos.org/c/522854))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: hold the uvc_device while a request is queued *(ID: [522853](https://review.lineageos.org/c/522853))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: do not read the frame number in the payload header *(ID: [522852](https://review.lineageos.org/c/522852))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: do not block unbind on an open video node *(ID: [522851](https://review.lineageos.org/c/522851))*
- **[LineageOS/android_hardware_google_pixel]** mm: Update pixel-mm-gki.rc from CP4A *(ID: [522610](https://review.lineageos.org/c/522610))*
- **[LineageOS/android_device_retroidpocket_cq7790s-common]** cq7790s-common: Fix WFD blobs for Android 17 libgui ABI *(ID: [522802](https://review.lineageos.org/c/522802))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: uvc: fix NULL pointer dereference during unbind race *(ID: [522850](https://review.lineageos.org/c/522850))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: allow for application to cleanly shutdown *(ID: [522849](https://review.lineageos.org/c/522849))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: uvc: fix multiple opens *(ID: [522848](https://review.lineageos.org/c/522848))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: fix issues in the format enumeration code *(ID: [522847](https://review.lineageos.org/c/522847))*
- **[LineageOS/android_kernel_qcom_sm8350]** usb: gadget: uvc: handle the Qualcomm frame-based format *(ID: [522846](https://review.lineageos.org/c/522846))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: uvc: configfs: ensure guid to be valid before set *(ID: [522845](https://review.lineageos.org/c/522845))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: uvc: Fix ERR_PTR dereference in uvc_v4l2.c *(ID: [522844](https://review.lineageos.org/c/522844))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: Remove nested locking *(ID: [522843](https://review.lineageos.org/c/522843))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb: gadget: uvc: Fix use are free during STREAMOFF *(ID: [522842](https://review.lineageos.org/c/522842))*
- **[LineageOS/android_kernel_qcom_sm8350]** UPSTREAM: usb:gadget:uvc Do not use worker thread to pump isoc usb requests *(ID: [522841](https://review.lineageos.org/c/522841))*
- **[LineageOS/android_kernel_qcom_sm8350]** BACKPORT: usb: gadget: uvc: Fix use-after-free for inflight usb_requests *(ID: [522840](https://review.lineageos.org/c/522840))*

</details>

## 📱 Línea Motorola Activa (99)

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
