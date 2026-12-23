# 02. Client: ebook route with Range support

- Repository: audiobookshelf-client-react
- Needs: none
- Status: done

Spec 3.4. The upstream ebook route reads the full file into memory.

## Done when

- [x] New route `src/app/internal-api/fork/items/[id]/ebook/[[...fileId]]/route.ts`
- [x] Forwards `Range`; returns upstream status, `Content-Range`, `Accept-Ranges` and a body stream
- [x] Refreshes session cookies
- [x] Operates for the primary file and a selected file

## Notes

Next removes `Content-Length` from streamed responses. The reader gets the file size from `Content-Range`.
