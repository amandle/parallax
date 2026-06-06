# parallax

Head-tracked, head-coupled-perspective 3D in the browser — a recreation of the
classic [Johnny Lee Wii head-tracking demo](https://www.youtube.com/watch?v=Jd3-eiid-Uw),
using a webcam instead of a Wii remote.

Your screen behaves like a window into a 3D scene: as you move your head, the
perspective shifts to match, and objects in front of the screen plane appear to
extend out of the monitor. Everything is a single self-contained `index.html`.

## How it works

- **Head tracking** — [MediaPipe FaceLandmarker](https://ai.google.dev/edge/mediapipe)
  reads your eye positions from the webcam. Eye midpoint gives head x/y;
  inter-eye distance estimates how close you are (z).
- **Off-axis projection** — the screen aperture is a fixed rectangle on the z=0
  plane; the virtual eye moves to your tracked head position and an asymmetric
  view frustum is rebuilt every frame
  ([Kooima's generalized perspective projection](https://csc.lsu.edu/~kooima/articles/genperspective/)).
  This keeps straight lines straight and makes depth read as true parallax —
  the part that sells the illusion versus naively rotating the camera.
- **Scene** — a wireframe grid tunnel (no back wall, fades to black) with
  floating crosshair targets, drawn with [three.js](https://threejs.org/).

## Running

It needs a webcam and a secure context (`localhost` counts). Serve the folder:

```sh
python3 -m http.server 8732
# then open http://localhost:8732
```

Allow the camera when prompted. No camera? It falls back to mouse control.

## Controls

| Key | Action |
| --- | --- |
| `R` | Re-center (do this seated in your normal position) |
| `M` | Toggle mouse / camera head input |
| `F` | Fullscreen — best for the illusion (the bezel becomes the window frame) |
| `H` | Hide the HUD |
| `C` | Toggle the webcam preview |

Sliders tune parallax strength, distance sensitivity, and smoothing.

The effect is strongest fullscreen, in a darkened room, viewed with one eye.
