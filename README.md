# CanvasProjection

CanvasProjection is a small browser tool for projecting source images, references, and sketches onto a physical canvas while painting. It lets you compose one or more images, move and deform them until they line up with your canvas or subject, and then cast the browser tab to a projector.

The app is a single static HTML file. No server, install step, account, or build process is required.

## Use Cases

- Project a drawing or underpainting guide onto a canvas.
- Align a reference photo to a canvas, wall, board, or other painting surface.
- Combine multiple source images into one projected composition.
- Correct keystone-like distortion by dragging image corners.
- Keep an editing tab on your computer while casting a rotated output tab to another screen.

## Getting Started

Open `index.html` in Chrome or another modern browser.

Then drag and drop one or more image files onto the page. The first image is fitted to the viewport. Additional images copy the active layer transform, which is useful when swapping or stacking related references.

## Features

- **Drag and drop images**: Drop image files directly onto the page to add them as layers.
- **Multiple layers**: Build a composition from several images.
- **Layer selection**: Click a layer to select it.
- **Move layers**: Drag the selected image around the screen.
- **Zoom layers**: Use the mouse wheel over an image to scale it around the pointer.
- **Corner deformation**: Drag the four corner handles to skew, stretch, and fit an image to a projected surface.
- **Layer ordering**: Move the selected layer up or down in the stack.
- **Rotation**: Rotate the selected layer in 15 degree steps.
- **Deletion**: Remove unwanted layers.
- **Blackout mode**: Press `B` to hide the image output behind a black screen while keeping the help controls available.
- **Project slots**: Use number keys `0` through `9` to switch between saved compositions.
- **Automatic persistence**: Projects are saved locally in the browser.
- **Large image storage**: Image data is stored in IndexedDB, with lightweight project metadata in localStorage.
- **Cast output mode**: Open a second tab with `?cast=90`, `?cast=180`, or `?cast=270` to rotate the projected/cast view without rotating your main editing tab.
- **Fast cross-tab updates**: When one tab edits a project, another tab updates through browser storage events. This is useful for dragging in the editor tab while watching the cast/output tab.
- **Rotation toggle button**: The circular rotate button next to the help icon cycles the view through `0`, `90`, `180`, and `270` degrees.

## Controls

| Action | Control |
| --- | --- |
| Add image | Drag and drop an image file |
| Select layer | Click image |
| Deselect | `Esc` or click empty stage |
| Move layer | Drag selected image |
| Zoom layer | Mouse wheel over image |
| Deform layer | Drag corner handles |
| Move layer forward | `ArrowUp` |
| Move layer backward | `ArrowDown` |
| Rotate layer | `R` |
| Rotate layer backward | `Shift + R` |
| Delete layer | `Delete`, `Backspace`, `X`, or `x` |
| Toggle blackout | `B` |
| Switch project slot | `0` through `9` |
| Rotate view/cast output | Rotate button next to help |

## Casting Workflow

For normal casting, cast the browser tab that displays `index.html`.

For rotated output, use two tabs:

1. Open `index.html` in the first tab and use it as your editor.
2. Open a second tab with one of these URLs:
   - `index.html?cast=90`
   - `index.html?cast=180`
   - `index.html?cast=270`
3. Cast the second tab to your projector or Chromecast target.
4. Edit in either tab. The other tab will follow changes quickly.

Rotated cast tabs are fully functional.

## Local Storage

CanvasProjection saves data only in your browser:

- Project metadata, layer positions, and project slot state are stored in localStorage.
- Image data is stored in IndexedDB to avoid localStorage size limits.

No project data is uploaded anywhere.

## Notes

- Browser storage is per browser profile and per local file origin. Moving the file or changing browsers may create a separate storage area.
- If browser storage is full, CanvasProjection shows an on-screen warning.
- Because this is a projection tool, final alignment should always be checked against the physical canvas or surface.
