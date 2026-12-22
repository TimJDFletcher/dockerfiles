ARG PYTHON_VERSION="3.15.3-alpine"

# Build the wheel from upstream, pinned by commit SHA
FROM python:${PYTHON_VERSION} AS build
ARG FRITZ_EXPORTER_REPO="https://github.com/pdreker/fritz_exporter.git"
# fritzexporter-v4.1.0
ARG FRITZ_EXPORTER_COMMIT="514029eb2fa4482005a8b602bdca6dc15102cb84"

RUN apk add --no-cache build-base libffi-dev openssl-dev rust cargo git && \
    pip install --no-cache-dir --upgrade pip build

WORKDIR /src
RUN git init -q . && \
    git fetch --depth 1 "${FRITZ_EXPORTER_REPO}" "${FRITZ_EXPORTER_COMMIT}" && \
    git checkout -q FETCH_HEAD && \
    test "$(git rev-parse HEAD)" = "${FRITZ_EXPORTER_COMMIT}" && \
    python -m build --wheel

FROM python:${PYTHON_VERSION}

LABEL Name=fritz-exporter
EXPOSE 9787
# The exporter defaults to 127.0.0.1, unreachable through a published port
ENV PIP_NO_CACHE_DIR="true" \
    FRITZ_LISTEN_ADDRESS="0.0.0.0"

COPY --from=build /src/dist/*.whl /tmp/

RUN pip install /tmp/fritz_exporter-*.whl && \
    rm /tmp/fritz_exporter-*.whl

USER 65534:65534
ENTRYPOINT ["python", "-m", "fritzexporter"]
