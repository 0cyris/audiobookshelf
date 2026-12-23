# Fork specification: PDF reader on Audiobookshelf v3

Status: in progress. See [`tickets/`](tickets/README.md).
Checked against server v3.0.1, React client v1.1.0 and `foliate-js` `abs-1.0.1`.

## 1. Goal

- Keep the custom PDF reader, on the v3 React client.
- Get upstream changes automatically. Repair the fork only when a sync fails.
- This is a permanent fork. There are no upstream pull requests.

## 2. Structure

v3 has two repositories. The Docker build downloads a prebuilt client archive from a GitHub release.

| Repository | Fork content |
|---|---|
| `0cyris/audiobookshelf-client-react` | PDF reader, client sync, client release |
| `0cyris/audiobookshelf` | Server sync, client pin, GHCR image build |

Rule: put fork code in new files. Change as few upstream lines as possible. Each changed upstream line is a possible conflict.

## 3. Client fork

### 3.1 Files

New files:

- `src/fork/pdf/`: reader component, layout, search, thumbnails, settings, strings, types
- `src/app/internal-api/fork/items/[id]/ebook/[[...fileId]]/route.ts`: ebook route with Range support
- `public/vendor/pdfjs-fork/`: PDF.js files that upstream does not ship (see 3.3)
- `cypress/tests/fork/`: tests
- `.github/workflows/fork-sync.yml`: sync and release

Changed upstream file (only one line): the `EreaderOverlay` import in `src/contexts/EreaderContext.tsx`. It points to `src/fork/ForkEreaderOverlay.tsx`, which sends `pdf` to the fork reader and all other formats to the upstream reader.

Do not change `package.json`, the lockfile, `en-us.json` or `foliate-js`. Keep the English strings in `src/fork/pdf/`.

### 3.2 Features to port

Source: `client/components/readers/PdfReader.vue` and the PDF settings in `Reader.vue`, at commit `932e439`.

- Layout: continuous scroll, single page, two page
- Zoom: fit width, fit page, actual size, steps, pinch, Ctrl + plus / minus / 0
- Navigation: collapsible outline, thumbnails, page number entry, links to exact positions
- Search: full text, highlights, next and previous match, Ctrl + F
- Display: rotate, invert colors
- Input: arrow keys, Page Up/Down, Home, End, wheel page turn in single page mode
- Memory: render only the pages near the view. Release the canvas of other pages.
- Progress: 1-based page number in `ebookLocation`. Current saved positions stay valid.

Port the logic, not the Vue structure. Move layout, search and text normalization into plain TypeScript modules with tests. Use the client's own buttons, inputs and modal.

Obey the v3 reader rules: stay above the media player, set `inert` when the player is full screen, and do not save progress when `keepProgress` is false.

Save PDF settings under a separate `localStorage` key. Upstream owns `ereaderSettings`.

### 3.3 PDF.js

Use the PDF.js 5.5 files that upstream copies to `/vendor/pdfjs/`. Load them at run time with the base path added. `foliate-js` does not export these files, so a normal import does not work.

- Replace `renderTextLayer()` (3.11) with the `TextLayer` class (5.x). Set the 5.x scale CSS variables.
- Set `cMapUrl`, `standardFontDataUrl` and `isEvalSupported: false`.
- Upstream does not ship the PDF.js `wasm` files, which scanned PDFs (JPEG 2000, JBIG2) need. The fork adds them from the same PDF.js version and sets `wasmUrl`.
- Test that the PDF.js version is the expected version, so that an upstream update cannot change it silently.

### 3.4 Loading large files

The upstream ebook route ignores Range requests and reads the full file into memory. The fork route forwards `Range`, and returns the status, `Content-Range`, `Accept-Ranges` and body stream. Next removes `Content-Length`, so the reader uses `PDFDataRangeTransport` and gets the size from `Content-Range`. Use the upstream `items/[id]/file/[fileId]/media` route as the pattern. It also refreshes the session cookies.

Keep `disableAutoFetch: true` and the 64 KB range size from the Vue reader.

## 4. Server fork

- Accept the v3 deletion of `client/`. Delete `component-tests.yml` and `i18n-integration.yml`, which test the Vue client.
- Add `FORK_CLIENT_RELEASE`. It contains one tag, for example `v1.1.0-fork.1`.
- `Dockerfile`: add `ARG CLIENT_REACT_REPOSITORY` and `ARG CLIENT_REACT_RELEASE` to the `fetch-client` stage. The upstream fetch script already reads these names. This is the only changed upstream file outside `.github/`.
- `docker-build.yml`: send the two build arguments. In `paths`, replace `client/**` with `FORK_CLIENT_RELEASE` and `scripts/fetch-client-react-runtime.js`.
- Do not change `clientReactRelease` in `package.json`. Upstream changes it for each client release.

Version rule: the tag without `-fork.N` must equal `clientReactRelease`. The Docker workflow must stop if they are different. This prevents a client that does not match the server.

## 5. Sync

| Time (UTC) | Job | Action |
|---|---|---|
| 05:00 | Client `fork-sync.yml` | Read `clientReactRelease` from upstream server `master`. Merge that client **tag**, not client `master`. Run checks, fork tests and build. Push. Publish `<tag>-fork.N`. |
| 06:00 | Server `sync-upstream.yml` | Merge upstream `master`. Find the newest matching fork client release. Write `FORK_CLIENT_RELEASE`. Push. |

- Both jobs keep the fork's workflow files, as the server job does now.
- If there is no matching client release, the server job stops and pushes nothing. It tries again the next day.
- The client job must build and publish the release itself. A tag pushed with `GITHUB_TOKEN` does not start the upstream `release-runtime.yml` workflow.
- The client job also needs a manual start, to publish `fork.N+1` after a change to the reader.
- For the same reason, a server sync does not start an image build. Start "Build and Push Docker Image" manually, as now. Thus, no upstream change reaches the running server without a decision.

### When a sync fails

| Failure | Repair |
|---|---|
| Conflict in `EreaderContext.tsx` | Point the `EreaderOverlay` import to `@/fork/ForkEreaderOverlay` again |
| Conflict in `Dockerfile` | Add the two `ARG` lines again |
| Typecheck fails in `src/fork/` | Upstream changed a shared component. Update the import or props. |
| PDF.js version test fails | Test the reader with the new version. Update the wasm files and expected version. |
| No matching client release | Repair the client job first. Then run the server job. |

## 6. Work sequence

1. **Client base:** range route, PDF.js loading, continuous scroll, zoom, progress. Test large, scanned and non-Latin PDFs.
2. **Client features:** all other items in 3.2, with tests.
3. **Client release:** `fork-sync.yml`, then publish `v1.1.0-fork.1`.
4. **Server:** merge v3, add the pin and Docker changes, update the sync job.
5. **Test image:** build with a test tag, not `latest`. Use a copy of the config folder.
6. **Change over:** back up the config and metadata folders, build `latest`, then enable the sync workflow.

Until step 6, the running server stays on v2.39.0 and the sync stays disabled. In this period, the server gets no upstream fixes.

Before step 6, read the v3 release notes. They report that legacy auth tokens are removed, so old API clients can need a new login or API key.

## 7. Acceptance

- Each feature in 3.2 operates on desktop. Pinch, scroll and the outline operate on a phone.
- A PDF of more than 200 MB opens before the full file is downloaded.
- A page saved by the Vue reader opens at the same page.
- The reader operates with the default base path and with a custom `ROUTER_BASE_PATH`.
- EPUB, MOBI and comics use the unchanged upstream reader.
- One manual run of each sync job passes with no conflict.
