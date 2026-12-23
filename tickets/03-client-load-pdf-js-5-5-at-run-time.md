# 03. Client: load PDF.js 5.5 at run time

- Repository: audiobookshelf-client-react
- Needs: none
- Status: done

Spec 3.3.

## Done when

- [x] Loads `/vendor/pdfjs/pdf.mjs` with the base path, one time only
- [x] Sets worker, cMaps, standard fonts and `isEvalSupported: false`
- [x] A test fails if the PDF.js version is not the expected version; the reader only logs a warning
- [x] Scanned PDFs (JPEG 2000, JBIG2) tested; `wasm` files added if necessary

## Notes

JPEG 2000 tested; it needs the added `wasm` files. JBIG2 uses the same folder but is not tested: no sample file.
