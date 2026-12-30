# Xiaomi SM4450 (`sky` / `ravelin` / `parrot`) — Android 18 Linux `7.3.5` Bring-Up Status

Last updated: `2026-12-30T13:55Z`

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
| Last HW-Verified Build | **`ci-153`** (`bb292ac`) — **FIRST SCREEN LIGHT-UP!** With `dsi_cmd_fifo=1`, `IRQ 157` (`dsi_ctrl`) fired `48` times, `cmd_dma_done OK`, `ktd3136` turned on (`0x04=0x05 0x05=0xca`), and the full `1080x2460` panel lit up with a repeating vertical grid/stripe pattern (missing 128 B DSC PPS) |
| Immediate Check | Read-only `3_smmu_dump.txt` on `ci-153` to dump `arm-smmu apps:` `boot smr[]`/`wr_s2cr[]` lines and `iommu_groups` for `smmu_sde_unsec_cb` |
| Flashing Target | Slot `_b` only (`boot_b`, `vendor_boot_b`, `dtbo_b`, `vendor_dlkm_b`) |

### Immediate Status

- **Stage reached (`ci-153`, `bb292ac`) — FIRST PANEL LIGHT-UP ON LINUX `7.3.5`:**
  - **`dsi_cmd_fifo=1` (`FIFO_STORE` bypass for small commands) immediately unblocked DSI command TX:**
    - `IRQ 157` (`sde 4 dsi_ctrl`) jumped from `0` to **`48`**, logging **`dsi_ctrl: cmd_dma_done OK ret=50 trig=1 fl=0x150 fifo_mode=1`**.
    - Panel ON commands (`0x11` Sleep Out / `0x29` Display On) reached the panel, PWM started, `ktd3136` enabled (`br:547 pwr:0`, `0x04=0x05 0x05=0xca`), and the full `1080x2460` panel lit up evenly (repeating vertical grid/stripe pattern).
  - **Baseline (`dsi_cmd_fifo=0`):** `IRQ 157 = 0`, `to#1..3` all timed out on `FETCH_MEMORY` (`fl=0x160`, `off=0xfffd6000`, `len=0x8`, `st=0x0`), and `reg_dma` timed out (`rc=-110 val=0x0 mask=0x10000 off=0x160 iova=0xfffff000`).
- **Root cause of striped pattern & remaining blocker:**
  - `to#1` in `FIFO_TEST` (`26.631s`) is **`len=0x84` (132 B = 4 B header + 128 B DSC PPS)**. Because `DSI_CTRL_MAX_CMD_FIFO_STORE_SIZE` is `64` B, DSC PPS still fell back to `FETCH_MEMORY` (`fl=0x160`, `off=0xfffd6000`) and timed out (`st=0x0`), leaving the panel without DSC PPS.
  - Both `dsi_ctrl` `FETCH_MEMORY` (`0xfffd6000`) and `reg_dma` (`0xfffff000`) read through **`smmu_sde_unsec_cb` (`SID 0x800`, mask `0x402`, `dma-coherent`)**, while `FIFO_STORE` bypasses AXI DMA/SMMU and works.
  - After `to#1` stalled CMD DMA, `to#2`/`to#3` (`fl=0x150`, `tpg=0x30006`, `st=0x10`, `ic=0x10002`) also timed out until the `29.971s`/`30.005s` disable/enable reset.
