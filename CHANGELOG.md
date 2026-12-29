# Changelog & Hardware Verification Log

All notable commits, CI builds, and hardware verification milestones for Xiaomi SM4450 (`sky` / `ravelin` / `parrot`) Android 18 Linux `7.3.5`.

---

## `2026-12-29` — `afdcee1` (Modules, CI Dispatched)
- Fixed unclocked-IRQ race in `_dsi_ctrl_setup_isr()` (`dsi_ctrl.c`): pass `IRQF_NO_AUTOEN` to `devm_request_threaded_irq()` and drop `disable_irq_nosync()`.
- Added `drm_commit_stage=20..29` (`stop20_pre_isr` .. `stop29_pre_panel_pwr`), `prep_*` breadcrumbs, and `skip_unprep` guards across `dsi_display.c`, `dsi_panel.c`, `dsi_drm.c`, and `msm_atomic.c`.
- Status: pushed and `phase61` CI dispatched; **NOT YET HW-VERIFIED**.

## `2026-12-29` — `ci-146` / `65e451d` (Modules) — HW VERIFIED PARTIAL
- Guarded `!panel->cur_mode->priv_info` in `dsi_panel_tx_cmd_set()`, `panel->panel_initialized` in `dsi_panel_pre_disable()`/`dsi_panel_disable()`, and `touch_priximity_enable` access.
- Tracked `alloc_cur_mode` in `dsi_display_set_mode()` to free & clear partial `cur_mode` on error or `91..97`.
- Rejected `dsi_host_transfer_sub()` and `dsi_ctrl_transfer_prepare()` when `!host_initialized`.
- Guarded `enter_*` `dsi_bind_diag` writes with `strncmp(dsi_bind_diag, "commit:stop", 11)` so follow-up `ms=0` commits do not overwrite stop markers.
- **Hardware results:**
  - `CS:9` **SURVIVED** all 15s (`commit:stop9_pre_disp_prep` preserved; previously hung 3/3 times).
  - `CS:10`, `CS:13`, `CS:14`, `CS:15`, `CS:0` **HUNG** (isolated inside `dsi_display_prepare()` before `ocp2131_enable()`).
  - `oot_display_errors.txt` = 0 B, `oot_kgsl_errors.txt` = 0 B, single `vermagic` across 108 `.ko`.

## `2026-12-29` — `ci-145` / `056f217` (Modules)
- Fixed `90..97` early-return guards in `dsi_drm.c` and `msm_atomic.c`; added `vi`/`hi`/`dfps_ret`/`stop97`/`stop98`.
- **Hardware results:** `CS:90` survived 15s (2/2 times); `CS:94` hung after `W2:ok(...)`.

## `2026-12-29` — `ci-144` / `481975a` (Modules)
- Fixed latent `||` -> `&&` infinite loop in `sde_encoder_phys_vid_poll_for_active_region()`.
- Guarded `!mode->priv_info` / ctrl index bounds in `dsi_display_set_mode()` and unclocked MMIO writes in `dsi_display_set_mode_sub()`.
- **Hardware results:** `CS:9` reached `T20:commit:stop9_pre_disp_prep` once before hanging (3/3 total hangs across `ci-142`/`ci-144`). `CS:90` survived 7s. `CS:93` hung due to missing early return (fixed in `056f217`).

## `2026-12-29` — `ci-142` / `dd3d983` (Modules)
- Guarded stages `7..14`/`71` on `ms=0` and added `sde_kms_commit` trace stages `80..87`.
- **Hardware results:** `CS:8`, `CS:64`, and `CS:70` survived (`CS:70` passed 7/7 on rerun); `CS:9` and `CS:14` hung.

## Earlier Verified Milestones

- **`ci-137` / `df66a4d` (Modules):** Fixed missing `mutex_init(&chip->i2c_rw_lock)` in `ktd3136_bl` and `ocp2131_bias`; added `drm_commit_stage` `1..16` bisect.
- **`ci-136` / `40e0297` (Modules):** Added `FOP_UNSIGNED_OFFSET` on DRM fops for Linux `7.3` -> `/dev/dri/{card0,renderD128}`, `card0-DSI-1/status=connected`, `panel0-backlight=2047/2047`.
- **`ci-135` (Modules `4819d4e`..`354461c` series):** Fixed `msm_drm_uninit`, IRQ, affinity notifier, aspace unwind, `drm_atomic_helper_bridge` state ops, `devm_drm_bridge_alloc`/`drm_bridge_add`, `IS_ERR_OR_NULL` on `sde_connector_init` -> full `msm_drm.ko` bind (`FULL_RC:0`).
- **`ci-131` / `96d4cfa6c` (Kernel):** `qcom_smmu_def_domain_type()` identity domain for `qcom,smmu-kgsl-cb` + NULL `drvdata` guard -> Adreno 613 GPU (`msm_kgsl.ko` + `nvmem_qfprom.ko`) verified working cleanly.
- **`ci-128` / `1de1bf043` (Kernel):** `gpio: shared` ignores Xiaomi SM4450 multi-variant panel/touch/fp DT nodes -> `fts_ts` FT8720 (`spi0.0`, IRQ `155`) registers `/dev/input/event0`, `xiaomi_panel_notif ret=0`.
- **Builder `125c695` / `e897dfe` / `564458e` / `349f024`:** Unified `phase61` build target, combined sky `dtbo.img` (GPU + display), M19 `xiaomi/touch` modules, `pinctrl-spmi-gpio.ko` + `gpi.ko` early load.
- **Core Boot / Storage / USB (`ci-108`+):**
  - `bf68b4d` (Builder): Deleted `dma-coherent` on `dwc3_0` while `iommus` is stripped (fixed USB / ADB).
  - `4f5e514` (Builder): Added `#phy-cells = <0>` on `usb2_phy0`.
  - `92c752dfa` / `78540bbe6` (Kernel): Matched `apps_smmu` to `6.6` `qsmmuv500` (`qcom_apps_smmu_mode=10`).
  - `1e60bcd32` (Kernel), `020f6fc` / `35a1cf9` (Builder): Matched `qcom-ice` to SM4450 `6.6` HWKM v2; ordered `qcom_hwspinlock`, `msm_qmp`, and `tmecom-intf`.
  - `4a9891d67` / `5edd0d87b` / `17a678eef` (Kernel): `qseecom` TZ listener registration and `INCOMPLETE` callbacks.
  - `ebcae19e9` (Kernel): Enabled `CONFIG_HWSPINLOCK_QCOM`.
  - Full Android 18 boot, UFS, `/data` (`f2fs` + `inlinecrypt`), `/vendor_dlkm`, `/metadata`, `apex.all.ready=true`, `bpfloader`, `netd1shot`, `odsign`, `SELinux: Enforcing`.
