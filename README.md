# Xiaomi SM4450 (`sky` / `ravelin` / `parrot`) — Android 18 Linux `7.3.5` Bring-Up Status

Last updated: `2026-12-29T12:18Z`

Public status tracker, verification checklist, and changelog for bringing up **Android 18** on **Linux `7.3.5`** for **Xiaomi `sky` / `ravelin` / `parrot` (`SM4450`, model `23076RN4BI`)**.

> **Status Legend** (text-only for accessibility):
> - `[x]` **VERIFIED** — proven on real hardware
> - `[ ]` **OPEN** / **PENDING** — not yet fixed or not yet hardware-verified
> - **IN PROGRESS** — patch pushed or active bisect underway
> - **BLOCKED** — waiting on an earlier stage

---

## Current Snapshot

| Field | Value |
| --- | --- |
| Device | Xiaomi `sky` / `ravelin` / `parrot` (`SM4450`, `23076RN4BI`) |
| Target OS / Kernel | Android 18 / Linux `7.3.5` (`7.3.5-4k-g96d4cfa6cf98`) |
| Active Target | Display commit path (`dsi_display_prepare()`), lockscreen, and basic functionality |
| Last HW-Verified Build | **`ci-146`** (modules `65e451d`, kernel `96d4cfa6c`) — `CS:9` survived 15s; `CS:10` hung |
| Dispatched Next Build | Modules **`afdcee1`** (`IRQF_NO_AUTOEN` fix + `CS:20..29` bisect in `dsi_display_prepare()`) — awaiting build & hardware test |
| Flashing Target | Slot `_b` only (`boot_b`, `vendor_boot_b`, `dtbo_b`, `vendor_dlkm_b`) |

### Immediate Blocker

- **Stage reached:** Atomic commit through **`dsi_display_set_mode()` (`CS:9`)** is now **VERIFIED** on hardware (`ci-146`, surviving the full 15-second poll).
- **Current hang:** **`CS:10`** hangs inside **`dsi_display_prepare()`** before `ocp2131_enable()`. (`CS:13`, `CS:14`, `CS:15`, and `CS:0` also hang in the same path.)
- **Active fix / bisect (`afdcee1`):**
  1. `_dsi_ctrl_setup_isr()` (`dsi_ctrl.c`): switched `devm_request_threaded_irq()` to use `IRQF_NO_AUTOEN` and removed the racy `disable_irq_nosync()` call before `DSI_CORE_CLK` is enabled.
  2. Added `drm_commit_stage=20..29` (`stop20_pre_isr` .. `stop29_pre_panel_pwr`), `prep_*` breadcrumbs, and `skip_unprep` guards in `dsi_display.c`, `dsi_panel.c`, `dsi_drm.c`, and `msm_atomic.c`.
- **Note:** No claim is made that `afdcee1` alone fixes display; hardware testing of `CS:10` and `CS:20..29` will confirm whether `IRQF_NO_AUTOEN` resolves the hang or pinpoint the exact failing step.

---

## Detailed Bring-Up Checklist

### 1. Core Boot, Storage, Crypto & Security

- [x] Linux `7.3.5` kernel boots into Android 18 userspace (working since `ci-108`+)
- [x] UFS storage functional (SMMU props stripped temporarily during early bring-up)
- [x] `/data` mounted (`f2fs` + `inlinecrypt`)
- [x] `qcom-ice` HWKM v2 support aligned with `6.6` (SCM v2, `slot+10`, TME TPKEY, `1e60bcd32`)
- [x] `qcom_hwspinlock.ko` ordered before `qcom_smem.ko` (`020f6fc`) and `msm_qmp` / `tmecom-intf` ordered before `qcom_ice` (`35a1cf9`)
- [x] `qseecom` listener registration with TZ and `INCOMPLETE` callback handling (`4a9891d67`, `5edd0d87b`, `17a678eef`)
- [x] `/vendor_dlkm` and `/metadata` mounted cleanly
- [x] `apex.all.ready=true`
- [x] `bpfloader`, `netd1shot`, `odsign` completing
- [x] `SELinux: Enforcing`
- [x] Binder IPC verified enabled in kernel config (`22c3268`)

### 2. USB & Early Debugging

