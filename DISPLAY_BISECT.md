# Display Bring-Up & Atomic Commit Bisect (`msm_drm.ko`)

Last updated: `2026-12-29T17:56Z`

This document tracks the exact technical state of the Linux `7.3.5` display bring-up on Xiaomi `sky` / `ravelin` / `parrot` (`SM4450`).

---

## Panel & Device Tree Facts

Active panel overlay entry (`dtbo.img` Entry 0): `qcom,mdss_dsi_m19_42_03_0b_fhd_dsc_vid`

| Component | Details |
| --- | --- |
| Resolution / Refresh | `1080x2460@90` (`dfps-list = 90, 60, 49, 30`) |
| Mode / DFPS | `dsi_video_mode`, `dfps_immediate_porch_mode_vfp`, dynamic FPS enabled |
| DSC | `bpp=8`, `bpc=8`, `slice_per_pkt=2`, `slice_w=540`, `slice_h=20`, lanes `0..3` |
| Dynamic Clock | `qcom,dsi-dyn-clk-enable` absent |
| DSI Controller | `qcom,mdss_dsi_ctrl0@ae94000`, `qcom,dsi-ctrl-hw-v2.6`, supplies `vdda-1p2`, reg windows `0xae94000` (`dsi_ctrl`), `0xaf0f000` (`disp_cc_base` inside `clock-controller@af00000`), `0xae36000` (`mdp_intf_base`) |
| DSI PHY / PLL | `qcom,mdss_dsi_phy0@ae94900`, `qcom,dsi-phy-v4.3` (`dsi_phy_hw_v4_0.c`), `pll-label = "dsi_pll_5nm"`, supplies `vdda-0p9` |
| LP11 Init | `qcom,mdss-dsi-lp11-init` is set -> `dsi_panel_pre_prepare()` is a no-op; `dsi_panel_power_on()` runs inside `dsi_panel_prepare()` |
| Panel Supply Entries | `qcom,panel-supply-entries` points to `dsi_panel_pwr_supply_sim` (`dummy`) |
| Backlight IC | `ktd3136@36` (`bl_ctrl_i2c`), `ktd,hwen-gpio` active |
| Bias IC | `ocp2131@3e`, SPMI GPIOs `lcm-enp-gpio` and `lcm-enn-gpio` |
| Clocks | `dispcc-sm4450.c` uses `clk_byte2_ops` (`disp_cc_mdss_byte0_clk_src`) and `clk_pixel_ops` (`disp_cc_mdss_pclk0_clk_src`) with `CLK_SET_RATE_PARENT`; `dsi_pll_5nm.c` registers stub `prepare`/`unprepare`/`set_rate` plus `determine_rate`/`recalc_rate` |

Static audit checks verified clean:
- All 4 DSI mutexes are initialized (`phy_lock`, `display_lock`, `panel_lock`, `ctrl_lock`).
- `lane_v4` array size matches `DSI_PHY_TIMING_V4_SIZE = 14`.
- `ktd3136_bl` and `ocp2131_bias` `i2c_rw_lock` mutexes are initialized (`df66a4d`).
- `oot_display_build.log` has zero errors and no unexpected warnings in edited files.

---

## Hardware Verification Matrix (Atomic Commit Stages)

