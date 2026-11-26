# Mode1 Pocket (MD-07P) kernel prebuilts

Prebuilt kernel for `device/mode1/md07p`, taken from the stock firmware
(`MD-07P:15/AP3A.240905.015.A2`, slot A) of a Mode1 Pocket.

| Path | Source |
| --- | --- |
| `Image.gz` | GKI 5.10.226 rebuilt from the same source as stock, plus SukiSU-Nova (see below) |
| `Image.gz.stock` | Stock `boot_a` kernel (GKI 5.10.226-android12-9), byte for byte; not used by the build |
| `dtb/mt6789.dtb` | Stock `vendor_boot_a` DTB blob, byte for byte |
| `dtbo.img.stock` | Stock `dtbo_a`, for reference / restoring stock (not used by the build) |
| `modules/` | Stock vendor ramdisk + `vendor_dlkm` kernel modules |
| `modules.load*` | Stock module load lists (`modules.load`, vendor ramdisk, recovery) |
| `kernel-headers/` | UAPI headers from 2by2's SX3 kernel source, `SUBLEVEL` set to 226 to match |

`Image.gz` is an Android GKI kernel; its source is Android's common kernel
(`android12-5.10`). The vendor modules are MediaTek's.

## Kernel with SukiSU-Nova

Stock `Image.gz` is Google's official GKI build `5.10.226-android12-9-00047-g4968e29b7f92-ab12786767`,
i.e. tag `android12-5.10-2024-11_r3` (commit `4968e29b7f92`) of
https://android.googlesource.com/kernel/common. `Image.gz` is that same commit built with Google's
`build.config.gki.aarch64` (gki_defconfig, full LTO, the manifest's clang) with
[SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) `v3.0.0` built in (`CONFIG_KSU=y`, no SUSFS).
Root then survives every build and sideload; no Magisk re-patching.

Checked against stock before use:

- `.config` is identical to the one embedded in stock apart from `CONFIG_KSU=y`,
  `CONFIG_KSU_MANUAL_SU=y` and the `CONFIG_UNUSED_KSYMS_WHITELIST` build path.
- Every `__versions` CRC that the 350 modules in `modules/` import from vmlinux (16023 references)
  matches the new `vmlinux.symvers`, so the stock (and patched) vendor modules load unchanged.
  (`leds-mtk-disp.ko` imports `mtk_drm_gateic_set_backlight`, which neither kernel nor any shipped
  module provides; that was already the case with stock.)
- Kernel release string is `5.10.226-android12-9-dirty` (stock: `...-00047-g4968e29b7f92-ab12786767`);
  modversions make module loading ignore it.

The manager is the official `com.sukisu.nova` release APK (signing cert SHA-256 `947ae944...3eef`,
pinned in the kernel). It must be installed as a normal app (`adb install`): the kernel only looks
for its manager under `/data/app`.

Rebuild:

```sh
mkdir gki && cd gki
repo init -u https://android.googlesource.com/kernel/manifest -b common-android12-5.10-2024-11 --depth=1
repo sync -c --no-tags   # "common" fails: its branch moved to deprecated/; clone it by tag instead
rm -rf common && git clone --depth=1 -b android12-5.10-2024-11_r3 \
    https://android.googlesource.com/kernel/common common
git clone https://github.com/SukiSU-Nova/SukiSU-Nova KernelSU && git -C KernelSU checkout -B main v3.0.0
git -C KernelSU tag -d manager-ci   # same commit as v3.0.0; otherwise the version label says manager-ci
# Kbuild asks the GitHub API for the commit count of current main at build time; blank
# KSU_GITHUB_VER and GITHUB_COMMITS in KernelSU/kernel/Kbuild so the version comes from the checkout.
# (Upstream setup.sh clones from a non-GitHub mirror, so wire it up by hand:)
ln -sfn ../../KernelSU/kernel common/drivers/kernelsu
printf '\nobj-$(CONFIG_KSU) += kernelsu/\n' >> common/drivers/Makefile
sed -i '/^endmenu/i source "drivers/kernelsu/Kconfig"' common/drivers/Kconfig
BUILD_CONFIG=common/build.config.gki.aarch64 build/build.sh
# SukiSU's preinit runner needs out/.../common/usr/include, which only exists after a first build:
SKIP_MRPROPER=1 BUILD_CONFIG=common/build.config.gki.aarch64 build/build.sh
gzip -9 -n -c out/android12-5.10/dist/Image > Image.gz
```

To go back to stock: `cp Image.gz.stock Image.gz`.

Used by the device tree via `KERNEL_PATH := device/mode1/md07p-kernel`.

## Changes from stock

- `modules/leds-mtk.ko`: two instructions patched to remove the backlight floor and cap. Stock
  `mtk_set_brightness` maps levels 1-34 to 35 and caps levels at 191 (of 255, i.e. hw 1533 of
  2047). The floor makes the bottom of the brightness slider do nothing and keeps the screen
  fairly bright at minimum:
  - floor: `cmp w8, #0x22` at `.text+0xd98` (file offset `0x1d98`, `1f 89 00 71`) is changed to
    `cmp w8, #0x0` (`1f 01 00 71`) so the floor check never matches. Level 0 still turns the
    backlight off.
  - cap: `csel w23, w8, w10, lo` at `.text+0xda8` (file offset `0x1da8`, `17 31 8a 1a`) is
    changed to `mov w23, w8` (`f7 03 08 2a`). The device tree's lights HAL applies the stock
    191 cap instead, unless Settings > Display > Brightness boost is on.

- `modules/mtk_gpufreq_mt6789.ko`: one instruction patched to unlock the GPU's full signed-off
  OPP table (opt-in overclock). This MD-07P's GPU is efuse segment 1, which makes
  `__gpufreq_pdrv_probe` start the working table at signed OPP 7 (1003 MHz) and stop at 37.
  Segment 0 parts use the whole 45-entry table, up to 1100 MHz.
  - `orr w8, w8, w9` at `.text+0x7c68` (file offset `0x8c68`, `08 01 09 2a`) is changed to
    `mov w8, wzr` (`e8 03 1f 2a`). The "segment 1" flag is always clear, so the driver builds
    the segment 0 table (OPP 0-44).
  - Voltages are not changed. AVS still sets each OPP from this chip's efuse; on the test unit
    1100 MHz runs at 0.775 V (1003 MHz: 0.744 V).
  - The device tree caps devfreq `max_freq` at 1003000000 at boot (`init.mt6789.rc`), so the
    default stays stock. Settings > System > GPU boost (`persist.sys.md07p.gpu_boost`) raises
    it to 1100000000; writing `/sys/class/devfreq/13000000.mali/max_freq` directly (for
    example with a kernel tuning app) also works. Thermal throttling is a separate devfreq
    request and still applies. The working table indices shift by 7, so the device tree's
    `powerhint.json` GPU levels were shifted to match.

  The kernel has no module signing (`CONFIG_MODULE_SIG` unset).
