# Installing & Upgrading Freefield Studio (`v1.1.1`) in SimpliGen

## System Requirements

- **SimpliGen:** Version `1.104.x` or newer supporting Plugin Toolkit `^1.4.0` (verified on SimpliGen `1.104.4`, ComfyUI engine `v0.50.0`).
- **GPU:** NVIDIA RTX GPU with CUDA 13 support (8 GB minimum for light/utility apps; **16 GB VRAM RTX 5080 + 64 GB RAM** recommended for FLUX 3 Lite + LTX-2.5 workflows; 24–48 GB VRAM for full-precision video workflows without RAM offload).
- **Disk Space:** Plugin package itself is ~4 MB. AI model weights are downloaded on demand only for the apps you choose to run, and compatible weights already present in your SimpliGen model folders (including v1.0.0 FLUX 3 INT8 and Krea 2 Lite files) are reused automatically.

---

## Option 1: Install from Release ZIP (`Freefield-Studio-v1.1.1.zip` / GitHub)

### From GitHub Release
1. Open **SimpliGen**.
2. Go to **Settings -> Plugins**.
3. Paste the GitHub repository URL into the plugin install box and click **Add** (SimpliGen downloads the `simpligen-plugin.zip` release asset automatically).
4. Review the requested permissions:
   - `files` — Use clips, images, and audio you pick
   - `gallery` — Save results to your SimpliGen Gallery
   - `presets` — Install Freefield Studio preset packs and their models
   - `run` — Execute presets on your local GPU
   - `media` — Probe clip dimensions/duration/FPS
   - `characters` — Select characters from SimpliGen Character Studio
5. Click **Install**. SimpliGen validates all 23 preset packs and 355 workflows automatically.
6. Click **Freefield Studio** in the left **PLUGINS** sidebar.

### From Downloaded `Freefield-Studio-v1.1.1.zip` (Discord / Manual Download)
1. Extract `Freefield-Studio-v1.1.1.zip` into a permanent folder (e.g., `C:\Users\<You>\Documents\SimpliGen-Plugins\freefield-studio`) so that `simpligen-plugin.json`, `index.html`, `main.js`, `style.css`, `icon.png`, `assets/`, `packs/`, and `workflows/` sit directly inside that folder.
2. Open **SimpliGen** -> **Settings -> Plugins**.
3. Enable **Developer mode**, click **Load from folder**, and select that extracted folder.
4. Confirm the permissions modal and click **Install**.
5. Wait ~15–20 seconds while SimpliGen registers all 23 preset packs and 355 workflows, then open **Freefield Studio** in the left sidebar.

---

## Upgrading from `v1.0.0` or `v1.1.0`

Freefield Studio `v1.1.1` preserves the exact plugin ID (`freefield-studio`), all saved favorites, prompt templates, per-app form inputs, generation history, and existing model directories:

1. **If installed via Developer Mode folder:** Extract `Freefield-Studio-v1.1.1.zip` over your existing Freefield Studio plugin folder (or replace the folder contents with the extracted `v1.1.1` files), then click **Reload** or restart SimpliGen.
2. **If installed via GitHub URL:** Click **Check for Updates** / **Update** next to **Freefield Studio** in **SimpliGen -> Settings -> Plugins**.
3. **No model re-downloads required:**
   - **FLUX 3 INT8 users from v1.0.0:** Your existing `flux3-image-klein-int8-convrot.safetensors` file is detected and reused in-place via verified SHA-256 (`847d8933…`) with **0 B downloaded** — do not delete or rename it.
   - **Krea 2 Lite users from v1.0.0 or v1.1.0:** Both v1.0.0 (`61527003…`) and SimpliGen/v1.1.0 (`5394fca4…`) installations are reused automatically with **0 B downloaded**. New downloads use public ungated Hugging Face (`Comfy-Org/Krea-2`) with **no Civitai token required**.

---

## First-Run Setup & Model Installation

1. **Select Your GPU Profile:** Click the GPU badge at the bottom-left of Freefield Studio (or open **Settings**) and confirm your VRAM tier (`16 GB VRAM (RTX 5080)` is selected by default).
2. **5-Tier Model Resolution Order:** When you open any app or visit **Models -> Rescan Installed Models**, Freefield Studio resolves models in strict order:
   1. Compatible SimpliGen Preset Store presets already installed (when **Prefer SimpliGen Native Models** is enabled, the default).
   2. Compatible models already installed in SimpliGen's shared model directories.
   3. Compatible existing local Freefield Studio model installations.
   4. Compatible legacy `v1.0.0` model installations (reused in-place by verified SHA-256).
   5. New downloads only when no compatible local model is installed (Preset Store first when native preference is enabled, else Freefield with explicit confirmation).
3. **Gated Hugging Face Repositories:** Two model families require upstream Hugging Face license acceptance and a read-only Hugging Face token in **SimpliGen -> Settings -> API Keys** when downloading directly from Hugging Face:
   - **FLUX 3 Image Klein (`black-forest-labs/flux-3-image-klein-comfy`)** — applies to **both Standard INT8 (`flux3_image_klein_sd_int8_convrot.safetensors`) and Lite NVFP4 (`flux3-image-klein-nvfp4.safetensors`)** as well as `qwen3vl_4b_int8_convrot.safetensors`. (Companion `flux2-vae.safetensors` is ungated from `Comfy-Org/flux2-dev`.)
   - **LTX-2.5 (`Lightricks/LTX-2.5`)** — applies to Standard `INT8` weights and the shared LTX-2.5 video/audio VAEs and spatial upscaler.
   - If you already installed FLUX 3 or LTX-2.5 via **SimpliGen's Preset Store**, Freefield Studio reuses your installed weights automatically with **0 B downloaded**.

---

## Uninstalling

Go to **SimpliGen -> Settings -> Plugins**, click **Remove** next to **Freefield Studio**. Removing the plugin does **not** delete your SimpliGen Gallery outputs or shared model weights.
