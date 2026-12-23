# 01. Block script execution in the v2 PDF reader

- Repository: audiobookshelf
- Needs: none
- Status: done

The v2 reader uses PDF.js 3.11 (CVE-2024-4367). A malicious PDF can run JavaScript.

## Done when

- [x] `getDocument()` in `client/components/readers/PdfReader.vue` sets `isEvalSupported: false`
