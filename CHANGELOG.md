# Changelog & Hardware Verification Log

All notable commits, CI builds, and hardware verification milestones for Xiaomi SM4450 (`sky` / `ravelin` / `parrot`) Android 17 Linux `7.3.5`.

---

## `2026-12-30` — Kernel `ac15a37b5` + Builder `a0f7b0b` (`phase61` CI dispatched)
- **Kernel `ac15a37b5` (`gpucc-sm4450.c`):** removed `.power_on = gdsc_gx_do_nothing_enable` from `gpu_cc_gx_gdsc` so `gdsc_register()` uses `gdsc_enable()`. SM4450 (`Adreno 613` / `gen6_3_26_0`) uses `gmu_wrapper` with no GMU firmware, so leaving `gdsc_gx_do_nothing_enable` kept the GX rail off (`gpu_cc_gx_gfx3d_clk status stuck at 'off'`, `-16`).
- **Builder `a0f7b0b` (`config/sm4450-7.3-bringup.dtsi`):** pinned `&ramoops_mem` to `0x97700000` (`2 MB`, `no-map`) and added `ecc-size = <16>` on `qcom_ramoops`.

## `2026-12-30` — `ci-159` / `3f9861b` (Modules on Kernel `469d8c137`) — HW VERIFIED (**ANDROID 17 SYSTEM BOOTED**)
- Fixed Linux `7.3.5` `v4l2-ioctl.c` `fh = NULL` crash in `rotator/sde_rotator_dev.c`: added `sde_rotator_ctx_from_file()` via `file_to_v4l2_fh(file)` across all `18` `sde_rotator_ioctl_ops` callbacks (previously panicked at `38.587s` in `sde_rotator_enum_fmt_vid_out+0x18/0x118 [msm_drm]`).
- **Hardware results (`oot_display_errors.txt` = `0 B`, `msm_drm.ko` `sha256: e6d784e7f2bd...`, `vendor_dlkm.img` `sha256: b89df1e4ec29...`):**
  - Android 17 System (`CQ2A.260820.002-CP2A.260605.016`) booted cleanly with `uid=2000(shell)`, `SELinux: Enforcing`, `adbd`, `zygote64`, `system_server`, `composer-service`, `/dev/dri/{card0,renderD128}`, and `panel0-backlight`.
  - `SurfaceFlinger` aborted in `SkiaGLRenderEngine::chooseEglConfig` with `open(/dev/kgsl-3d0) failed: errno 110`.
  - `console-ramoops-0` captured the exact root cause: `gpu_cc_gx_gfx3d_clk status stuck at 'off'` (`-16`) -> `CP initialization failed to idle` (`rbbm_status=00000000/00000000`).
  - Secondary expected HAL crashes seen while subsystems remain pending: `sensors@2.1` (waiting for SLPI/SSC QMI), `camera.provider` (`CamX::HwEnvironment::Initialize`), `audiohal` (waiting for sound card).

## `2026-12-30` — `ci-158` / `483fc7f` (Modules on Kernel `469d8c137`) — HW VERIFIED (**ZERO-PARAM PERMANENT DISPLAY FIX**)
- Defaulted `sde_skip_axi_halt = true` in `sde_vbif.c` (keeping defensive `sde_clear_axi_halt_en = true` on `POST_ENABLE`) and quieted VBIF halt logs.
- **Hardware results (`msm_drm.ko` `4268792` B, `sha256: b1355cdb1181...`, `vendor_dlkm.img` `sha256: 364e21b982c1...`, `INS:0`):**
  - `1_verify_auto.txt`: **`PARAMS:clr=Y skip=Y`**, `status:connected`, `enabled:enabled`, `dpms:On`, **`br:547 pwr:0`**, `IRQ 155` (`fts_ts`) `= 8`, `IRQ 156 = 81`, `IRQ 157 = 62`, zero errors/warnings/timeouts/underruns, TWRP screen displayed cleanly.
  - Confirmed bootloader `/proc/cmdline` already supplies `msm_drm.dsi_display0=qcom,mdss_dsi_m19_42_03_0b_fhd_dsc_vid:`.
  - Ready for System boot (slot `_b`) lockscreen + live touch test.

