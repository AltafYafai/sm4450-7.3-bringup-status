# Display Bring-Up & Atomic Commit Bisect (`msm_drm.ko`)

Last updated: `2026-12-30T13:55Z`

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
| `0` | Full atomic commit (`kms->funcs->commit` + `wait_for_commit_done`) | `ci-151` (`60cbac5` + `d6f2273`) | **SURVIVED (15s)** | No hang (`T0..W14:ok(...)`; `dsi_bind_diag` only updates for `CS > 0`); visual confirmation pending |
| `8` | Stop before `dsi_display_set_mode()` | `ci-142` (`dd3d983`) | **SURVIVED** | Survived full 7s (`T15:commit:stop8_pre_set_mode`) |
| `9` | Stop after `dsi_display_set_mode()`, before `dsi_display_prepare()` | `ci-146` (`65e451d`) | **SURVIVED (15s)** | Previously hung 3/3 times on `ci-142`/`ci-144`; `dsi_bind_diag` preserved `commit:stop9_pre_disp_prep` |
| `10` | Inside `dsi_display_prepare()`, stop before `ocp2131_enable()` | `ci-151` (`60cbac5` + `d6f2273`) | **SURVIVED (15s)** | Reached `T24:commit:stop10_pre_ocp` |
| `11` | Stop before `ktd3136_reg_init(false)` | `ci-151` (`60cbac5` + `d6f2273`) | **SURVIVED (15s)** | Reached `T29:commit:stop11_pre_ktd` |
| `12` | Stop before `dsi_panel_reset()` | `ci-151` (`60cbac5` + `d6f2273`) | **SURVIVED (15s)** | Reached `T25:prep_panel`, `T26:commit:stop12_pre_reset` |
| `13` | Stop before `dsi_display_enable()` | `ci-151` (`60cbac5` + `d6f2273`) | **SURVIVED (15s)** | Reached `T4:commit:stop13_pre_disp_enable` |
| `14` | Stop before `sde_encoder_virt_enable()` | `ci-151` (`60cbac5` + `d6f2273`) | **SURVIVED (15s)** | `T5->T37` (~3.2s) and `T40->T71` (~3.1s) in `dsi_display_enable()`; `fts_ts` chip-id errors follow `UNBLANK` |
| `15` | Stop before `kms->funcs->commit` | `ci-151` (`60cbac5` + `d6f2273`) | **SURVIVED (15s)** | `T27->T58` (~3.1s) and `T61->T93` (~3.2s) in `dsi_display_enable()`; empty filtered `DMESG` |
| `24` | Stop before `dsi_display_ctrl_init()` | `ci-147` (`afdcee1`) | **SURVIVED (15s)** | Cleared ISR setup, `DSI_CORE_CLK ON`, PHY sw reset, and PHY enable |
| `25` | Stop before `dsi_display_ctrl_host_enable()` | `ci-150` (`16697ef`) | **SURVIVED (15s)** | `T27:prep_phy_en`, `T28:hi_chk_err(-22)` on commit #2 |
| `26` | Stop before `DSI_LINK_CLK ON` | `ci-150` (`16697ef`) | **SURVIVED (15s)** | `T23:hi_chk_err(-22)` on commit #2 (`ci-147` earlier stuck at `prep_ctrl_init`) |
| `28` | Stop before `dsi_panel_prepare()` | `ci-151` (`60cbac5` + `d6f2273`) | **SURVIVED (15s)** | `T13:hi_chk_err(-22)` on commit #2 (previously hung on `ci-147`/`ci-150`) |
| `30` | Inside `dsi_ctrl_host_init()`, stop before `host_setup` | `ci-149` (`0b11d5e`) | **SURVIVED (15s)** | Cleared `dsi_ctrl_check_state()` |
| `31` | Inside `dsi_ctrl_host_init()`, stop before `video_engine_setup` | `ci-149` (`0b11d5e`) | **SURVIVED (15s)** | Cleared `setup_lane_map()` and `host_setup()` (first `DSI_R32`) |
| `34` | Inside `dsi_ctrl_host_init()`, stop before `dsi_ctrl_toggle_error_interrupt_status(true)` | `ci-149` (`0b11d5e`) | **SURVIVED (15s)** | Cleared `video_engine_setup()`, `set_video_timing()`, `enable_status_interrupts(0x0)` |
| `35` | After `toggle_error_interrupt_status(true)` snapshot | `ci-150` (`16697ef`) | **SURVIVED (15s)** | `ic=0,m=7ffffbff,f=11111010,c=c0f7c3,t=0,p=0,a=0,s=0` |
| `64`, `70` | Early atomic stages | `ci-142` (`dd3d983`) | **SURVIVED** | `CS:70` dropped USB once at `W:1`, then passed 7/7 |
| `90` | Pre-`set_mode` diagnostic stop | `ci-145` (`056f217`) | **SURVIVED (15s, 2/2)** | Earlier `ms=0` commits overwrote `dsi_bind_diag` before `65e451d` |
| `94` | Mid-`set_mode` stop before host cfg | `ci-145` (`056f217`) | **HUNG** | Superseded by `65e451d` (`CS:9` now survives) |

---

## Root-Cause Resolution (`ci-150` + `ci-151`, HW-Verified Non-Hanging Through `CS:0`)

