# ClearTone Studio — Granular Audio Source Separation & Noise Divider

ClearTone Studio is a CPU-only, low-RAM audio workbench that separates human speech from background audio, detects and identifies multiple distinct background sounds, isolates each detected sound into its own audio stem, and lets you either selectively remove any specific sound or export it independently.

---

## Core Capabilities

1. **Multi-Sound Detection & Identification (`sound_events.py`)**
   - Uses a pure-NumPy YAMNet (521 AudioSet classes) forward pass combined with per-cell acoustic feature extraction (`extract_acoustic_cues`) to detect multiple overlapping or sequential background sounds in a single audio file (`.mp3`, `.wav`, `.flac`, `.m4a`, `.ogg`, etc.).
   - Identifies environmental textures (`wind`, `rain`, `water`, `rustle`, `fire`, `thunder`, `static`), mechanical/vehicle sounds (`vehicle_truck`, `vehicle_car`, `vehicle_motorcycle`, `vehicle_train`, `vehicle_aircraft`, `vehicle_boat`, `vehicle_horn`, `vehicle_other`, `appliance`, `tools`), alerts (`siren`, `phone`, `bell`), and specific animal sounds (`animal_cat`, `animal_dog`, `animal_rooster`, `animal_chick`, `animal_camel`, `animal_birds`, `animal_crow`, `animal_duck`, `animal_cow`, `animal_horse`, `animal_pig`, `animal_sheep`, `animal_insects`, `animal_frog`, `animal_wild`, `animal_other`), plus unassigned AudioSet classes (`as_<index>`).
   - Preserves distinct co-occurring species (subsuming only broad taxonomic parents via `_TAXONOMIC_PARENTS` rather than merging different animals in the same group).

2. **Individual Source Separation (`separator.py`)**
   - `divide_and_analyze(...)` first divides the recording into Human Voice and Background Noise (`_divide_to_wavs`), then runs `_separate_background_sources(...)` to split the background into **one isolated WAV stem per detected sound** (`stems/<category_id>.wav`) plus an unclaimed residual (`stems/_residual.wav`).
   - Uses solo-weighted prototype learning (`_learn_source_prototypes`), spectral-temporal layer decomposition (texture floor, tonal/harmonic peaks, and impulsive transients via `_source_layer_mode`), Wiener ratio masking, and voice-leak reclamation (`tonal_event_mask`).
   - Maintains additive stem conservation:
     `human_voice.wav + sum(source_stems) + _residual.wav ≈ original`

3. **Selective Removal & Independent Isolation (`separator.py`)**
   - `render_selection(...)` supports four output modes:
     - `background`: Delete all background noise (keep clean Human Voice).
     - `voice`: Delete Human Voice (keep combined Background Noise).
     - `custom`: Selectively remove one or more detected sounds (and optionally Human Voice), leaving the rest of the background audio intact (`_render_custom_from_stems`).
     - `isolate`: Export only the selected background sound stem(s) independently (`_render_isolated_from_stems` / `export_isolated_source`).

---

## Project Structure & Updated Functions

| File | Role & Key Functions |
| --- | --- |
| `audio_core.py` | Low-CPU thread caps (`configure_low_cpu_threads`), FFmpeg decoding/encoding (`prepare_input`, `encode_audio`, `get_audio_info`), and streaming waveform peak extraction (`extract_waveform_peaks`). |
| `sound_events.py` | YAMNet NumPy inference (`YamNet`, `load_model`, `classify_file`), chick/camel acoustic cues (`extract_acoustic_cues`), multi-sound timeline & detection analysis (`analyze_scores`), voice-stem reclaim gating (`voice_reclaim_gate`, `tonal_event_mask`). |
| `separator.py` | Voice/background STFT divider (`_divide_to_wavs`), fallback spectral analyzer (`analyze_background`), granular per-source separator (`_learn_source_prototypes`, `_separate_background_sources`), `DivisionResult` (with `source_stems`, `residual_wav`, `stem_peaks`), `render_selection`, and `export_isolated_source`. |
| `cleaner.py` | CLI entry point with `--divide` (saves voice, background, and per-sound stems), `--isolate`, `--delete {background,voice,custom,isolate}`, `--remove-noise`, `--list-sounds`, `--analyze`, `--json`, and `--web`. |
| `cleaner_gui.py` | Tkinter Desktop Studio (`ClearToneStudioApp`) with per-sound stem playback (`▶ Play Stem`), single-stem export (`Export Stem...`), one-click `Remove Only This`, **Isolate & Export Selected Sound(s) Only** mode, and **Save All Stems...**. |
| `web_ui.py` | Stdlib HTTP Web Studio (`WebStudioHandler`, `start_web_server`, `launch_web_ui`) with Range-streaming stem playback, per-stem download links, `Remove Only This` / `Isolate Only This` actions, and **Isolate Sound(s)** mode. |
| `try.py` | Quick launcher for the Desktop Studio (or Web Studio when passed `--web`). |
| `SETUP.md` | Quick-start installation and usage reference. |

