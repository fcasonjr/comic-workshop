# Comic Workshop

A single-file browser app for making and unpacking comic files. No account, no subscription, and your files aren't uploaded.

**Use it online:** https://comic-workshop.netlify.app/

**Use it offline:** download `index.html` from this repository and open it in Chrome or Edge.

## Features
- Create CBZ files from JPEG, PNG, WebP, GIF, BMP, AVIF and PDF
- Open CBZ, CBR and CB7 files
- Reorder pages, choose a cover, and save all or selected pages
- Extract chosen images, including images embedded in PDFs
- Add optional comic details (ComicInfo.xml), including manga reading direction

## Limitations
- Password-protected CBR and CB7 files aren't supported
- Very large files may be slow

## Built with
JSZip, PDF.js, pdf-lib and 7z-wasm (7-Zip, including UnRAR code). Each is covered by its own license.
