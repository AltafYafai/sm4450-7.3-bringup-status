# Display Bring-Up & Atomic Commit Bisect (`msm_drm.ko`)

Last updated: `2026-12-29T12:18Z`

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
| `10` | Inside `dsi_display_prepare()`, stop before `ocp2131_enable()` | `ci-146` (`65e451d`) | **HUNG** | Hung after `W1:ok(...)` (duplicate logs `172730` / `172704`) |
| `11` | Stop before `ktd3136_reg_init(false)` | — | **NOT TESTED** | Blocked until `CS:10` survives |
| `12` | Stop before `dsi_panel_reset()` | — | **NOT TESTED** | Blocked until `CS:10` survives |
| `13` | Stop before `dsi_display_enable()` | `ci-146` (`65e451d`) | **HUNG** | Hung after `W1:ok(...)` |
| `14` | Stop before `sde_encoder_virt_enable()` | `ci-146` (`65e451d`) | **HUNG** | Hung after `W1:ok(...)` |
| `15` | Stop before `kms->funcs->commit` | `ci-146` (`65e451d`) | **HUNG** | Hung after `T0:ok(...)` |
| `64`, `70` | Early atomic stages | `ci-142` (`dd3d983`) | **SURVIVED** | `CS:70` dropped USB once at `W:1`, then passed 7/7 |
| `90` | Pre-`set_mode` diagnostic stop | `ci-145` (`056f217`) | **SURVIVED (15s, 2/2)** | Earlier `ms=0` commits overwrote `dsi_bind_diag` before `65e451d` |
| `94` | Mid-`set_mode` stop before host cfg | `ci-145` (`056f217`) | **HUNG** | Superseded by `65e451d` (`CS:9` now survives) |

---

## Active Fix & Bisect in `afdcee1` (Dispatched, Not Yet Tested)

### 1. Real Race Fixed in `_dsi_ctrl_setup_isr()` (`dsi_ctrl.c`)
- Previously called `devm_request_threaded_irq(..., 0, "dsi_ctrl", dsi_ctrl)` followed by `disable_irq_nosync(irq_num)` before `DSI_CORE_CLK` was enabled.
- Changed to pass `IRQF_NO_AUTOEN` and drop the immediate `disable_irq_nosync(irq_num)`.
- IRQ enable depth starts cleanly at `1`, balancing `enable_irq()` (`1 -> 0`) in `dsi_ctrl_enable_status_interrupt()` and `disable_irq_nosync()` (`0 -> 1`) in `dsi_ctrl_disable_status_interrupt()`.

### 2. New Sub-Stages Inside `dsi_display_prepare()` (`20..29`)

`prep_*` breadcrumbs are recorded for `10..29`. `dsi_display_unprepare()` skips teardown for `20..29` (updating `commit:skip_unprep(%d)` only when `dsi_bind_diag` does not already begin with `commit:stop`). `dsi_drm.c` returns early after `dsi_display_prepare()` for `20..29`.

| Stage | Breadcrumb | Stops Immediately Before |
| --- | --- | --- |
| `20` | `stop20_pre_isr` | `dsi_display_ctrl_isr_configure(display, true)` |
| `21` | `stop21_pre_core_clk` | `DSI_CORE_CLK ON` (`vdda-1p2`, `vdda-0p9`, core clocks, `irq_update(true)`) |
| `22` | `stop22_pre_phy_rst` | `dsi_display_phy_sw_reset()` |
| `23` | `stop23_pre_phy_en` | `dsi_display_phy_enable()` |
| `24` | `stop24_pre_ctrl_init` | `dsi_display_ctrl_init()` (`host_init`, `error_intr`) |
| `25` | `stop25_pre_host_en` | `dsi_display_ctrl_host_enable()` |
| `26` | `stop26_pre_link_clk` | `DSI_LINK_CLK ON` (`pll_5nm`, `phy_reset_config`, `resync_fifo`, `clk_gating`) |
| `27` | `stop27_pre_soft_rst` | `dsi_display_soft_reset()` |
| `28` | `stop28_pre_panel_prep` | `dsi_panel_prepare()` |
| `29` | `stop29_pre_panel_pwr` | `dsi_pwr_enable_regulator()` inside `dsi_panel_power_on()` |

