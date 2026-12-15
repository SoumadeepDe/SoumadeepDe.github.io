FROM golang:1.23.12-bookworm AS go
FROM mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm

# Match .go-version, .node-version, hugoblox.yaml, and package.json.
ARG HUGO_VERSION=0.162.1
COPY --from=go /usr/local/go /usr/local/go
ENV PATH="/usr/local/go/bin:${PATH}"

RUN set -eux; \
    arch="$(dpkg --print-architecture)"; \
    curl -fsSL "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-${arch}.tar.gz" -o /tmp/hugo.tar.gz; \
    tar -xzf /tmp/hugo.tar.gz -C /usr/local/bin hugo; \
    rm /tmp/hugo.tar.gz; \
    corepack enable; \
    corepack prepare pnpm@10.14.0 --activate; \
    mkdir -p /home/node/.local/share/pnpm; \
    chown -R node:node /home/node/.local
