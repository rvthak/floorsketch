# FloorSketch

A simple, single-file web app for sketching a 2D floor plan of your home. Add
rooms with real dimensions and drag them together — edges snap wall-to-wall for
a seamless apartment layout.

No build step, no dependencies, no server. Just open `index.html` in a browser.

![FloorSketch screenshot](FloorSketch.png)

## Features

- **Add rooms** by name, width, and height (in meters)
- **Edge & grid snapping** so rooms click together seamlessly
- **Select & edit** dimensions precisely, rename, or delete rooms
- **Pan & zoom** the canvas (scroll to zoom, Space+drag or middle-drag to pan)
- **Live totals** — per-room m² and total floor area
- **Save / Load** plans as `.json`
- **Export** the plan as a PNG

## Usage

Open `index.html` in any modern browser, or visit the hosted version via
GitHub Pages if enabled.

### Controls

| Action            | How                                      |
| ----------------- | ---------------------------------------- |
| Move a room       | Drag it                                  |
| Select a room     | Click it, or pick it in the sidebar list |
| Zoom              | Scroll wheel                             |
| Pan               | Space + drag, or middle-mouse drag       |
| Delete a room     | Select it, press Delete                  |

## License

MIT
