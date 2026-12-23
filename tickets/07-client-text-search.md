# 07. Client: text search

- Repository: audiobookshelf-client-react
- Needs: 05
- Status: done

Port `normalizeText`, `runSearch` and highlights. Keep the text functions in a tested module.

## Done when

- [x] Ligatures, soft hyphens and whitespace
- [x] Progress, excerpts, highlights, next and previous match
- [x] Ctrl + F opens search

## Notes

Highlights use the CSS Highlight API. A browser without it shows the results but no color on the page. The styles are in `highlights.css`, because a CSS module renames the highlights.

Search of a 273 MB, 300 page PDF with 9300 matches took 10 seconds.
