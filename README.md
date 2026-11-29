# DRYNN — Dragon & TNSTC 3D Showcase

A browser-based 3D showcase featuring an animated dragon model and a TNSTC ordinary bus model. Explore both models directly in your browser.

## Live demos

- **Dragon viewer:** [Open index.html](./index.html)
- **TNSTC bus viewer:** [Open bus.html](./bus.html)

## Features

### Dragon viewer
- Interactive 3D dragon scene powered by Three.js.
- Loads the dragon scene and its textures from the `models/dragon/` directory.
- Uses JSZip to extract the packaged model assets in the browser.

### TNSTC bus viewer
- Displays the TNSTC ordinary bus as a 3D model.
- Rotate and inspect the model.
- Use camera controls to reset the view or switch to front, side, and rear views.
- Supports fullscreen viewing.

## Project structure

```text
.
├── index.html
├── bus.html
├── tnstc_ordinary_bus.glb
└── models/
    └── dragon/
        ├── scene.gltf
        ├── tarisland_-_dragon_high_poly.zip
        └── textures/
```

## Run locally

Because the pages load model assets and browser modules, run the project through a local web server rather than opening the HTML files directly.

With Python installed:

```bash
python -m http.server 8000
```

Then open:

- Dragon: http://localhost:8000/index.html
- Bus: http://localhost:8000/bus.html

## Deploy with GitHub Pages

1. Open the repository **Settings**.
2. Select **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/(root)` folder.
5. Save and wait for GitHub Pages to publish the site.

The pages should then be available at:

- `https://gokulmaniraj2008-collab.github.io/Dragon/`
- `https://gokulmaniraj2008-collab.github.io/Dragon/bus.html`

## Technologies and dependencies

- [Three.js](https://threejs.org/) for the dragon 3D scene.
- [JSZip](https://stuk.github.io/jszip/) for handling the packaged dragon assets.
- [model-viewer](https://modelviewer.dev/) for the bus 3D viewer.

These browser libraries are loaded from external CDNs, so an internet connection is required when viewing the pages.

## Model credits and licensing

The dragon model is credited in the project as **“Tarisland - Dragon (High Poly)” by Doctor A.**, with a [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. Please retain the original attribution and comply with that license when redistributing the model.

If you own or have permission to redistribute the TNSTC bus model, add its creator and license information here.

## Notes

- The 3D model assets are large, so the initial load may take some time.
- Keep the `models/dragon/` folder and `tnstc_ordinary_bus.glb` in their expected locations; the HTML pages refer to these paths.
- This project is a 3D model showcase. It is not a live bus-tracking, timetable, or ticket-booking service.
