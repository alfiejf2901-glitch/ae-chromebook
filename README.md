# AE25 Chromebook — Motion Studio

A lightweight browser-based motion-design editor for Chromebooks. It runs as a static website and does not need an install or build step.

## Open the editor

Visit the GitHub Pages site after Pages is enabled:

https://alfiejf2901-glitch.github.io/ae-chromebook/

If the page is not published yet, open **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then save. GitHub may take a few minutes to publish the first build.

## Current features

- Responsive dark editor layout for desktop and Chromebook-sized screens.
- Text and rectangle layers, layer selection, reordering and deletion.
- Editable position, size, colour, scale, rotation, font size and opacity.
- Timeline scrubbing and real-time playback.
- Keyframes for position, size, scale, rotation and opacity, with linear interpolation between keys.
- Save and reopen projects in the AE25 JSON project format.
- Export the current composition frame as SVG.
- Keyboard shortcuts: Space to play/pause, K to add a keyframe, Ctrl/⌘+S to save.

## Important format compatibility

This project is an independent browser editor, **not Adobe After Effects and not a native After Effects project converter**.

- `.json`: supported for projects saved by this editor.
- `.aep`: not supported. It is a proprietary After Effects project format.
- `.aepx`: the file is XML-based, but converting its full composition, footage, effects, expressions and layer data into this editor is not implemented.
- `.ffx`: preset selection is detected, but decoding and applying After Effects presets is not implemented.

Do not rely on this editor to preserve or convert an After Effects project. Keep a backup of original project files and use the editor's own JSON format for work created here.

## Roadmap

Potential future work includes media and audio tracks, easing controls, more shape types, effects, video rendering, richer import/export, and a dedicated AEPX conversion pipeline.
