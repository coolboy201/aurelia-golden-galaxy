# Aurelia · 鎏金星河

A cinematic, golden-galaxy Christmas tree built with Three.js.

## Features
- 300,000 GPU-rendered particles with gather, scatter, and heart formations
- Golden spiral rings, bloom, ambient snowfall, and particle fireworks
- Upload floating photo memories
- Custom greeting text
- Optional webcam hand tracking (MediaPipe): fist to gather, open palm to scatter, pinch to select, two-hand motion for zoom/fireworks
- Cinematic sequence, portrait framing, and browser video recording

## Run
Open the GitHub Pages URL over HTTPS, or serve this directory locally:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

Camera access requires HTTPS or localhost and user permission. Three.js and MediaPipe are loaded from public CDNs. GPU performance varies; use the particle-count selector on mobile devices.

## Publish
The included GitHub Actions workflow deploys the site to GitHub Pages when pushed to `main`. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions** if it is not already selected.
