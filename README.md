# Silverpoint

A photo editor that runs entirely in your web browser. No install, no account, no subscription. Your photos never leave your computer.

## Using it

Open `index.html` in Chrome, Edge, Firefox or Safari. Then:

1. **File → Open image…** (or drag a photo onto the canvas).
2. Edit.
3. **File → Export…**, then right-click the preview and choose **Save image**.

Edits aren't saved automatically, so export before closing the page.

## A quick routine for family photos

1. **Image → Auto tone** to fix dull or washed-out colour.
2. **Crop tool (C)**. Pick a print size (6×4, 7×5, 10×8) from **Shape**. Use **Straighten** to level a tilted horizon.
3. **Spot healing brush (J)**. Paint over spots, scratches or stray hairs.
4. **Red-eye (J again)**. Click each red pupil.
5. **Image → Curves (Ctrl+M)**. Gently lift or deepen the tones.

## Resizing and rotating a single layer

Pick the layer in the Layers panel, then press **Q** (or **Layer → Free transform**, or the **Resize / rotate** button on the Move tool). A box with handles appears around that layer only.

- **Drag a corner** to resize. It keeps its proportions; hold **Shift** to stretch freely, **Alt** to resize from the centre.
- **Drag an edge handle** to stretch one way.
- **Drag outside the box**, or the round knob above it, to rotate. **Shift** snaps to 15° steps.
- **Drag inside** to move. Arrow keys nudge 1 px, Shift+arrow 10 px.
- Or type exact **W**, **H** (pixels) and **Angle** in the top bar, and use Rotate left/right, Flip, Fit to canvas, Fill canvas or Centre.
- **Enter** or **Apply** finishes. **Esc** or **Cancel** puts it back.

If there's a selection, only the selected pixels are transformed. A layer mask moves with its layer.

The Layer menu also has one-step **Scale layer…**, **Rotate layer…**, rotate 90°, flip, fit, fill and centre commands. The Move tool's top bar can align the layer to any edge or the centre of the canvas.

## Features

- **Layers:** blend modes, opacity and layer masks, plus per-layer free transform (resize, rotate, flip, move, align).
- **Retouching:** spot healing, content-aware fill, clone stamp, red-eye, and dodge and burn.
- **Selections:** rectangle, ellipse, lasso and magic wand, with feathering.
- **Colour fixes:** auto tone, auto contrast, auto white balance, curves, levels, white balance, hue/saturation, and brightness/contrast.
- **Cropping:** crop with print-size ratios, straighten, rotate, flip, and image and canvas size.
- **Drawing:** brush, eraser, gradient, shapes and text.
- **Filters:** blur, sharpen, noise, pixelate, emboss and vignette.
- **Undo:** a 40-step history panel.

## Keyboard shortcuts

| Key | Tool | | Key | Action |
|---|---|---|---|---|
| V | Move | | Ctrl+Z / Ctrl+Shift+Z | Undo / redo |
| Q | Free transform (resize/rotate layer) | | Arrow keys | Nudge layer (Move tool) |
| M | Select (rectangle/ellipse) | | Ctrl+A / Ctrl+D | Select all / deselect |
| L | Lasso | | Ctrl+M | Curves |
| W | Magic wand | | Ctrl+Shift+L | Auto tone |
| C | Crop | | Shift+F5 | Content-aware fill |
| J | Spot healing / red-eye | | Ctrl+J | Duplicate layer |
| B | Brush | | [ and ] | Brush size |
| S | Clone stamp | | 1–0 | Brush opacity |
| E | Eraser | | X / D | Swap / reset colours |
| O | Dodge / burn | | Space + drag | Pan |
| G | Fill / gradient | | Ctrl+scroll | Zoom |
| T | Type | | Ctrl+0 | Fit on screen |

## Hosting it as a website (optional)

In this repository go to **Settings → Pages**. Set the source to the `main` branch, root folder. GitHub will give you a link you can open from any device. On a free GitHub account this needs the repository to be public.
