# 02. Client: ebook route with Range support

- Repository: audiobookshelf-client-react
- Needs: none
- Status: todo

Spec 3.4. The upstream ebook route reads the full file into memory.

## Done when

- [ ] New route `src/app/internal-api/fork/items/[id]/ebook/[[...fileId]]/route.ts`
- [ ] Forwards `Range`; returns upstream status, `Content-Range`, `Accept-Ranges`, `Content-Length` and a body stream
- [ ] Refreshes session cookies
- [ ] Operates for the primary file and a selected file
