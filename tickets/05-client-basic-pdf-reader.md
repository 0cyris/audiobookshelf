# 05. Client: basic PDF reader

- Repository: audiobookshelf-client-react
- Needs: 02, 03, 04
- Status: in progress

Spec 3.1 and 3.2.

## Done when

- [x] `EreaderContext.tsx` sends only `pdf` to the fork reader
- [x] Continuous scroll, page layouts, zoom, page number entry
- [x] Renders only the pages near the view; releases other canvases
- [ ] Text selection
- [x] Resumes and saves the page; obeys `keepProgress`
- [ ] Stays above the media player
- [x] A large PDF opens before the full download

## Notes

Tested on server v3.0.1 with a 273 MB, 300 page PDF. Opening it three times transferred 30 MB.

Not tested yet: with the media player open, `keepProgress` off, a phone, and selecting text by hand. The position of the text layer is correct.
