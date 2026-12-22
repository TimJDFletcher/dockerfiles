# fritz-exporter Docker Image

[pdreker/fritz_exporter](https://github.com/pdreker/fritz_exporter) built from upstream at a pinned release. For FRITZ!Box Fiber models whose TR-064 interface reports 0 for both optical levels, the exporter reads the levels from the web UI instead.

Upgrading from 3.x: read upstream's [upgrade notes](https://github.com/pdreker/fritz_exporter/blob/main/docs/upgrading.md). Set `FRITZ_NAME` to keep the `friendly_name` label (the old default was `Fritz!Box`), and check dashboards and alerts for labels that moved to `_info` metrics.

## Usage

```bash
docker run --rm -p 9787:9787 \
  -e FRITZ_HOSTNAME=fritz.box -e FRITZ_USERNAME=exporter \
  -v /path/to/password:/pw:ro -e FRITZ_PASSWORD_FILE=/pw \
  timjdfletcher/fritz-exporter
```

The container runs as uid 65534: the password file must be readable by it. Configuration is the upstream environment variables (see upstream's documentation).

## Build

```bash
./run build
```

## Test

```bash
./run test
```

## Release

```bash
git tag fritz-exporter-v<version>
./run release
```
