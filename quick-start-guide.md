# Unabara Quick Start Guide

## Overview

Unabara is a powerful tool for creating dive computer-style telemetry overlays for your scuba diving videos. It extracts data from Subsurface (XML/SSRF), UDDF and FIT dive logs (Garmin and Suunto dive computers), displays this information on a timeline, and generates transparent overlay images that can be composited with your diving footage.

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
3. Navigate to your dive log file (Subsurface `.xml` / `.ssrf`, UDDF `.uddf`, or Garmin/Suunto `.fit` format)
4. Select the file and click **Open**

![Import dive log](medias/import-screenshot.png)

### 2. Explore the Dive Data

After importing, you'll see:
- A **timeline** showing your dive profile at the bottom of the screen
- A **preview** of the overlay in the main area

The main area is organized into four tabs: **Dive Computer Overlay** (the telemetry overlay),
**Dive Profile** (a depth-over-time profile graphic), **Video Preview** (play and sync your
footage), and **Settings** (units, template directory, export defaults, camera profiles). The
timeline at the bottom is shared across the first three tabs.

You can:
- **Zoom** in/out of the timeline using the zoom buttons or mouse wheel — the zoomed range is also what "Export only visible time range" exports
- **Pan** left/right by clicking and dragging the timeline
- **Select different points** in the dive by clicking on the timeline
- **Collapse** the timeline from the chevron in its header when you want more room

### 3. Customize the Overlay

The Dive Computer Overlay tab is one large canvas with an **Edit / Render** toggle at its top left, and an inspector sidebar of collapsible sections on the right.

1. Choose a template: open the sidebar's **Template** section and pick one from the **Template** dropdown (23 are bundled, from dive-computer faces to [HUD and social-media designs](bundled-hud-templates))
2. Toggle which data appears using the checkboxes in the **Cells** section — depth, temperature, dive time, gas, CNS, mean/max depth, NDL/TTS, deco stop depth and time, tank pressure, and CCR PO2 cells. Checking a cell the template doesn't have creates it at the center of the canvas.
3. In **Edit** mode, **drag** cells into place (snap-to-grid and alignment guides help) and **resize** them with the corner handles
4. Customize fonts, the **label** and **data** colors, and **text shadows** in the **Text** section — globally, or per selected cell
5. Switch to **Render** mode to see the exact pixels your export will produce
6. Made a mistake? Use **Undo/Redo** (Ctrl+Z / Ctrl+Y, or the **Edit** menu in the toolbar) to step back
   and forward through your changes
7. Optionally save your layout as a template using **Save Template** (see the [Creating Custom Templates](creating-custom-templates) tutorial for a detailed walkthrough)

![Overlay Editor](medias/settings-screenshot.png)

### 4. Generate a Dive Profile (optional)

Switch to the **Dive Profile** tab to generate a depth-over-time profile graphic that can be composited
alongside (or instead of) the dive computer overlay.

1. Click the **Dive Profile** tab in the main area
2. The sidebar on the right holds the profile's appearance settings (depth curve color and thickness,
   indicator, optional deco-zone shading, grid, and output dimensions) — or apply the overlay
   template's color scheme from the **Template Colors** section so the profile matches the overlay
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
4. Select the export range — full dive, visible range, or video duration (each option shows the exact
   times it covers)
5. Set the frame rate and quality options
6. Click **Export** — a toast confirms the result, with an **Open folder** shortcut

**Video import:**

![Export dialog](medias/export-screenshot.png)

**Video Preview & synchronization:**

![Video Preview](medias/video-preview-screenshot.png)

### 7. Use the Overlays in Your Video Editor

1. Import the generated image sequence or video file into your video editing software
2. Align the overlay with your dive footage
3. Set the overlay track's blend mode to "Normal" or "Screen" to preserve transparency

## Pro Tips

- Use the bundled templates as a starting point and customize them to match your dive computer — for vertical video (Shorts/TikTok/Reels), start from the [Social templates](bundled-hud-templates)
- Higher frame rates (e.g., 30fps) produce smoother overlays but generate more files
- The timeline shows you the maximum depth, which helps with synchronizing your footage
- You can export only a specific range if you don't need the entire dive — zoom the timeline and pick "visible range"
- Enable **Snap to grid** above the canvas for precise cell alignment
- Use **per-cell font, color and shadow** customization to highlight important data (e.g., make depth stand out with a larger font)
- A **text shadow** (especially the outline style) keeps values readable over bright or busy water
- Toggle **Show label** off for a cleaner, value-only overlay — globally or per cell
- Don't be afraid to experiment: **Undo/Redo** (Ctrl+Z / Ctrl+Y) lets you revert any editor change
- For CCR dives, enable the PO2 cells in the **Cells** section (under CCR)
- Use the **Video Preview** tab for the easiest, fully graphical video sync — the red cursor follows the video so you just line it up with your dive computer
- Save a **camera profile** once per camera and future dives shot on it will sync automatically (manage saved profiles in the **Settings** tab)
- If you use multiple dive computers with the same camera (e.g., a Petrel for your CCR dive and a Perdix for OC), add the dive computer name to the **camera profile** (as the time drift with the camera will probably be different from one computer to the other)

## Next Steps

For more detailed information on all of Unabara's features, please refer to the [Unabara User Manual](user-manual).

## Getting Help

If you encounter any issues or have questions, please:
- Check the [Troubleshooting section](user-manual#troubleshooting) of the User Manual
- Visit the [GitHub repository](https://github.com/arnauddupuis/unabara)
- Submit an issue on GitHub if you encounter a bug
