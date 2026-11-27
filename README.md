# Prepare Form (offline)

Turn any PDF, scan, photo or blank page into a **fillable PDF form**, entirely in your browser.
One self-contained HTML file. No install, no server, no uploads. It works with the network off.

Open `prepare-form.html` in Chrome, Edge, Firefox or Safari (double-clicking the file is fine).

## Features

**Start**
- **Single File**: PDF or images (PNG/JPG/WebP…). Existing fillable PDFs open with their fields, which you can edit (round-trips formats, calculations, actions, items, styles).
- **Scanner**: capture pages live from any camera (document camera, webcam, phone-as-webcam), or import pages saved by your scanner app. Presets: Autodetect Color, Black & White, Color, Grayscale, Color Photo. Also page size, DPI and an "Enhance" option (levels and paper whitening). Can append to an existing PDF.
- **Create New**: blank pages (Letter, Legal, A4, A5, Tabloid, custom; portrait or landscape).
- **Text recognition (OCR) for scans**: the built-in Tesseract 5 engine with its most accurate English model (`tessdata_best`) runs in a background worker. Tilted scans are straightened first. It is used for three things:
  - **Naming fields on scans**: detected fields get their names from the printed labels ("First Name", "Date of Birth", `QtyRow1`, radio choices…), the same as on typed PDFs.
  - **Searchable scans**: saved PDFs get an invisible text layer, so scanned pages can be searched (Ctrl+F), selected, copied and read by screen readers. Toggle it in More ▾.
  - **Editing text on scans**: the Edit text & images tool can replace recognized words on a scan. The cover patch matches the paper colour and the new text matches the ink colour.
- **Auto-detect form fields**: finds underlines, boxes, boxes with captions, table cells (named `ItemRow1`, `QtyRow1`…), comb boxes, check boxes and radio circles (grouped). It names fields from nearby labels and recognises date and signature lines. It handles slightly skewed, noisy scans.

**Toolbar** (same order as Acrobat): Select · Edit text & images · Add Text · Text field · Check box · Radio button · List box · Dropdown · Button · Image field · Date field · Digital signature · Barcode · Keep tool selected · Help.

**Editing**: click to place, or drag to draw. A name / Required / All Properties popup appears after placing. You can move, resize, nudge with the arrow keys, marquee-select, cut/copy/paste/duplicate, and undo/redo. Align, distribute, match size and center on page. Create Multiple Copies (grids named `Name.r.c`), Duplicate Across Pages, change field type, and use current properties as the new default. Use the Fields panel to filter, rename and drag to set tab order. Tab order can be manual, by row, by column or by structure, with Show tab numbers. Pages can be inserted, rotated or deleted.

**Properties** (Acrobat tabs):
- **General**: name, tooltip, visibility (visible / hidden / no-print / print-only), orientation, read-only, required, locked.
- **Appearance**: border colour, thickness and style, fill, font, size (Auto), text colour.
- **Position**: in inches, points, mm or cm.
- **Options**:
  - Text fields: alignment, default value, multi-line, scroll, rich text, character limit, password, file select, spell check, comb.
  - Check boxes and radio buttons: style (check, circle, cross, diamond, square, star), export value, checked by default, radios in unison.
  - Lists: items with export values, defaults, sort, custom text, multi-select, commit immediately.
  - Buttons: layout, label, icon, highlight.
- **Actions** (mouse up/down/enter/exit, focus, blur): JavaScript, reset form, submit form (FDF/HTML/XFDF/PDF), open link, print, show/hide fields, go to page, email.
- **Format**: number, percentage, date, time, special (zip, phone, SSN, arbitrary mask) or custom.
- **Validate**: range or script.
- **Calculate**: sum, product, average, min or max; simplified field notation; or a script, plus calculation order.
- **Signed** (signature fields): lock fields after signing.

All of these are written as standard Acrobat JavaScript (`AFNumber_Format`, `AFDate_FormatEx`, `AFSimple_Calculate`…), so they work in Acrobat/Reader and most viewers.

**Preview**: fill the form in the app with live formatting, keystroke filtering, validation, calculations, show/hide, reset, a date picker, image upload and a drawn or typed signature. Then save it **filled** or **filled & flattened**.

**Templates**: export or import a field layout as JSON and reuse it on a new version of the same form.

## Limitations (browser sandbox)
- Web pages can't drive TWAIN/WIA/SANE scanners. Scan with your OS app and import, or use a camera.
- OCR reads printed English text well, but handwriting and very small or faint print poorly. Recognition takes about 1–3 seconds per page. Untick "Recognize text" on the start screen to skip it.
- Word/Excel input isn't supported; save them as PDF first.
- Added text uses the 14 standard PDF fonts (Western European characters).
- Barcodes are real QR codes. Fixed content is stored in the PDF. A barcode that encodes form data is generated when you save a filled copy, because Acrobat's live barcode fields are proprietary.
- Signature fields are real, empty certificate-signature fields. The Preview "sign" is a drawn image, not a certificate signature.

## Building from source
`src/` contains the app. `build.mjs` inlines the libraries into one HTML file:

```
npm i pdfjs-dist@3.11.174 pdf-lib@1.17.1 qrcode-generator
cd ocr && npm i tesseract.js-core@6.1.2 && cd ..
# put tessdata_best English at ocr/dl/eng_best.traineddata
#   https://github.com/tesseract-ocr/tessdata_best/raw/main/eng.traineddata
node build.mjs            # -> dist/prepare-form.html (about 22 MB, with OCR)
node build.mjs --no-ocr   # -> lite build (about 2.3 MB, no OCR)
```

## Licences
The app is MIT. It bundles pdf.js (Apache-2.0, Mozilla), pdf-lib (MIT), qrcode-generator (MIT, Kazuhiko Arase), tesseract.js-core / Tesseract 5 (Apache-2.0) and the tessdata_best English model (Apache-2.0).
