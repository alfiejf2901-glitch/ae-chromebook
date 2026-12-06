# AE25 Chromebook

A lightweight, browser-based motion-design editor prototype designed to run on Chromebooks. It uses plain HTML, CSS, and JavaScript; no build tools or installation are required.

## Run it
Open [index.html](./index.html) in a modern browser, or enable GitHub Pages in the repository settings to host it as a static site.

## Included in this prototype
- Composition preview with text and rectangle layers
- Basic layer selection and property editing (position, size, colour, font size, opacity)
- Simple timeline with playhead and manually added keyframe markers
- Save and reopen projects in the prototype's own JSON format
- Export the current composition as an SVG frame

## After Effects format limitations
This is **not** a native After Effects replacement and does not currently provide full project compatibility:
- `.aep` is a proprietary format and cannot be opened here.
- `.aepx` is XML-based; this prototype can inspect that it is valid XML, but does not yet convert its compositions and layers into editable objects.
- `.ffx` is a proprietary binary preset format; this prototype can detect the file but cannot decode or apply the preset.

Use the prototype's JSON project format to save and continue editing work in this version.

## Roadmap
AEPX layer mapping, richer keyframe interpolation, transforms, effects, audio/video export, and expanded import/export support are future development goals.