### `ci-150` (`16697ef`)
- `CS:35`, `CS:25`, and `CS:26` **SURVIVED (15s)** (`ic=0,m=7ffffbff,f=11111010,c=c0f7c3,t=0,p=0,a=0,s=0`), while `CS:28`, `CS:29`, and `CS:10` **HUNG** — isolating the remaining hang strictly to `CS:26 -> CS:28` (`DSI_LINK_CLK ON` / `dsi_display_soft_reset()`).

### `ci-151` (`a12f052` + `d6f2273` + `033ad5a` + `60cbac5`)
1. **DT `dispcc` fix (`a12f052`, `d6f2273`, `033ad5a`):** Vendor `ravelin.dtsi` gave `dispcc` only 4 clocks (`bi_tcxo`, `bi_tcxo_ao`, `sleep_clk`, `iface`) with `sleep_clk`/`GCC_DISP_AHB_CLK` swapped and omitted `dsi0_phy_pll_out_byteclk` (index 4) and `dsi0_phy_pll_out_dsiclk` (index 5). Linux `7.3.5` `dispcc-sm4450.c` uses `clk_parent_data.index`, so `dsi_ctrl_set_clock_source()` failed with `-EINVAL`. Fixed order `0..3` in `sm4450-7.3-bringup.dtsi` and full `0..5` (with `<&mdss_dsi_phy0 0>` / `<&mdss_dsi_phy0 1>`) in `ravelin-sde-display-sky-common.dtsi`.
2. **Module fixes (`60cbac5`):** Propagated `phy_config_cb()` / `phy_pll_toggle_cb()` return codes in `dsi_clk_manager.c`, guarded zero-div in `dsi_pll_5nm.c`, added `CS:36..42` bisect probes and `pr_emerg` error logs.
3. **Hardware result:** **`CS:28`, `CS:10`, `CS:11`, `CS:12`, `CS:13`, `CS:14`, `CS:15`, and `CS:0` ALL SURVIVED 15s.**

### Remaining Open Checks After `ci-153` (`bb292ac`)
1. **`sde_encoder_kickoff()` / `read_poll_timeout()` RESOLVED (`ci-152`, `aa9c211`):**
   - `msm_drm` IRQ `156` (`GICv3 115`) runs at **~90 Hz** (`1177 -> 9884 -> 11107`, stopping cleanly on blank at `t=190.77s`).
   - `sde_connector_helper_bridge_enable()` ran and wrote `ktd3136` `0x04=0x05 0x05=0xca` (`bl_mapping_table_ktd3136_b[547] = 1621`), and `6_bl_live.txt` wrote `0x04=0x07 0x05=0xff` live (`0x0a=0x00`).
   - `plane-0` has `recovery`'s `1080x2460` `XB24` framebuffer (`fb=44`, `start=0x00100000`).
2. **`FIFO_STORE` command TX & panel light-up VERIFIED (`ci-153`, `bb292ac`):**
   - `dsi_cmd_fifo=1` (`FIFO:Y`): `IRQ 157` (`dsi_ctrl`) jumped from `0` to **`48`**, logging **`dsi_ctrl: cmd_dma_done OK ret=50 trig=1 fl=0x150 fifo_mode=1`**.
   - Panel exited sleep/display-on, PWM started, `ktd3136` enabled (`br:547 pwr:0`, `0x04=0x05 0x05=0xca`), and the full `1080x2460` screen lit up evenly (repeating vertical grid/stripe pattern).
   - `dsi_cmd_fifo=0` (`FIFO:N`): `IRQ 157 = 0`, `to#1..3` all timed out on `FETCH_MEMORY` (`fl=0x160`, `off=0xfffd6000`, `len=0x8`, `st=0x0`), and `reg_dma` timed out (`rc=-110 val=0x0 mask=0x10000 off=0x160 iova=0xfffff000`).
3. **Active blocker — `smmu_sde_unsec_cb` DMA fetch (`FETCH_MEMORY` / `reg_dma` / 128 B DSC PPS):**
   - `to#1` in `FIFO_TEST` (`26.631s`) is `len=0x84` (132 B = 4 B header + 128 B DSC PPS), which exceeds `DSI_CTRL_MAX_CMD_FIFO_STORE_SIZE` (`64` B) and falls back to `FETCH_MEMORY` (`fl=0x160`, `off=0xfffd6000`), timing out (`st=0x0`).
   - Missing DSC PPS explains the repeating vertical grid/stripe pattern across the lit panel. After `to#1` stalled CMD DMA, `to#2`/`to#3` (`fl=0x150`, `tpg=0x30006`, `st=0x10`, `ic=0x10002`) also timed out until the `29.971s`/`30.005s` disable/enable reset.
   - Both `tx_cmd_buf` (`0xfffd6000`) and `reg_dma` (`0xfffff000`) go through `smmu_sde_unsec_cb` (`SID 0x800`, mask `0x402`, `dma-coherent`). Zero-reflash `3_smmu_dump.txt` collects `arm-smmu apps:` `boot smr[]`/`pin`/`wr_s2cr[]` lines and `iommu_groups` next.
4. Also note `[sde error]enc35 intf1 failure waiting for disable: -110` on blank (`t=190.77s`) and `fts_ts` `focaltech_ts_fw_.bin` / `avc: denied { firmware_load }` in recovery.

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
