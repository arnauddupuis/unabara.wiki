# Unabara User Manual

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [User Interface](#user-interface)
4. [Importing Dive Data](#importing-dive-data)
5. [Working with the Timeline](#working-with-the-timeline)
6. [Video Integration](#video-integration)
7. [Overlay Customization](#overlay-customization)
8. [Dive Profile](#dive-profile)
9. [Exporting Overlays](#exporting-overlays)
10. [Advanced Features](#advanced-features)
11. [Troubleshooting](#troubleshooting)
12. [Appendix](#appendix)

## Introduction

Unabara is a specialized tool designed for scuba divers and underwater videographers who want to add professional telemetry overlays to their diving footage. Named after the Japanese word for "the ocean" (海原), Unabara extracts data from Subsurface and UDDF dive logs and generates customizable, transparent overlays that display important dive metrics like depth, temperature, time, NDL, tank pressure, and CCR PO2 values.

### Key Features

- Import dive data from Subsurface XML/SSRF and UDDF log files
- Interactive timeline for navigating dive profiles
- Video import with a fully graphical sync workflow (the timeline cursor follows the video)
- Per-camera sync profiles that remember a camera's clock offset for future dives
- Dive Profile graphic — a customizable depth-over-time curve, exportable as its own overlay
- Drag-and-drop overlay editor with cell-based layout
- Per-cell font and color customization, with optional (per-cell or global) data labels
- Undo/redo for template-editor changes (Ctrl+Z / Ctrl+Y)
- Template system with bundled and user-created templates (`.utp` format)
- CCR (rebreather) support with PO2 cell displays
- Image sequence export with transparency
- Video export with FFmpeg integration (H.264, ProRes, VP9, HEVC)
- Multi-tank support with gas switching visualization
- Metric and Imperial unit support

![Unabara main interface](medias/main-interface-screenshot.png)

## Installation

### System Requirements

- **Operating Systems**: Windows 10/11, macOS 10.14+, or Linux
- **Processor**: Multi-core processor, 2GHz or higher recommended
- **Memory**: 4GB RAM minimum, 8GB recommended
- **Graphics**: OpenGL 3.3 compatible graphics adapter
- **Disk Space**: 200MB for installation plus space for exported overlays
- **Optional**: FFmpeg (required for direct video export)

### Installation Instructions

#### Windows

1. Download the latest Windows zip archive from the [releases page](https://github.com/arnauddupuis/unabara/releases)
2. Extract the archive and run `unabara.exe`
3. Optional: Install FFmpeg to enable direct video export

#### macOS

1. Download the latest macOS DMG file from the [releases page](https://github.com/arnauddupuis/unabara/releases)
2. Open the DMG file
3. Drag the Unabara icon to the Applications folder
4. Optional: Install FFmpeg to enable direct video export
   ```
   brew install ffmpeg
   ```

#### Linux

**Flatpak (Recommended)**

1. Make sure Flatpak is installed on your system
2. Download the Flatpak file from the [releases page](https://github.com/arnauddupuis/unabara/releases)
3. Install using:
   ```
   flatpak install unabara-linux-x.x.x.flatpak
   ```

**From Source**

See the [README.md](https://github.com/arnauddupuis/unabara/README.md) file for detailed build instructions.

## User Interface

Unabara's interface is designed to be intuitive while providing powerful functionality. This section describes the main components of the user interface.

### Main Application Window

The application window is divided into several key areas:

1. **Toolbar** - Contains the main action buttons:
   - **Import** (dropdown menu): Import Dive Log, Import Video
   - **Export**: Opens the export dialog for the active tab. The label and target change with the tab —
     **Export Overlay** on the Dive Computer Overlay tab, **Export Profile** on the Dive Profile tab
     (disabled on the Video Preview tab)
   - **Overlay Editor**: Toggle button to show/hide the editor panel
   - **Edit** (dropdown menu): **Undo** and **Redo** for template-editor changes (also available via
     Ctrl+Z / Ctrl+Y)
   - Active dive name displayed in the center

2. **Content Tabs** - The main area is organized into three tabs, all sharing the same timeline below:
   - **Dive Computer Overlay** - The cell-based telemetry overlay (depth, temperature, pressure, etc.)
   - **Dive Profile** - A customizable depth-over-time profile graphic (see [Dive Profile](#dive-profile))
   - **Video Preview** - Play your imported footage and sync it with the dive (see [Video Integration](#video-integration))

3. **Main Preview Area** (left) - Displays the C++ rendered preview of the active tab's overlay at full template resolution, scaled to fit the panel

4. **Overlay Editor Panel** (right, when open) - Contains the interactive preview, template management, text settings, display options, and all customization controls for the active tab (the dive computer overlay or the dive profile)

5. **Timeline** (bottom) - Shows the dive profile and allows navigation through the dive
   - Depth profile graph
   - Current time indicator
   - Video duration indicator (when a video is imported)
   - Zoom and navigation controls
   - Video offset adjustment

## Importing Dive Data

Unabara works with dive log files exported from Subsurface (a popular open-source dive log application) as well as the open UDDF interchange format supported by many dive computers and applications.

### Supported Formats

- Subsurface XML (.xml)
- Subsurface SSRF (.ssrf)
- UDDF (.uddf)

### Import Process

1. Click the **Import** button in the toolbar
2. Select **Import Dive Log** from the dropdown menu
3. Navigate to your dive log file
4. Select the file and click **Open**

![Import dive log dialog](medias/import-screenshot.png)

### Handling Multiple Dives

If your log file contains multiple dives, Unabara will automatically import the most recent one. To work with a specific dive:

1. Import the dive log containing multiple dives
2. Use the dive selector dropdown (if available) to switch between dives

### Data Import Details

Unabara extracts the following information from dive logs:

- Dive profile (depth over time)
- Temperature readings
- NDL (No Decompression Limit) values
- TTS (Time To Surface) for decompression dives
- Tank pressure readings
- Gas mixtures (air, nitrox, trimix)
- Gas switches during the dive
- Decompression ceiling information
- CCR oxygen cell PO2 readings (Cell 1, Cell 2, Cell 3, and Composite)
- Dive location and date/time

## Working with the Timeline

The timeline is where you navigate through your dive data and synchronize video footage with telemetry.

![Timeline component](medias/timeline-screenshot.png)

### Timeline Controls

The toolbar above the timeline provides:

- **First / Last** - Jump to the beginning or end of the dive
- **Previous / Next** - Step through the dive frame by frame
- **Zoom In / Out** - Adjust the timeline scale
- **Reset Zoom** - Return to the default view showing the entire dive
- **Current Time** display - Shows the currently selected time point
- **Video Offset** spinbox - Adjust the video synchronization offset in seconds (visible when a video is imported)

### Timeline Elements

- **Depth Profile** - Blue graph showing depth changes during the dive
- **Video Duration** - Orange rectangle showing the imported video's duration (if any)
- **Current Time Indicator** - Red vertical line showing the currently selected time point
- **Time Markers** - Regular interval time markers along the bottom
- **Depth Markers** - Depth measurements along the left side

### Interacting with the Timeline

- **Click** anywhere on the timeline to jump to that time point
- **Drag** the video rectangle to adjust video sync timing
- **Hover** over the depth profile to see detailed information at that point
- Use the **mouse wheel** to zoom in/out

## Video Integration

Unabara allows you to import video footage and synchronize it with your dive data.

### Importing Video

1. Click the **Import** button in the toolbar
2. Select **Import Video** from the dropdown menu (only available after importing a dive log)
3. Navigate to your video file (MP4, MOV, AVI formats supported)
4. Select the file and click **Open**

### Synchronizing Video with Dive Data

After importing video footage, you'll see an orange rectangle on the timeline representing the video duration. To synchronize:

1. Drag the orange video rectangle to align with the correct position in the dive timeline
2. Fine-tune the position using the **Video Offset** spinbox in the timeline toolbar
3. Preview the alignment by clicking through the timeline to see if depth data matches the video contents

### Video Preview Tab (Graphical Sync)

The **Video Preview** tab provides an easier, fully graphical way to synchronize your footage. Instead of guessing an offset, you line the video up visually against your dive computer.

![Video Preview and sync](medias/video-import-screenshot.png)

**Player controls:**

- **Play / Pause** - Start and stop playback
- **Seek slider** - Scrub through the video; the current and total time are shown as MM:SS
- **Dive Computer / Profile** toggles - Choose which overlay is drawn on top of the video while you preview

As the video plays, the **red timeline cursor follows the current video frame's dive time**, so the timeline and the video stay in lock-step.

**To synchronize:**

1. **Pause** when your dive computer is clearly visible in the footage
2. Drag the video band on the timeline, or use the **-1s** / **+1s** nudge buttons, until the overlay's data matches the values shown on your computer
3. For fine or known values, type directly into the **Dive time at this frame:** field (format `MM:SS`, e.g. `12:15`) — Unabara recomputes the offset so that the current frame maps to that dive time

The on-screen instructions summarize this: *"Pause when your dive computer is clearly visible, then drag the video band on the timeline (or nudge below) until the overlay's data matches the display on your computer. The red cursor follows the video."*

### Camera Sync Profiles

Camera and dive-computer clocks are rarely in sync, but a given camera's offset is consistent. Once you've aligned a video, you can save that relationship and reuse it:

- **Save Camera Profile** - Give the camera a name (e.g. "GoPro Hero 12") and Unabara stores its clock offset. This is available when the video's creation time could be read from the file.
- **Apply Saved Camera Profile** - For a new video from a saved camera, pick its profile to get a **suggested offset** automatically, then apply it. Future dives shot with the same camera sync with little or no manual adjustment.

> Camera profiles rely on the video file's creation timestamp. If that metadata is missing, Unabara shows a notice and profiles cannot be saved or applied for that file — use the graphical sync above instead.

### Video Synchronization Tips

- Look for recognizable events in your dive profile, such as:
  - Initial descent
  - Major depth changes
  - Safety stops
  - Ascent
- Use a reference point that's clearly visible in the video (e.g., reaching maximum depth)
- If needed, trim your video in a separate editor before importing for easier synchronization

## Overlay Customization

Unabara provides a comprehensive overlay editor that lets you customize every aspect of your telemetry overlay using a cell-based, drag-and-drop interface.

### Opening the Overlay Editor

Click the **Overlay Editor** button in the toolbar to toggle the editor panel on the right side of the window. The editor contains several sections described below.

### Interactive Preview

At the top of the editor panel is an interactive preview showing your overlay cells positioned on the template background image.

- **Click** a cell to select it (highlighted with a blue border)
- **Drag** a cell to reposition it on the template
- **Click** the background to deselect all cells
- The header shows whether you are editing all cells globally or a specific selected cell

When a cell is selected, the Text Settings below apply to that individual cell. When no cell is selected, settings apply globally to all cells.

### Template Management

Templates (`.utp` files) store the complete overlay layout including cell positions, fonts, colors, and background image.

- **Background Image**: Shows the current background image filename. Click **Change...** to select a different background image (PNG, JPG)
- **Template**: Dropdown to select from available templates (bundled + templates in the template directory)
- **Template Directory**: Path to the folder where user templates are stored. Click **Browse...** to change
- **Background Opacity**: Slider (0-100%) to control the transparency of the background image
- **Save Template**: Save the current layout as a `.utp` file
- **Load Template**: Load a template from a `.utp` file
- **Reset Layout**: Reset all cells to their default positions

#### Bundled Templates

Unabara ships with several built-in templates:

- **OC Rec NoTanks Ocean** - Open circuit recreational diving, clean ocean-themed background without tank display
- **OC Tek All Data AllTanks** - Open circuit technical diving with all data elements and multi-tank display
- **CCR Tek Rugged** - Closed circuit rebreather technical diving with PO2 displays

#### Creating Your Own Templates

For a detailed step-by-step walkthrough, see the [Creating Custom Templates](creating-custom-templates) tutorial. Here's a quick summary:

1. Start with a bundled template or reset the layout
2. Optionally change the background image to your own design
3. Drag cells to your desired positions in the interactive preview
4. Customize fonts and colors as needed
5. Toggle which data elements to show/hide
6. Click **Save Template** and choose a location (ideally your template directory)

### Grid and Snap Settings

- **Snap to Grid**: When enabled, cells snap to grid positions when dragged
- **Grid Spacing**: Adjust the grid size (5-100 pixels)
- **Show Grid**: Toggle grid line visibility in the interactive preview

### Text Settings

Customize the appearance of text displayed in overlay cells.

- **Font**: Select from available system fonts using the dropdown
- **Reset Font** (per-cell): When a cell is selected and has a custom font, click to reset it to the global font
- **Font Size**: Adjust text size (8-72pt) using the spinbox
- **Color**: Click the color swatch to open a color picker
- **Reset Color** (per-cell): When a cell is selected and has a custom color, click to reset it to the global color
- **Show label**: Toggle whether the text label (e.g. "DEPTH", "TEMPERATURE", "TIME") is drawn above each data value. Use the **↺** button next to it to reset a selected cell's label setting back to the global value.

**Per-cell vs. Global settings**: When no cell is selected, font, color, and label changes apply to all cells globally. When a specific cell is selected, changes apply only to that cell, creating a per-cell override. Per-cell overrides can be reset back to the global setting using the reset buttons.

### Display Options

Toggle the visibility of telemetry data elements:

- **Show Depth** - Current depth
- **Show Temperature** - Water temperature
- **Show Time** - Elapsed dive time
- **Show No Decompression Limit** - NDL countdown (switches to TTS when in decompression)
- **Show Tank Pressure** - Pressure readings for all tanks

### CCR Settings

For closed-circuit rebreather dives, toggle individual PO2 displays:

- **Show Cell 1 PO2** - Oxygen cell 1 partial pressure
- **Show Cell 2 PO2** - Oxygen cell 2 partial pressure
- **Show Cell 3 PO2** - Oxygen cell 3 partial pressure
- **Show Composite PO2** - Averaged/composite partial pressure

### Units

Select between measurement systems:

- **Metric** - Depth in meters (m), temperature in Celsius (°C), pressure in bar
- **Imperial** - Depth in feet (ft), temperature in Fahrenheit (°F), pressure in psi

### Preview Behavior

The application has two preview areas that render overlays:

- **Main Preview** (left panel): Renders the overlay at full template resolution using the C++ engine, then scales it down to fit the panel. This represents exactly what the exported overlay will look like.
- **Interactive Preview** (editor panel): Renders at panel size with draggable cells. Text is scaled proportionally to match the main preview appearance.

The two previews may look slightly different due to panel size differences. This is expected — the exported overlay will match the template resolution exactly.

## Dive Profile

In addition to the dive computer overlay, Unabara can generate a **Dive Profile** graphic: a depth-over-time curve showing how the dive unfolded, with a position indicator that moves along the curve to mark the current point in time. It can be composited alongside (or instead of) the telemetry overlay.

Switch to the **Dive Profile** tab in the main area to view it. With the **Overlay Editor** open, the profile's appearance settings are available, grouped as follows:

![Dive Profile settings](medias/settings-dive-profile-screenshot.png)

### Background

- **Color** - Background fill color (color picker)
- **Opacity** - Background transparency (0-100%)

### Depth Curve

- **Color** - Color of the depth-over-time line

### Deco Zone

Optional shading that highlights decompression portions of the dive.

- **Color** - Deco-zone shading color
- **Opacity** - Deco-zone shading transparency (0-100%)

### Indicator

The marker that tracks the current position on the curve.

- **Color** - Indicator color
- **Mode** - **Static** (a fixed dot) or **Pulsing** (an animated dot)
- **Radius (px)** - Indicator size (1-64 px)
- **Pulse period (ms)** - Animation speed when Mode is set to Pulsing (200-10000 ms)

### Output Resolution

- **Width (px)** - Output width (default 1920)
- **Height (px)** - Output height (default 400)

### Grid

An optional reference grid behind the curve.

- **Enable grid** - Show or hide the grid (enables the controls below)
- **Depth interval** - Spacing of depth grid lines (in m or ft, per the selected unit system)
- **Time interval** - Spacing of time grid lines (in seconds)
- **Color** - Grid line color
- **Opacity** - Grid transparency (0-100%)
- **Line width (px)** - Grid line thickness (1-8 px)
- **Show axis labels** - Show or hide the depth/time labels along the axes

### Exporting the Dive Profile

With the **Dive Profile** tab active, the toolbar Export button reads **Export Profile** and exports the profile graphic — as an image sequence or a video — using the same dialog and ranges as the overlay export (see [Exporting Overlays](#exporting-overlays)).

![Export Dive Profile](medias/export-dive-profile-screenshot.png)

## Exporting Overlays

Unabara offers two ways to export your dive telemetry overlays. The export always targets the **active tab** — the dive computer overlay (**Export Overlay**) or the dive profile (**Export Profile**) — so switch to the tab you want before exporting.

### Image Sequence Export

Creates individual transparent PNG images for each time point:

1. Click the **Export** button in the toolbar
2. Select the **Images** tab
3. Choose the export range:
   - **Full dive** - Export the entire dive profile
   - **Visible range** - Export only the portion visible in the timeline
   - **Video range** - Export only the portion covered by the imported video
4. Set the **frame rate** (e.g., 10fps, 24fps, 30fps)
5. Optionally adjust **frame skip** and **JPEG quality** settings
6. Click **Export**

![Export dialog](medias/export-screenshot.png)

The exported images will be saved to a folder named with the dive date and location.

### Video Export (requires FFmpeg)

If FFmpeg is installed, you can export directly to a video file:

1. Click the **Export** button in the toolbar
2. Select the **Video** tab
3. Choose the export range
4. Set the video options:
   - **Frame rate** - 1 to 60 frames per second (default: 30)
   - **Codec**:
     - **H.264** - Most compatible format, no transparency support
     - **ProRes 4444** - High quality with transparency (alpha channel)
     - **VP9** - Compact format with transparency, recommended for web
     - **HEVC (H.265)** - Better compression than H.264, no transparency support
   - **Quality** - Bitrate slider (1-20 Mbps)
   - **Match video resolution** - Option to match the dimensions of an imported video
5. The estimated file size is displayed based on your settings
6. Click **Export**

**Note**: Only ProRes and VP9 codecs support transparency (alpha channel). H.264 and HEVC will render with an opaque background.

### Using Exported Overlays

#### In Video Editing Software

1. Import the image sequence or video file into your video editing software
2. Place the overlay track above your video footage
3. Set the overlay track's blend mode to "Normal" (with alpha channel) or "Screen"
4. Ensure the overlay frame rate matches your video's frame rate
5. Align the overlay with your footage (the first overlay frame should align with the first frame of your synchronized video)

#### Popular Video Editors

- **Adobe Premiere Pro**: Import as an Image Sequence, ensure "Alpha Channel" is selected
- **Final Cut Pro**: Import as an Image Sequence
- **DaVinci Resolve**: Import as an Image Sequence, set "Alpha Channel" to "Premultiplied"
- **Kdenlive**: Import as an Image Sequence

## Advanced Features

### Undo/Redo

The template editor keeps a full edit history. Use **Undo** and **Redo** from the toolbar's **Edit** menu, or the keyboard shortcuts **Ctrl+Z** / **Ctrl+Y** (⌘Z / ⌘⇧Z on macOS), to step back and forward through your changes. Undo covers template-editor edits — cell positions, fonts, colors, sizes, label and visibility toggles, and background/opacity changes. Loading a different template or switching dives starts a fresh history.

### Camera Sync Profiles

Unabara can remember a camera's clock offset so videos from the same camera sync automatically. After aligning a video on the **Video Preview** tab, use **Save Camera Profile** to name and store the offset; for later videos, **Apply Saved Camera Profile** suggests the matching offset. See [Video Integration](#video-integration) for details.

### Multi-Tank Support

Unabara can display pressure and gas information for multiple tanks used during a dive:

- Each tank is displayed with its gas mixture (Air, Nitrox, Trimix)
- Gas switches are tracked and displayed correctly
- Pressure interpolation provides continuous readings between sample points

### CCR (Rebreather) Support

For closed-circuit rebreather dives, Unabara displays oxygen cell PO2 readings:

- **Individual cell readings**: Display PO2 values for each of the three oxygen cells independently
- **Composite PO2**: Display the averaged/composite PO2 value
- Each PO2 display can be toggled on/off independently in the CCR Settings section
- PO2 cells can be positioned and styled just like any other data cell

### Alignment Guides

When dragging cells in the interactive preview, alignment guides appear to help you:

- **Center alignment**: Guides show when a cell's center aligns with another cell's center (horizontal or vertical)
- **Edge alignment**: Guides show when cell edges align
- **Overlap detection**: Cells display a red border warning when they overlap with another cell

### Template System

The template system allows you to save and share overlay layouts:

- Templates are stored as `.utp` files containing cell positions, fonts, colors, visibility settings, and background image references
- **Template directory**: Set a folder where your custom templates are stored. All `.utp` files in this directory appear in the Template dropdown
- **Active template**: Unabara remembers the last-used template across sessions
- Templates can be shared with other users by distributing the `.utp` file along with the background image

## Troubleshooting

### Common Issues and Solutions

#### "Failed to import dive log"

- Check that the file is a valid Subsurface XML/SSRF or UDDF (.uddf) format
- Ensure the file isn't corrupted
- Try exporting a new file from Subsurface (or re-exporting the UDDF from your dive application)

#### "Cannot find FFmpeg"

- Ensure FFmpeg is installed on your system
- Add FFmpeg to your system PATH
- Restart Unabara after installing FFmpeg

#### "Export failed" or "No frames exported"

- Check that you have write permissions for the export directory
- Ensure you have sufficient disk space
- Try selecting a different export path

#### "Video playback issues"

- Ensure your video format is supported (MP4, MOV, AVI recommended)
- Try converting the video to a different format
- Restart Unabara and import the video again

#### "CPU usage is very high during export"

- Lower the export frame rate
- Export a smaller range
- Close other applications during export

#### Background image not loading in the editor

- Ensure the image file still exists at its original location
- On Windows, images on network or non-C: drives may require the file to be accessible
- Try re-selecting the background image using the **Change...** button

### Logs and Diagnostics

Unabara writes log files that can help diagnose issues:

- **Windows**: `C:\Users\[Username]\AppData\Local\UnabaraProject\Unabara\logs\`
- **macOS**: `~/Library/Logs/UnabaraProject/Unabara/`
- **Linux**: `~/.local/share/UnabaraProject/Unabara/logs/`

Include these logs when reporting issues on GitHub.

## Appendix

### File Formats

#### Template Files (.utp)

- Format: Custom JSON-based format
- Contains: Cell positions (normalized 0.0-1.0), font settings, colors, visibility flags, background image path
- Location: Stored in the user-configured template directory or anywhere on disk

#### Exported Image Sequence

- Format: PNG with transparency (alpha channel)
- Naming: `frame_XXXXXX.png` (where XXXXXX is the frame number)
- Resolution: Based on template dimensions (defined by the background image)

#### Exported Video

- Formats: MP4 (H.264), MOV (ProRes 4444), WebM (VP9), MP4 (HEVC/H.265)
- Resolution: Same as template dimensions or matched to source video
- Alpha Channel: Supported with ProRes and VP9 codecs

### Units and Measurements

- **Depth**: Meters (m) or Feet (ft)
- **Temperature**: Celsius (°C) or Fahrenheit (°F)
- **Pressure**: Bar or PSI
- **PO2**: Bar (always)
- **Time**: Minutes:Seconds (MM:SS)

### Resource Usage

- **Memory**: 100-200MB typical
- **Disk Space**: ~100KB per exported frame (PNG)
- **CPU**: Moderate during preview, high during export

### Settings Storage

Unabara stores its settings in:

- **Windows**: `C:\Users\[Username]\AppData\Local\UnabaraProject\Unabara.ini`
- **macOS**: `~/Library/Preferences/org.unabara.Unabara.plist`
- **Linux**: `~/.config/UnabaraProject/Unabara.conf`

Settings include the active template path, template directory, and display preferences. These persist across sessions automatically.