- **Next check (zero reflash):** `3_smmu_dump.txt` collects `arm-smmu apps:` `boot smr[]`/`pin`/`wr_s2cr[]` lines, `iommu_groups`, and `dri/0/state` on `ci-153` to fix `smmu_sde_unsec_cb` in one build.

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
- [x] Atomic commit `CS:24` (through `dsi_display_phy_enable()`), `CS:30`, `CS:31`, and `CS:34` (through `enable_status_interrupts(0x0)` inside `dsi_ctrl_host_init()`) survived 15s (`ci-147` / `ci-149`)
- [x] **`CS:35` / `dsi_ctrl_toggle_error_interrupt_status(true)`** with `dsi_err_irq_en=0` (`16697ef`, `ci-150`, `ic=0,m=7ffffbff,t=0,p=0,a=0,s=0`)
- [x] **`CS:25` & `CS:26` — `dsi_display_ctrl_host_enable()`** survived 15s (`16697ef`, `ci-150`)
- [x] **`dispcc` 6-clock DT order & PLL parent fix** (`a12f052` + `d6f2273` + `033ad5a`, `ci-151`) + `dsi_clk_manager` / `dsi_pll_5nm` error guards (`60cbac5`)
- [x] **`CS:28` — `DSI_LINK_CLK ON` + `dsi_display_soft_reset()`** survived 15s (`ci-151`)
- [x] **`CS:10` — `dsi_panel_power_on()` (pre `ocp2131_enable`)** survived 15s (`ci-151`, `stop10_pre_ocp`)
- [x] **`CS:11` — `ocp2131_enable()` (bias regulators / SPMI GPIOs `enp`/`enn`)** survived 15s (`ci-151`, `stop11_pre_ktd`)
- [x] **`CS:12` — `ktd3136_reg_init(false)` (backlight IC init)** survived 15s (`ci-151`, `stop12_pre_reset`)
- [x] **`CS:13` — `dsi_panel_reset()` / `DSI_CMD_SET_PRE_ON`** survived 15s (`ci-151`, `stop13_pre_disp_enable`)
- [x] **`CS:14` — `dsi_display_enable()`** survived 15s (`ci-151`, `stop14_pre_enc_enable`; ~3.1–3.2s per call)
- [x] **`CS:15` — `sde_encoder_virt_enable()`** survived 15s (`ci-151`, `stop15_pre_kms_commit`)
- [x] **`CS:0` — Full `kms->funcs->commit` + `wait_for_commit_done`** survived 15s without hang (`ci-151`)
- [x] **DSI 5nm PLL locked & `dispcc` clocks live on HW** (`ci-151`: `pclk0=112.5 MHz`, `byte0=84.375 MHz`, `byte_intf=42.1875 MHz`)
- [x] **`ktd3136` backlight IC alive on I2C** (`0x00=0x18`, `0x0a=0x00` no fault; direct reg writes verified)
- [x] **`sde_encoder_kickoff()` / `read_poll_timeout()` infinite wait fixed** (`aa9c211`, `ci-152` — `msm_drm` IRQ `156` now ticks at ~90 Hz, `plane-0` attached to `recovery` `fb=44` `1080x2460` `XB24`)
- [x] **`sde_connector_helper_bridge_enable()` & `ktd3136_bl_set_brightness(547)` verified on HW** (`ci-152`: `0x04=0x05 0x05=0xca` = exact table entry `1621`, zeroed on blank; `actual_brightness` reads `0` only because `sde_backlight_device_get_brightness()` returns `0`)
- [x] **Panel light-up & `FIFO_STORE` DSI command TX verified on HW** (`ci-153`, `bb292ac`, `dsi_cmd_fifo=1`: `IRQ 157 = 48`, `cmd_dma_done OK ret=50 trig=1 fl=0x150 fifo_mode=1`, `ktd3136` PWM active at `0x04=0x05 0x05=0xca`, full `1080x2460` panel evenly lit)
- [ ] **`smmu_sde_unsec_cb` DMA fetch (`FETCH_MEMORY` / `reg_dma` / 128 B DSC PPS)** — **IN PROGRESS** (`dsi_ctrl` `len=0x84` PPS at `0xfffd6000` and `reg_dma` at `0xfffff000` both time out while `FIFO_STORE` works; dumping `arm-smmu apps:` / `iommu_groups` via `3_smmu_dump.txt`)
- [ ] **Clean unscrambled recovery UI on `CS:0`** (DSC PPS loaded, DSC slice-boundary check at `x = 540`) (BLOCKED by `smmu_sde_unsec_cb` / DSC PPS timeout)
- [ ] Check `enc35 intf1 failure waiting for disable: -110` on blank (`ci-152`, `t=190.77s`) and `fts_ts` `get_chip_id` error after panel resume notifier (PENDING)
- [ ] Boot System (slot `_b`) and reach Android 18 lockscreen with working display & touch (PENDING visual check)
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
| CI Builder | `AltafYafai/Action-SM4450-Kernel-Builder-7.3` | Public | `main` | `033ad5a` |
| Kernel Tree | `AltafYafai/android_kernel_xiaomi_sm4450_7.3` | Private | `bringup/android18-7.3` | `96d4cfa6c` |
| OOT Modules | `AltafYafai/android_kernel_xiaomi_sm4450-modules_7.3` | Private | `bringup/android18-7.3` | `bb292ac` (`ci-153`) |
| Devicetrees | `AltafYafai/android_kernel_xiaomi_sm4450-devicetrees_7.3` | Private | `bringup/android18-7.3` | `d6f2273` (`a12f052` + `d6f2273`, `ci-151`) |

---

## Additional Documents

- [DISPLAY_BISECT.md](DISPLAY_BISECT.md) — Detailed display stack audit, `drm_commit_stage` matrix, and `CS:10` / `CS:20..29` bisect plan
- [CHANGELOG.md](CHANGELOG.md) — Chronological CI builds, commits, and hardware test results
- [PENDING_AND_ROADMAP.md](PENDING_AND_ROADMAP.md) — Phased roadmap, cleanup list, and remaining subsystems
- [NOTES_AND_ENVIRONMENT.md](NOTES_AND_ENVIRONMENT.md) — Active cmdline, module facts, known non-fatal logs, flashing rules, and verified `ci-146` checksums
