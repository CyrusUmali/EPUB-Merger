# EPUB Merger

Merge several EPUB books into one, right in your browser. Reorder, rename or remove chapters before saving. Your books are processed on your device and aren't uploaded.

## Features

- Merge two or more EPUB files
- Reorder chapters by dragging or with the arrow buttons
- Move several selected chapters together
- Remove and restore chapters, with undo and redo
- Filter chapters by title or file name
- Remove cover, contents and copyright pages in one step
- Sort by title, reverse the order, or alternate between books
- Rename chapters and preview their text
- Set the title, author, language code and cover
- Build a new table of contents, optionally grouped by book
- Add a title page where each book starts
- Orange theme with light and dark modes

## Getting started

The whole app is one file, `index.html`. There is nothing to install or build.

**Open it directly:** double-click `index.html`.

**Or use a local server**, such as the Live Server extension in VS Code: right-click `index.html` and choose **Open with Live Server**.

You need an internet connection, because the ZIP library (JSZip 3.10.1) and the fonts load from the web.

## How to use

1. **Add books.** Drop your EPUB files onto the box, or tap it to choose them.
2. **Arrange chapters.** Put them in order and remove any you don't want.
3. **Set the details.** Enter the title and author, and pick a cover.
4. **Merge.** Select **Merge and save EPUB**.

### Chapter controls

| Control | What it does |
| --- | --- |
| `⠿` | Drag a chapter to a new place |
| `↑` `↓` | Move one step |
| `👁` | Preview the chapter's text |
| `✕` / `↺` | Remove or restore |
| Checkbox | Select for moving or removing together |
| Contents | List the chapter in the table of contents |

## Limitations

- DRM-protected books can't be merged.
- Images used only by removed chapters stay in the file.
- Links to removed chapters become plain text.
- Read-along audio timing (media overlays) isn't carried over.
- Very large books may be slow, or run out of memory on phones.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| "The ZIP library didn't load" | Check your internet connection and reload. |
| "This isn't a readable EPUB file" | The file may be damaged or not an EPUB. Download it again. |
| Old version still showing | Hard refresh with Ctrl+Shift+R (Cmd+Shift+R on a Mac). |

## Built with

HTML, CSS and plain JavaScript, plus [JSZip](https://stuk.github.io/jszip/). Fonts: Outfit and IBM Plex Mono.
