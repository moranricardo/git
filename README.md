# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-29-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (193)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_kernel_amlogic_common_drivers]** input: ir: Only declare mouse mode capabilities if supported *(ID: [525095](https://review.lineageos.org/c/525095))*
- **[LineageOS/android_kernel_xiaomi_sm8450-devicetrees]** {unicorn, zeus}: Use touch tuning from thor *(ID: [525094](https://review.lineageos.org/c/525094))*
- **[LineageOS/android_kernel_xiaomi_sm8450-devicetrees]** {mayfly, zizhan}: Set the touch game mode register *(ID: [525093](https://review.lineageos.org/c/525093))*
- **[LineageOS/android_kernel_xiaomi_sm8450]** input: touchscreen: xiaomi: Return errors when setting touch modes *(ID: [525092](https://review.lineageos.org/c/525092))*
- **[LineageOS/android_kernel_xiaomi_sm8450]** input: touchscreen: fst2: Return an error for unsupported touch modes *(ID: [525091](https://review.lineageos.org/c/525091))*
- **[LineageOS/android_kernel_xiaomi_sm8450]** input: touchscreen: goodix_berlin_driver: Return report rate errors *(ID: [525090](https://review.lineageos.org/c/525090))*
- **[LineageOS/android_kernel_xiaomi_sm8450]** input: touchscreen: synaptics_s3907: Fix return value of touch modes *(ID: [525089](https://review.lineageos.org/c/525089))*
- **[LineageOS/android_kernel_xiaomi_sm8450]** input: touchscreen: fts_spi: Implement high touch polling rate support *(ID: [431575](https://review.lineageos.org/c/431575))*
- **[LineageOS/android_hardware_qcom_audio]** hw audio: Fix compipation error *(ID: [525088](https://review.lineageos.org/c/525088))*
- **[LineageOS/android_kernel_motorola_mt6879]** misc: awinic: Fix AW86715 Kconfig symbol in Makefile *(ID: [525084](https://review.lineageos.org/c/525084))*
- **[LineageOS/android_kernel_xiaomi_sm8450-devicetrees]** {unicorn, zeus}: Enable HBM through the backlight range *(ID: [525081](https://review.lineageos.org/c/525081))*
- **[LineageOS/android_kernel_xiaomi_sm8450-modules]** disp: msm: mi_disp: Keep HBM on while the fingerprint spot is lit *(ID: [525080](https://review.lineageos.org/c/525080))*
- **[LineageOS/android_kernel_xiaomi_sm8450-modules]** disp: msm: mi_disp: Map the upper half of the backlight range to HBM *(ID: [525079](https://review.lineageos.org/c/525079))*
- **[LineageOS/android_kernel_xiaomi_sm8450-modules]** disp: msm: mi_disp: Apply the brightness clone cooling state to the backlight *(ID: [525078](https://review.lineageos.org/c/525078))*
- **[LineageOS/android_kernel_xiaomi_sm8450-modules]** disp: msm: mi_disp: Reread the refresh rate during the LHBM delay *(ID: [525077](https://review.lineageos.org/c/525077))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Label adspd hwservice, sysfs and properties *(ID: [510918](https://review.lineageos.org/c/510918))*
- **[LineageOS/android_hardware_motorola]** MotoActions: Only enable proximity sensor while handling chop *(ID: [511001](https://review.lineageos.org/c/511001))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Label smith power supply and vibrator nodes *(ID: [511000](https://review.lineageos.org/c/511000))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Address fpc fingerprint denials *(ID: [510921](https://review.lineageos.org/c/510921))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Allow sensors HAL to access uhid *(ID: [510919](https://review.lineageos.org/c/510919))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Label smith wakeup, touchscreen and extcon nodes *(ID: [510922](https://review.lineageos.org/c/510922))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dsi: defer HBM until the panel is on *(ID: [525070](https://review.lineageos.org/c/525070))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: log the local hbm alpha actually applied *(ID: [525069](https://review.lineageos.org/c/525069))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: keep the hbm sentinel out of the local hbm dbv *(ID: [525068](https://review.lineageos.org/c/525068))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dp: keep the mst vcpi when the hub never confirms its removal *(ID: [525067](https://review.lineageos.org/c/525067))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dp: fail the mst stream when the hub never acknowledges the payload *(ID: [525066](https://review.lineageos.org/c/525066))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dp: unwind the mst payload when its install fails *(ID: [525065](https://review.lineageos.org/c/525065))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** scripts: count refused hw-fence txq updates in the DP signature *(ID: [525064](https://review.lineageos.org/c/525064))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** scripts: match the always-on intf-stopped line *(ID: [525063](https://review.lineageos.org/c/525063))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: log the interface-stopped commit wait at info level *(ID: [525062](https://review.lineageos.org/c/525062))*

</details>

## 📱 Línea Motorola Activa (165)

<details>
<summary><b>Click para desplegar cambios Motorola</b></summary>

- **[LineageOS/android_device_motorola_mt6879-common]** mt6879-common: Inherit telephony-common-stub *(ID: [525087](https://review.lineageos.org/c/525087))*
- **[LineageOS/android_kernel_motorola_mt6879]** misc: awinic: Fix AW86715 Kconfig symbol in Makefile *(ID: [525084](https://review.lineageos.org/c/525084))*
- **[LineageOS/android_device_motorola_sm8550-common]** sm8550-common: Enable IWLAN in the network manager *(ID: [525043](https://review.lineageos.org/c/525043))*
- **[LineageOS/android_device_motorola_sm8550-common]** sm8550-common: Switch to OSS audio HAL *(ID: [525039](https://review.lineageos.org/c/525039))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Label adspd hwservice, sysfs and properties *(ID: [510918](https://review.lineageos.org/c/510918))*
- **[LineageOS/android_hardware_motorola]** MotoActions: Only enable proximity sensor while handling chop *(ID: [511001](https://review.lineageos.org/c/511001))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Label smith power supply and vibrator nodes *(ID: [511000](https://review.lineageos.org/c/511000))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Address fpc fingerprint denials *(ID: [510921](https://review.lineageos.org/c/510921))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Allow sensors HAL to access uhid *(ID: [510919](https://review.lineageos.org/c/510919))*
- **[LineageOS/android_hardware_motorola]** sepolicy: Label smith wakeup, touchscreen and extcon nodes *(ID: [510922](https://review.lineageos.org/c/510922))*
- **[LineageOS/android_device_motorola_sm8550-common]** sm8550-common: Enable remote key provisioning *(ID: [525037](https://review.lineageos.org/c/525037))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dsi: defer HBM until the panel is on *(ID: [525070](https://review.lineageos.org/c/525070))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: log the local hbm alpha actually applied *(ID: [525069](https://review.lineageos.org/c/525069))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: keep the hbm sentinel out of the local hbm dbv *(ID: [525068](https://review.lineageos.org/c/525068))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dp: keep the mst vcpi when the hub never confirms its removal *(ID: [525067](https://review.lineageos.org/c/525067))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dp: fail the mst stream when the hub never acknowledges the payload *(ID: [525066](https://review.lineageos.org/c/525066))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dp: unwind the mst payload when its install fails *(ID: [525065](https://review.lineageos.org/c/525065))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** scripts: count refused hw-fence txq updates in the DP signature *(ID: [525064](https://review.lineageos.org/c/525064))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** scripts: match the always-on intf-stopped line *(ID: [525063](https://review.lineageos.org/c/525063))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: log the interface-stopped commit wait at info level *(ID: [525062](https://review.lineageos.org/c/525062))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** scripts: count interface-stopped commit waits in the DP signature *(ID: [525061](https://review.lineageos.org/c/525061))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: ignore HDR metadata on a sink without HDR support *(ID: [525060](https://review.lineageos.org/c/525060))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: treat a stopped interface as teardown when waiting for commit done *(ID: [525059](https://review.lineageos.org/c/525059))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** scripts: add a one-line DP storm signature helper *(ID: [525058](https://review.lineageos.org/c/525058))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: share the guarded phys vblank programming between both loops *(ID: [525057](https://review.lineageos.org/c/525057))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: skip the phys vblank disable when its irq is not registered *(ID: [525056](https://review.lineageos.org/c/525056))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dp: clamp the link rate to max_bw_code instead of using failsafe params *(ID: [525055](https://review.lineageos.org/c/525055))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** sde: stop waiting for a vblank-off that cannot arrive *(ID: [525054](https://review.lineageos.org/c/525054))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dp: probe the source HDCP capabilities once per connection *(ID: [525053](https://review.lineageos.org/c/525053))*
- **[LineageOS/android_kernel_motorola_sm8550-modules]** dp: also reject modesets that re-enable the DP connector without a sink *(ID: [525052](https://review.lineageos.org/c/525052))*

</details>

---
*Generado automáticamente por Ra Pulse*
