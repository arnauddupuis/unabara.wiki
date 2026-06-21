# Unabara Quick Start Guide

## Overview

Unabara is a powerful tool for creating dive computer-style telemetry overlays for your scuba diving videos. It extracts data from Subsurface dive logs, displays this information on a timeline, and generates transparent overlay images that can be composited with your diving footage.

![Unabara main interface](medias/main-interface-screenshot.png)

## Installation

1. Download the appropriate installation package for your operating system:
   - **Windows**: Download the `.zip` archive, extract it, and run `unabara.exe`
   - **macOS**: Download the `.dmg` file, open it, and drag the Unabara app to your Applications folder
   - **Linux**: Install the Flatpak package or build from source following the instructions in the README

## Basic Workflow

Getting started with Unabara is quick and easy. Just follow these simple steps:

### 1. Import a Dive Log

1. Click the **Import** button in the toolbar
2. Select **Import Dive Log** from the dropdown menu
3. Navigate to your Subsurface dive log file (`.xml` or `.ssrf` format)
4. Select the file and click **Open**

![Import dive log](medias/import-screenshot.png)

### 2. Explore the Dive Data

After importing, you'll see:
- A **timeline** showing your dive profile at the bottom of the screen
- A **preview** of the overlay in the main area

You can:
- **Zoom** in/out of the timeline using the zoom buttons or mouse wheel
- **Pan** left/right by clicking and dragging the timeline
- **Select different points** in the dive by clicking on the timeline

### 3. Customize the Overlay

1. Click the **Overlay Editor** button in the toolbar to open the editor panel
2. The editor appears on the right side of the window with an **interactive preview** at the top showing your overlay cells on the template background
3. Choose a template from the **Template** dropdown, or load a custom template using the **Load Template** button
4. Toggle which data elements to display using the checkboxes under **Display Options** and **CCR Settings**:
   - Depth, Temperature, Time, NDL, Tank Pressure
   - CCR Cell 1/2/3 PO2, Composite PO2 (for rebreather dives)
5. **Drag and drop** cells in the interactive preview to reposition them
6. Customize fonts and colors in the **Text Settings** section
7. Optionally save your layout as a template using **Save Template** (see the [Creating Custom Templates](creating-custom-templates) tutorial for a detailed walkthrough)

![Overlay Editor](medias/overlay-editor-screenshot.png)

### 4. Export Overlays

1. Click the **Export** button in the toolbar
2. Choose the export format:
   - **Images**: Export as a PNG image sequence with transparency
   - **Video**: Export directly to a video file (requires FFmpeg)
3. Select the export range (full dive, visible range, or video duration)
4. Set the frame rate and quality options
5. Click **Export**

![Export dialog](medias/export-screenshot.png)

### 5. Use the Overlays in Your Video Editor

1. Import the generated image sequence or video file into your video editing software
2. Align the overlay with your dive footage
3. Set the overlay track's blend mode to "Normal" or "Screen" to preserve transparency

## Pro Tips

- Use the bundled templates as a starting point and customize them to match your dive computer
- Higher frame rates (e.g., 30fps) produce smoother overlays but generate more files
- The timeline shows you the maximum depth, which helps with synchronizing your footage
- You can export only a specific range if you don't need the entire dive
- Enable **Snap to Grid** in the editor for precise cell alignment
- Use **per-cell font and color** customization to highlight important data (e.g., make depth stand out with a larger font)
- For CCR dives, enable the PO2 cell displays under CCR Settings

## Next Steps

For more detailed information on all of Unabara's features, please refer to the [Unabara User Manual](user-manual).

## Getting Help

If you encounter any issues or have questions, please:
- Check the [Frequently Asked Questions](FAQ.md)
- Visit the [GitHub repository](https://github.com/arnauddupuis/unabara)
- Submit an issue on GitHub if you encounter a bug
