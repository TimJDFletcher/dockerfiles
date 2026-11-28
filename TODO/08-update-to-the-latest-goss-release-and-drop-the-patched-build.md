# Update to the latest goss release and drop the patched-build workaround

Status: open
Section: Future Enhancements
Source: `containers/dockerfiles/samba-timemachine/TODO.md` (migrated 2026-09-17, removed from source repo)

**Update to the latest goss release and drop the patched-build workaround** — The `../goss` sibling project exists solely because goss `v0.4.9` (pinned in `GOSS_VERSION`) shipped vulnerable Go dependencies (`golang.org/x/crypto`), so it's compiled from source with `go get golang.org/x/crypto@latest` applied before build. Check https://github.com/goss-org/goss/releases for a version where those deps are already current upstream — if one exists, this whole multi-stage `COPY --from=goss` build (a separate Dockerfile, its own `./run build`/`test`/`release`, and the `GOSS_IMAGE`/`GOSS_VER` ARGs here) can likely be replaced with a plain pinned-and-checksummed download of the official release binary, same as most other consumers of goss do. Note: this project's own checksum-verification concern (see the completed "No checksum verification for goss binary" item above) was solved *by* switching to a from-source build — reverting to a prebuilt binary means re-adding explicit checksum verification, not just deleting the `../goss` project outright.

## Checked 2026-11-28: v0.4.10 still needs the patch

The official `goss_0.4.10_linux_{x86_64,arm64}.tar.gz` binaries (checksums match `goss_0.4.10_SHA256SUMS`) are built with Go 1.25.12, `x/crypto` v0.54.0, `x/net` v0.57.0 and `x/text` v0.40.0. `trivy rootfs --severity HIGH,CRITICAL --ignore-unfixed` reports 15 HIGH findings (34 at all severities), mostly in the Go stdlib. Our patched v0.4.10 build on Go 1.27 scans clean, so the patched build stays. Release assets are now goreleaser tarballs, not bare `goss-linux-<arch>` binaries; a switch to upstream has to download and extract the tarball.
