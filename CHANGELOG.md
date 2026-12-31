# Changelog

All notable changes to **Freefield Studio** (`freefield-studio`) are documented in this file.

## [1.1.1] - 2026-12-31

### Fixed — Native SimpliGen Store Preset Parameter Mapping
- **Centralized Store Parameter Mapper (`src/simpligen/storeParameterMapper.ts`):** Audited every SimpliGen Store preset schema directly against SimpliGen's queue API, `jobInputs.js`, `localSubmit.js`, and `@simpligen/workflow-core`, replacing ad-hoc option construction with a validated schema-driven mapping layer.
- **Image to Video (LTX-2.5 — `ltx-2.5-video-pack:ltx-2.5-i2v-int8`):** Fixed missing parameters when routing through SimpliGen's native Store preset. Now forwards prompt, negative prompt, seed (preserving valid `0`), input image, optional audio/dialogue, duration (`durationSeconds` with verified 24 fps frame-count calculation and range-clamp notices), aspect ratio/format (with multiple-of-32 custom dimensions for non-native ratios), and resolution tier (defaulting to `720p` instead of `480p`).
- **Create Image (FLUX 3 — `flux3-klein-nvfp4-t2i` & `flux3-klein-t2i`):** Fixed aspect ratio and resolution forwarding across all 10 Freefield aspect ratios (`1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, `2:3`, `5:4`, `4:5`, `21:9`) and all resolutions (`1K` / `1.5K` / `2K` / `4K`). Non-native ratios (`3:2`, `2:3`, `5:4`, `4:5`) now omit `options.aspectRatio` while passing exact multiple-of-16 `options.width` & `options.height` so SimpliGen's `checkAspectRatio` accepts them and renders exact custom dimensions. Also fixed `{prompt} {look}` order reversal and empty-string numeric coercion.
- **Expand Image / Outpainting (`community--flux3-klein-outpaint-pack:flux3-klein-outpaint` & standalone):** Removed hardcoded `anchor: 5` and `zoom_out: 1.25 / 1.15`. Added directional expansion options (`Left`, `Right`, `Top`, `Bottom` alongside `Zoom out`, `Wider`, `Taller`) and an `Expansion amount` selector (`Small`, `Medium`, `Standard`, `Large`) across both the Store preset and standalone Freefield workflows. Single-axis expansions now set `zoom_out = 1.0` with exact keypad `anchor` placement (0 px perpendicular bleed), and all-around expansions compute `zoom_out` dynamically from the user's selected amount.
- **Audited All Other Store-Mapped Tools:**
  - `z-image` & `moss-image`: Forward exact user-selected `width`/`height` instead of snapping to preset defaults, and never send `options.resolution` to presets without resolution tiers.
  - `edit`: Probes primary image dimensions via `MediaBridge.probeImageDimensions` so landscape/portrait photos preserve their natural aspect ratio instead of cropping to `1:1`.
  - `h3-video` & `h3-photo`: Respect user resolution choices, match input photo aspect on `h3-photo`, and emit warnings when duration/steps are clamped.
  - `upscale` & `upscale-video` (SeedVR2): Forward deterministic `options.seed`, warn when explicit `4×` scale is not exposed by the Store preset, and automatically fall back to an already-installed local Freefield SeedVR2 preset when available (without overriding manual user pins).

### Fixed — Queue Recovery, Cancellation & Stability
- **Robust Job Recovery (`src/simpligen/queue.ts`):** Fixed the bug where any error from `queue.status` immediately saved active jobs as `cancelled / not_found`. Now classifies errors by structured `@simpligen/plugin-toolkit` `ErrorCodes` first:
  - Marks `status: 'not_found'` (distinct from `cancelled`) ONLY when SimpliGen explicitly returns structured `code === 'not_found'`.
  - Marks `status: 'cancelled'` ONLY when confirmed by SimpliGen.
  - Treats API timeouts (`host_timeout`), slow backend initialization (`not_ready`), service unavailability (`busy`, `internal`, `no_bridge`), disconnects, and malformed responses as transient — preserving the original `jobId`, metadata, and `lastKnownStatus` with bounded exponential backoff retries (`recovering` / `reconnecting` / `exhausted`) and a manual **Retry Recovery** button in Workspace and Recent Generations.
  - Recovers ALL unfinished persisted jobs on reload/restart (removing the previous 5-job cap), falls back cleanly to status polling if `queue.watch` drops, prevents duplicate polling/recovery loops and duplicate submissions, guards against stale responses overwriting newer live progress or terminal states, and cleans up all timers on `dispose()`.
- **General Stability & Security Fixes:**
  - Fixed empty-string numeric/seed coercion in `src/forms/renderer.ts` (clearing a seed field now selects random `-1` instead of locking seed to `0`).
  - Added automatic token/credential redaction (`hf_...`, `Bearer ...`, `?token=...`, `api_key=...`) in `src/simpligen/diagnostics.ts` and `src/errors/classifier.ts`, plus dedicated error guidance for missing/invalid auth tokens and interrupted/partial downloads (`presentBytes`).
  - Added `SettingsStore.dispose()` timer cleanup and v1.0.0 `appValues[id].appPreset -> presetId` migration.
  - Added `Escape` key closing + listener cleanup on prompt template and tool picker modals, deduplicated concurrent `ModelManager.refreshList()` / `checkReadiness()` calls, and added throttled focus/visibility auto-refresh when users install or remove Store presets in SimpliGen.

### Changed — Model Sources, Upgrade Compatibility & Documentation
- **Krea 2 Lite Switched to Ungated Hugging Face (`Comfy-Org/Krea-2`):** Replaced the v1.1.0 Civitai download URL (which required a Civitai authentication token) with official public Hugging Face commit `66f1fa57cdaf240708af196dea3155e49f77317b` (`krea2_turbo_nvfp4.safetensors`, `7,673,668,288` bytes, exact SHA-256 `5394fca4…`) — **100% byte-identical** to SimpliGen's `krea2-turbo-nvfp4-pack` and optional Civitai `models/3064058`, with **zero authentication token required**.
- **Zero-Redownload v1.0.0 Upgrade Compatibility (`src/simpligen/modelAliases.ts`, `packs/ff-flux3-legacy.json`, `packs/ff-krea2-lite-legacy.json`):**
  - Users upgrading from `v1.0.0` who already downloaded `flux3-image-klein-int8-convrot.safetensors` (`5.83 GB`, byte-identical SHA-256 `847d8933…`) or v1.0.0 `krea2_turbo_nvfp4.safetensors` (`61527003…`) are detected and executed in-place automatically with **0 B downloaded**, without deleting, renaming, moving, or duplicating files.
- **5-Tier Model Resolution Order (`src/simpligen/modelResolver.ts`):** Installed local Freefield (Tier 3) and verified legacy v1.0.0 checkpoints (Tier 4) now take precedence over uninstalled Store downloads (Tier 5), while keeping **Prefer SimpliGen Native Models** enabled by default (Tier 1 installed Store -> Tier 2 installed SimpliGen shared -> Tier 3 installed Freefield -> Tier 4 installed legacy -> Tier 5 new download).
- **Updated `THIRD_PARTY_NOTICES.md` & Docs:** Corrected outdated `mosche-brain` mirror claims to accurately reflect the official gated `black-forest-labs/flux-3-image-klein-comfy` repository (`gated: true` across catalog and `verified-models.json`), clearly distinguished official repositories from community repacks/LoRAs, and aligned `README.md`, `INSTALLATION.md`, `TROUBLESHOOTING.md`, and `MODEL_COMPATIBILITY_REPORT.md`.

### Credits
- Special thanks to **Melvyl** for reporting the Store preset parameter mapping, queue recovery, documentation, Krea 2 download source, and FLUX 3 upgrade compatibility issues addressed in `v1.1.1`.

---

## [1.1.0] - 2026-12-30

### Added — SimpliGen-First Native Model Integration
- **Manifest `storePresets` Integration (`simpligen-plugin.json`):** Declared **29 verified SimpliGen Preset Store presets** covering FLUX 3 Image Klein (`NVFP4` & `INT8` T2I/Edit/Outpaint), Z-Image Turbo (`NVFP4` & `INT8`), MOSS-Image (`SFT` & `Distilled`), Krea 2 Turbo (`NVFP4` & `INT8`), LTX-2.5 (`INT8`), MiniMax H3 (`T2V`, `I2V`, `Image`), MiniMax Music 3, Wan 2.2 (`T2V`/`I2V`), Qwen-Image 2.1 (`Edit`), SeedVR2 (`Image`/`Video`), RTX Video Super Resolution (`Image`/`Video`), and Kandinsky SR (`Image`). Keeps minimal 6-permission footprint (still zero `cloud` permission).
- **Centralized 3-Tier Model Resolution Engine (`src/simpligen/modelResolver.ts`):**
  - **Priority 1 — SimpliGen Installed Models:** Automatically executes installed SimpliGen Preset Store presets via `buildResolvedSubmission` + `buildStorePresetSubmission` or reuses SimpliGen-managed checkpoints directly with 0 B download.
  - **Priority 2 — SimpliGen Preset Store:** Offers native installation via SimpliGen's `presets.install` download manager plus a guided **Open Preset Store** modal, and automatically refreshes the host preset registry upon completion.
  - **Priority 3 — Freefield Original Fallback:** Used only when no compatible SimpliGen Store equivalent exists, gated behind an explicit user confirmation modal listing missing files, sizes, repositories, licenses, and already-reused SimpliGen components.
- **Intelligent Compatibility & Dependency Engine (`src/simpligen/compatibility.ts`, `src/simpligen/storeRegistry.ts`):**
  - Validates exact architecture, version, 64-hex SHA-256 checksums, quantization (`NVFP4`, `INT8 ConvRot`, `FP8`, `BF16`, `FP16`, `W4A8`, `W6A8`, `GGUF`, `Safetensors`), hardware VRAM fit, and workflow role.
  - Strict non-substitution guards prevent incompatible swaps (e.g., never substitutes Qwen-Image 2.1 for Qwen-Image-Edit 2509 LoRAs or Wan 2.2 for Wan 2.1 effect LoRAs).
  - Shared component detection across VAEs, text encoders, CLIP/Vision encoders, SAM 3.1, upscalers, and LoRAs ensures only missing components are downloaded.
- **Upgraded "Manage Models" View (`src/ui/modelsView.ts`, `src/ui/modelModals.ts`):**
  - Added all 7 status indicators (`Installed — SimpliGen`, `Available — SimpliGen Preset Store`, `Installed — Freefield`, `External Download Required`, `Missing Dependencies`, `Incompatible Model`, `Update Available`), status filter pills, and search.
  - Added Storage Optimization & Duplicate Detection panel showing total GB reused from SimpliGen, overlapping Freefield vs. SimpliGen installations, potentially recoverable space, one-click **Switch Workflows to SimpliGen**, and safe read-only **Review Duplicates** modal (never automatically deletes, moves, renames, or modifies any model file).
  - Added **Use SimpliGen Model**, **Install from Preset Store**, **Open Preset Store**, **Refresh Models**, **Rescan Installed Models**, and **View Model Details** actions.
- **New Settings -> "Model Management" Section (`src/ui/settingsView.ts`, `src/simpligen/storage.ts`):**
  - Added and persisted all 7 Model Management preferences (`Prefer SimpliGen Native Models`, `Reuse Installed SimpliGen Checkpoints`, `Prevent Duplicate Downloads`, `Automatically Detect Shared Dependencies`, `Allow External Model Downloads` + confirmation toggle, `Use SimpliGen Native Download Manager`, `Automatically Refresh Model Registry`) plus per-workflow manual checkpoint selector persistence and a live diagnostic log viewer/exporter.
  - 100% backward-compatible state migration preserves all v1.0.0 favorites, templates, per-app inputs, and generation history.
- **Diagnostics, Registry Resilience & Error Handling (`src/simpligen/diagnostics.ts`, `src/simpligen/models.ts`, `src/errors/classifier.ts`):**
  - If SimpliGen's preset registry or Preset Store is temporarily unavailable, Freefield Studio enters `registry_unavailable` state, blocks accidental external downloads, logs structured diagnostics, and offers a **Retry Registry** action.
  - Extended `classifyError` with `registry_unavailable`, `incompatible_model`, `duplicate_download_blocked`, `missing_dependencies`, `preset_store_not_found`, `invalid_model_path`, and `model_load_failed`.
- **Optional Read-Only Local Disk Duplicate Auditor (`scripts/scan-duplicates.mjs`, `npm run scan-duplicates`):**
  - Reads SimpliGen's configured `extra_model_paths.yaml` (no hardcoded directories) to detect exact duplicates (with optional `--hash` SHA-256 verification) and superseded v1.0.0 Freefield files without ever deleting or modifying any file.
- **Expanded Automated Testing (`tests/model-resolution.test.mjs`):**
  - Added comprehensive tests covering all 10 required model-resolution scenarios, strict incompatibility negative guards, actual `queue.submit` payload verification, v1.0.0 -> v1.1.0 settings migration, and full 112-app / 1,197-model integrity sweep (**41 / 41 tests passing**).
- **Documentation:** Added [MODEL_COMPATIBILITY_REPORT.md](./MODEL_COMPATIBILITY_REPORT.md) documenting every Freefield ↔ SimpliGen Preset Store match, shared SHA-256 component, disk savings, and remaining external-only models.

### Changed & Fixed — Canonical SimpliGen Checkpoint Alignments (`55.3+ GB` Saved)
- **Fixed Critical Krea 2 Turbo Lite Collision (`ff-image-krea2-lite`, 10 presets):** Aligned `krea2_turbo_nvfp4.safetensors` to SimpliGen's canonical Civitai checksum (`5394fca4…`) so SimpliGen no longer rejects the file with a SHA-256 collision (**7.67 GB** saved, Krea 2 Lite unblocked).
- **Aligned FLUX 3 Image Klein Standard (`ff-image-flux3`, 58 presets):** Renamed `flux3-image-klein-int8-convrot.safetensors` -> `flux3_image_klein_sd_int8_convrot.safetensors` (cryptographically verified identical SHA-256 `847d8933…`, saving **5.83 GB**).
- **Aligned Z-Image Turbo (`ff-image-other`, Standard & Lite):** Switched `qwen_3_4b_fp8_mixed` / `qwen_3_4b_fp4_mixed` -> SimpliGen shared `qwen_3_4b.safetensors` (`6c671498…`, saving **9.11 GB** and making `z-image` 100% ready).
- **Aligned MiniMax H3 (`ff-video-h3`, `h3-video`, `h3-photo`, `extend-video`):** Switched `qwen3vl_32b_minimax_h3_int8_convrot` (`27.14 GB`) -> SimpliGen native `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` (`15.69 GB`, SHA `35a88d51…`), saving **27.14 GB** disk space, reducing VRAM/RAM footprint by 11.45 GB, and making all 3 H3 video apps 100% ready.
- **Aligned MiniMax Music 3 (`ff-audio`, `music`):** Switched `minimax_music3_dit_fp16` (`4.91 GB`) -> SimpliGen native `minimax_music3_dit_int8_convrot.safetensors` (`2.50 GB`, SHA `d6b95963…`), saving **4.91 GB**, halving DiT VRAM, and making `music` 100% ready.
- **Aligned MOSS-Image (`ff-image-moss`, `moss-image`):** Switched `flux2-vae_small` -> SimpliGen shared `flux2-vae.safetensors` (`d64f3a68…`, saving **0.25 GB** and making `moss-image` 100% ready).
- **Aligned Wan 2.1 VAE (`recast`, `motion-transfer`):** Unified `Wan2_1_VAE_bf16` -> SimpliGen canonical `wan_2.1_vae.safetensors` (`2fc39d31…`, shared across all Wan apps and `local-core-pack`).
- **Fixed FLUX 3 Catalog Family Regex (`src/catalog/registry.ts` & `scripts/generate-compat-doc.mjs`):** Updated regex to match both `flux3-image-klein` and `flux3_image_klein`.
- **Fixed Standalone Readiness Component Calculation (`src/simpligen/modelResolver.ts`):** Prevented unchecked/empty-missing-list `{ ready: false, missing: [] }` responses from marking components as installed.
- **Fixed Manage Models Card Header Layout (`src/styles/app.css`, `src/ui/modelsView.ts`):** Wrapped action rows cleanly so buttons never clip on 1080p/1440p grids, and pinned flagship representative apps per model family (`create-image`, `z-image`, `upscale`, `music`, `h3-video`, `video`, `relight`, `styles`) so SimpliGen Store presets always appear prominently.

---

## [1.0.0] - 2026-12-29

### Added
- **Initial Native SimpliGen Plugin Release** converting upstream [Freefield](https://github.com/neuregex/freefield) commit `5d5545fa9cf3d77eaf7403250b759245873f2b04` (120 discovered apps).
- **112 Converted Local AI Workflows** packaged into **21 validated SimpliGen preset packs** (`278` presets, `278` ComfyUI API workflows) with **104 Lite (`nvfp4`/`w4a8`) variants**.
- **Automated Workflow Rewrites for SimpliGen Compliance:** `LTXICLoRALoaderModelOnly`, `LTXVFreezeLatent`, `ComfyMathExpression`, sandbox-safe prompt upsampler pruning, and client-side `concatRules`.
- **Premium Studio UI:** Explore dashboard, Cinema Studio & 24-Effect VFX Hub, 3-panel collapsible Generation Workspace, Before/After wipe comparison, zoom & fullscreen preview, interactive canvas Inpaint mask painter, Models & Licenses manager, Recent Generations history, and Hardware/Settings view.
- **GPU & VRAM Optimization:** 6 hardware profiles (`8 GB`, `12 GB`, `16 GB RTX 5080`, `24 GB`, `32 GB`, `48 GB+`), `Draft` / `Balanced` / `Quality` profiles, honest estimated vs. measured VRAM display, and RAM-offload / OOM guidance.
- **Verified Live SimpliGen Testing:** Installed via SimpliGen `1.104.3` Developer Mode (all 21 packs / 278 workflows accepted cleanly) and verified 6 end-to-end generations (`cinema-studio`, `create-image`, `edit`, `video`, `video-t2v`, `smoke`) on an RTX 5080 16 GB GPU.

### Known Limitations
- 8 upstream apps (`dub`, `reframe`, `reshoot`, `sdr-hdr`, `genjutsu`, `vfx-clean-plate`, `vfx-day-to-night`, `vfx-water`) are excluded from installable packs and documented in `COMPATIBILITY.md` due to unapproved ComfyUI custom nodes or gated Lightricks IC-LoRAs without verifiable public SHA-256 checksums.
- `inpaint` is classified **Partially Supported**: the built-in brush paints and exports the mask PNG to SimpliGen Gallery cleanly, after which the user selects that mask in the Mask slot (Toolkit `1.4.0` does not yet expose direct plugin-file-to-`HeldFile` conversion without a file picker click).