- [x] USB `dwc3@a600000` working (`bf68b4d` deleted `dma-coherent` while `iommus` is stripped; `4f5e514` added `#phy-cells = <0>` on `usb2_phy0`)
- [x] Recovery shell / ADB access working for hardware testing
- [ ] Normal-boot (System) `adbd` verified working (PENDING post-lockscreen)
- [ ] Restore `dwc3` / `ufshc` SMMU properties once safe (PENDING)

### 3. Clocks, Buses, GPIO, Regulators & SMMU

- [x] Early `vendor_boot` module loading (`dispcc-sm4450.ko`, `gpucc-sm4450.ko`, `qcom-geni-se.ko`, `gpi.ko`, `i2c-qcom-geni.ko`, `spi-geni-qcom.ko`, `nvmem_qfprom.ko`, `pinctrl-spmi-gpio.ko`)
- [x] `gpucc-sm4450` aligned with `6.6`, including `GPUCC_GPU_CC_FREQUENCY_LIMITER_IRQ_CLEAR` reset (`1c40b9a81`, `ca789c692`)
- [x] `geni-se` accepts `se-clk` on SM4450 `7.3` (`ca789c692`)
- [x] `apps_smmu` matched to `6.6` `qsmmuv500`, `qcom_apps_smmu_mode=10` verified (`92c752dfa`, `78540bbe6`)
- [x] `gpio: shared`: ignore Xiaomi SM4450 multi-variant panel/touch/fp DT nodes (`1de1bf043`)
- [x] `qcom_smmu_def_domain_type()` returns `IOMMU_DOMAIN_IDENTITY` for `qcom,smmu-kgsl-cb` and guards NULL `drvdata` (`96d4cfa6c`)
- [ ] Audit/remove temporary SMMU diagnostic knobs once bring-up stabilizes (PENDING)

### 4. Input (Touchscreen)

- [x] `fts_ts` FT8720 (`spi0.0`, IRQ `155`) registers `/dev/input/event0` (`ci-128`, kernel `1de1bf043`)
- [x] `xiaomi_panel_notif` returns `ret=0`
- [x] `NT36672C_SPI` updated for Linux `7.3` `controller` / `SPI_CONTROLLER_HALF_DUPLEX` (`fe50228`)
- [ ] Real touch input verified against live lockscreen / UI (PENDING display working)
- [ ] Touch firmware load outside recovery verified (`focaltech_ts_fw_.bin -2` expected in recovery) (PENDING)

### 5. GPU (Adreno 613 / KGSL)

- [x] `msm_kgsl.ko` compiles cleanly for Linux `7.3.5` (`oot_kgsl_errors.txt` = 0 bytes)
- [x] `nvmem_qfprom.ko` autoloaded in `vendor_boot`
- [x] `msm_kgsl.ko` loads and binds cleanly on hardware (`ci-131`, kernel `96d4cfa6c`)
- [ ] GPU rendering verified with live display / SurfaceFlinger / lockscreen (PENDING display working)
- [ ] Remove temporary `kgsl_diag_stage` instrumentation (PENDING post-lockscreen)

### 6. Display (`msm_drm.ko` — `m19_42_03_0b_fhd_dsc_vid`)

