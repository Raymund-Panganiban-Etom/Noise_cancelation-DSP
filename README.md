<div align="center">

<!-- Animated Wave Header -->
<img src="assets/banner.svg" width="100%" alt="ClearTone Studio Banner" />

<!-- Animated Typing Tagline -->
<a href="#core-capabilities">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=780&lines=CPU-Only+%26+Low-RAM+Audio+Workbench;Pure-NumPy+YAMNet+(521+AudioSet+Classes)+Detection;Isolate%2C+Preview+%26+Export+Individual+Background+Stems;Additive+Conservation%3A+Voice+%2B+Stems+%2B+Residual+%E2%89%88+Original" alt="Animated Feature Ticker" />
</a>

<p align="center">
  <img src="https://img.shields.io/badge/Compute-CPU--Only%20%7C%20Low--RAM-0EA5E9?style=for-the-badge&logo=intel&logoColor=white" alt="CPU Only" />
  <img src="https://img.shields.io/badge/Inference-Pure%20NumPy%20YAMNet-2563EB?style=for-the-badge&logo=numpy&logoColor=white" alt="Pure NumPy" />
  <img src="https://img.shields.io/badge/Mode-100%25%20Offline%20Ready-10B981?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Offline Ready" />
  <img src="https://img.shields.io/badge/Interfaces-Desktop%20GUI%20%7C%20Web%20UI%20%7C%20CLI-8B5CF6?style=for-the-badge" alt="Interfaces" />
</p>

<p align="center">
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-signal-processing-pipeline">Pipeline</a> •
  <a href="#-core-capabilities">Capabilities</a> •
  <a href="#-project-structure--updated-functions">Architecture</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-usage">Usage</a>
</p>

</div>

---

**ClearTone Studio** is a CPU-only, low-RAM audio workbench that separates human speech from background audio, detects and identifies multiple distinct background sounds, isolates each detected sound into its own audio stem, and lets you either selectively remove any specific sound or export it independently.

---

## 🖼️ Screenshots

| Desktop Studio Overview | Stem Division & Waveform View |
| :---: | :---: |
| <img width="430" alt="ClearTone Studio Desktop UI" src="https://github.com/user-attachments/assets/2cb9ea11-3094-489d-be2b-335265912cc4" /> | <img width="430" alt="Voice and Background Noise Stem Division" src="https://github.com/user-attachments/assets/414f8692-e4f8-40b9-a53a-6d637e1cb086" /> |
| **Background Noise Recognition** | **Selective Noise Removal Controls** |
| <img width="430" alt="Detected Noise Categories and Segments" src="https://github.com/user-attachments/assets/4dae2f32-efe7-4c06-a181-fbcc0f5c4ddc" /> | <img width="430" alt="Selective Noise Deletion Options" src="https://github.com/user-attachments/assets/12d6091a-9ecf-4edb-8af0-dce1ed3d8269" /> |

| Web Studio & Stem Workspace | Granular Source Isolation View |
| :---: | :---: |
| <img width="430" alt="ClearTone Studio Interface" src="https://github.com/user-attachments/assets/34d073d2-014c-4f7b-acc4-501b03758484" /> | <img width="430" alt="Granular Source Isolation" src="https://github.com/user-attachments/assets/8c0c55fc-101e-45be-9f6c-6390e2b2166b" /> |

| Stem Playback & Export View |
| :---: |
| <img width="600" alt="Isolated Stem Playback and Export" src="https://github.com/user-attachments/assets/a4ea4473-47f9-4ec7-9949-7d8a8b81ad2d" /> |


---

**ClearTone Studio** is a CPU-only, low-RAM audio workbench that separates human speech from background audio, detects and identifies multiple distinct background sounds, isolates each detected sound into its own audio stem, and lets you either selectively remove any specific sound or export it independently.

---

## 🎛️ Signal Processing Pipeline

<!-- Save the custom animated SVG below as assets/pipeline.svg to display the live animated waveform flow -->
<div align="center">
  <img src="assets/gemini-svg.svg" width="100%" alt="ClearTone Studio Animated Audio Separation Pipeline" />
</div>

```text
  [ Input Audio ] (.mp3, .wav, .flac, .m4a, .ogg, .mp4)
         │
         ▼
  ┌──────────────────────────────────────────────────────────┐
  │ 1. STFT Voice / Background Divider (_divide_to_wavs)     │
  └──────┬────────────────────────────────────────────┬──────┘
         │                                            │
         ▼                                            ▼
  [ human_voice.wav ]                      [ Combined Background ]
         │                                            │
         │   ┌────────────────────────────────────────┘
         │   ▼
         │  ┌────────────────────────────────────────────────┐
         │  │ 2. YAMNet (521 Classes) + Acoustic Cues        │
         │  │    Detects overlapping & sequential events     │
         │  └───────────────────────┬────────────────────────┘
         │                          ▼
         │  ┌────────────────────────────────────────────────┐
         │  │ 3. Granular Source Separation                  │
         │  │    Prototype learning + Wiener ratio masking   │
         │  │    + Voice-leak reclamation (tonal_event_mask) │
         │  └───────┬───────────────┬────────────────┬───────┘
         │          ▼               ▼                ▼
         │   [ cat.wav ]     [ wind.wav ]    [ _residual.wav ]
         │          │               │                │
         └──────────┴───────────────┴────────────────┘
                                    │
                                    ▼
         Additive Conservation: Voice + Σ(Stems) + Residual ≈ Original
