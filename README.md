# 🎨 Real-Time Post Processing in Unity

A focused Unity project exploring **real-time post-processing effects**
to enhance visual mood, depth, and cinematic feel — without killing performance.

---

## 🌌 Overview

This project demonstrates how post-processing works in real time in
:contentReference[oaicite:1]{index=1}, applied per-frame after camera rendering.
The goal is to balance **visual polish** with **frame stability**.

---

## ✨ Effects Used

- Bloom (light glow & highlights)
- Color Grading (LUT-based mood control)
- Vignette (cinematic focus)
- Depth of Field (camera realism)
- Motion Blur (speed & impact)
- Chromatic Aberration (stylized edge distortion)

All effects update dynamically at runtime.

---

## 🛠 Tech Stack

- Unity 6
- Universal Render Pipeline (URP)
- Volume System
- GPU-based post-processing
- C#

---

## 🎥 How It Works

1. Scene is rendered by the Camera
2. Post-processing is applied using a **Global Volume**
3. Effects are calculated on the GPU
4. Final image is composited every frame

No baking. No static tricks.  
Pure real-time visuals.

---

## ⚡ Performance Notes

- Lightweight post-processing profile
- Effects tuned for mid-range hardware
- Suitable for gameplay scenes
- Can be scaled down for mobile

> Visual quality is adjustable using Quality Settings and Volume overrides.

---

## 🎮 Controls (Optional)

| Action | Input |
|------|------|
| Toggle Effects | Key / UI Button |
| Adjust Intensity | Runtime Sliders |

---

## 🧠 What I Learned

- Post-processing runs **every frame**
- Small intensity changes have huge visual impact
- Performance cost varies per effect
- Visual polish should support gameplay, not distract from it

---

## 🚧 Future Improvements

- Multiple volume profiles (mood switching)
- Area-based post-processing
- Mobile-optimized presets
- Custom post-processing shaders

---

## ▶ Getting Started

1. Clone the repository
2. Open with Unity Hub (Unity 6+)
3. Load the main scene
4. Press Play

---

## 📜 License

This project is open-source and intended for learning and experimentation.
