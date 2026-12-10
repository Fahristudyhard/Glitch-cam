# GLITCH CAM — Hand Tracking
Replace the current repository root `index.html` with this file, commit to `main`, and wait for GitHub Pages to deploy.
Uses MediaPipe Hand Landmarker in the browser. The index fingertip is tracked live. A snap-like motion is approximated by thumb/middle-finger contact followed by rapid separation; each detected snap locks the previous box and creates a new box at the index fingertip. This is a heuristic and may need tuning for different camera angles/lighting. Requires HTTPS and internet to load the MediaPipe model and WASM files.
