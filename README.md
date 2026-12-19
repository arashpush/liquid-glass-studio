# Liquid Glass Studio

**[Live Demo → arashpush.github.io/liquid-glass-studio](https://arashpush.github.io/liquid-glass-studio/)**

A browser-based real-time **Liquid Glass** optical shader & motion studio powered by **WebGL2**, **Jump Flooding Algorithm (JFA) Signed Distance Fields**, and **WebCodecs MP4 export**.

Turn any animated **SVG**, **Lottie (`.json` / `.lottie`)**, or shape mask into a physically-inspired refractive glass lens over custom videos or images — completely client-side in a single HTML file with zero build steps.

---

## Features

- **Real-Time WebGL Optical Pipeline**
  - **GPU Jump Flooding Algorithm (JFA):** Computes smooth, real-time 2D Signed Distance Fields (SDF) from animated masks on every frame.
  - **3D Dome Reconstruction & Refraction:** Normal estimation from beveled dome heightfields with physically-based refraction (`IOR` from `1.05` to `2.30`).
  - **Chromatic Dispersion & Frosted Blur:** Per-channel RGB refractive index splitting plus adjustable 12-tap Vogel-disk frosted blur and color saturation/vibrancy.
  - **Directional Lighting, Tint & Glass Layer Controls:** Adjustable bevel curvature, light angle, edge glow (Fresnel rim), drop shadows, glass opacity, layer rotation, and custom glass tint color.
  - **Debug Views:** Toggle between final Liquid Glass render, raw alpha Mask overlay, and computed SDF field.
- **Animated Masks, Overlay Images & Custom Media**
  - Import static or animated **SVG** (supports CSS `@keyframes`, Web Animations API, and SMIL `<animate>`), **Lottie / dotLottie**, or **PNG/JPG/WebP** image masks.
  - Add an independent **Overlay Image Layer** (logos, stickers, typography) with drag/resize, opacity control, and above/below-glass ordering.
  - Import custom **background videos** or **images** with **Seamless Crossfade Loop** (connects end of video smoothly to the start for both video & audio), **Ping-Pong** playback, and GPU **Background FX** (B&W, Cinematic, Vintage, Cool, Invert, Blur, Brightness, Contrast, Saturation, Vignette).
- **Figma-Style Canvas & Multi-Track Timeline**
  - Direct on-canvas drag, resize handles, aspect-ratio locking, and center-snap guides for Glass, Overlay Image, and Background layers.
  - Glass layer **Fade-In / Fade-Out** transitions, expandable **SVG & Lottie Keyframes** (double-click Glass Layer to drag keyframes and choose **Linear, Quick, Ease-In, Ease-Out, Ease-In-Out, Smooth, Spring, Bounce, Step** easing curves), live timeline scrubbing preview, `Space` play/pause shortcut, draggable/trimmable layer bars, and `Ctrl+Z` / `Cmd+Z` undo history.
- **Hardware-Accelerated MP4 Export**
  - Frame-accurate offline rendering via the browser's **WebCodecs API** (`VideoEncoder` + `AudioEncoder`) and `mp4-muxer`.
  - Exports crisp H.264 `.mp4` videos at **30 or 60 FPS** (up to 30 Mbps) with synchronized AAC audio.

---

## Quick Start

No bundler, server, or installation is required:

1. Clone the repository:
   ```bash
   git clone https://github.com/arashpush/liquid-glass-studio.git
   cd liquid-glass-studio
   ```
2. Open `index.html` directly in any modern Chromium-based browser (Chrome, Edge, Arc, Brave) or serve it locally:
   ```bash
   npx serve .
   ```

> **Browser Compatibility Note:** Real-time WebGL preview works across all modern browsers. Client-side **MP4 export** relies on the `WebCodecs` API (`VideoEncoder` / `AudioEncoder`), which works best in Chromium-based browsers or recent Safari/Firefox versions with WebCodecs support.

---

## Tech Stack

- **Rendering:** Vanilla WebGL2 / WebGL1 GLSL Shaders (Multi-pass JFA + Separable Gaussian Blur + Refractive Lens Shader)
- **Animation Inputs:** Live DOM SVG Rasterizer, `lottie-web`, `@lottiefiles/dotlottie-web`
- **Video Encoding:** WebCodecs API (`VideoEncoder`, `AudioEncoder`) + [`mp4-muxer`](https://github.com/Vanilagy/mp4-muxer)
- **UI:** Tailwind CSS (CDN) + Vazirmatn Font

---

## License

MIT