- [x] `msm_drm.ko` compiles cleanly for Linux `7.3.5` (`oot_display_errors.txt` = 0 bytes)
- [x] Combined GPU + display overrides merged into `sky` `dtbo.img` (`564458e`, `349f024`)
- [x] `msm_drm.ko` full bind (`FULL_RC:0`, `ci-135`)
- [x] DRM fops `FOP_UNSIGNED_OFFSET` fix for Linux `7.3` (`40e0297`, `ci-136`)
- [x] `/dev/dri/card0` and `/dev/dri/renderD128` created (`ci-136`)
- [x] `card0-DSI-1/status=connected` and `panel0-backlight=2047/2047` (`ci-136`)
- [x] `ktd3136_bl` and `ocp2131_bias` I2C mutex init fix (`df66a4d`, `ci-137`)
- [x] `sde_encoder_phys_vid_poll_for_active_region` infinite loop fix (`||` -> `&&`, `481975a`, `ci-144`)
- [x] `dsi_display_set_mode()` NULL/power-state guards & `dsi_panel`/`dsi_ctrl` uninitialized cmd-tx guards (`481975a`, `056f217`, `65e451d`, `ci-146`)
- [x] Atomic commit `CS:8` (pre `dsi_display_set_mode`) survived (`ci-142`)
- [x] Atomic commit `CS:9` (post `dsi_display_set_mode`, pre `dsi_display_prepare`) survived 15s (`ci-146`, previously hung 3/3 times)
- [x] `dsi_bind_diag` preservation across follow-up `ms=0` commits (`65e451d`, `ci-146`)
- [ ] **`CS:10` / `dsi_display_prepare()` before `ocp2131_enable()`** — **IN PROGRESS** (`afdcee1`: `IRQF_NO_AUTOEN` fix + `CS:20..29` bisect dispatched, not yet HW-verified)
- [ ] `CS:11` — `ocp2131_enable()` (bias regulators / SPMI GPIOs `enp`/`enn`) (NOT TESTED)
- [ ] `CS:12` — `ktd3136_reg_init(false)` (backlight IC init) (NOT TESTED)
- [ ] `CS:13` — `dsi_panel_reset()` / `DSI_CMD_SET_PRE_ON` (BLOCKED by `CS:10`)
- [ ] `CS:14` — `dsi_display_enable()` (BLOCKED by `CS:10`)
- [ ] `CS:15` — `sde_encoder_virt_enable()` (BLOCKED by `CS:10`)
- [ ] `CS:0` — Full `kms->funcs->commit` + `wait_for_commit_done` / recovery UI visible (BLOCKED by `CS:10`)
- [ ] Boot System (slot `_b`) and reach Android 18 lockscreen with working display & touch (BLOCKED by `CS:0`)
- [ ] Verify dynamic refresh rates (`90 / 60 / 49 / 30 Hz`) and backlight brightness control (PENDING)
- [ ] Remove temporary `drm_commit_stage` / `drm_diag_stage` / `dsi_bind_diag` debug code (PENDING post-lockscreen)

See [DISPLAY_BISECT.md](DISPLAY_BISECT.md) for the complete stage table, DT facts, and binary-search plan.

### 7. Post-Lockscreen Basics & Hardware Subsystems

- [ ] Clean up temporary bring-up debug knobs (`drm_commit_stage`, `drm_diag_stage`, `kgsl_diag_stage`)
- [ ] Normal-boot `adbd`
- [ ] Display brightness / backlight ramp (`ktd3136`)
- [ ] Battery reporting, charging & thermal zones
- [ ] Haptics / vibrator
- [ ] Fingerprint sensor
- [ ] SD card (external storage)
- [ ] Wi-Fi
- [ ] Bluetooth
- [ ] Video encode / decode (V4L2 / Venus / Iris)
- [ ] Sensors (accel, gyro, proximity, ambient light)
- [ ] Audio (speaker, earpiece, mic, headphone / BT audio)
- [ ] RIL / cellular / modem
- [ ] Camera

---

## Repository Map

| Component | Repo | Visibility | Branch | Current HEAD |
| --- | --- | --- | --- | --- |
| Status Tracker | `AltafYafai/sm4450-7.3-bringup-status` | Public | `main` | this repo |
| CI Builder | `AltafYafai/Action-SM4450-Kernel-Builder-7.3` | Public | `main` | `125c695` |
| Kernel Tree | `AltafYafai/android_kernel_xiaomi_sm4450_7.3` | Private | `bringup/android18-7.3` | `96d4cfa6c` |
| OOT Modules | `AltafYafai/android_kernel_xiaomi_sm4450-modules_7.3` | Private | `bringup/android18-7.3` | `afdcee1` (dispatched; `ci-146` built `65e451d`) |
| Devicetrees | `AltafYafai/android_kernel_xiaomi_sm4450-devicetrees_7.3` | Private | `bringup/android18-7.3` | `1949216b5` |

---

## Additional Documents

- [DISPLAY_BISECT.md](DISPLAY_BISECT.md) — Detailed display stack audit, `drm_commit_stage` matrix, and `CS:10` / `CS:20..29` bisect plan
- [CHANGELOG.md](CHANGELOG.md) — Chronological CI builds, commits, and hardware test results
- [PENDING_AND_ROADMAP.md](PENDING_AND_ROADMAP.md) — Phased roadmap, cleanup list, and remaining subsystems
- [NOTES_AND_ENVIRONMENT.md](NOTES_AND_ENVIRONMENT.md) — Active cmdline, module facts, known non-fatal logs, flashing rules, and verified `ci-146` checksums
