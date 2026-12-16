# Quiete Lab

**Free, open-source, real-time procedural soundscape & tinnitus relief studio.**  
No audio files. No ads. No subscriptions. No tracking. Runs 100% locally in your browser via the Web Audio API.

👉 **[Open Live App](https://trevisanfrancesco99-treva.github.io/Quiete/)**

*Available in **English & Italian** (auto-detected from your browser, switchable anytime in the header).*

---

## Why I built this

After 10 years living with noise-induced unilateral tinnitus, I got tired of masking apps that only offer looped MP3 tracks, basic volume sliders, or expensive yearly subscriptions. I wanted a tool that could generate non-repetitive procedural sounds (similar to clinical fractal tone generators), adapt to my specific tinnitus pitch, and let me shape frequencies and stereo balance right from my phone.

So I built **Quiete Lab** as a single, lightweight HTML file that works as an installable Web App (PWA) on iOS, Android, and Desktop.

---

## Key Features

### 100% Procedural Web Audio Engine
Every sound is synthesized mathematically in real time—no external `.mp3` loops, no abrupt seams:
* **Colored & Narrowband Noises:** White, Pink, Brown, Violet, Blue, Gray, Narrowband Tinnitus Masker, and High-Frequency Crickets.
* **Procedural & Therapeutic Tones:** 5 non-repeating **Fractal Tone** engines (*Zen*, *Silk*, *Harp*, *Tibetan Bowls*, and *Notch-calibrated Fractals*), **Coordinated Reset (CR)** acoustic sequences, **Notch Orbit** harmonic drones, and **Binaural Beats**.
* **Natural & ASMR Soundscapes:** Procedural realistic rain, ocean waves, stream, crackling fire, underwater, wind, and ambient sci-fi textures.

### Deep Sound Design (Up to 5 Layers)
* **High-Pass (HPF) & Low-Pass (LPF)** filters with adjustable **Resonance (Q)**
* **LFO Modulation** (volume or filter breathing from 0.05 Hz to 20 Hz)
* **Stereo Panning (L/C/R)** for targeted unilateral masking

### Frequency Matching & Surgical Master Filter
* **Pitch Matcher:** Safe tone generator with **Octave Test (÷2 / ×2)** and Left/Right ear routing.
* **Surgical Notch Filter (TMNST-inspired):** Carve a narrow silent band around your tinnitus pitch—from wide (1 oct) down to surgical/laser precision (up to Q 30) with optional 2-stage cascade depth.
* **Focus Mode:** Gently emphasize the target band for low-volume masking.
* **3-Band Master EQ** and real-time **Spectrum Analyzer**.

### Calming Themes, Sleep & Offline Export
* **4 Calming Visual Themes:** *Deep Ocean* (default), *Deep Violet Night* (ultra-dark), *Soft Lilac Light* (anti-glare), and *Sage Mist* (biophilic dark), plus **Pure Black OLED Mode** (`#000000`) & **Screen Wake Lock**.
* **Sleep Timer** (up to 6 hours) with a smooth 60-second fade-out.
* **Seamless `.WAV` Loop Exporter:** Render your exact custom mix offline into a click-free `.wav` file to play with your screen completely off.
* **Local Storage & JSON Backup:** All custom mixes stay privately on your device, with one-tap JSON export/import.

---

## How to Install on Your Phone

### iPhone (iOS)
1. Open the **[Live App](https://trevisanfrancesco99-treva.github.io/Quiete/)** in **Safari**.
2. Tap **Share** → **Add to Home Screen**.
3. Launch **Quiete** from your Home Screen for full-screen app mode.

### Android
1. Open the **[Live App](https://trevisanfrancesco99-treva.github.io/Quiete/)** in **Chrome** (or Edge/Brave).
2. Tap the **three dots menu (⋮)** in the top-right corner.
3. Tap **Add to Home screen** (or **Install app**) → **Add**.
4. Launch **Quiete** directly from your Home Screen.

---

## Privacy & Disclaimer

* **Zero telemetry:** Pure single-file HTML/CSS/JS (`index.html`). No analytics, no backend server, no cookies.
* **Not a medical device:** Quiete Lab is not intended to diagnose, treat, or cure tinnitus or any hearing condition. Keep playback volume at safe, comfortable levels and consult a qualified audiologist or ENT specialist for medical advice.

## License

Released under the **MIT License** — feel free to fork, improve, translate, or customize it.
