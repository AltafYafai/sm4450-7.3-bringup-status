# Pending Work & Bring-Up Roadmap

Last updated: `2026-12-29T12:18Z`

---

## Phase A — Display & Lockscreen (Active)

1. [ ] Receive CI build for modules **`afdcee1`** (do not poll CI; wait for build completion notice).
2. [ ] Verify build outputs: `oot_display_errors.txt == 0 B`, `oot_kgsl_errors.txt == 0 B`, zero unexpected warnings in edited files, single `vermagic`, and `afdcee1` markers in `msm_drm.ko`.
3. [ ] Flash slot `_b` only and run **`CS:10`** to test whether `IRQF_NO_AUTOEN` alone resolves the hang.
4. [ ] If `CS:10` still hangs, binary-search **`CS:20..29`** (`24` -> `22` or `26` -> `28` -> `29`, plus odd neighbors as needed) to isolate and fix the exact failing step in `dsi_display_prepare()`.
5. [ ] Progress through downstream stages:
   - [ ] `CS:11` (`ocp2131_enable()`)
   - [ ] `CS:12` (`ktd3136_reg_init(false)`)
   - [ ] `CS:13` (`dsi_panel_reset()` / `DSI_CMD_SET_PRE_ON`)
   - [ ] `CS:14` (`dsi_display_enable()`)
   - [ ] `CS:15` (`sde_encoder_virt_enable()`)
   - [ ] `CS:0` (full `kms->funcs->commit` + `wait_for_commit_done`, recovery UI visible)
6. [ ] Clear `misc` and boot System (slot `_b`) to Android 18 lockscreen.
7. [ ] Confirm touch input (`fts_ts`) and GPU rendering (`msm_kgsl`) on live UI.

---

## Phase B — Cleanup & Daily-Driver Basics

1. [ ] Remove temporary bring-up diagnostic code:
   - `drm_commit_stage` / `drm_diag_stage` / `dsi_bind_diag` instrumentation (`msm_drm.ko`)
   - `kgsl_diag_stage` instrumentation (`msm_kgsl.ko`)
   - Temporary SMMU / boot debug logging where no longer needed
2. [ ] Verify normal-boot (System) `adbd`.
3. [ ] Verify display brightness / backlight curve (`ktd3136`) and refresh-rate switching (`90 / 60 / 49 / 30 Hz`).
4. [ ] Battery reporting, charging, and thermal zones.
5. [ ] Haptics / vibrator.
6. [ ] Fingerprint sensor.
7. [ ] SD card (external storage).

---

## Phase C — Connectivity & Media

1. [ ] Wi-Fi — reference: `sky-linux` working `ath10k_snoc` (`WCN3988` via `qcom,wcn3990-wifi`, DTS + firmware layout)
2. [ ] Bluetooth — reference: `sky-linux` `qcom,wcn3950-bt` (`hci_qca` patches `0003`, `0004`, `0016`)
3. [ ] Video encode / decode — reference: `sky-linux` SM4450 Venus Gen2 H.264 & VP9 decode patches (`0018..0032`)
4. [ ] Sensors (accelerometer, magnetometer, ambient light, proximity; note: `sky` has **no gyroscope** per vendor SSC registry) — reference: `sky-linux` M15 FastRPC/SSC discovery (`BMA4xy`, `QMC630x`, `BU27030`)
5. [ ] Audio (speaker, earpiece, microphone, wired / BT audio) — reference: `sky-linux` `WCD9370` + `AW87389` SoundWire/ASoC/q6prm/q6apm patches (`0005..0014`)
6. [ ] RIL / cellular / modem
7. [ ] Camera

---

## External Reference (`sky-linux`, Mainline `7.3.0-sky`)

Public reference: [sky-linux](https://github.com/orange200213/sky-linux) (mainline Linux `7.3.0-sky` + Debian 13 on the Japanese `sky` unit, `m19-36-02-0a` panel, `NT36672C` touch, `aw37503` bias — different stack/variant from our Android 18 OOT `msm_drm.ko` + `m19_42_03_0b` + `FT8720` + `ocp2131`, so use as hardware/SoC reference, not a drop-in patch set).

Items worth cross-checking during Phase A / B:
- [ ] Add `ramoops@97700000` DT node (`reg = <0x0 0x97700000 0x0 0x200000>`, `record-size = 0x20000`, `console-size = 0x100000`, `pmsg-size = 0x40000`, `no-map`) — `CONFIG_PSTORE_RAM=y` is already enabled in our bring-up config (captures panics/sysrq via raw deflate `.enc.z`, not silent hangs).
- [ ] Check SM4450 TZ/XPU-protected TLMM GPIOs (`0001-pinctrl-msm-tolerate-tz-protected-gpios.patch`) if `CS:10..12` hits a protected pin; our `pinctrl-msm.c` still exposes plain `msm_gpio_get_direction`.
- [ ] Check DSC output buffer max address once `CS:0` lights up: `sky-linux` proves SM4450 has a **600-byte** DSC rate buffer (`max_addr=299` for 2 slices, `0003-dpu-dsc-sm4450-output-buffer-size.patch`), while our OOT `sde_hw_catalog.c` sets `has_reduced_ob_max = true` for `IS_RAVELIN_TARGET` (yielding `599` when `SDE_DSC_NATIVE_422_EN` is unset).
- [ ] Cross-check `dispcc-sm4450.c` against ROCKNIX `0011` (`disp_cc_mdss_mdp_clk_src` ops), `0012` (`dispcc` quiesce splash + DSI RCG parent enable), and `0019` (stop boot scanout) if `CS:21` or `CS:26` hangs.
- [ ] Cross-check `sky-linux` `docs/m6-power.md` (`ADSP` + `QRTR` + `pd-mapper` + `pmic-glink` + `qcom-battmgr`) when bringing up Phase B battery/charging.
- [ ] Backup architectural option only: `sky-linux` proves mainline `dpu1` + `dsi` works at `1080x2460@90` on `sky` if OOT `msm_drm.ko` ever becomes untenable.

---

## Phase D — Hardening & Polish

1. [ ] Investigate restoring `ufshc` and `dwc3` SMMU properties (and `dma-coherent` on `dwc3_0`).
2. [ ] Clean up any remaining non-fatal bring-up warnings that impact runtime behavior (e.g., `Unbalanced regulator off:dummy` from Commit 1 `msm_disable_outputs` when `is_cont_splash_enabled` is false).
3. [ ] Audit latent driver issues noted in [DISPLAY_BISECT.md](DISPLAY_BISECT.md) (`ocp2131_bias.c` SPMI GPIO `cansleep`/`direction_output`, `dsi_host_alloc_cmd_tx_buffer()` `IS_ERR_OR_NULL`).
4. [ ] Re-verify `SELinux: Enforcing`, boot stability, and OTA/slot hygiene.