### 3. Hardware Binary-Search Plan Once `afdcee1` Is Built

1. Run **`CS:10`** first — tests whether `IRQF_NO_AUTOEN` alone fixed the hang.
2. If `CS:10` still hangs, run midpoint **`CS:24`**:
   - If `CS:24` hangs -> test **`CS:22`** (then `20`, `21`, or `23` if needed).
   - If `CS:24` survives -> test **`CS:26`**, then **`CS:28`**, then **`CS:29`** (and odd neighbors `25`/`27` if needed).
   - If `CS:29` survives while `CS:10` hangs -> inspect `dsi_panel_power_on()` lines `468..489` and `dsi_display_unprepare()`.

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

- `dsi_ctrl_hw_cmn_set_video_timing()` computes `DIV_ROUND_UP(mode->h_active * mode->pclk_scale.numer, mode->pclk_scale.denom)` — verify `denom != 0` if `CS:24` hangs.
- `ocp2131_bias.c` calls `gpio_set_value()` instead of `gpio_set_value_cansleep()` on SPMI GPIOs and does not call `gpio_direction_output()` in `ocp2131_parse_dt()`.
- `dsi_host_alloc_cmd_tx_buffer()` checks `== NULL` instead of `IS_ERR_OR_NULL`.
- Earlier `msm_drm.ko` `pr_emerg` lines missing from some `dmesg` captures remain unexplained; worked around via `dsi_bind_diag` `commit:stop` preservation.
- Mainline `sky-linux` cross-checks (different variant/stack — Japanese `sky`, `m19-36-02-0a`, mainline `dpu1`/`dsi`):
  - **DSC rate buffer:** `sky-linux` `0003-dpu-dsc-sm4450-output-buffer-size.patch` proves SM4450 has a **600-byte** DSC output buffer (`max_addr=299` for 2 slices, vs `1199`). Our OOT `sde_hw_catalog.c` sets `has_reduced_ob_max = true` for `IS_RAVELIN_TARGET`, which gives `599` in `sde_hw_dsc_1_2.c` when `SDE_DSC_NATIVE_422_EN` is unset — watch for slice-boundary banding at `x = 540` once `CS:0` lights up.
  - **Live-confirmed DSI/panel rails:** `vdda-supply = vreg_l16b_1p2` (`dsi_ctrl`), `vdds-supply = vreg_l5b_0p88` (`dsi_phy`), and `vreg_panel_1p8` (`gpio97`, `regulator-always-on`).
  - **TZ/XPU-protected TLMM GPIOs:** `0001-pinctrl-msm-tolerate-tz-protected-gpios.patch` flags synchronous external aborts on protected SM4450 TLMM pages during plain reads / `get_direction`; our `pinctrl-msm.c` still exposes plain `msm_gpio_get_direction`.
  - **`dispcc` / splash:** compare our `dispcc-sm4450.c` (`clk_rcg2_shared_ops` on `disp_cc_mdss_mdp_clk_src`) against ROCKNIX `0011` (`mdp_clk_src` ops), `0012` (`dispcc` quiesce splash + DSI RCG parent enable), and `0019` (stop boot scanout) if `CS:21` or `CS:26` hangs.
  - **`ramoops@97700000`:** `sky` supports 2 MiB `ramoops` at `0x97700000` (not yet added to our DT; `CONFIG_PSTORE_RAM=y` is already enabled).
  - **PHY timing offsets:** vendor vs runtime PHY timing registers mapped at `0xae94400 + 0xb4..0xe8`.
