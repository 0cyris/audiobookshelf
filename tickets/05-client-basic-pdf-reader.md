# 05. Client: basic PDF reader

- Repository: audiobookshelf-client-react
- Needs: 02, 03, 04
- Status: done

Spec 3.1 and 3.2.

## Done when

- [x] `EreaderContext.tsx` sends only `pdf` to the fork reader
- [x] Continuous scroll, page layouts, zoom, page number entry
- [x] Renders only the pages near the view; releases other canvases
- [x] Text selection
- [x] Resumes and saves the page; obeys `keepProgress`
- [x] Stays above the media player
- [x] A large PDF opens before the full download

## Notes

Tested on server v3.0.1 with a 273 MB, 300 page PDF. Opening it three times transferred 30 MB.

Also tested: media player open, a file opened without progress, and text selection by double click.

Not tested: a real phone, and a JBIG2 image (no sample).
