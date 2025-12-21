# Build stage - using Alpine for smaller base and musl for static linking
FROM rust:alpine AS builder

# Install build dependencies (perl/make needed for vendored openssl)
RUN apk add --no-cache musl-dev git pkgconfig openssl-dev perl make

WORKDIR /app

# Clone phos repo (try tagged version first, fall back to main)
ARG UPSTREAM_VERSION=0.4.3
RUN git clone --depth 1 --branch v${UPSTREAM_VERSION} https://github.com/Hydepwns/phos.git . || \
    git clone --depth 1 https://github.com/Hydepwns/phos.git .

# Build the aggregator binary
RUN PHOS_GIT_HASH=$(git rev-parse --short HEAD 2>/dev/null || echo "dappnode") \
    PHOS_BUILD_DATE=$(date -u +%Y-%m-%d) \
    cargo build --release --bin phos-aggregator

# Strip binary for smaller size
RUN strip target/release/phos-aggregator

# Final stage - Alpine for CA certs (required by bollard/reqwest TLS)
FROM alpine:3.21

# Install CA certificates for TLS connections
RUN apk add --no-cache ca-certificates

# Copy the binary
COPY --from=builder /app/target/release/phos-aggregator /usr/local/bin/phos-aggregator

# Expose web UI port
EXPOSE 8180

ENTRYPOINT ["/usr/local/bin/phos-aggregator"]