## `2026-12-30` — `ci-157` / `29ffd61` (Modules on Kernel `469d8c137`) — HW VERIFIED (**CLEAN FULL `1080x2460` DISPLAY**)
- Added `sde_hw_clear_axi_halt()` in `sde_hw_vbif.c` called on `SDE_POWER_EVENT_POST_ENABLE` (`sde_kms.c`), plus `sde_clear_axi_halt_en` (default `1`) and `sde_skip_axi_halt` (default `0`).
- **Hardware results (`msm_drm.ko` `4269272` B, `sha256: ba23f80c7726...`, `vendor_dlkm.img` `sha256: 59520236e7ab...`, `INS:0`):**
  - **`1_vbif_fix.txt` (`fifo=N clr=Y skip=N shcfg=-1 actlr=-1 qmip=N dc=N`):** `sde_vbif: clear axi_halt rc=0 ah0=0x1->0x0 ah1=0x11->0x10`; `xh1` changed from `0x3fff3fff` to **`0x3f7f0000`** (only XIN `7` = `qcom,sde-reg-dma-xin-id` stuck waiting on memory). Still timed out with zero SMMU faults (`gfsr=0x0`, `fsr=0x400`).
  - **`2_all_knobs.txt` (`fifo=N clr=Y skip=Y shcfg=0 actlr=1 qmip=Y dc=Y`):** **`IRQ 156: 82->83`, `IRQ 157: 63->64` (real `FETCH_MEMORY` DMA, no FIFO bypass), `br:547 pwr:0`, zero timeouts, zero errors, crisp `1080x2460` TWRP 3.7.1_12-0 splash screen** (no DSC split at `x = 540`). Recovery touch did not respond yet (to be checked with `fts_ts` in next pass).
  - **Bisection proved the exact minimal fix:**
    - `1_no_dc_skip.txt` (`clr=Y skip=N shcfg=0 actlr=1 qmip=Y dc=N`): dark (`xh1=0x3f7f0000`, `IRQ 157 = 0`).
    - `2_only_shcfg0.txt` (`clr=Y skip=N shcfg=0`): dark (`xh1=0x3f7f0000`, `IRQ 157 = 0`).
    - `3_actlr_qmip.txt` (`clr=Y skip=N actlr=1 qmip=Y`): dark (`xh1=0x3f7f0000`, `IRQ 157 = 0`).
    - **`1_only_skip.txt` (`clr=Y skip=Y shcfg=-1 actlr=-1 qmip=N dc=N`):** **TWRP screen displayed cleanly!** `INS:0`, `br:547 pwr:0`, `IRQ 155` (`fts_ts`) `= 10` on `/dev/input/event0`, `IRQ 156 = 82`, `IRQ 157 = 63`, zero errors.
  - **Permanent fix pushed (`483fc7f`):** default `sde_skip_axi_halt = true` in `sde_vbif.c` (keeping defensive `sde_clear_axi_halt_en = true` on `POST_ENABLE`) and quiet VBIF halt logs; `oot_display` CI dispatched.

## `2026-12-30` — `ci-156` / `c4054d5` (Modules) — HW VERIFIED (Root Cause Found: Stuck `VBIF_AXI_HALT_CTRL0`)
- Added timeout dumps (`msm_dump_apps_smmu_ex`, `msm_dump_ptw`, `msm_dump_disp_hw`) and opt-in test params (`msm_s2cr_shcfg`, `msm_actlr_val`, `msm_qmip_en`).
- **Hardware results:** all 4 runs showed clean SMRs/PTW/leaf data (`0` SMMU faults) and **`VBIF_AXI_HALT_CTRL0=0x1`, `ah1=0x11`, `xh1=0x3fff3fff`**, masking the 3 knobs and halting every MDSS AXI read inside VBIF.

