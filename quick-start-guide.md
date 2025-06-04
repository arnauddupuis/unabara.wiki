# Unabara Quick Start Guide

## Overview

Unabara is a powerful tool for creating dive computer-style telemetry overlays for your scuba diving videos. It extracts data from Subsurface dive logs, displays this information on a timeline, and generates transparent overlay images that can be composited with your diving footage.

![Unabara main interface](medias/main-interface-screenshot.png)

## Installation

1. Download the appropriate installation package for your operating system:
   - **Windows**: Download and run the `.exe` installer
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

1. Open the **Settings** dialog from the toolbar
2. Select which data elements to display:
   - Depth
   - Temperature
   - Time
   - No Decompression Limit (NDL)
   - Tank Pressure
3. Click **OK** to apply your changes

![Settings dialog](medias/settings-screenshot.png)

### 4. Export Overlay Images

1. Click the **Export** button in the toolbar
2. Choose whether to export the full dive or just the visible range
3. Set the frame rate (default is 10 fps)
4. Click **Export**
5. The overlay images will be saved to a folder named with the dive's date, time, and name

![Export dialog](medias/export-screenshot.png)

### 5. Use the Overlays in Your Video Editor

1. Import the generated image sequence into your video editing software
2. Align the overlay with your dive footage
3. Set the overlay track's blend mode to "Normal" or "Screen" to preserve transparency

## Pro Tips

- Higher frame rates (e.g., 30fps) produce smoother overlays but generate more files
- The timeline shows you the maximum depth, which helps with synchronizing your footage
- You can export only a specific range if you don't need the entire dive

## Next Steps

For more detailed information on all of Unabara's features, please refer to the [Unabara User Manual](user-manual.md).

## Getting Help

If you encounter any issues or have questions, please:
- Check the [Frequently Asked Questions](FAQ.md)
- Visit the [GitHub repository](https://github.com/arnauddupuis/unabara)
- Submit an issue on GitHub if you encounter a bug
