# Bundled HUD & Social Templates

Starting with v0.3, Unabara ships a family of **HUD-style and social-media templates** alongside the classic dive-computer faces. They depart from the "hardware replica" look and lean into sci-fi HUD, cyberpunk, and broadcast aesthetics — designed to stay readable over real underwater footage (that's why the hero colors are amber, phosphor green, and magenta rather than the genre's usual blue).

Every design ships in **two color variations**, uses the bundled **Orbitron** and **Share Tech Mono** typefaces (see [Creating Custom Templates](creating-custom-templates#bundled-fonts)), and works like any other template: select it from the Template dropdown, toggle cells in the sidebar's **Cells** section, drag cells to reposition, and save your own variant.

## The HUD family

### HUD Tactical Bar — *Amber / White*

A full-width lower third with corner-bracket data slots. Open-circuit recreational data (depth, dive time, temperature, NDL) plus pre-positioned deco STOP/TIME cells you can enable in the Cells section. Canvas 1920×280.

![HUD Tactical Bar](medias/hud-tactical-bar-amber.jpg)

### HUD Sonar Reticle — *Green / Amber*

A circular sonar/targeting reticle with a tick ring and sweep arc. Depth sits huge in the center; dive time, temperature, NDL, and tank pressure occupy the cardinal points. The NDL cell flips to TTS automatically in deco. Canvas 900×900.

![HUD Sonar Reticle](medias/hud-sonar-reticle-green.jpg)

### HUD Neon Deck — *Magenta / Cyan*

A cyberpunk chamfered panel with scanlines and glitch accents. A dedicated depth pane (label baked into the art) plus a 2×2 grid for time, temperature, NDL, and tank pressure. Canvas 1100×700.

![HUD Neon Deck](medias/hud-neon-deck-magenta.jpg)

### HUD Data Rail — *Amber / Green*

A vertical side panel for technical dives: depth, time, temperature, NDL/TTS, deco STOP/TIME, max & average depth, active gas, CNS, and two tanks — everything, in one 380×1080 strip that hugs the edge of the frame.

![HUD Data Rail](medias/hud-data-rail-amber.jpg)

### HUD CCR Console — *Green / White*

Made for rebreather divers: the three PO2 cells and the composite PO2 live in hex frames on the left, dive data on the right. Canvas 1600×400.

![HUD CCR Console](medias/hud-ccr-console-green.jpg)

### Broadcast Lower Third — *Cool / Amber*

No sci-fi ornament at all: a clean translucent bar with an accent underline, in the spirit of TV sports telemetry. Text uses an outline shadow so it stays readable even where the bar is nearly transparent. Canvas 1920×220.

![Broadcast Lower Third](medias/hud-broadcast-lower-third-cool.jpg)

## The social-media family

For vertical video (YouTube Shorts, TikTok, Instagram Reels), the consensus is that three data points are enough: **depth, dive time, and temperature**. These templates are compact widgets rather than full frames — drop them onto your video in the Video Preview tab and drag/resize them wherever the platform UI leaves room.

### Social Stack HUD — *Amber / White*

Three bracket-framed cells stacked vertically with depth dominant. Canvas 520×1120.

![Social Stack HUD](medias/hud-social-stack-hud-amber.jpg)

### Social Glass — *Light / Dark*

Frosted-glass pills, no HUD ornament — the minimal, modern look. The Light variant frosts white for bright water; the Dark variant smokes the pills for high-contrast footage.

![Social Glass Light](medias/hud-social-glass-light.jpg)
![Social Glass Dark](medias/hud-social-glass-dark.jpg)

## Matching dive profile

Every template in this family carries a **color scheme** (`defaultPrimaryColor` / `defaultSecondaryColor` in the `.utp`). When you load one, Unabara offers to apply it to the dive profile graph: the depth curve and indicator take the scheme colors directly, while the grid and deco zone get automatically darkened shades — so the profile matches the overlay without any manual color picking. Choose *Apply* in the popup, tick *Remember my choice* to make it automatic (or to never be asked again), and use the **Template Colors** section in the Dive Profile editor to re-apply the scheme or change the behavior later.

Your own templates can carry a scheme too: set the **Primary Color** and **Secondary Color** selectors in the Overlay Editor's Template section before saving (the **×** button removes the scheme).

## Making them yours

All of these are ordinary `.utp` templates: load one, change colors/fonts/positions in the Overlay Editor, and **Save Template** under a new name. The background artwork sources (SVG) live in the repository under `resources/images/HUD/` if you want to recolor or remix the art itself — see [Creating Custom Templates](creating-custom-templates) for the full workflow.
