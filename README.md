# RAC OpsSpec Converter — Keyboard Terminal Edition

This is a deliberately archaic, keyboard-only GitHub Pages version of the RAC OpsSpec Portfolio Converter.

## Controls

- `1` — Load a PDF Portfolio from disk
- `2` or `Enter` — Execute conversion after a portfolio is loaded
- `O` — Cycle document order
- `Q` — Cycle output quality (144 / 180 / 216 DPI)
- `A` — Toggle embedding of original signed component PDFs
- `D` — Save/download the completed PDF
- `N` — Start a new job after conversion
- `Esc` — Abort/reset to the main menu

The page intentionally disables pointer interaction and hides the mouse cursor. The operating system file chooser is opened from the keyboard when `1` is pressed.

## GitHub Pages

Place `index.html`, `styles.css`, `app.js`, and `.nojekyll` in the repository root. In GitHub Pages choose:

- Deploy from a branch
- Branch: `main`
- Folder: `/(root)`

## Signature behavior

The combined PDF preserves the visible appearance of signatures by rendering each page. When the "embed originals" option is enabled, the original signed component PDFs are also attached to the output unchanged for separate verification in Adobe Acrobat.
