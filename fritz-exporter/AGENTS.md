# fritz-exporter Agent Documentation

Our build of [pdreker/fritz_exporter](https://github.com/pdreker/fritz_exporter), the Prometheus exporter for FRITZ! devices, from upstream at a pinned release commit. It used to build the fork `TimJDFletcher/fritz_exporter` for one patch: when TR-064 answers 0 for both optical levels (FRITZ!Box 5530 Fiber, FRITZ!OS 8.25), read them from the web UI page `data.lua?page=fiberStats`. Upstream merged it ([#730](https://github.com/pdreker/fritz_exporter/pull/730)) and ships it since 4.0.0. Tracked in tim/estate#117.

## Core Components

| Component | Value |
|-----------|-------|
| Source | `FRITZ_EXPORTER_REPO` at `FRITZ_EXPORTER_COMMIT` (ARG, commit SHA of upstream's tag `fritzexporter-v<version>`) |
| Base image | `python:${PYTHON_VERSION}` (ARG), the same as upstream's Dockerfile |
| Build | Multi-stage: wheel built with `python -m build`, installed into a clean base |
| User | `65534:65534` (the Monitoring stack runs it as that uid) |
| Port | 9787 |
| Entrypoint | `python -m fritzexporter` |

## Developer Workflow (`./run`)

| Command | Description |
|---------|-------------|
| `build` | Build local image `timjdfletcher/fritz-exporter:tmp` |
| `test` | Build, then run the image tests |
| `clean` | Remove images and prune builder |
| `release` | Test, then multi-arch build/push of the newest `fritz-exporter-v*` tag |

## Testing

Direct container tests, no goss:

| Test | Expects |
|------|---------|
| `--version` | reports `EXPECTED_VERSION` (in `run`) |
| uid | `id -u` is 65534 |
| Optical-level fallback present | `fritzexporter.fritz_fiber` imports |
| No credentials | exit 1 and "Required env variables missing" |
| Published port | `/metrics` answers from the host with the device offline |

## Pitfalls

- The exporter listens on `127.0.0.1` by default; the image sets `FRITZ_LISTEN_ADDRESS=0.0.0.0`. A config file sets `listen_address` itself.
- 4.0.0 breaks labels and config: `FRITZ_NAME` defaults to the hostname (was `Fritz!Box`), which changes `friendly_name`; many labels moved to `_info` metrics; unknown config keys stop the exporter.
- `data.lua` pages are not a published interface: a FRITZ!OS update can rename `fiberStats`, and the levels read 0 again.
- The levels change once an hour whatever the scrape interval; the fallback adds one web request per scrape.
- Password: use `FRITZ_PASSWORD_FILE` with a file readable by uid 65534; never `FRITZ_PASSWORD` in a compose file.

## Dependency Update Workflow

1. Read upstream's upgrade notes for breaking changes: https://pdreker.github.io/fritz_exporter/ (`docs/upgrading.md`).
2. Set `FRITZ_EXPORTER_COMMIT` (and the comment above it) to the `fritzexporter-v<version>` tag's commit SHA, and `EXPECTED_VERSION` in `run`.
3. Check the Python tag upstream's Dockerfile uses (https://github.com/pdreker/fritz_exporter/blob/main/Dockerfile) and update `PYTHON_VERSION`.
4. `./run test`, then `git tag fritz-exporter-v<version> && ./run release` (owner only).
