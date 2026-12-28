# Image Zoom for ONLYOFFICE

Right-click an image and choose **Preview image** to see it enlarged over the document, just like Quick Look in Finder. Works in **Document**, **Spreadsheet**, and **Presentation** editors.

| Action | How |
| --- | --- |
| Open | Right-click an image and choose **Preview image** |
| Open with the keyboard | `Space`, with a single image selected (Spreadsheet and Presentation editors only) |
| Close | `Space`, `Esc`, `×`, or click outside the image |
| Zoom | Mouse wheel, trackpad pinch, `+` / `-`, or the bottom control bar |
| Scroll direction | Follows system preference: with natural scrolling, scrolling up zooms in; without it, scrolling up zooms out |
| Fit / Actual size | `0` / `1`, or double-click to toggle zoom |
| Pan zoomed image | Drag or use arrow keys |

## Compatibility

- ONLYOFFICE Docs / Desktop Editors **9.3.0+**
- Document, Spreadsheet, and Presentation editors

## Install

In **Desktop Editors**: go to **Plugins > Plugin Manager**, manually install `image-zoom-1.1.0.plugin`, and reopen the document. The plugin runs in the background and starts automatically; to disable it, use **Plugins > Background plugins**.

In **Document Server**: copy the contents of `image-zoom/` to `sdkjs-plugins/{09F4B4D4-C01C-46F2-9677-2566A9924C60}`.

Symbolic links in the Desktop Editors plugins folder are ignored: copy the folder instead.

## How it works

- `image-zoom/scripts/plugin.js`: adds **Preview image** to the context menu of images, retrieves the selected image, and opens the viewer window. The `Space` shortcut is not used in the Document Editor, because there the editor itself also types a space and a plugin cannot cancel the key.
- `image-zoom/viewer.html` and `image-zoom/scripts/viewer.js`: transparent modal window with open/close animations, zoom, and panning.
- `image-zoom/translations/`: Portuguese (`pt-BR`) localization; English is the default language.
- `image-zoom/CHANGELOG.md`: version history and release notes for the ONLYOFFICE Plugin Marketplace.

## Build Package

```bash
cd image-zoom && zip -r ../image-zoom-1.1.0.plugin . -x '.*' -x '__MACOSX/*'
```

This package loads `plugins.js` and `plugins-ui.js` from `onlyoffice.github.io`, so it needs internet access. The marketplace build makes these paths relative, and works offline in Desktop Editors.

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
