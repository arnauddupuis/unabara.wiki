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
9. [Settings](#settings)
10. [Exporting Overlays](#exporting-overlays)
11. [Advanced Features](#advanced-features)
12. [Troubleshooting](#troubleshooting)
13. [Appendix](#appendix)

## Introduction

Unabara is a specialized tool designed for scuba divers and underwater videographers who want to add professional telemetry overlays to their diving footage. Named after the Japanese word for "the ocean" (海原), Unabara extracts data from Subsurface, UDDF and FIT dive logs and generates customizable, transparent overlays that display important dive metrics like depth, temperature, time, NDL/TTS, deco stops, tank pressure, breathing gas, CNS, and CCR PO2 values.

### Key Features

- Import dive data from Subsurface XML/SSRF, UDDF, and FIT log files (Garmin and Suunto dive computers, e.g. Descent, Nautic)
- Interactive timeline for navigating dive profiles — zoom, pan, collapse
- Video import with a fully graphical sync workflow (the timeline cursor follows the video)
- Per-camera sync profiles that remember a camera's clock offset for future dives
- Dive Profile graphic — a customizable depth-over-time curve, exportable as its own overlay
- Single-canvas overlay editor with an Edit / Render toggle: drag, snap, resize and align cells, then check the exact export pixels
- Per-cell font, color, label and shadow customization; independent label and value colors; text shadows (offset, blur, outline)
- Undo/redo for template-editor changes (Ctrl+Z / Ctrl+Y)
- Template system with 23 bundled templates (dive-computer faces plus the [HUD, Social and Broadcast families](bundled-hud-templates)) and user-created templates (`.utp` format)
- Template color schemes that can theme the dive profile to match the overlay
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

If you want to install FFmpeg:
1. It is recommended to install FFmpeg from [FFmpeg website](https://ffmpeg.org/download.html) ([Direct download link](https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-master-latest-win64-gpl-shared.zip))
2. Alternatively you can use the [Chocolatey package manager](https://github.com/chocolatey/choco/releases) to install FFmpeg. Once Chocolatey is installed on your windows, open a command prompt as administrator and run: `choco install ffmpeg`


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
     **Export Overlay** on the Dive Computer Overlay and Video Preview tabs, **Export Profile** on the
     Dive Profile tab
   - **Edit** (dropdown menu): **Undo** and **Redo** for template-editor changes (also available via
     Ctrl+Z / Ctrl+Y)
   - **What's New**: Appears after an update — reopens the release notes with their **Show me**
     buttons (see [Advanced Features](#advanced-features))
   - Active dive name displayed in the center

2. **Content Tabs** - The main area is organized into four tabs; the first three share the same timeline below:
   - **Dive Computer Overlay** - The cell-based telemetry overlay, edited on a single large canvas (see [Overlay Customization](#overlay-customization))
   - **Dive Profile** - A customizable depth-over-time profile graphic (see [Dive Profile](#dive-profile))
   - **Video Preview** - Play your imported footage and sync it with the dive (see [Video Integration](#video-integration))
   - **Settings** - Units, template directory, update checks, export defaults, and camera profile management (see [Settings](#settings))

3. **The Canvas** (Dive Computer Overlay tab) - One large view of your overlay with a toggle at the top left:
   - **Edit** mode is where you arrange things: drag cells, snap them to the grid, resize them with the corner handles
   - **Render** mode shows the exact pixels your export will produce, rendered by the same engine as the export
   - The **Snap to grid** spacing and **Show grid** controls sit next to the toggle

![Render mode showing the exact export pixels](medias/render-mode-screenshot.png)

4. **Inspector Sidebar** (right) - Collapsible sections holding all customization controls: **Cells** (which data appears), **Text** (fonts, colors, shadows), **Layout** (alignment and size), and **Template** (background, template management, color scheme). Each section collapses from its header, the whole sidebar collapses from the chevron in its header bar, and Unabara remembers which sections you keep open. The Dive Profile tab has its own inspector sidebar with the profile's settings.

5. **Timeline** (bottom) - Shows the dive profile and allows navigation through the dive
   - Depth profile graph
   - Current time indicator
   - Video duration indicator (when a video is imported)
   - Zoom and navigation controls
   - Video offset adjustment
   - A chevron in its slim header collapses the whole timeline when you need the vertical room

## Importing Dive Data

Unabara works with dive log files exported from Subsurface (a popular open-source dive log application), the open UDDF interchange format supported by many dive computers and applications, and the FIT format used by Garmin and Suunto dive computers.

### Supported Formats

- Subsurface XML (.xml)
- Subsurface SSRF (.ssrf)
- UDDF (.uddf)
- FIT (.fit) — native files from Garmin Descent and Suunto (e.g. Nautic) dive computers, no export through another application needed

Unabara detects the format from the file's content, not its extension, so a renamed file still imports correctly.

> **FIT specifics**: a FIT file contains a single dive. The dive's start time is interpreted with the watch's own UTC offset, so times display as your watch showed them while video synchronization against the camera's clock stays exact.

### Import Process

1. Click the **Import** button in the toolbar
2. Select **Import Dive Log** from the dropdown menu
3. Navigate to your dive log file
4. Select the file and click **Open**

![Import dive log dialog](medias/import-screenshot.png)

### Handling Multiple Dives

If your log file contains multiple dives, Unabara opens a dive-selection dialog listing every dive in the file with its dive number and date/time. Pick the dive you want to work with and confirm — you can re-import the same file later to pick a different one.

### Data Import Details

Unabara extracts the following information from dive logs:

- Dive profile (depth over time)
- Temperature readings
- NDL (No Decompression Limit) values
- TTS (Time To Surface) for decompression dives
- Tank pressure readings
- Gas mixtures (air, nitrox, trimix)
- Gas switches during the dive
- Decompression ceiling and stop information (stop depth and time)
- CNS oxygen toxicity
- Mean depth (from the log, or computed from the profile)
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
- Use the **mouse wheel** to zoom in/out — zooming is centered on the cursor, so point at the moment you care about and scroll
- **Pan** left/right by clicking and dragging when zoomed in

### Zoom is more than navigation

The visible (zoomed) range is a first-class selection: the export dialog's **"Export only visible time range"** option exports exactly what the timeline currently shows, and the dialog displays the exact start/end times next to each range option. Zoom into the interesting part of the dive, and you can export just that.

### Collapsing the Timeline

The timeline's slim header carries a **chevron** (▾/▸) — click it to collapse the timeline to just its header when you want the vertical space for the canvas or the video, and click again to bring it back.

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

Saved camera profiles can be reviewed and deleted in the [Settings tab](#settings).

### Exporting from the Video Preview Tab

The toolbar's **Export Overlay** button also works on the Video Preview tab, so you can export right after checking the sync. The overlays export with transparency for compositing in your editor (a composited video export — overlay burned into the footage — is planned for v0.4).

### Video Synchronization Tips

- Look for recognizable events in your dive profile, such as:
  - Initial descent
  - Major depth changes
  - Safety stops
  - Ascent
- Use a reference point that's clearly visible in the video (e.g., reaching maximum depth)
- If needed, trim your video in a separate editor before importing for easier synchronization

## Overlay Customization

Unabara provides a comprehensive overlay editor built around one large canvas with two views, plus an inspector sidebar of collapsible sections.

### The Canvas: Edit and Render

The Dive Computer Overlay tab is a single canvas with a mode toggle at its top left:

- **Edit** mode is where you arrange the overlay:
  - **Click** a cell to select it (highlighted with a green border); click the background to deselect
  - **Drag** a cell to reposition it — alignment guides appear as you go
  - **Resize** a selected cell with its corner and edge handles (eight per cell); snapping and guides apply to resizing too
  - The **Snap to grid** checkbox and spacing value, and **Show grid**, sit in the strip above the canvas
- **Render** mode shows the exact pixels your export will produce, rendered at full template resolution by the same engine as the export. It follows the timeline, so you can scrub through the dive and watch the real output. Clicking a cell in Render mode switches back to Edit with that cell selected.

Corner dots on a cell flag per-cell overrides: **cyan** = custom font, **magenta** = custom color, **orange** = custom shadow.

### The Cells Section

The sidebar's **Cells** section lists every data field the overlay can show — Standard (depth, temperature, dive time, gas mix, CNS, mean depth, max depth), Decompression (NDL/TTS, time to surface, stop depth, stop time), CCR (PO2 cells 1-3, composite PO2), and Tank Pressure:

- The **checkbox** shows or hides that cell on the canvas. If the current template doesn't have that cell yet, checking it creates one at the center of the canvas, ready to drag into place.
- **Clicking a row** selects that cell on the canvas (and in the Text/Layout sections).
- **Colored dots** on a row mark cells carrying their own font, color, or shadow overrides.
- **Tank Pressure** is a single master toggle that shows one pressure cell per tank of the imported dive.

About the deco cells: the **NDL / TTS** cell automatically switches between NDL (no-deco time remaining) and TTS (time to surface) when you enter decompression. **Stop Depth** and **Stop Time** are dedicated cells that stay blank outside of deco and display the current ceiling and stop duration during it.

### The Text Section

The **Text** section controls how cell text looks. At its top, the **Editing:** selector shows the current scope — **All cells** (global defaults) or one specific cell (a per-cell override); selecting a cell on the canvas or in the Cells list switches the scope automatically.

- **Font**: Family, size (8-72pt), Bold / Italic. The bundled Orbitron, Share Tech Mono, and DejaVu Sans faces are always available and render identically on every platform (see [bundled fonts](creating-custom-templates#bundled-fonts)).
- **Label color** and **Data color**: Labels (e.g. "DEPTH") and values now have independent colors — click either swatch to change it.
- **Label**: **Show label** toggles the text label above each value.
- **Shadow**: **Enable text shadow** with three styles — **Offset** (a crisp duplicate behind the text), **Blurred** (a soft halo), and **Outline** (a contour around each glyph) — plus shadow color, size, and opacity.
- Every control has a **↺** reset button when editing a single cell, reverting that property to the global default.

### The Layout Section

The **Layout** section controls the selected cell's geometry:

- **Alignment anchors**: Choose which point of the cell its position refers to — left/center/right horizontally, top/middle/bottom vertically. A center-anchored cell grows symmetrically when its value gets wider (e.g. depth going from 9.9 to 10.1 m), so the layout doesn't shift.
- **Auto-size**: On by default — the cell hugs its text. Turn it off to give the cell a fixed size independent of its content.

### The Template Section

Templates (`.utp` files) store the complete overlay layout including cell positions and anchors, fonts, colors, shadows, and background image.

- **Background Image**: Shows the current background image filename. Click **Change...** to select a different background image (PNG, JPG)
- **Template**: Dropdown to select from available templates (bundled + templates in the template directory; the directory is configured in the [Settings tab](#settings))
- **Background Opacity**: Slider (0-100%) to control the transparency of the background image
- **Primary / Secondary Color**: An optional color scheme saved with the template that can theme the dive profile (see [Dive Profile](#dive-profile)); the **×** button removes the scheme
- **Save Template**: Save the current layout as a `.utp` file
- **Load Template**: Load a template from a `.utp` file
- **Reset Layout**: Reset all cells to their default positions

#### Bundled Templates

Unabara ships 23 built-in templates:

- **Dive-computer faces** — classic layouts in the spirit of dive-computer displays, for open-circuit recreational, open-circuit technical (multi-tank), and CCR diving
- **The HUD, Social and Broadcast families** — sci-fi HUDs, compact vertical-video widgets, and a broadcast-style lower third, each design in two color variations. See [Bundled HUD & Social Templates](bundled-hud-templates) for the full gallery.

#### Creating Your Own Templates

For a detailed step-by-step walkthrough, see the [Creating Custom Templates](creating-custom-templates) tutorial. Here's a quick summary:

1. Start with a bundled template or reset the layout
2. Optionally change the background image to your own design
3. Check the cells you want in the **Cells** section, drag them into place on the canvas
4. Customize fonts, colors and shadows in the **Text** section
5. Check the result in **Render** mode
6. Click **Save Template** and choose a location (ideally your template directory)

## Dive Profile

In addition to the dive computer overlay, Unabara can generate a **Dive Profile** graphic: a depth-over-time curve showing how the dive unfolded, with a position indicator that moves along the curve to mark the current point in time. It can be composited alongside (or instead of) the telemetry overlay.

Switch to the **Dive Profile** tab in the main area to view it. With the **Overlay Editor** open, the profile's appearance settings are available, grouped as follows:

![Dive Profile settings](medias/settings-dive-profile-screenshot.png)

### Background

- **Color** - Background fill color (color picker)
- **Opacity** - Background transparency (0-100%)

### Depth Curve

- **Color** - Color of the depth-over-time line
- **Line thickness (px)** - Width of the depth curve line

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

### Template Colors

Overlay templates can carry an optional **color scheme** (a primary and a secondary color). The **Template Colors** section lets the dive profile adopt it, so the profile matches the overlay without manual color picking:

- The **depth curve** and **deco zone** take the primary color (the deco zone as a darkened shade)
- The **indicator** and **grid** take the secondary color (the grid as a darkened shade)
- **Apply template colors** re-applies the current template's scheme on demand
- **When a template carries profile colors** sets the policy: **Ask** (a dialog offers the scheme when you load such a template), **Always apply**, or **Never apply**. The dialog's *Remember my choice* checkbox sets the same policy.

All 16 templates of the [HUD & Social family](bundled-hud-templates) carry a scheme; your own templates can too (set the Primary/Secondary swatches in the overlay editor's Template section before saving).

### Exporting the Dive Profile

With the **Dive Profile** tab active, the toolbar Export button reads **Export Profile** and exports the profile graphic — as an image sequence or a video — using the same dialog and ranges as the overlay export (see [Exporting Overlays](#exporting-overlays)).

![Export Dive Profile](medias/export-dive-profile-screenshot.png)

## Settings

The **Settings** tab gathers the application-wide options:

![Settings tab](medias/settings-tab-screenshot.png)

### General

- **Units**: **Metric** (meters, °C, bar) or **Imperial** (feet, °F, psi) — applies to every overlay cell, the profile axes, and the timeline
- **Check for updates at startup**: Unabara checks the project page for a newer release and shows a notice when one is available
- **Show What's New...**: Reopens the release notes for this and past versions

### Templates

- **Template directory**: The folder where your custom templates live. All `.utp` files in this directory appear in the overlay editor's Template dropdown.
- **When a template carries profile colors**: The Ask / Always / Never policy for template color schemes (the same setting as in the Dive Profile's Template Colors section)

### Camera Profiles

Your saved camera sync profiles (see [Video Integration](#video-integration)) are listed here with their clock-offset constants — delete outdated ones without having to re-import a video. Profiles are created from the Video Preview tab.

### Export Defaults

- **Export directory**: The base folder where exports are created
- **Image sequence frame rate**: The default frame rate offered by the export dialog

## Exporting Overlays

Unabara offers two ways to export your dive telemetry overlays. The export targets the **active tab** — the dive computer overlay (**Export Overlay**, also available from the Video Preview tab) or the dive profile (**Export Profile**) — so switch to the tab you want before exporting.

Every export range option in the dialog shows the **exact start and end times** it covers, so you always know what you're about to render. Exports can be **cancelled at any point** — including during video encoding — and a successful export shows a toast notification with an **Open folder** shortcut to the result. Exports land in the **export directory** configured in the [Settings tab](#settings), in a subfolder named after the dive.

### Image Sequence Export

Creates individual transparent PNG images for each time point:

1. Click the **Export** button in the toolbar
2. Select the **Images** tab
3. Choose the export range (each option displays the exact times it covers):
   - **Full dive** - Export the entire dive profile
   - **Visible range** - Export only the portion visible in the timeline (zoom first, then export)
   - **Video range** - Export only the portion covered by the imported video
4. Set the **frame rate** (e.g., 10fps, 24fps, 30fps)
5. Click **Export**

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

### What's New and "Show me"

After an update, Unabara opens a **What's New** dialog summarizing the release. Each highlight has a **Show me** button that jumps straight to the feature in the interface and pulses a highlight around it — the fastest way to discover what changed. The dialog can be reopened anytime from the **What's New** toolbar button (shown for the rest of the session after an update) or from **Settings → General → Show What's New...**.

![What's New dialog](medias/whatsnew-dialog.png)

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
- **Composite PO2**: Display the composite PO2 value
- Each PO2 display can be toggled on/off independently in the **Cells** section (under CCR) — and can be added to any template, even one that didn't originally include it
- PO2 cells can be positioned and styled just like any other data cell

### Alignment Guides

When dragging or resizing cells on the Edit canvas, alignment guides appear to help you:

- **Center alignment**: Gold guides show when a cell's center aligns with another cell's center (horizontal or vertical)
- **Edge alignment**: Cyan guides show when cell edges align
- **Overlap detection**: Cells display a red border warning when they overlap with another cell
- **Snap to grid** applies to both moving and resizing, using the grid spacing set above the canvas

### Template System

The template system allows you to save and share overlay layouts:

- Templates are stored as `.utp` files containing cell positions and anchors, fonts, colors, shadows, visibility settings, and background image references
- **Template directory**: Set a folder (in the **Settings** tab) where your custom templates are stored. All `.utp` files in this directory appear in the Template dropdown
- **Active template**: Unabara remembers the last-used template across sessions
- Templates can be shared with other users by distributing the `.utp` file along with the background image

## Troubleshooting

### Common Issues and Solutions

#### "Failed to import dive log"

- Check that the file is a valid Subsurface XML/SSRF, UDDF (.uddf), or FIT (.fit) format
- Ensure the file isn't corrupted
- For FIT files, copy the original file straight from the watch/app — Unabara reads native FIT files, no conversion needed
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

- Format: Custom JSON-based format (current version 1.2)
- Contains: Cell positions (normalized 0.0-1.0) with alignment anchors (`hAlign`/`vAlign`) and sizes, font settings, independent label/value colors, text shadows, visibility flags, background image path, and an optional dive-profile color scheme
- Older template versions (1.0/1.1) load transparently; saving upgrades them to the current version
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
