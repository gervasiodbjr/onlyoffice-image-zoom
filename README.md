# Image Zoom for ONLYOFFICE

Select an image and press **Space** to preview it enlarged over the document, just like Quick Look in Finder. Works in **Document**, **Spreadsheet**, and **Presentation** editors.

| Action | How |
| --- | --- |
| Open | `Space`, with a single image selected |
| Close | `Space`, `Esc`, `×`, or click outside the image |
| Zoom | Mouse wheel, trackpad pinch, `+` / `-`, or the bottom control bar |
| Scroll direction | Follows system preference: with natural scrolling, scrolling up zooms in; without it, scrolling up zooms out |
| Fit / Actual size | `0` / `1`, or double-click to toggle zoom |
| Pan zoomed image | Drag or use arrow keys |

## Install

In **Desktop Editors**: go to **Plugins > Plugin Manager**, manually install `image-zoom-1.0.1.plugin`, and reopen the document. The plugin runs in the background and starts automatically; to disable it, use **Plugins > Background plugins**.

In **Document Server**: copy the contents of `plugin/` to `sdkjs-plugins/{09F4B4D4-C01C-46F2-9677-2566A9924C60}`.

Symbolic links in the Desktop Editors plugins folder are ignored: copy the folder instead.

## How it works

- `plugin/scripts/plugin.js`: receives `onKeyDown` from the editor, retrieves the selected image, and opens the viewer window. In the Document Editor, pressing `Space` clears the image selection before the event fires, so the plugin caches the image when selected and restores the selection right after.
- `plugin/viewer.html` and `plugin/scripts/viewer.js`: transparent modal window with open/close animations, zoom, and panning.
- `plugin/translations/`: Portuguese (`pt-BR`) localization; English is the default language.
- `plugin/CHANGELOG.md`: version history and release notes for the ONLYOFFICE Plugin Marketplace.

## Build Package

```bash
cd plugin && zip -r ../image-zoom-1.0.1.plugin . -x '.*' -x '__MACOSX/*'
```

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
