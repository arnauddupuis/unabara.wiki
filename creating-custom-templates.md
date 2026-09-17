<!-- medias/tuto-template-editor-panel.png
medias/tuto-template-background-change.png
medias/tuto-template-display-options.png
medias/tuto-template-cell-positioning.png
medias/tuto-template-text-settings.png
medias/tuto-template-save-dialog.png
medias/tuto-template-in-dropdown.png -->


# Unabara - Creating Custom Templates

## Overview

Templates in Unabara define how your telemetry overlay looks: which data cells are displayed, where they are positioned, what fonts and colors are used, and what background image sits behind the data. Templates are saved as `.utp` files and can be shared with other users.

In this tutorial, you'll create a custom template from scratch with your own background image, position the data cells exactly where you want them, customize fonts and colors, and save the result for future use.

## Prerequisites

Before you begin, make sure you have:

- Unabara installed and running
- A dive log imported (you need dive data to see values in the preview)
- A background image ready (PNG or JPG — see Step 1 for guidance)

## Step 1: Prepare Your Background Image

The background image is the foundation of your template. Its resolution determines the resolution of your exported overlay, and its design sets the visual tone.

### Choosing the Right Format

- **Transparent PNG** (recommended): Only your background design and telemetry data will appear over the video. This is the most common choice for overlays.
- **Opaque image** (PNG or JPG): Use this if you want a solid background behind the data, for example to replicate the look of a specific dive computer screen.

### Choosing the Right Size

The template resolution matches your background image resolution. Common choices include:

| Use Case | Suggested Resolution | Description |
|----------|---------------------|-------------|
| Bottom bar overlay | 1920×200 | A thin strip along the bottom of 1080p video |
| Side panel | 300×1080 | A vertical panel on the side of the frame |
| Square widget | 400×400 | A compact, repositionable block |
| Full-frame overlay | 1920×1080 | Covers the entire 1080p frame |

You can use any resolution you like — these are just starting points. Keep in mind that a larger background image produces a higher-resolution export but also larger output files.

### Design Tips

- Use a semi-transparent background (e.g., a dark rectangle at 50% opacity) to ensure telemetry text is readable over varying underwater footage
- Leave enough space between data areas so cells don't overlap
- If you're replicating a dive computer face, take a photo or find an image of the display and use it as your background
- You can also use a fully transparent PNG and rely solely on text color and font to make the data readable — Unabara's background opacity slider lets you fine-tune this later

## Step 2: Get to Know the Editor

