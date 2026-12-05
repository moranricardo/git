# ⚡ Ra Pulse - Telemetría de Kernels

![Última sync](https://img.shields.io/badge/Sincronizado-2026-12-05-brightgreen)
![Analizados](https://img.shields.io/badge/Analizados-500-blue)

> Monitor automatizado para la auditoría de parches en LineageOS y Motorola.

---

## 🚨 Parches Críticos Detectados (375)

<details>
<summary><b>Click para desplegar parches críticos</b></summary>

- **[LineageOS/android_device_oneplus_volkswagen]** volkswagen: overlay: Fix keyguard text too close to FOD *(ID: [517463](https://review.lineageos.org/c/517463))*
- **[LineageOS/android_kernel_daylight_mt6789]** rt9471: Continue probe if IRQ registration fails *(ID: [516023](https://review.lineageos.org/c/516023))*
- **[LineageOS/android_kernel_oneplus_sm8150]** Merge remote-tracking branch 'qcom/lineage-20' into lineage-24.0 *(ID: [517455](https://review.lineageos.org/c/517455))*
- **[LineageOS/android_kernel_qcom_sm8150]** UPSTREAM: hardening: Remove Clang's enable flag for -ftrivial-auto-var-init=zero *(ID: [517453](https://review.lineageos.org/c/517453))*
- **[LineageOS/android_kernel_qcom_sm8150]** UPSTREAM: hardening: Avoid harmless Clang option under CONFIG_INIT_STACK_ALL_ZERO *(ID: [517452](https://review.lineageos.org/c/517452))*
- **[LineageOS/android_kernel_qcom_sm8150]** UPSTREAM: hardening: Clarify Kconfig text for auto-var-init *(ID: [517451](https://review.lineageos.org/c/517451))*
- **[LineageOS/android_kernel_qcom_sm8150]** UPSTREAM: security: allow using Clang's zero initialization for stack variables *(ID: [517450](https://review.lineageos.org/c/517450))*
- **[LineageOS/android_kernel_qcom_sm8150]** kbuild: add CONFIG_LD_IS_LLD *(ID: [517449](https://review.lineageos.org/c/517449))*
- **[LineageOS/android_kernel_qcom_sm8150]** BACKPORT: kbuild: check the minimum assembler version in Kconfig *(ID: [517448](https://review.lineageos.org/c/517448))*
- **[LineageOS/android_kernel_qcom_sm8150]** UPSTREAM: kbuild: Add support for 'as-instr' to be used in Kconfig files *(ID: [517447](https://review.lineageos.org/c/517447))*
- **[LineageOS/android_kernel_qcom_sm8150]** UPSTREAM: kconfig: introduce m32-flag and m64-flag *(ID: [517446](https://review.lineageos.org/c/517446))*
- **[LineageOS/android_kernel_qcom_sm8150]** UPSTREAM: kbuild: Fail if gold linker is detected *(ID: [517445](https://review.lineageos.org/c/517445))*
- **[LineageOS/android_kernel_qcom_sm8150]** UPSTREAM: kbuild: terminate Kconfig when $(CC) or $(LD) is missing *(ID: [517444](https://review.lineageos.org/c/517444))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: fix infinite loop when expanding a macro at the end of file *(ID: [517443](https://review.lineageos.org/c/517443))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: fix possible buffer overflow *(ID: [517442](https://review.lineageos.org/c/517442))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: let 'shell' return enough output for deep path names *(ID: [517441](https://review.lineageos.org/c/517441))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: fix return value of do_error_if() *(ID: [517440](https://review.lineageos.org/c/517440))*
- **[LineageOS/android_kernel_qcom_sm8150]** kbuild: use -S instead of -E for precise cc-option test in Kconfig *(ID: [517439](https://review.lineageos.org/c/517439))*
- **[LineageOS/android_kernel_qcom_sm8150]** kbuild: Check for unknown options with cc-option usage in Kconfig and clang *(ID: [517438](https://review.lineageos.org/c/517438))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: Clear "written" flag to avoid data loss *(ID: [517437](https://review.lineageos.org/c/517437))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: fix missing choice values in auto.conf *(ID: [517436](https://review.lineageos.org/c/517436))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: do not require pkg-config on make {menu,n}config *(ID: [517435](https://review.lineageos.org/c/517435))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: remove a spurious self-assignment *(ID: [517434](https://review.lineageos.org/c/517434))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: suppress "configuration written to .config" for syncconfig *(ID: [517433](https://review.lineageos.org/c/517433))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: fix "Can't open ..." in parallel build *(ID: [517432](https://review.lineageos.org/c/517432))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: improve the recursive dependency report *(ID: [517431](https://review.lineageos.org/c/517431))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: report recursive dependency involving 'imply' *(ID: [517430](https://review.lineageos.org/c/517430))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: error out when seeing recursive dependency *(ID: [517429](https://review.lineageos.org/c/517429))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: add build-only configurator targets *(ID: [517428](https://review.lineageos.org/c/517428))*
- **[LineageOS/android_kernel_qcom_sm8150]** kconfig: remove P_ENV property type *(ID: [517427](https://review.lineageos.org/c/517427))*

</details>

## 📱 Línea Motorola Activa (35)

<details>
<summary><b>Click para desplegar cambios Motorola</b></summary>

- **[LineageOS/android_hardware_motorola]** MotoActions: Add flip open and close call actions *(ID: [509260](https://review.lineageos.org/c/509260))*
- **[LineageOS/android_device_motorola_sm8750-common]** sm8750-common: Read BT MAC from moto utags *(ID: [517037](https://review.lineageos.org/c/517037))*
- **[LineageOS/android_device_motorola_lyriq]** lyriq: Switch to kernel platform *(ID: [516936](https://review.lineageos.org/c/516936))*
- **[LineageOS/android_device_motorola_racer]** racer: Add proprietary-firmware.txt *(ID: [510735](https://review.lineageos.org/c/510735))*
- **[LineageOS/android_device_motorola_nairo]** nairo: Build audio & soundtrigger HALs from source *(ID: [428927](https://review.lineageos.org/c/428927))*
- **[LineageOS/android_device_motorola_nairo]** nairo: Switch to qcom audio effects *(ID: [428926](https://review.lineageos.org/c/428926))*
- **[LineageOS/android_device_motorola_nairo]** nairo: audio_amplifier: Use hw_module_t->dso instead of RTLD_NEXT *(ID: [428925](https://review.lineageos.org/c/428925))*
- **[LineageOS/android_device_motorola_nairo]** nairo: Convert audio_amplifier to blueprint *(ID: [428924](https://review.lineageos.org/c/428924))*
- **[LineageOS/android_device_motorola_nairo]** nairo: audio_amplifier: Make all the functions static *(ID: [428923](https://review.lineageos.org/c/428923))*
- **[LineageOS/android_device_motorola_nairo]** nairo: audio_amplifier: Fix PCM device check *(ID: [428922](https://review.lineageos.org/c/428922))*
- **[LineageOS/android_device_motorola_nairo]** nairo: amplifier: Add amplifier usecase to head of usecase list *(ID: [428921](https://review.lineageos.org/c/428921))*
- **[LineageOS/android_device_motorola_nairo]** nairo: amplifier: Clean up makefile *(ID: [428920](https://review.lineageos.org/c/428920))*
- **[LineageOS/android_device_motorola_nairo]** nairo: amplifier: Rebrand to AW882xx *(ID: [428919](https://review.lineageos.org/c/428919))*
- **[LineageOS/android_device_motorola_nairo]** nairo: amplifier: Fix device list initializations *(ID: [428918](https://review.lineageos.org/c/428918))*
- **[LineageOS/android_device_motorola_nairo]** nairo: Add custom audio amplifier for TFA amp feedback *(ID: [428917](https://review.lineageos.org/c/428917))*
- **[LineageOS/android_device_motorola_nairo]** nairo: Add proprietary-firmware.txt *(ID: [510738](https://review.lineageos.org/c/510738))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** kleaf: Define Motorola external module path with MOTO_MODULES_REPO_PATH *(ID: [516955](https://review.lineageos.org/c/516955))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** [ALPS09654558] kernel: kleaf: remove ethernet-related ko *(ID: [516954](https://review.lineageos.org/c/516954))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** [ALPS09654558] arm64: configs: mediatek: disable ethernet function *(ID: [516953](https://review.lineageos.org/c/516953))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** ANDROID: Export led_set_brightness_nosleep symbol to ABI *(ID: [516952](https://review.lineageos.org/c/516952))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** ANDROID: Drop dupplicated ABI symbols list *(ID: [516951](https://review.lineageos.org/c/516951))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** BUILD.bazel: Add extra KMI rules from mgk 6.12 *(ID: [516950](https://review.lineageos.org/c/516950))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** BUILD.bazel: Move bazel_mgk_rules to vendor/mediatek *(ID: [516949](https://review.lineageos.org/c/516949))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** BUILD.bazel: Remove vendor/mediatek from mtk_uapi_tarball genrule *(ID: [516948](https://review.lineageos.org/c/516948))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** kleaf: Define MediaTek external module path with EXT_MODULES_REPO_PATH *(ID: [516947](https://review.lineageos.org/c/516947))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** kleaf: Stop referrencing unwanted MediaTek external modules *(ID: [516946](https://review.lineageos.org/c/516946))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** kleaf: Don't hardcode path to kernel_device_modules-6.6 *(ID: [516945](https://review.lineageos.org/c/516945))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** kleaf: Get rid of @mgk_info *(ID: [516944](https://review.lineageos.org/c/516944))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** kleaf: Hardcode the GKI kernel path to common *(ID: [516943](https://review.lineageos.org/c/516943))*
- **[LineageOS/android_kernel_motorola_lyriq-modules]** treewide: Drop legacy bash build scripts and BSP leftovers *(ID: [516942](https://review.lineageos.org/c/516942))*

</details>

---
*Generado automáticamente por Ra Pulse*