## `2026-12-30` — `ci-155` / `469d8c137` (Kernel) — HW VERIFIED (HF0/HF1 TBUs Enabled)
- Populated and enabled `mnoc_hf_0_tbu` (`0x151ed000`) and `mnoc_hf_1_tbu` (`0x151f1000`) with their GDSCs (`hlos1_vote_mmnoc_mmu_tbu_hf{0,1}_gdsc`, `raw=0x80000001 pwr_on=1`, `vdd_rc=0 clk_rc=0`, vote clocks `1 1 0 Y`).

## `2026-12-30` — `ci-154` / `14d1ddc` (Modules) — HW VERIFIED
- Ruled out cache coherency alone while `ah0=0x1` was still set (`msm_dcache_clean=1`).

## `2026-12-30` — `ci-153` / `bb292ac` (Modules) — HW VERIFIED (**FIRST PANEL LIGHT-UP**, `smmu_sde_unsec_cb` Isolated)
- Added full raw `dsi_ctrl` + `disp_cc_base` + `cmd_buffer_iova` register snapshot on the first 3 `cmd_dma_done` timeouts (`dsi_ctrl.c`), plus one-shot `cmd_dma_done OK` log and `tx_cmd_buf` `aspace`/`iova` log (`dsi_display.c`).
- Added `dsi_cmd_fifo` module param (default `false`) to force `DSI_CTRL_CMD_FIFO_STORE` for small commands (`msg->tx_len + 7 <= 64`), deferring `reset_cmd_fifo()` until after `cmd_dma_done`.
- **Hardware results (`msm_drm.ko` `4213584` B, `sha256: f073c64e5c0e...`, `vendor_dlkm.img` `sha256: 9cdf8500f77d...`, `INS:0`):**
  - **`1_dma_dump.txt` (`FIFO:N`):** `IRQ 157 = 0`, `IRQ 156 = 54 -> 54`, `br:0 act:0 pwr:4`, `ktd: 0x04=0x00 0x05=0x00`, `to#1..3` all timed out on `FETCH_MEMORY` (`fl=0x160`, `off=0xfffd6000`, `len=0x8`, `st=0x0`), plus `reg_dma: poll wait failed rc=-110 val=0x0 mask=0x10000 off=0x160 iova=0xfffff000`.
  - **`2_fifo_test.txt` (`FIFO:Y`):** **`IRQ 157 = 48`**, `IRQ 156 = 102 -> 102`, `cmd_dma_done OK ret=50 trig=1 fl=0x150 fifo_mode=1`, `br:547 act:0 pwr:0`, `ktd: 0x04=0x05 0x05=0xca`, **full `1080x2460` panel lit up evenly** (repeating vertical grid/stripe pattern).
  - **Root cause of stripes & remaining blocker:** `to#1` (`26.631s`) is **`len=0x84` (132 B = 4 B header + 128 B DSC PPS)**, which exceeds `DSI_CTRL_MAX_CMD_FIFO_STORE_SIZE` (`64` B) and fell back to `FETCH_MEMORY` (`off=0xfffd6000`). Both `tx_cmd_buf` (`0xfffd6000`) and `reg_dma` (`0xfffff000`) read through `smmu_sde_unsec_cb` (`SID 0x800`, mask `0x402`, `dma-coherent`). After `to#1`, `to#2`/`to#3` (`fl=0x150`, `tpg=0x30006`, `st=0x10`, `ic=0x10002`) also timed out until the `29.971s`/`30.005s` reset.
  - Zero-reflash `3_smmu_dump.txt` queued to capture `arm-smmu apps:` `boot smr[]`/`wr_s2cr[]` lines and `iommu_groups`.

