# Unabara User Manual

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [User Interface](#user-interface)
4. [Importing Dive Data](#importing-dive-data)
5. [Working with the Timeline](#working-with-the-timeline)
6. [Video Integration](#video-integration)
7. [Overlay Customization](#overlay-customization)
8. [Exporting Overlays](#exporting-overlays)
9. [Advanced Features](#advanced-features)
10. [Troubleshooting](#troubleshooting)
11. [Appendix](#appendix)

## Introduction

Unabara is a specialized tool designed for scuba divers and underwater videographers who want to add professional telemetry overlays to their diving footage. Named after the Japanese word for "the ocean" (海原), Unabara extracts data from Subsurface dive logs and generates customizable, transparent overlays that display important dive metrics like depth, temperature, time, NDL, and tank pressure.

### Key Features

- Import dive data from Subsurface XML/SSRF log files
- Interactive timeline for navigating dive profiles
- Video import and synchronization with dive data
- Customizable overlay appearance with multiple templates
- Image sequence export with transparency
- Video export with FFmpeg integration
- Multi-tank support with gas switching visualization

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

1. Download the latest Windows installer from the [releases page](https://github.com/arnauddupuis/unabara/releases)
2. Run the installer and follow the on-screen instructions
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

![Annotated Unabara interface](placeholder-for-annotated-interface-screenshot.png)

### Main Application Window

The application window is divided into several key areas:

1. **Toolbar** - Contains the main action buttons:
   - Import (Dive Log and Video)
   - Export (Overlays as Images or Video)
   - Settings
   
2. **Main Viewing Area** - Displays the preview of the current overlay

3. **Timeline** - Shows the dive profile and allows navigation through the dive
   - Depth profile graph
   - Current time indicator
   - Video duration indicator (when a video is imported)
   - Zoom and navigation controls

4. **Status Bar** - Displays the current dive name, depth, and application status

### Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Import Dive Log | Ctrl+O (Cmd+O on macOS) |
| Import Video | Ctrl+Shift+O (Cmd+Shift+O on macOS) |
| Export | Ctrl+E (Cmd+E on macOS) |
| Settings | Ctrl+, (Cmd+, on macOS) |
| Zoom In | Ctrl++ (Cmd++ on macOS) |
| Zoom Out | Ctrl+- (Cmd+- on macOS) |
| Reset Zoom | Ctrl+0 (Cmd+0 on macOS) |
| Move Left | Left Arrow |
| Move Right | Right Arrow |
| Go to Start | Home |
| Go to End | End |

## Importing Dive Data

Unabara works with dive log files exported from Subsurface, a popular open-source dive log application.

### Supported Formats

- Subsurface XML (.xml)
- Subsurface SSRF (.ssrf)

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
- Tank pressure readings
- Gas mixtures (air, nitrox, trimix)
- Gas switches during the dive
- Decompression ceiling information
- Dive location and date/time

## Working with the Timeline

The timeline is where you navigate through your dive data and synchronize video footage with telemetry.

![Timeline component](medias/timeline-screenshot.png)

### Timeline Controls

- **Zoom In/Out** - Use the zoom buttons or mouse wheel to adjust the timeline scale
- **Reset Zoom** - Return to the default view showing the entire dive
- **Move Left/Right** - Pan the timeline to see different portions of the dive
- **Go to Start/End** - Jump to the beginning or end of the dive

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
- **Drag** the current time indicator to scrub through the dive

## Video Integration

Unabara allows you to import video footage and synchronize it with your dive data.

### Importing Video

1. Click the **Import** button in the toolbar
2. Select **Import Video** from the dropdown menu
3. Navigate to your video file (MP4, MOV, AVI formats supported)
4. Select the file and click **Open**

![Video import dialog](medias/video-import-screenshot.png)

### Synchronizing Video with Dive Data

After importing video footage, you'll see an orange rectangle on the timeline representing the video duration. To synchronize:

1. Drag the orange video rectangle to align with the correct position in the dive timeline
2. Fine-tune the position using the **Video Offset** control in the timeline toolbar
3. Preview the alignment by clicking through the timeline to see if depth data matches the video contents

### Video Synchronization Tips

- Look for recognizable events in your dive profile, such as:
  - Initial descent
  - Major depth changes
  - Safety stops
  - Ascent
- Use a reference point that's clearly visible in the video (e.g., reaching maximum depth)
- If needed, trim your video in a separate editor before importing for easier synchronization

## Overlay Customization

Unabara lets you customize the appearance and content of your telemetry overlays.

### Overlay Settings

Access overlay settings by clicking the **Settings** button in the toolbar.

![Overlay settings dialog](medias/settings-screenshot.png)

#### Display Options

You can toggle the visibility of various telemetry elements:

- **Depth** - Current depth in meters
- **Temperature** - Water temperature in Celsius
- **Time** - Elapsed dive time
- **NDL** - No Decompression Limit (or TTS in decompression)
- **Tank Pressure** - Pressure readings for one or more tanks

Each element can be individually shown or hidden based on your preferences.

### Template Selection

Unabara includes several built-in overlay templates:

- **Default** - Clean, modern design with semi-transparent background
- **Modern** - Sleek design with minimalist elements
- **Classic** - Traditional dive computer look
- **Minimal** - Bare essentials with maximum transparency

You can also import custom templates or modify existing ones.

### Font and Color Customization

You can adjust:

- **Font Family** - Select from available system fonts
- **Font Size** - Adjust text size for better readability
- **Text Color** - Change the color of telemetry text

### Preview

Changes to the overlay settings are reflected in real-time in the main preview area, allowing you to see exactly how your overlay will appear.

## Exporting Overlays

Unabara offers several ways to export your dive telemetry overlays.

### Image Sequence Export

This is the primary export method, creating individual transparent PNG images for each time point:

1. Click the **Export** button in the toolbar
2. Select **Export as Image Sequence** (default)
3. Choose the export range:
   - **Full dive** - Export the entire dive profile
   - **Visible range** - Export only the portion visible in the timeline
   - **Video range** - Export only the portion covered by the imported video
4. Set the frame rate (e.g., 10fps, 24fps, 30fps)
5. Click **Export**

![Export dialog](medias/export-screenshot.png)

The exported images will be saved to a folder named with the dive date and location, inside the default export directory (typically in Pictures/Unabara).

### Video Export (with FFmpeg)

If FFmpeg is installed, you can export directly to a video file:

1. Click the **Export** button in the toolbar
2. Select **Export as Video File**
3. Choose the export range
4. Set the video options:
   - **Codec** - H.264 (most compatible), ProRes (high quality with alpha), VP9 (web-friendly)
   - **Frame rate** - Video frames per second
   - **Quality** - Bitrate slider
   - **Match video resolution** - Option to match imported video dimensions
5. Click **Export**

### Using Exported Overlays

#### In Video Editing Software

1. Import the image sequence into your video editing software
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

### Multi-Tank Support

Unabara can display pressure and gas information for multiple tanks used during a dive:

- Each tank is displayed with its gas mixture (Air, Nitrox, Trimix)
- Gas switches are tracked and displayed correctly
- Pressure interpolation provides continuous readings

### Custom Template Creation

Advanced users can create their own overlay templates:

1. Create a transparent PNG image with your desired layout
2. Save it with dimensions proportional to 16:9 (e.g., 1920x1080)
3. Import it via the Template selection in Settings

### Command Line Usage

Unabara supports basic command line operations for batch processing:

```
unabara --import-dive dive.xml --export-images /path/to/output --framerate 30
```

See the README for complete command line documentation.

## Troubleshooting

### Common Issues and Solutions

#### "Failed to import dive log"

- Check that the file is a valid Subsurface XML or SSRF format
- Ensure the file isn't corrupted
- Try exporting a new file from Subsurface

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

### Logs and Diagnostics

Unabara writes log files that can help diagnose issues:

- **Windows**: `C:\Users\[Username]\AppData\Local\UnabaraProject\Unabara\logs\`
- **macOS**: `~/Library/Logs/UnabaraProject/Unabara/`
- **Linux**: `~/.local/share/UnabaraProject/Unabara/logs/`

Include these logs when reporting issues on GitHub.

## Appendix

### File Formats

#### Exported Image Sequence

- Format: PNG with transparency
- Naming: `frame_XXXXXX.png` (where XXXXXX is the frame number)
- Resolution: Based on template (typically 640x120 or 1920x360)

#### Exported Video

- Formats: MP4 (H.264), MOV (ProRes), WebM (VP9)
- Resolution: Same as image sequence or matched to source video
- Alpha Channel: Supported with ProRes and VP9 codecs

### Units and Measurements

- **Depth**: Meters (m)
- **Temperature**: Celsius (°C)
- **Pressure**: Bar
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
