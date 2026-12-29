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

1. [ ] Wi-Fi
2. [ ] Bluetooth
3. [ ] Video encode / decode
4. [ ] Sensors (accelerometer, gyroscope, proximity, ambient light)
5. [ ] Audio (speaker, earpiece, microphone, wired / BT audio)
6. [ ] RIL / cellular / modem
7. [ ] Camera

---

## Phase D — Hardening & Polish

1. [ ] Investigate restoring `ufshc` and `dwc3` SMMU properties (and `dma-coherent` on `dwc3_0`).
2. [ ] Clean up any remaining non-fatal bring-up warnings that impact runtime behavior (e.g., `Unbalanced regulator off:dummy` from Commit 1 `msm_disable_outputs` when `is_cont_splash_enabled` is false).
3. [ ] Audit latent driver issues noted in [DISPLAY_BISECT.md](DISPLAY_BISECT.md) (`ocp2131_bias.c` SPMI GPIO `cansleep`/`direction_output`, `dsi_host_alloc_cmd_tx_buffer()` `IS_ERR_OR_NULL`).
4. [ ] Re-verify `SELinux: Enforcing`, boot stability, and OTA/slot hygiene.
