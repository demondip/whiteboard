# Whiteboard Pro | Excalidraw Studio

**Live App:** https://demondip.github.io/whiteboard/

A zero-build, single-file browser whiteboard and presentation studio built with HTML5 Canvas, featuring Excalidraw-inspired hand-drawn vector graphics, multi-board & slide management, PDF/PPTX presentation mode, and local-first auto-save.

---

## Key Features

### Vector Drawing & Excalidraw-Style Engine
- **Drawing Tools**: Freehand Pen, Highlighter, Rectangle, Diamond, Ellipse, Arrow, Line, Inline Text, Sticky Notes, Image Insert (upload or drag-and-drop), Object Eraser, and Fading Laser Pointer.
- **Select & Transform**: Click, `Shift+Click`, or marquee-drag to select multiple objects; move, resize with 8 handles, reorder layers, copy/paste, duplicate, and undo/redo (per slide).
- **Hand-Drawn Styling**: Toggle **Sloppiness** (`Clean`, `Sketch`, `Rough`), **Fill Style** (`Solid`, `Hachure`, `Cross-hatch`), **Stroke Style** (`Solid`, `Dash`, `Dot`), stroke width (`1–24px`), opacity, and fonts (`Hand` / `Caveat`, `Sans`, `Mono`).
- **Infinite Pan & Zoom**: Hold `Space` + drag (or use Hand tool) to pan; `Ctrl + Wheel` or bottom-left controls to zoom and fit content.

### Multi-Board & Slide Management
- **Left Smart Sidebar** *(collapsible via side handle)*:
  - Quick slide navigation (`Prev`, `Next`, `New Slide`, `Duplicate`, `Delete`).
  - **Slide Thumbnails Drawer**: Click the slide counter badge (`1/1 BOARD` or `PDF`) to view live miniature previews and jump between slides.
  - **Stroke Size Slider** directly on the left panel, synced with the right inspector.
  - **Multiple Whiteboards (`Alt+B`)**: Create, switch, rename, and delete independent whiteboard workspaces.
  - **Canvas Themes & Patterns**: Light / Dark mode (with smart ink contrast) and background patterns (`Dots`, `Grid`, `Lines`, `Blank`).
- **Right Slide-to-Open/Hide Inspector**: Click or drag the protruding right tab to slide all styling options and shortcuts open or hidden.

### Fullscreen Presentation, PDF & PPTX Support
- **Fullscreen Presentation Mode (`Alt+F` or `F5`)**:
  - Hides sidebars/toolbars and auto-fits PDF pages or whiteboard slides to fullscreen.
  - **Floating Presenter HUD**: Slide navigation, live `MM:SS` presentation timer (click to pause, double-click to reset), quick Pen/Highlighter/Laser/Eraser & color dots, and Undo.
  - **Screen Curtains**: Press `B` for a black pause screen or `W` for a white screen.
  - **Slide Overview Grid (`Alt+G` / `G`)**: Visual grid of all slides/PDF pages for 1-click jumping.
- **PDF & PPTX Import**:
  - **PDF (`pdf.js`)**: High-DPI rendering with `Fit Screen` / `Fill Width` (`F`) modes and coordinate-locked vector annotations.
  - **PPTX (`JSZip`)**: Extracts slide text and embedded images into editable whiteboard slides. *(For exact PowerPoint animations or complex layouts, export PPTX to PDF before importing.)*

### Export & Persistence
- **Local-First Auto-Save**: Automatically persists all whiteboards and slides to browser `localStorage`.
- **Exports**: Export current slide as **PNG** or **SVG**, **Print / Save Deck as PDF**, and **Save / Open Project (`.json`)**.

---

## Keyboard Shortcuts

| Action | Shortcut |
| :--- | :--- |
| Select / Move | `Alt + V` |
| Pan / Hand | `Alt + H` or hold `Space` |
| Pen / Highlighter | `Alt + P` / `Alt + M` |
| Rectangle / Diamond / Ellipse | `Alt + R` / `Alt + D` / `Alt + O` |
| Arrow / Line | `Alt + A` / `Alt + L` |
| Text / Sticky Note / Image | `Alt + T` / `Alt + S` / `Alt + I` |
| Object Eraser / Laser Pointer | `Alt + E` / `Alt + K` |
| Switch or Create Whiteboard | `Alt + B` |
| New Slide / Prev / Next Slide | `Alt + N` / `PageUp` / `PageDown` |
| Fullscreen Presentation | `Alt + F` or `F5` |
| Slides Grid View | `Alt + G` (`G` in presentation) |
| Black / White Screen Curtain | `B` / `W` *(in presentation)* |
| Fit Screen / Fill Width (PDF) | `F` *(in presentation)* |
| Undo / Redo | `Ctrl + Z` / `Ctrl + Y` |
| Copy / Paste / Duplicate | `Ctrl + C` / `Ctrl + V` / `Ctrl + D` |
| Zoom In / Out / Reset | `Ctrl + =` / `Ctrl + -` / `Ctrl + 0` |
| Shortcuts Help Modal | `?` or `Ctrl + /` |

---

## Getting Started

- **Use Online:** Open https://demondip.github.io/whiteboard/ directly in your browser.
- **Run Locally** *(no build step or server required)*:
  1. Clone or download this repository.
  2. Open `index.html` directly in any modern desktop or mobile browser (Chrome, Edge, Firefox, Safari).

*(Internet access is only needed on first load for external CDNs: Lucide Icons, PDF.js, JSZip, and Google Fonts).*