| Stage (`drm_commit_stage`) | Meaning | Last Tested Build | Result | Notes |
| --- | --- | --- | --- | --- |
| `0` | Full atomic commit (`kms->funcs->commit` + `wait_for_commit_done`) | `ci-146` (`65e451d`) | **HUNG** | Hung immediately after `T0:ok(...)` |
| `8` | Stop before `dsi_display_set_mode()` | `ci-142` (`dd3d983`) | **SURVIVED** | Survived full 7s (`T15:commit:stop8_pre_set_mode`) |
| `9` | Stop after `dsi_display_set_mode()`, before `dsi_display_prepare()` | `ci-146` (`65e451d`) | **SURVIVED (15s)** | Previously hung 3/3 times on `ci-142`/`ci-144`; `dsi_bind_diag` preserved `commit:stop9_pre_disp_prep` |
| `10` | Inside `dsi_display_prepare()`, stop before `ocp2131_enable()` | `ci-149` (`0b11d5e`) | **HUNG** | Hung after `T0:ok(...)` (previously `W1`/`W2` on `ci-146`/`ci-147`) |
| `11` | Stop before `ktd3136_reg_init(false)` | — | **NOT TESTED** | Blocked until `CS:10` survives |
| `12` | Stop before `dsi_panel_reset()` | — | **NOT TESTED** | Blocked until `CS:10` survives |
| `13` | Stop before `dsi_display_enable()` | `ci-146` (`65e451d`) | **HUNG** | Hung after `W1:ok(...)` |
| `14` | Stop before `sde_encoder_virt_enable()` | `ci-146` (`65e451d`) | **HUNG** | Hung after `W1:ok(...)` |
| `15` | Stop before `kms->funcs->commit` | `ci-146` (`65e451d`) | **HUNG** | Hung after `T0:ok(...)` |
| `24` | Stop before `dsi_display_ctrl_init()` | `ci-147` (`afdcee1`) | **SURVIVED (15s)** | Cleared ISR setup, `DSI_CORE_CLK ON`, PHY sw reset, and PHY enable |
| `26` | Stop before `DSI_LINK_CLK ON` | `ci-147` (`afdcee1`) | **STUCK** | Stuck at `commit:prep_ctrl_init` (never reached `prep_host_en`) |
| `28` | Stop before `dsi_panel_prepare()` | `ci-147` (`afdcee1`) | **HUNG** | Hung after `T0:ok(...)` |
| `30` | Inside `dsi_ctrl_host_init()`, stop before `host_setup` | `ci-149` (`0b11d5e`) | **SURVIVED (15s)** | Cleared `dsi_ctrl_check_state()` |
| `31` | Inside `dsi_ctrl_host_init()`, stop before `video_engine_setup` | `ci-149` (`0b11d5e`) | **SURVIVED (15s)** | Cleared `setup_lane_map()` and `host_setup()` (first `DSI_R32`) |
| `34` | Inside `dsi_ctrl_host_init()`, stop before `dsi_ctrl_toggle_error_interrupt_status(true)` | `ci-149` (`0b11d5e`) | **SURVIVED (15s)** | Cleared `video_engine_setup()`, `set_video_timing()`, `enable_status_interrupts(0x0)` |
| `64`, `70` | Early atomic stages | `ci-142` (`dd3d983`) | **SURVIVED** | `CS:70` dropped USB once at `W:1`, then passed 7/7 |
| `90` | Pre-`set_mode` diagnostic stop | `ci-145` (`056f217`) | **SURVIVED (15s, 2/2)** | Earlier `ms=0` commits overwrote `dsi_bind_diag` before `65e451d` |
| `94` | Mid-`set_mode` stop before host cfg | `ci-145` (`056f217`) | **HUNG** | Superseded by `65e451d` (`CS:9` now survives) |

---

## Active Fix in `16697ef` (Dispatched, Not Yet Tested)

### Exact Hang Isolation (`ci-147` -> `ci-149`)
- `ci-147` (`afdcee1`): `CS:24` **SURVIVED (15s)**, `CS:26` **STUCK** at `prep_ctrl_init`, isolating the hang to **`dsi_ctrl_host_init()`**.
- `ci-149` (`0b11d5e`, includes `f3a9985`): `CS:30`, `CS:31`, and `CS:34` **ALL SURVIVED (15s)**, while `CS:10` still **HUNG** right after `T0:ok(...)` — isolating the hang to **`dsi_ctrl_toggle_error_interrupt_status(dsi_ctrl, true)`** (`dsi_ctrl.c`).
- Why `sde_irq()` can livelock on `DSI_ERROR`:
  - `sde_core_irq_chip.irq_mask` only clears a software bit in `enabled_mask`.
  - `sde_irq()` dispatches `HW_INTR_STATUS` without checking `enabled_mask` and returns `IRQ_HANDLED` when `handle_level_irq()` skips a disabled child IRQ (`IRQF_NO_AUTOEN` / `disable_irq_nosync()`).
  - Unmasking `DSI_INT_CTRL` `BIT(25)` when an error asserts while masked or uncleared traps the CPU in an interrupt loop.

### Changes Pushed in `16697ef`
1. **`dsi_ctrl.c`:** Added `dsi_err_irq_en` module param (default `false`); `dsi_ctrl_toggle_error_interrupt_status()` keeps `DSI_ERROR` (`BIT(25)`) masked unless opted in and `irq_stat_mask != 0`.
2. **`dsi_ctrl.c`:** Mask `DSI_ERR_INT_MASK0 = 0xFFFFFFFF` in both storm breakers and before `disable_irq_nosync()` when `irq_stat_mask == 0`; gate `dsi_ctrl_mask_error_status_interrupts()` re-enable behind `dsi_err_irq_en`; snapshot `ic/m/f/c/t/p/a/s` on `CS:35`.
3. **`dsi_ctrl_hw_cmn.c`:** When `errors == 0`, write `DSI_ERR_INT_MASK0 = 0xFFFFFFFF` (previously `0x7FFF3BFF`, leaving bits `10, 14, 15, 31` unmasked).
4. **`sde_irq.c`:** Reject asserted `hwirq` missing from `enabled_mask` with `pr_emerg_ratelimited` + `goto error;` (`IRQ_NONE`) instead of silently looping on `IRQ_HANDLED`.
5. **`dsi_display.c`:** Guard `!display->panel || !display->panel->cur_mode` in `dsi_display_post_enable()`.

### Next Test Plan Once `16697ef` Is Built
1. Run **`CS:10`** first.
2. If `CS:10` survives -> walk zero-reflash through `CS:11` -> `CS:12` -> `CS:13` -> `CS:14` -> `CS:15` -> `CS:0` (recovery UI).
3. If `CS:10` still hangs -> run `CS:35` (register snapshot), then `CS:25` / `CS:26` / `CS:28` / `CS:29`.