1. Launch Unabara and import a dive log if you haven't already
2. Make sure the **Dive Computer Overlay** tab is active and the canvas is in **Edit** mode (the Edit / Render toggle sits at the canvas's top left)

The canvas shows your overlay at work size, and the **Overlay Editor** sidebar on the right holds the controls in collapsible sections: **Cells**, **Text**, **Layout**, and **Template**. If the sidebar is collapsed, expand it from the chevron in its header.

![Overlay Editor panel](medias/tuto-template-editor-panel.png)

## Step 3: Set the Background Image

1. In the sidebar, expand the **Template** section
2. Locate the **Background Image** row — it shows the filename of the current background
3. Click **Change...**
4. Navigate to your prepared background image and select it
5. The canvas updates immediately to display your image

![Changing the background image](medias/tuto-template-background-change.png)

The template resolution now matches your image dimensions. All cell positions will be relative to this new background.

## Step 4: Choose Which Data to Display

Expand the sidebar's **Cells** section: it lists every data field Unabara can display, grouped as **Standard**, **Decompression**, **CCR**, and **Tank Pressure**:

- **Standard** — Depth, Temperature, Dive Time, Gas Mix, CNS, Mean Depth, Max Depth
- **Decompression** — NDL/TTS (switches from NDL to TTS during decompression), Time To Surface, Stop Depth and Stop Time (blank outside of deco, live during it)
- **CCR** — PO2 Cell 1/2/3 and Composite PO2, for rebreather dives
- **Tank Pressure** — one master toggle that shows a pressure cell per tank of the dive

Check the boxes for the data you want. If the template doesn't have that cell yet, checking it **creates the cell at the center of the canvas**, ready to drag into place. Uncheck any data you don't need — fewer cells mean a cleaner overlay.

Clicking a row selects that cell on the canvas, and the colored dots at the row's right edge mark cells carrying font/color/shadow overrides (more on those below).

![Display options](medias/tuto-template-display-options.png)

## Step 5: Position Your Cells

Now comes the fun part — arranging your data cells on the background.

### Drag and Drop

On the canvas (in **Edit** mode), simply **click and drag** any cell to move it to your desired position. The cell snaps into place when you release the mouse button.

### Resizing

Select a cell and use its **eight handles** (corners and edges) to resize it. By default cells **auto-size** to their text; resizing a cell turns auto-size off and gives it a fixed size. The **Layout** section in the sidebar has the **Auto-size** toggle if you want the cell to hug its text again.

### Anchors: keeping the layout stable

Numbers change width as they change value (9.9 → 10.1), and a growing cell can visibly shift your layout. The **Layout** section's **alignment anchors** control which point of the cell stays put: anchor a cell's **center** and it grows symmetrically in place; anchor its **right** edge and it grows leftward — ideal for right-aligned columns. Pick anchors that match your design and the overlay stays rock steady during playback.

![Layout section — anchors and auto-size](medias/tuto-template-layout-section.png)

### Using Alignment Guides

As you drag a cell, alignment guides appear automatically to help you line things up:

- **Cyan lines** appear when cell edges align with another cell's edges
- **Gold lines** appear when cell centers align horizontally or vertically

These guides make it easy to create clean, symmetrical layouts without measuring pixel positions.

### Using the Grid

For even more precision:

1. Enable **Snap to grid** in the strip above the canvas — cells will snap to grid intersections when dropped or resized
2. Adjust the grid spacing value to control how fine the grid is (smaller values = more precision)
3. Enable **Show grid** to display grid lines on the canvas for visual reference

![Positioning cells with grid and guides](medias/tuto-template-cell-positioning.png)

### Overlap Detection

If two cells overlap, they display a **red border** as a warning. While overlapping cells are allowed, they may make your overlay harder to read.

![Overlap Detection](medias/tuto-overlap-detection.png)

## Step 6: Customize Text Appearance

The **Text** section lets you control fonts, colors and shadows for your data cells. The **Editing:** selector at its top shows the current scope, and it works in two modes:

### Global Mode ("All cells")

When no cell is selected, any changes you make apply to **all cells** at once (except cells that carry their own override for that property):

1. **Font**: Choose a font family from the dropdown
2. **Size**: Set the text size (8–72pt)
3. **Style**: Toggle **Bold** and/or **Italic**
4. **Label color** and **Data color**: Labels (e.g. "DEPTH") and values have independent colors — click either swatch to open a color picker
5. **Label**: **Show label** displays or hides the text label above each value
6. **Shadow**: **Enable text shadow** and pick a style — **Offset** (crisp duplicate), **Blurred** (soft halo), or **Outline** (contour around each glyph) — plus the shadow color, size and opacity. An outline shadow is the single best readability trick for text over open water.

### Per-Cell Mode (Cell Selected)

Click a cell on the canvas (it gets a green border) or a row in the Cells list — the **Editing:** selector switches to that cell, and any changes now apply to **that cell only**:

1. Customize the font, size, style, colors, label, or shadow for just this cell
2. A **cyan dot** appears on cells with a custom font override
3. A **magenta dot** appears on cells with a custom color override
4. An **orange dot** appears on cells with a custom shadow override
5. Use the **↺** reset buttons to revert a property back to the global settings

Click the background (outside any cell) to deselect and return to global mode.

![Text settings with a cell selected](medias/tuto-template-text-settings.png)

This per-cell customization is powerful — for example, you could make the depth value larger and brighter than other readings to draw attention to it, or give only the headline cell a glowing blurred shadow.

### Bundled fonts

Unabara ships two open-licensed typefaces that are always available in the font dropdown, on every platform:

- **Orbitron** — a geometric sci-fi display face, used for labels and headline values in the bundled [HUD templates](bundled-hud-templates). Weights from Regular to Black are available.
- **Share Tech Mono** — a terminal-style monospace, ideal for data values: digits keep the same width as they change, so numbers don't wobble during playback. It only exists in one weight — don't enable **Bold** with it, or a synthesized (ugly) bold is used.

Templates that reference these families render identically on Linux, Windows, and macOS, so they're the safest choice for templates you plan to share.

### Template color scheme (optional)

The **Template** section has **Primary Color** and **Secondary Color** selectors. These don't affect the overlay itself — they define an optional color scheme saved with the template (`defaultPrimaryColor`/`defaultSecondaryColor`) that Unabara can apply to the dive profile graph when the template is loaded (see [Bundled HUD & Social Templates](bundled-hud-templates#matching-dive-profile)). Leave them "not set" (or press **×**) if you don't want your template to carry a scheme.

## Step 7: Adjust Background Opacity

Use the **Background Opacity** slider to control how transparent your background image appears:

- **100%** = Fully opaque — the background is shown at full intensity
- **0%** = Fully transparent — only the text data is visible, with no background at all

A value around 50–80% often works well: the background provides visual context and helps with readability, while still letting the underlying video show through.

## Step 8: Save Your Template

Once you're happy with your layout:

1. Click **Save Template** (in the sidebar's **Template** section)
2. In the save dialog, choose a filename for your template (e.g., `My_Custom_Overlay.utp`)
3. **Recommended**: Save it in your **Template Directory**. Templates saved here automatically appear in the Template dropdown for easy access.
4. Your template directory is configured in the **Settings** tab (Templates → Template directory)

![Save template dialog](medias/tuto-template-save-dialog.png)

Your template is saved as a `.utp` file containing all cell positions, fonts, colors, visibility settings, and a reference to the background image.

## Step 9: Verify and Use Your Template

After saving:

1. Your new template appears in the **Template** dropdown at the top of the editor
2. Select it anytime to reload your layout
3. Unabara remembers the last-used template across sessions, so your template will be loaded automatically next time you start the application

![Template in dropdown](medias/tuto-template-in-dropdown.png)

## Tips

- **Start from a bundled template** if you'd rather modify an existing layout than build from scratch. Load one from the dropdown, tweak it, and save under a new name.
- **Higher resolution = sharper exports**. The export resolution matches your background image, so use a larger image if you need crisp output.
- **Share templates** with other divers by sending them your `.utp` file along with the background image. They'll need to update the background image path after loading.
- **Background image moved?** If you relocate your background image file, use **Change...** to update the path in the template.
- **Start over** by clicking **Reset Layout** — this recreates default cell positions without changing your background image.

## Template File Format (Advanced)

Under the hood, `.utp` files are standard JSON. Here's a simplified view of the structure:

```json
{
  "version": "1.2",
  "templateName": "My Custom Overlay",
  "backgroundImage": "/path/to/background.png",
  "backgroundOpacity": 0.8,
  "defaultFont": {
    "family": "Share Tech Mono",
    "pointSize": 12,
    "bold": false,
    "italic": false
  },
  "defaultLabelColor": "#ff3182bc",
  "defaultValueColor": "#ffffffff",
  "defaultPrimaryColor": "#ffffb300",
  "defaultSecondaryColor": "#ffffffff",
  "cells": [
    {
      "cellId": "depth",
      "cellType": "Depth",
      "position": { "x": 0.1, "y": 0.3 },
      "hAlign": "center",
      "vAlign": "middle",
      "visible": true
    }
  ]
}
```

Colors use the `#AARRGGBB` form. Labels and data values have independent default colors (`defaultLabelColor` / `defaultValueColor`; older templates with a single `defaultTextColor` still load). `defaultPrimaryColor` / `defaultSecondaryColor` are the optional [profile color scheme](bundled-hud-templates#matching-dive-profile) — omit them if the template shouldn't carry one. Since format 1.2, each cell can carry alignment anchors (`hAlign`: left/center/right, `vAlign`: top/middle/bottom — the point of the cell its position refers to) and a stored size; templates saved by older versions (1.0/1.1) load transparently and are upgraded on save. Templates also store default text-shadow settings (`defaultShadowEnabled`, `defaultShadowType`, `defaultShadowColor`, `defaultShadowSize`, `defaultShadowOpacity`) and, per cell, optional font/color/shadow overrides — the easiest way to see the full structure is to save a template from the app and open it in a text editor.

Cell positions use **normalized coordinates** (0.0 to 1.0), where (0.0, 0.0) is the top-left corner and (1.0, 1.0) is the bottom-right corner — positions adapt to any background resolution. **Font sizes do not scale**, however: a point size renders at the same pixel height regardless of the background's resolution, so a template's font sizes are tuned to the background it was designed for. If you swap in a much larger or smaller background, expect to adjust the font sizes too.

For full details on the template file format, see the [Template Files section](user-manual#file-formats) in the User Manual.
