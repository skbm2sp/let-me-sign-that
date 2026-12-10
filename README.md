# Let me sign that

A small web app that stamps the same signature block onto any PDF. Set the printed names, captions, signature images and signing dates once, and they land in the same place on every file, whatever the page size or orientation.

Everything runs in your browser. PDFs and signature images are never uploaded anywhere.

## Features

- **Layouts:** signatories side by side (one column each) or stacked like a formal letter, from one to four people, each with an optional label such as "Prepared by:" or "Noted by:".
- **Alignment:** left, center or right for the text, and for where a stacked block sits on the page.
- **Fonts:** Arial, Calibri, Century Gothic, Helvetica, Lato and Times New Roman, with separate sizes for name, caption, date and label, plus capital or bold names and an optional signature line.
- **Dates:** shown beside the signature, above it, or under the caption, in six formats, with editable text before the date (for example `signed:`).
- **Signatures:** upload a photo or scan (the white paper background is removed automatically) or draw one on screen.
- **Placement:** last page, first page, every page, or a list such as `1, 3-4, last`. Drag the block on the preview to move it.
- **Units:** mm, cm, inches or points.
- **Any page size:** keep the block the same physical size on every PDF, or scale it with the page. Portrait, landscape and rotated pages are all handled.
- **Batch:** add many PDFs at once and download them all as one `.zip`.
- **Templates:** five built-in ones, plus your own. Saved templates live in your browser; use Export and Import to move them between computers.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `let-me-sign-that`).
2. Upload everything in this folder to it, keeping the `fonts` and `vendor` folders as they are. On github.com: **Add file → Upload files**, then drag in the folder contents.
3. Open **Settings → Pages**, set **Source** to *Deploy from a branch*, pick the `main` branch and the `/ (root)` folder, and save.
4. After a minute or two the app is live at `https://<your-username>.github.io/let-me-sign-that/`.

## Run it on your own computer

- **Quickest:** double-click `index.html`. Everything works, but the live page preview needs an internet connection the first time to fetch its viewer library.
- **Fully offline:** from this folder, run `python -m http.server 8000`, then open <http://localhost:8000>.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole app: layout, styles and code |
| `fonts/` | The bundled fonts (`.ttf`) and the same data as `fonts.js`, so fonts also work when the page is opened straight from disk |
| `vendor/` | Local copies of the libraries the app uses, with their licenses |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## About the fonts

Arial, Calibri and Century Gothic are commercial fonts that can't be redistributed, so the app embeds free equivalents in the PDFs it makes:

- **Arial:** Liberation Sans, which has the same letter widths.
- **Calibri:** Carlito, which has the same letter widths.
- **Century Gothic:** TeX Gyre Adventor, which has the same geometric design.
- **Lato:** Lato itself. Bold Lato uses Carlito Bold, which is drawn from Lato.
- **Helvetica and Times New Roman:** the versions built into every PDF reader.

The bundled fonts only include Western European characters (English, Filipino, Spanish, French and similar). Other characters are replaced with `?`.

## Credits

- [pdf-lib](https://pdf-lib.js.org) 1.17.1: writes the signed PDFs (MIT).
- [PDF.js](https://mozilla.github.io/pdf.js/): draws the preview (Apache 2.0).
- [JSZip](https://stuk.github.io/jszip/) 3.10.1: bundles several files into one download (MIT).
- The fonts' licenses are in `fonts/LICENSE.txt` (SIL Open Font License 1.1 and GUST Font License).

## License

The app's own code is released under the MIT License (see `LICENSE`). The bundled libraries and fonts keep their own licenses.
