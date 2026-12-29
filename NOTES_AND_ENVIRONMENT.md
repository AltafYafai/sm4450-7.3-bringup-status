# Build Notes, Active Environment & Checksums

Last updated: `2026-12-29T12:18Z`

---

## Active Kernel Command Line (`vendor_boot`)

```text
bootconfig printk.devkmsg=on fw_devlink=permissive panic=0 bringup_usb_diag qcom_apps_smmu_mode=10 initcall_blacklist=simpledrm_platform_driver_init deferred_probe_timeout=60
```

## Module Version Magic (`vermagic`)

Verified uniform across all `108` `.ko` instances in `ci-146` (`vendor_boot` + `vendor_dlkm`):

```text
7.3.5-4k-g96d4cfa6cf98 SMP preempt mod_unload modversions aarch64
```

## Partition Layout & Module Counts (`ci-146`)

- `vendor_boot.img`: `100` cpio entries (`66` `.ko`, `modules.load` = `43` lines). Key early modules: `dispcc-sm4450.ko`, `gpucc-sm4450.ko`, `qcom-geni-se.ko`, `gpi.ko`, `i2c-qcom-geni.ko`, `spi-geni-qcom.ko`, `nvmem_qfprom.ko`, `pinctrl-spmi-gpio.ko`.
- `vendor_dlkm.img`: `16M` ext4, `42` `.ko`, `modules.load` = `42` lines (`gpi.ko` ordered before `i2c-qcom-geni.ko`), `52/52` inodes labeled `u:object_r:vendor_file:s0`, `e2fsck rc=0`.
- `msm_drm.ko` (`ci-146`): `4189016` bytes (`sha256: 288627478ae447ea102dab8009adba915df0c52fc486871061c2b2fa1595e65b`).

## Verified `ci-146` Image SHA-256 Checksums

Release tag: `Action-SM4450-Kernel-Builder-7.3` `ci-146` (`build_target=phase61`, `lto_mode=none`).

| Image | SHA-256 |
| --- | --- |
| `boot.img` | `6d2688551a04be07ec7c0b9790b9ace0f3cddaf5c6eb3dc1167e33316eea39bb` |
| `vendor_boot.img` | `fe6ce9a0c945d2d238529c810b8114978400bbaf078991bf259a5b6b8763630d` |
| `dtbo.img` | `02d20838ab7514b9ceb0c1adec19c71acdf40b4fde1502d17caf59b2ba432241` |
| `vendor_dlkm.img` | `e7831d4f68e12716ee92eee82ca40ac977dca37288a5fdfad6961d4d895ed8ba` |

## Flashing Safety Rules

- Flash **slot `_b` only** (`boot_b`, `vendor_boot_b`, `dtbo_b`, `vendor_dlkm_b`).
- Keep slot `_a` completely untouched as fallback.
- Keep a backup of stock `6.6.166` `dtbo_b`.

## Known Non-Fatal Boot Messages

These log entries are currently expected / non-fatal during recovery bring-up:
- `/dev/ion err=-2`
- `sde_rsc` mode 2 `rc:-22`
- `qseecomd` `open_fail` on `ssd` / `/data/misc/qsee/`
- `plane-0..3` blend warning
- `focaltech_ts_fw_.bin` `-2` (expected in recovery)
- `Core refcount is zero` / `Unbalanced regulator off:dummy` (from Commit 1 `msm_disable_outputs` calling `dsi_display_unprepare` while `is_cont_splash_enabled` is false)

## Hardware Diagnostics Constraint

- `pstore` / `ramoops` is unavailable on this DTS, so hang bisection uses `drm_commit_stage`, `dsi_bind_diag`, and short polling captures from recovery shell.