---

## Installation

Open PowerShell in `F:\midterm_v2` and create the virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install numpy scipy soundfile noisereduce imageio-ffmpeg h5py
```

- `imageio-ffmpeg` supplies FFmpeg for `.mp3`, `.m4a`, `.aac`, `.wma`, `.opus`, and `.mp4` decoding/encoding.
- On first run, `sound_events.py` downloads `yamnet.h5` (~15 MB) and `yamnet_class_map.csv` into `models/` and verifies their SHA-256 checksums. Afterwards, everything runs offline on CPU.

---

## Usage

### 1. Desktop Studio GUI
```powershell
python cleaner.py
```
or:
```powershell
python try.py
```
- Click **Divide & Recognize** to split voice/background, detect all background sounds, and generate isolated stems for each detected sound.
- In section **03 Recognized Background Sounds & Isolated Stems**, use **▶ Play Stem**, **Export Stem...**, or **Remove Only This** on any detected sound.
- In section **04 Remove, Isolate & Download**, choose between deleting background noise, deleting human voice, removing specific selected sounds (keeping the rest intact), or **Isolate & Export Selected Sound(s) Only**, then export as `wav`, `mp3`, `flac`, or `ogg`, or click **Save All Stems...**.

### 2. Local Web Studio UI
```powershell
python cleaner.py --web
```
Opens `http://127.0.0.1:8765/` in your browser.

**Web Studio API Endpoints:**
- `POST /api/analyze` — Upload audio (`X-Filename`, `X-Mono`, `X-Sensitivity`) to start division, recognition, and per-source stem separation.
- `GET /api/job/<job_id>` — Poll job status and receive `detections`, `segments`, `stem_peaks`, and `audio_urls` (`original`, `voice`, `background`, and `stems[category_id]`).
- `GET /api/audio/<job_id>/stem/<category_id>` — Stream an individual isolated source stem WAV (supports HTTP `Range` requests).
- `GET /api/download/<job_id>/stem_<category_id>.<fmt>` — Download an isolated stem in `wav`, `mp3`, `flac`, or `ogg`.
- `POST /api/render/<job_id>` — Render and prepare download for `delete_mode` in `{"background", "voice", "custom", "isolate"}`.

### 3. Command-Line Interface (`cleaner.py`)

Divide an audio file into voice, combined background, and an individual stem for every detected sound:
```powershell
python cleaner.py "C:\Audio\recording.mp3" --divide --format wav --out-dir "C:\Audio\stems"
```

Isolate and export only one specific detected sound (e.g., only `cat`, `chick`, `camel`, `rooster`, `dog`, `wind`, or `truck`):
```powershell
python cleaner.py "C:\Audio\yard.wav" --isolate cat -o cat_only.wav
```

Remove only one specific sound from the mix (leaving speech and the rest of the background intact):
```powershell
python cleaner.py "C:\Audio\yard.wav" --delete custom --remove-noise cat -o yard_no_cat.wav
```

Delete human voice and keep only background noise:
```powershell
python cleaner.py "C:\Audio\recording.mp3" --delete voice -f mp3 -o background_only.mp3
```

Analyze only (text report or JSON):
```powershell
python cleaner.py "C:\Audio\outdoor.mp3" --analyze
python cleaner.py "C:\Audio\outdoor.mp3" --analyze --json
```

List all removable/isolatable sound names:
```powershell
python cleaner.py --list-sounds
```
