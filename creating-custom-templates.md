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

## Step 2: Open the Overlay Editor

1. Launch Unabara and import a dive log if you haven't already
2. Click the **Overlay Editor** button in the toolbar

The editor panel opens on the right side of the window, with an interactive preview at the top showing the current overlay layout.

![Overlay Editor panel](medias/tuto-template-editor-panel.png)

## Step 3: Set the Background Image

1. In the editor panel, find the **Template Management** section
2. Locate the **Background Image** row — it shows the filename of the current background
3. Click **Change...**
4. Navigate to your prepared background image and select it
5. The interactive preview updates immediately to display your image

![Changing the background image](medias/tuto-template-background-change.png)

The template resolution now matches your image dimensions. All cell positions will be relative to this new background.

## Step 4: Choose Which Data to Display

Under **Display Options**, check the boxes for the data you want in your overlay:

- **Show Depth** — Current depth
- **Show Temperature** — Water temperature
- **Show Time** — Elapsed dive time
- **Show No Decompression Limit** — NDL countdown (switches to TTS during decompression)
- **Show Tank Pressure** — Tank pressure readings (supports multiple tanks)

For **CCR (rebreather) dives**, expand the **CCR Settings** section:

- **Show Cell 1/2/3 PO2** — Individual oxygen cell partial pressures
- **Show Composite PO2** — Averaged composite PO2 value

Each checked option adds a data cell to the interactive preview. Uncheck any data you don't need — fewer cells mean a cleaner overlay.

![Display options](medias/tuto-template-display-options.png)

## Step 5: Position Your Cells

Now comes the fun part — arranging your data cells on the background.

### Drag and Drop

In the interactive preview, simply **click and drag** any cell to move it to your desired position. The cell snaps into place when you release the mouse button.

### Using Alignment Guides

As you drag a cell, alignment guides appear automatically to help you line things up:

- **Cyan lines** appear when cell edges align with another cell's edges
- **Gold lines** appear when cell centers align horizontally or vertically

These guides make it easy to create clean, symmetrical layouts without measuring pixel positions.

### Using the Grid

For even more precision:

1. Enable **Snap to Grid** — cells will snap to grid intersections when dropped
2. Adjust the **Grid Spacing** value to control how fine the grid is (smaller values = more precision)
3. Enable **Show Grid** to display grid lines in the preview for visual reference

![Positioning cells with grid and guides](medias/tuto-template-cell-positioning.png)

### Overlap Detection

If two cells overlap, they display a **red border** as a warning. While overlapping cells are allowed, they may make your overlay harder to read.

![Overlap Detection](medias/tuto-overlap-detection.png)

## Step 6: Customize Text Appearance

The **Text Settings** section lets you control fonts and colors for your data cells. It works in two modes:

### Global Mode (No Cell Selected)

When no cell is selected in the preview, any changes you make apply to **all cells** at once:

1. **Font**: Choose a font family from the dropdown
2. **Size**: Set the text size (8–72pt)
3. **Style**: Toggle **Bold** and/or **Italic**
4. **Color**: Click the color swatch to open a color picker and choose your text color

### Per-Cell Mode (Cell Selected)

Click a cell in the preview to select it (it gets a green border). The section header changes to **"Text Settings - Cell: [name]"**, and any changes now apply to **that cell only**:

1. Customize the font, size, style, or color for just this cell
2. A **cyan dot** appears on cells with a custom font override
3. A **magenta dot** appears on cells with a custom color override
4. Use **Reset Font** or **Reset Color** to revert a cell back to the global settings

Click the background (outside any cell) to deselect and return to global mode.

![Text settings with a cell selected](medias/tuto-template-text-settings.png)

This per-cell customization is powerful — for example, you could make the depth value larger and brighter than other readings to draw attention to it.

## Step 7: Adjust Background Opacity

Use the **Background Opacity** slider to control how transparent your background image appears:

- **100%** = Fully opaque — the background is shown at full intensity
- **0%** = Fully transparent — only the text data is visible, with no background at all

A value around 50–80% often works well: the background provides visual context and helps with readability, while still letting the underlying video show through.

## Step 8: Save Your Template

Once you're happy with your layout:

1. Click **Save Template**
2. In the save dialog, choose a filename for your template (e.g., `My_Custom_Overlay.utp`)
3. **Recommended**: Save it in your **Template Directory** — this is the folder shown in the editor panel. Templates saved here automatically appear in the Template dropdown for easy access.
4. To change your template directory, click **Browse...** next to the template directory path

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
  "version": "1.0",
  "templateName": "My Custom Overlay",
  "backgroundImage": "/path/to/background.png",
  "backgroundOpacity": 0.8,
  "defaultFont": {
    "family": "Sans Serif",
    "pointSize": 12,
    "bold": false,
    "italic": false
  },
  "defaultTextColor": "#ffffffff",
  "cells": [
    {
      "cellId": "depth",
      "cellType": "Depth",
      "position": { "x": 0.1, "y": 0.3 },
      "visible": true
    }
  ]
}
```

Cell positions use **normalized coordinates** (0.0 to 1.0), where (0.0, 0.0) is the top-left corner and (1.0, 1.0) is the bottom-right corner. This means templates scale correctly regardless of background image resolution.

For full details on the template file format, see the [Template Files section](user-manual#file-formats) in the User Manual.
