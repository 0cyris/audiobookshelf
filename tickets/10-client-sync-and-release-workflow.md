# 10. Client: sync and release workflow

- Repository: audiobookshelf-client-react
- Needs: 05-09
- Status: todo

Spec 5. Upstream `release-runtime.yml` does not start from a `GITHUB_TOKEN` tag.

## Done when

- [ ] Merges the client tag that upstream server `master` uses
- [ ] Keeps fork workflow files
- [ ] Runs checks, fork tests and build before it pushes
- [ ] Publishes `<tag>-fork.N` with the runtime archive
- [ ] Manual start publishes `fork.N+1`