---

## Previous Bisect Steps (`afdcee1` / `f3a9985` / `0b11d5e`)

- `afdcee1` (`ci-147`): switched `_dsi_ctrl_setup_isr()` to `IRQF_NO_AUTOEN` and added `drm_commit_stage=20..29` + `prep_*` / `skip_unprep` breadcrumbs.
- `f3a9985` (included in `ci-149`): ordered `DSI_ERR_INT_MASK0` + `wmb()` before `DSI_INT_CTRL` `BIT(25)`, added error-IRQ/ISR storm breakers, and added `drm_commit_stage=30..35` inside `dsi_ctrl_host_init()`.
- `0b11d5e` (`ci-149`): 7 proactive fixes across `ocp2131_bias.c` (SPMI GPIO dir/`_cansleep`/`usleep_range`), `ktd3136_bl.c` (SPMI GPIO dir/`_cansleep`/NULL guard/`i2c_rw_lock`/clamp `2047`), `dsi_panel.c` (`gpio_direction_output` on reset, `tx_buf = NULL`, PPS NULL guards), `dsi_display.c` (`IS_ERR_OR_NULL`), `dsi_ctrl.c` (bounded DMA wait loop), and `FT8720` workqueue NULL guards.

---

## Downstream Branches After `CS:10` Survives

- `CS:10` survives, `CS:11` hangs -> root-cause `ocp2131_enable()` (SPMI GPIO `enp`/`enn` or bias I2C).
- `CS:11` survives, `CS:12` hangs -> root-cause `ktd3136_reg_init(false)`.
- `CS:12` survives, `CS:13` hangs -> root-cause `dsi_panel_reset()` or `DSI_CMD_SET_PRE_ON`.
- `CS:13` survives, `CS:14` hangs -> root-cause `dsi_display_enable()`.
- `CS:14` survives, `CS:15` hangs -> root-cause `sde_encoder_virt_enable()`.
- `CS:15` survives, `CS:0` hangs -> root-cause `kms->funcs->commit` / `wait_for_commit_done`.

---

## Latent Minor Notes (Tracked, Not Yet Changed)

- `dsi_ctrl_hw_cmn_set_video_timing()` computes `DIV_ROUND_UP(mode->h_active * mode->pclk_scale.numer, mode->pclk_scale.denom)` — verify `denom != 0` if `CS:24` hangs. (Already cleared through `CS:34` in `ci-149`.)
- Previously open items fixed in `0b11d5e` (`ci-149`): `ocp2131_bias.c` SPMI GPIO `gpio_direction_output()` / `gpio_set_value_cansleep()`, `ktd3136_bl.c` locking/SPMI GPIO, and `dsi_host_alloc_cmd_tx_buffer()` `IS_ERR_OR_NULL`.
- Earlier `msm_drm.ko` `pr_emerg` lines missing from some `dmesg` captures remain unexplained; worked around via `dsi_bind_diag` `commit:stop` preservation.
- Mainline `sky-linux` cross-checks (different variant/stack — Japanese `sky`, `m19-36-02-0a`, mainline `dpu1`/`dsi`):
  - **DSC rate buffer:** `sky-linux` `0003-dpu-dsc-sm4450-output-buffer-size.patch` proves SM4450 has a **600-byte** DSC output buffer (`max_addr=299` for 2 slices, vs `1199`). Our OOT `sde_hw_catalog.c` sets `has_reduced_ob_max = true` for `IS_RAVELIN_TARGET`, which gives `599` in `sde_hw_dsc_1_2.c` when `SDE_DSC_NATIVE_422_EN` is unset — watch for slice-boundary banding at `x = 540` once `CS:0` lights up.
  - **Live-confirmed DSI/panel rails:** `vdda-supply = vreg_l16b_1p2` (`dsi_ctrl`), `vdds-supply = vreg_l5b_0p88` (`dsi_phy`), and `vreg_panel_1p8` (`gpio97`, `regulator-always-on`).
  - **TZ/XPU-protected TLMM GPIOs:** `0001-pinctrl-msm-tolerate-tz-protected-gpios.patch` flags synchronous external aborts on protected SM4450 TLMM pages during plain reads / `get_direction`; our `pinctrl-msm.c` still exposes plain `msm_gpio_get_direction`.
  - **`dispcc` / splash:** compare our `dispcc-sm4450.c` (`clk_rcg2_shared_ops` on `disp_cc_mdss_mdp_clk_src`) against ROCKNIX `0011` (`mdp_clk_src` ops), `0012` (`dispcc` quiesce splash + DSI RCG parent enable), and `0019` (stop boot scanout) if `CS:21` or `CS:26` hangs.
  - **`ramoops@97700000`:** `sky` supports 2 MiB `ramoops` at `0x97700000` (not yet added to our DT; `CONFIG_PSTORE_RAM=y` is already enabled).
  - **PHY timing offsets:** vendor vs runtime PHY timing registers mapped at `0xae94400 + 0xb4..0xe8`.
