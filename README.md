<div align="center">

<!-- Animated Wave Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E3A8A,100:06B6D4&height=210&section=header&text=ClearTone%20Studio&fontSize=54&fontColor=F8FAFC&animation=fadeIn&fontAlignY=38&desc=Granular%20Audio%20Source%20Separation%20%26%20Noise%20Divider&descAlignY=60&descSize=18" width="100%" alt="ClearTone Studio Banner" />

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
  <a href="#-core-capabilities">Capabilities</a> •
  <a href="#-signal-processing-pipeline">Pipeline</a> •
  <a href="#-project-structure--updated-functions">Architecture</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-usage">Usage</a>
</p>

</div>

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
