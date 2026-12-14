# Silverpoint

A photo editor that runs entirely in your web browser. No install, no account, no subscription. Your photos never leave your computer.

## Using it

Open `index.html` in Chrome, Edge, Firefox or Safari. Then:

1. **File → Open image…** (or drag a photo onto the canvas).
2. Edit.
3. **File → Save project** (Ctrl+S) to keep your layers, or **File → Export image…** and **Download** for a finished JPEG or PNG.

## Changing one layer's colour and style

Double-click a layer's thumbnail, click the palette button under the Layers list, or choose **Layer → Layer style & colour…**. Changes affect only that layer and stay editable, so you can come back and tweak them later:

- **Colour:** brightness, contrast, saturation, hue shift, warmth and tint.
- **Replace colour:** click **Pick from photo**, click the colour to change (a red shirt, say), choose the new colour, and widen **Range** until the whole area changes.
- **Colourise:** tint the whole layer one colour, for example sepia or a duotone look.
- **Colour overlay**, **Outline**, **Drop shadow** and **Outer glow**, handy for text and cut-outs.

Layers with a style show **fx** in the Layers list. **Merge style into pixels** makes it permanent, and **Clear layer style** removes it. The Image menu adjustments (Curves, Levels and so on) also work on just the active layer, but they change its pixels directly.

## Path tool (P)

Draw a path, then turn it into a line, an arrow or a trail of shapes.

1. **Click points** to place each point (drag to fine-tune, drag any point later to move it), or switch to **Freehand** and just draw.
2. Pick a **Style**: Line, Dashed, Dotted, Arrow (heads at the end, start or both) or **Pattern**.
3. For patterns, choose the **Shape** (dots, stars, hearts, arrows, chevrons, triangles, diamonds, squares, flowers, leaves) and set:
   - **Amount** and **Size**.
   - **Size mix**, **Turn mix** and **Scatter**, for a hand-placed, varied look.
   - **Colours**: foreground, alternate, fade from foreground to background, or a random mix.
   - **Follow path**, which turns each shape along the line. **Shuffle** gives a new random arrangement.
4. **Enter** or double-click finishes. **Backspace** removes the last point, and **Esc** cancels.

Everything previews live, so you can change the settings before finishing. Each path goes on its own new layer by default, so you can move, resize or style it afterwards. Turn on **Smooth curve** for flowing lines or **Closed loop** to join the ends. Clicking the first point also closes the loop.

## Typing exact values

Every slider's number can be clicked and typed into. For example, click the brush size, type `1` and press Enter. The up and down arrow keys nudge the value (hold Shift for steps of 10), and Esc cancels the edit. The layer opacity box works the same way.

## Picking colours

With the Brush, Paint bucket, Gradient, Shape, Type or Path tool, **hold Alt and click** (or drag) to pick a colour from the picture without switching tools. A ring shows the new colour on top and the old one underneath. The Eyedropper tool can sample **All layers** or just the **Current layer**.

## Saving projects

**Save project** (Ctrl+S) keeps everything: every layer and its name, opacity, blend mode and mask, your selection, plus where you're at (zoom, position, tool, brush settings and colours). After the first save, changes save automatically, and the top-right corner shows **Saved**.

- When you come back, Silverpoint reopens the project you were last working on, exactly where you left off.
- Unsaved work is also autosaved, so a closed tab isn't lost.
- **File → Your projects…** lists everything you've saved, with thumbnails, so you can open or delete them.
- Projects live in the browser on that device. **File → Download project file…** saves a `.silverpoint.json` file to back up or move to another computer. **Open project file…** (or dropping the file on the canvas) brings it back.

Undo history starts fresh each time a project is opened.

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
| | | | Ctrl+S / Ctrl+Shift+S | Save project / save as new |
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
| P | Path | | Enter / Backspace | Finish path / remove last point |
| T | Type | | Ctrl+0 | Fit on screen |

## Hosting it as a website (optional)

In this repository go to **Settings → Pages**. Set the source to the `main` branch, root folder. GitHub will give you a link you can open from any device. On a free GitHub account this needs the repository to be public.
