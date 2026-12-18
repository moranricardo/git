# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-18-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (281)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_hardware_mediatek]** libshims: Add a shim to enable 60 FPS video *(ID: [520398](https://review.lineageos.org/c/520398))*
- **[LineageOS/android_frameworks_base]** fixup! SystemUI: Preserve pure black theme preference *(ID: [522577](https://review.lineageos.org/c/522577))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: test if ep->desc is valid on ep_queue *(ID: [522571](https://review.lineageos.org/c/522571))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: prevent index variables to start from 0 *(ID: [522548](https://review.lineageos.org/c/522548))*
- **[LineageOS/android_packages_apps_Settings]** Settings: Fix face enroll preview transform in non-natural orientations *(ID: [516502](https://review.lineageos.org/c/516502))*
- **[LineageOS/android_hardware_oplus]** interfaces: Add vendor.oplus.hardware.commondcs@1.0 *(ID: [459344](https://review.lineageos.org/c/459344))*
- **[LineageOS/android_hardware_samsung_slsi-linaro_graphics]** libhwc2.1: Read vsync period from fb in legacy mode *(ID: [522510](https://review.lineageos.org/c/522510))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: keep the isochronous cadence without video data *(ID: [522570](https://review.lineageos.org/c/522570))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: do not free video requests that are still queued *(ID: [522569](https://review.lineageos.org/c/522569))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: bound the wait for the video node release in unbind *(ID: [522568](https://review.lineageos.org/c/522568))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: fix NULL pointer dereference during unbind race *(ID: [522567](https://review.lineageos.org/c/522567))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: allow for application to cleanly shutdown *(ID: [522566](https://review.lineageos.org/c/522566))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: ensure the vdev is unset *(ID: [522565](https://review.lineageos.org/c/522565))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: fix multiple opens *(ID: [522564](https://review.lineageos.org/c/522564))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: drop the header reference when the header is not linked *(ID: [522563](https://review.lineageos.org/c/522563))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: do not cut the last character of the format description *(ID: [522562](https://review.lineageos.org/c/522562))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: compute bpp from the new width in set_format *(ID: [522561](https://review.lineageos.org/c/522561))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: match frames on the format, not the format type *(ID: [522560](https://review.lineageos.org/c/522560))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: handle the Qualcomm frame-based format *(ID: [522559](https://review.lineageos.org/c/522559))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: configfs: ensure guid to be valid before set *(ID: [522558](https://review.lineageos.org/c/522558))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: Fix ERR_PTR dereference in uvc_v4l2.c *(ID: [522557](https://review.lineageos.org/c/522557))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: don't put item still in use *(ID: [522556](https://review.lineageos.org/c/522556))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: also use try_format in set_format *(ID: [522555](https://review.lineageos.org/c/522555))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: add v4l2 try_format api call *(ID: [522554](https://review.lineageos.org/c/522554))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: add v4l2 enumeration api calls *(ID: [522553](https://review.lineageos.org/c/522553))*
- **[LineageOS/android_kernel_oneplus_sm8350]** media: uvcvideo: move uvc_format_desc to common header *(ID: [522552](https://review.lineageos.org/c/522552))*
- **[LineageOS/android_kernel_oneplus_sm8350]** media: v4l: move helper functions for fractions from uvc to v4l2-common *(ID: [522551](https://review.lineageos.org/c/522551))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: track frames in format entries *(ID: [522550](https://review.lineageos.org/c/522550))*
- **[LineageOS/android_kernel_oneplus_sm8350]** usb: gadget: uvc: move structs to common header *(ID: [522549](https://review.lineageos.org/c/522549))*
- **[LineageOS/android_hardware_motorola]** MotoActions: Fix chop-chop torch toggle *(ID: [510602](https://review.lineageos.org/c/510602))*

</details>

## 📱 Línea Motorola Activa (82)

<details>
<summary><b>Click para desplegar cambios Motorola</b></summary>

- **[LineageOS/android_hardware_motorola]** MotoActions: Fix chop-chop torch toggle *(ID: [510602](https://review.lineageos.org/c/510602))*
- **[LineageOS/android_kernel_motorola_exynos9610]** fbdev: dpu20: Report panel fps in decon vsync sysfs node *(ID: [522509](https://review.lineageos.org/c/522509))*
- **[LineageOS/android_device_motorola_bangkk]** bangkk: Pull updates from V1TCS35H.88-16-10 *(ID: [522313](https://review.lineageos.org/c/522313))*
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

</details>

---
*Generado automáticamente por Ra Pulse*
