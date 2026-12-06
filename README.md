# AE25 Chromebook — Motion Studio

A browser-based motion-design editor for Chromebooks. This is an independent project, not an Adobe product.

## Open the editor

https://alfiejf2901-glitch.github.io/ae-chromebook/

## Implemented features

- Responsive multi-panel workspace.
- Text and rectangle layers, plus imported image, video and audio layers.
- Layer selection, reordering, duplication, visibility, locking and deletion.
- Editable position, size, colour, scale, rotation, font size and opacity.
- Blur, brightness, contrast and saturation effects.
- Ellipse and rounded-rectangle clipping masks.
- Timeline scrubbing, playback and transform/opacity keyframes.
- Linear, ease-in, ease-out and ease-in-out interpolation.
- Drag layers in the Composition viewer and drag keyframes on the timeline.
- Undo/redo and browser local autosave.
- Downloadable/openable projects in the editor's own JSON format.
- SVG still-frame export.
- Browser-based video rendering using MediaRecorder. MP4 is used only if the browser supports it; otherwise the export is WebM. Imported media audio is included where browser capture support permits.

## Limitations

This is not Adobe After Effects and does not convert native After Effects projects.

- `.aep`: unsupported proprietary format.
- `.aepx`: XML can be checked, but full composition/footage/effects/expression conversion is not implemented.
- `.ffx`: decoding and applying presets is not implemented.
- Video export depends on browser codecs and Chromebook performance.
- Advanced graph editing, expressions, 3D layers, motion blur, plugins and full professional compositing are not implemented.

Keep backups of important projects. Use AE25 JSON for projects created here.