## `2026-12-29` — `ci-152` / `aa9c211` (Modules) — HW VERIFIED (Kickoff Unblocked, `cmd_dma_done` Isolated)
- Fixed swapped `timeout_us` and `sleep_before_read` arguments in **all 6** `read_poll_timeout()` calls in `msm/sde/` (`sde_hw_reg_dma_v1.c:1414`, `sde_hw_pingpong.c:258`, `sde_hw_lm.c:269`, `sde_hw_vbif.c:204`, `sde_hw_intf.c:676`, `sde_hw_intf.c:829`), which caused infinite polling (`timeout_us = 0`).
- Added `pr_emerg` timeout diagnostics in `sde_hw_reg_dma_v1.c` and `dsi_ctrl.c`, plus `commit:kick_*` breadcrumbs in `sde_encoder.c` (`CS:80..87`).
- **Hardware results (`msm_drm.ko` `4212424` B, `INS:0`, screen remained dark):**
  - `sde_encoder_kickoff()` unblocked: `msm_drm` IRQ `156` (`GICv3 115`) fired at **~90 Hz** (`1177 -> 9884 -> 11107`, stopping at blank `t=190.77s`).
  - `sde_connector_helper_bridge_enable()` ran and wrote `ktd3136` `0x04=0x05 0x05=0xca` (exact `bl_mapping_table_ktd3136_b[547] = 1621`); `6_bl_live.txt` wrote `0x04=0x07 0x05=0xff` live (`0x0a=0x00`), zeroed on blank.
  - `dri/0/state` confirmed `plane-0` attached to `recovery`'s `1080x2460` `XB24` framebuffer (`fb=44`, `start=0x00100000`).
  - **Root cause of dark screen:** all 24 panel ON commands (`0x11` and `0x29` included) failed with **`dsi_ctrl: cmd_dma_done timeout status=0x0 irq=157 mask=0x401`** (`DSI_INT_CTRL & BIT(0) == 0`, `dsi_ctrl` IRQ `157 = 0`).
  - Logged on blank (`t=190.77s`): `enc35 intf1 failure waiting for disable: -110`.

## `2026-12-29` — `ci-151` / `60cbac5` + `a12f052` + `d6f2273` + `033ad5a` — HW VERIFIED (PLL Locked, Kickoff Stalled)
- Fixed `dispcc` DT clock order (`iface` before `sleep_clk`) and added missing `dsi0_phy_pll_out_byteclk` (index 4) and `dsi0_phy_pll_out_dsiclk` (index 5) matching Linux `7.3.5` `dispcc-sm4450.c`.
- Propagated `phy_config_cb()` / `phy_pll_toggle_cb()` errors in `dsi_clk_manager.c`, guarded zero-div in `dsi_pll_5nm.c`, added `CS:36..42` probes and `pr_emerg` error logs.
- **Hardware results (`msm_drm.ko` `4211376` B, `INS:0`):**
  - **`CS:28`, `CS:10`, `CS:11`, `CS:12`, `CS:13`, `CS:14`, `CS:15`, and `CS:0` ALL SURVIVED 15s** (screen dark).
  - `clk_summary` verified live DSI PLL & clocks: `pclk0=112.5 MHz`, `byte0=84.375 MHz`, `byte_intf=42.1875 MHz`.
  - `ktd3136` verified live on I2C (`0x00=0x18`, `0x0a=0x00` no fault; direct reg writes `0x04=0x07, 0x05=0xff` still dark under PWM mode `0x06=0x1b` without scanout).
  - `CS:87` stuck forever at `commit:enter_enc_kickoff` (`msm_drm` IRQ `156 = 0`, `dsi_ctrl` IRQ `157 = 0`), blocking `enable_timing(1)` and `allow_bl_update`.
  - `fts_ts` reads boot ID `0x87 0x20` (`boot recovery pass`), blocked only by missing `focaltech_ts_fw_.bin` / `avc: denied { firmware_load }` in recovery.

