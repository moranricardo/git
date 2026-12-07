# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-07-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (281)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_kernel_google_msm-4.14]** UPSTREAM: hardening: Remove Clang's enable flag for -ftrivial-auto-var-init=zero *(ID: [518075](https://review.lineageos.org/c/518075))*
- **[LineageOS/android_kernel_google_msm-4.14]** UPSTREAM: hardening: Avoid harmless Clang option under CONFIG_INIT_STACK_ALL_ZERO *(ID: [518074](https://review.lineageos.org/c/518074))*
- **[LineageOS/android_kernel_google_msm-4.14]** UPSTREAM: hardening: Clarify Kconfig text for auto-var-init *(ID: [518073](https://review.lineageos.org/c/518073))*
- **[LineageOS/android_kernel_google_msm-4.14]** UPSTREAM: security: allow using Clang's zero initialization for stack variables *(ID: [518072](https://review.lineageos.org/c/518072))*
- **[LineageOS/android_kernel_google_msm-4.14]** kbuild: add CONFIG_LD_IS_LLD *(ID: [518071](https://review.lineageos.org/c/518071))*
- **[LineageOS/android_kernel_google_msm-4.14]** BACKPORT: kbuild: check the minimum assembler version in Kconfig *(ID: [518070](https://review.lineageos.org/c/518070))*
- **[LineageOS/android_kernel_google_msm-4.14]** BACKPORT: kbuild: collect minimum tool versions into scripts/min-tool-version.sh *(ID: [518069](https://review.lineageos.org/c/518069))*
- **[LineageOS/android_kernel_google_msm-4.14]** UPSTREAM: kbuild: Add support for 'as-instr' to be used in Kconfig files *(ID: [518068](https://review.lineageos.org/c/518068))*
- **[LineageOS/android_kernel_google_msm-4.14]** UPSTREAM: kconfig: introduce m32-flag and m64-flag *(ID: [518067](https://review.lineageos.org/c/518067))*
- **[LineageOS/android_kernel_google_msm-4.14]** UPSTREAM: kbuild: Fail if gold linker is detected *(ID: [518066](https://review.lineageos.org/c/518066))*
- **[LineageOS/android_kernel_google_msm-4.14]** UPSTREAM: kbuild: terminate Kconfig when $(CC) or $(LD) is missing *(ID: [518065](https://review.lineageos.org/c/518065))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: fix infinite loop when expanding a macro at the end of file *(ID: [518064](https://review.lineageos.org/c/518064))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: fix possible buffer overflow *(ID: [518063](https://review.lineageos.org/c/518063))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: let 'shell' return enough output for deep path names *(ID: [518062](https://review.lineageos.org/c/518062))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: fix return value of do_error_if() *(ID: [518061](https://review.lineageos.org/c/518061))*
- **[LineageOS/android_kernel_google_msm-4.14]** kbuild: use -S instead of -E for precise cc-option test in Kconfig *(ID: [518060](https://review.lineageos.org/c/518060))*
- **[LineageOS/android_kernel_google_msm-4.14]** kbuild: Check for unknown options with cc-option usage in Kconfig and clang *(ID: [518059](https://review.lineageos.org/c/518059))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: Clear "written" flag to avoid data loss *(ID: [518058](https://review.lineageos.org/c/518058))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: fix missing choice values in auto.conf *(ID: [518057](https://review.lineageos.org/c/518057))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: do not require pkg-config on make {menu,n}config *(ID: [518056](https://review.lineageos.org/c/518056))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: remove a spurious self-assignment *(ID: [518055](https://review.lineageos.org/c/518055))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: suppress "configuration written to .config" for syncconfig *(ID: [518054](https://review.lineageos.org/c/518054))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: fix "Can't open ..." in parallel build *(ID: [518053](https://review.lineageos.org/c/518053))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: improve the recursive dependency report *(ID: [518052](https://review.lineageos.org/c/518052))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: report recursive dependency involving 'imply' *(ID: [518051](https://review.lineageos.org/c/518051))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: error out when seeing recursive dependency *(ID: [518050](https://review.lineageos.org/c/518050))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: add build-only configurator targets *(ID: [518049](https://review.lineageos.org/c/518049))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: remove P_ENV property type *(ID: [518048](https://review.lineageos.org/c/518048))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: remove unused sym_get_env_prop() function *(ID: [518047](https://review.lineageos.org/c/518047))*
- **[LineageOS/android_kernel_google_msm-4.14]** kconfig: allow all config targets to write auto.conf if missing *(ID: [518046](https://review.lineageos.org/c/518046))*

</details>

## 📱 Línea Motorola Activa (8)

<details>
<summary><b>Click para desplegar cambios Motorola</b></summary>

- **[LineageOS/android_kernel_motorola_sm6225]** Merge remote-tracking branch 'sm8250/lineage-20' into lineage-24.0 *(ID: [517899](https://review.lineageos.org/c/517899))*
- **[LineageOS/android_kernel_motorola_lyriq-mediatek_modules]** connectivity: fmradio: Support connac2x only builds for MT6893 *(ID: [517684](https://review.lineageos.org/c/517684))*
- **[LineageOS/android_kernel_motorola_lyriq-motorola_modules]** motorola-modules: Drop unused Android.mk files *(ID: [517683](https://review.lineageos.org/c/517683))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** kernel: kleaf: Drop unused modules *(ID: [517682](https://review.lineageos.org/c/517682))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** kernel: configs: Skip unused platform modules *(ID: [517681](https://review.lineageos.org/c/517681))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** drivers: tee: gud: 600: Skip mcDrvModule-ffa on lyriq *(ID: [517680](https://review.lineageos.org/c/517680))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** kernel: configs: Unset CONFIG_TOUCHSCREEN_FOCALTECH_TOUCH *(ID: [517679](https://review.lineageos.org/c/517679))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** kernel: configs: Drop duplicate in-tree mt6360-core module *(ID: [517678](https://review.lineageos.org/c/517678))*

</details>

---
*Generado automáticamente por Ra Pulse*
