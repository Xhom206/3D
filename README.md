# 3D Studio

A browser-based 3D modeling platform that runs directly in your browser — no installation or setup required. Build geometry, edit your scene, and export finished models in popular formats.

![demo](docs/demo.gif)

## Features

- Create basic primitives: cube, sphere, cylinder, cone, torus
- 2D sketching: lines, arcs, circles, rectangles
- Geometry editing: extrude, revolve, chamfer, boolean operations
- Interactive scene with orbit camera and grid
- Import and export GLB, GLTF, STL, and OBJ
- Materials, lighting, and real-time preview
- Responsive interface for desktop and tablet
- Local project saving in the browser

## Tech Stack

- **Frontend:** React + TypeScript
- **3D engine:** Three.js
- **Geometry kernel:** OpenCascade (WASM) or similar
- **Build tool:** Vite
- **Styling:** Tailwind CSS

## Quick Start

```bash
git clone https://github.com/username/3d-studio.git
cd 3d-studio
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

## Build

```bash
npm run build
npm run preview
```

## Project Structure
