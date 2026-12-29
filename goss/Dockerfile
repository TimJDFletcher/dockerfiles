# Build goss from source with updated dependencies
# Usage: COPY --from=timjdfletcher/goss:latest /goss /path/to/goss

ARG GO_VERSION="1.27.5"
ARG GOSS_VERSION="v0.4.10"

# Compile on the build host and cross-compile: the Go toolchain crashes under qemu
FROM --platform=${BUILDPLATFORM} golang:${GO_VERSION} AS builder

ARG GOSS_VERSION
ARG TARGETARCH

WORKDIR /build

# Clone goss and update vulnerable dependencies before building
RUN git clone --depth 1 --branch ${GOSS_VERSION} https://github.com/goss-org/goss.git . && \
    go get golang.org/x/crypto@latest golang.org/x/net@latest && \
    go mod tidy && \
    CGO_ENABLED=0 GOOS=linux GOARCH="${TARGETARCH}" go build \
        -ldflags "-s -w -X github.com/goss-org/goss/util.Version=${GOSS_VERSION}-patched" \
        -o /goss \
        ./cmd/goss

# Verify the build (only the native binary can run here)
RUN if [ "${TARGETARCH}" = "$(go env GOHOSTARCH)" ]; then /goss --version; fi

# Minimal final image with just the binary
FROM scratch

COPY --from=builder /goss /goss

ENTRYPOINT ["/goss"]