## `2026-12-29` — `ci-150` / `16697ef` (Modules) — HW VERIFIED PARTIAL
- Added `dsi_err_irq_en` module param (default `false`) in `dsi_ctrl.c`; `dsi_ctrl_toggle_error_interrupt_status()` keeps `DSI_ERROR` (`BIT(25)`) masked unless opted in and `irq_stat_mask != 0`.
- Masked `DSI_ERR_INT_MASK0 = 0xFFFFFFFF` when `errors == 0` (`dsi_ctrl_hw_cmn.c`), in storm breakers, and before `disable_irq_nosync()`; gated `dsi_ctrl_mask_error_status_interrupts()` re-enable behind `dsi_err_irq_en`; added `CS:35` register snapshot (`ic/m/f/c/t/p/a/s`).
- Guarded `sde_irq()` to log and return `IRQ_NONE` if an asserted `hwirq` is absent from `enabled_mask`; guarded `dsi_display_post_enable()` against NULL `panel`/`cur_mode`.
- **Hardware results:** `CS:35` (`ic=0,m=7ffffbff,f=11111010,c=c0f7c3,t=0,p=0,a=0,s=0`), `CS:25`, and `CS:26` **SURVIVED 15s**; `CS:28`, `CS:29`, and `CS:10` **HUNG**, isolating the remaining hang to `CS:26 -> CS:28`.

## `2026-12-29` — `ci-149` / `0b11d5e` (includes `f3a9985`) — HW VERIFIED PARTIAL
- `f3a9985`: ordered `DSI_ERR_INT_MASK0` + `wmb()` before `DSI_INT_CTRL` `BIT(25)`, added error-IRQ/ISR storm breakers, and added `drm_commit_stage=30..35` inside `dsi_ctrl_host_init()`.
- `0b11d5e`: 7 proactive fixes across `ocp2131_bias.c`, `ktd3136_bl.c`, `dsi_panel.c`, `dsi_display.c`, `dsi_ctrl.c`, and `FT8720`.
- (`ci-148` was `f3a9985`-only and skipped.)
- **Hardware results:**
  - `CS:30`, `CS:31`, `CS:34` **ALL SURVIVED** all 15s (`stop30_pre_host_setup`, `stop31_pre_vid_setup`, `stop34_pre_eint`).
  - `CS:10` **HUNG** right after `T0:ok(...)` — isolated to `dsi_ctrl_toggle_error_interrupt_status(dsi_ctrl, true)`.
  - `oot_display_errors.txt` = 0 B, `oot_kgsl_errors.txt` = 0 B, single `vermagic` across 108 `.ko`.

## `2026-12-29` — `ci-147` / `afdcee1` (Modules) — HW VERIFIED PARTIAL
- Fixed unclocked-IRQ race in `_dsi_ctrl_setup_isr()` (`dsi_ctrl.c`): pass `IRQF_NO_AUTOEN` to `devm_request_threaded_irq()` and drop `disable_irq_nosync()`.
- Added `drm_commit_stage=20..29` (`stop20_pre_isr` .. `stop29_pre_panel_pwr`), `prep_*` breadcrumbs, and `skip_unprep` guards across `dsi_display.c`, `dsi_panel.c`, `dsi_drm.c`, and `msm_atomic.c`.
- **Hardware results:**
  - `CS:24` **SURVIVED** all 15s (`commit:stop24_pre_ctrl_init`).
  - `CS:26` **STUCK** at `commit:prep_ctrl_init` (never reached `prep_host_en`).
  - `CS:10` and `CS:28` **HUNG**.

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
  - Full Android 17 boot, UFS, `/data` (`f2fs` + `inlinecrypt`), `/vendor_dlkm`, `/metadata`, `apex.all.ready=true`, `bpfloader`, `netd1shot`, `odsign`, `SELinux: Enforcing`.
