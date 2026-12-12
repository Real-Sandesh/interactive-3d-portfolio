# Interactive 3D WebGL Experience

An immersive browser-based 3D environment built with WebGL and Three.js. The scene features an atmospheric icy landscape, a stylized igloo, mountain forms, interactive 3D objects, volumetric visual effects, custom shaders, post-processing, and spatial audio.

## Features

- Real-time 3D rendering with Three.js and WebGL
- Custom GLSL shader effects and post-processing
- Icy environment with an igloo, mountains, and atmospheric particles
- Interactive 3D objects and scene navigation
- Compressed geometry and texture assets
- Volumetric visual effects
- Multi-channel audio and interaction sound effects
- Responsive rendering for desktop and mobile viewports

## Technology and Assets

- **Rendering:** Three.js, WebGL
- **Shaders:** GLSL
- **Geometry compression:** Draco (`.drc`)
- **Texture compression:** Basis Universal (`.ktx2`)
- **Environment maps:** OpenEXR (`.exr`)
- **Audio:** Web Audio API (`.ogg`)
- **Local server:** Python standard library

## Run Locally

Requirements: Python 3.8+ and a modern browser with WebGL support.

```bash
python serve.py 8080
```

Then open [http://localhost:8080](http://localhost:8080).

You can also use another static HTTP server, provided it serves the asset file types with suitable MIME types and supports the required cross-origin isolation headers for features that need them.

## Project Structure

```text
├── assets/       # Compiled application, models, textures, fonts, audio, workers
├── shaders/      # GLSL shader sources
├── src/          # Scene and rendering controllers/configuration
├── index.html    # Application entry point
├── serve.py      # Local development server
└── README.md
```

## Notes

This repository is packaged as a standalone project demonstration. The shipped browser bundle is included so the experience can be run without a separate build step. Source modules and shader files are also included for inspection.

Some bundled libraries, fonts, models, textures, and other assets may have their own licenses or attribution requirements. Review the applicable upstream licenses and obtain any required permissions before redistributing the repository publicly. The project is marked `UNLICENSED` until those rights have been checked; do not assume that all included third-party assets are freely relicensable.
