# Unabara Quick Start Guide

## Overview

Unabara is a powerful tool for creating dive computer-style telemetry overlays for your scuba diving videos. It extracts data from Subsurface (XML/SSRF) and UDDF dive logs, displays this information on a timeline, and generates transparent overlay images that can be composited with your diving footage.

![Unabara main interface](medias/main-interface-screenshot.png)

## Installation

1. Download the appropriate installation package for your operating system:
   - **Windows**: Download the `.zip` archive, extract it, and run `unabara.exe`
   - **macOS**: Download the `.dmg` file, open it, and drag the Unabara app to your Applications folder
   - **Linux**: Install the Flatpak package or build from source following the instructions in the [README](https://github.com/arnauddupuis/unabara/blob/main/README.md)

## Basic Workflow

Getting started with Unabara is quick and easy. Just follow these simple steps:

### 1. Import a Dive Log

1. Click the **Import** button in the toolbar
2. Select **Import Dive Log** from the dropdown menu
3. Navigate to your dive log file (Subsurface `.xml` / `.ssrf`, or UDDF `.uddf` format)
4. Select the file and click **Open**

![Import dive log](medias/import-screenshot.png)

### 2. Explore the Dive Data

After importing, you'll see:
- A **timeline** showing your dive profile at the bottom of the screen
- A **preview** of the overlay in the main area

The main area is organized into three tabs: **Dive Computer Overlay** (the telemetry overlay),
**Dive Profile** (a depth-over-time profile graphic), and **Video Preview** (play and sync your
footage). The timeline at the bottom is shared across all tabs.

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
6. Customize fonts and colors in the **Text Settings** section, and toggle **Show label** to display or
   hide the text label (e.g. "DEPTH") above each value — globally, or per selected cell
7. Made a mistake? Use **Undo/Redo** (Ctrl+Z / Ctrl+Y, or the **Edit** menu in the toolbar) to step back
   and forward through your changes
8. Optionally save your layout as a template using **Save Template** (see the [Creating Custom Templates](creating-custom-templates) tutorial for a detailed walkthrough)

![Overlay Editor](medias/settings-screenshot.png)

### 4. Generate a Dive Profile (optional)

Switch to the **Dive Profile** tab to generate a depth-over-time profile graphic that can be composited
alongside (or instead of) the dive computer overlay.

1. Click the **Dive Profile** tab in the main area
2. Open the **Overlay Editor** to access the profile's appearance settings (depth curve, indicator,
   optional deco-zone shading, grid, and output dimensions)
3. The profile is exported the same way as the overlay — see below (the Export button reads **Export
   Profile** while this tab is active)

![Dive Profile settings](medias/settings-dive-profile-screenshot.png)

### 5. Sync a Video (optional)

If you import a video, the **Video Preview** tab lets you align it with your dive graphically:

1. Import a video via **Import → Import Video**
2. Click the **Video Preview** tab and press **Play**
3. **Pause** when your dive computer is clearly visible in the footage
4. Drag the video band on the timeline (or use the **-1s** / **+1s** nudge buttons) until the overlay's
   data matches your computer's display — the red timeline cursor follows the video as you go
5. Optionally **Save** a camera profile so future dives shot with the same camera sync automatically

![Video Preview and sync](medias/video-import-screenshot.png)

### 6. Export Overlays

1. Select the tab you want to export (**Dive Computer Overlay** or **Dive Profile**) — the Export button
   targets the active tab (**Export Overlay** / **Export Profile**)
2. Click the **Export** button in the toolbar
3. Choose the export format:
   - **Images**: Export as a PNG image sequence with transparency
   - **Video**: Export directly to a video file (requires FFmpeg)
4. Select the export range (full dive, visible range, or video duration)
5. Set the frame rate and quality options
6. Click **Export**

**Video import:**

![Export dialog](medias/export-screenshot.png)

**Video Preview & synchronization:**

![Video Preview](medias/video-preview-screenshot.png)

### 7. Use the Overlays in Your Video Editor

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
- Toggle **Show label** off for a cleaner, value-only overlay — globally or per cell
- Don't be afraid to experiment: **Undo/Redo** (Ctrl+Z / Ctrl+Y) lets you revert any editor change
- For CCR dives, enable the PO2 cell displays under CCR Settings
- Use the **Video Preview** tab for the easiest, fully graphical video sync — the red cursor follows the video so you just line it up with your dive computer
- Save a **camera profile** once per camera and future dives shot on it will sync automatically
- If you use multiple dive computers with the same camera (e.g., a Petrel for your CCR dive and a Perdix for OC), add the dive computer name to the **camera profile** (as the time drift with the camera will probably be different from one computer to the other)

## Next Steps

For more detailed information on all of Unabara's features, please refer to the [Unabara User Manual](user-manual).

## Getting Help

If you encounter any issues or have questions, please:
- Check the [Frequently Asked Questions](FAQ.md)
- Visit the [GitHub repository](https://github.com/arnauddupuis/unabara)
- Submit an issue on GitHub if you encounter a bug
