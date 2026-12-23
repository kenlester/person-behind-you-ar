# 👻 Person Behind You — AR Filter

A single-file Augmented Reality web application for **desktop, laptop, and mobile** browsers, built with **HTML5**, **CSS3**, **vanilla JavaScript**, and **Google MediaPipe Image Segmenter** (`@mediapipe/tasks-vision`).

## Features

- **Real-Time Foreground Occlusion:** Uses MediaPipe `selfie_segmenter.tflite` confidence masks to separate you from the background so the figure genuinely lurks *behind* your head and shoulders.
- **Suspense Director & Motion Reaction:** Automatically waits, peeks out from behind a shoulder, stares, and quickly ducks back out of sight if you suddenly turn or move.
- **3 Procedural Styles (Zero External Assets):** Switch between **Shadow**, **Watcher**, and **Glitch**, or swap in your own transparent PNG cutout via `CONFIG.CUSTOM_FIGURE_IMAGE_URL` in `index.html`.
- **Clean AR Mode & Recording:** Starts with controls and status overlay hidden by default; tap or click anywhere (or `👁️`) to access **Flip**, **Peek Now**, **Style**, and **Record** (`MediaRecorder` `.mp4`/`.webm` export).
