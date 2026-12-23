# 03. Client: load PDF.js 5.5 at run time

- Repository: audiobookshelf-client-react
- Needs: none
- Status: todo

Spec 3.3.

## Done when

- [ ] Loads `/vendor/pdfjs/pdf.mjs` with the base path, one time only
- [ ] Sets worker, cMaps, standard fonts and `isEvalSupported: false`
- [ ] Fails with a clear error if the PDF.js version is not the expected version
- [ ] Scanned PDFs (JPEG 2000, JBIG2) tested; `wasm` files added if necessary
