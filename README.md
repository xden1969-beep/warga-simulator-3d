# Warga Simulator 3D

A small browser-based 3D kampung simulator built with Three.js. Walk around the village, explore the rice fields, and ride a motorbike. No build step or package installation is required; Three.js is loaded from jsDelivr.

## Run locally

Because the page uses an ES module, serve the project over HTTP rather than opening `index.html` directly:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a WebGL-capable browser with an internet connection.

## Controls

- **WASD / arrow keys:** Move
- **Shift:** Run
- **E** or the on-screen **E** button: Mount or dismount the motorbike (stand near it)
- **Mouse drag:** Rotate the camera
- **Touch joystick:** Move on mobile
