FROM docker.io/library/node:24.24.0-alpine3.24 AS deps

RUN apk upgrade --no-cache \
    && apk add --no-cache 'ca-certificates>=20261020-r0' \
    && update-ca-certificates

WORKDIR /app

COPY package.json package-lock.json ./
# Keep npm's bundled archive and glob parsers out of downstream stages.
RUN npm ci --ignore-scripts --no-audit --no-fund \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx


FROM deps AS development

COPY . .

EXPOSE 5173

CMD ["./node_modules/.bin/vite", "--host", "0.0.0.0"]


FROM deps AS build

COPY . .

RUN ./node_modules/.bin/vite build


# Rebuild Caddy with the pinned builder's Go toolchain.
FROM docker.io/library/caddy:2.11.9-builder-alpine@sha256:9b3b78b3c3217d80a9c3b1ed0bef225f88a08b13b6ab49d2acb9c25236ce2d8b AS caddy-build

RUN apk upgrade --no-cache \
    && apk add --no-cache 'ca-certificates>=20261020-r0' \
        'brotli-libs>=1.2.1-r0' 'curl>=8.23.0-r0' 'libcurl>=8.23.0-r0' \
    && update-ca-certificates \
    && go version \
    && go mod download github.com/caddyserver/caddy/v2@v2.11.9 \
    && cp -R "$(go env GOMODCACHE)/github.com/caddyserver/caddy/v2@v2.11.9" /tmp/caddy-src \
    && cd /tmp/caddy-src \
    && go get golang.org/x/net@v0.65.0 github.com/klauspost/compress@v1.20.5 \
        go.opentelemetry.io/otel/sdk@v1.48.0 go.opentelemetry.io/otel/sdk/log@v1.48.0 \
    && CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X github.com/caddyserver/caddy/v2.CustomVersion=v2.11.9" -o /usr/bin/caddy ./cmd/caddy


# The official runtime currently bundles vulnerable curl/libcurl 8.22.0.
# Caddy is pure Go and does not need either; keep the application runtime minimal.
FROM docker.io/library/alpine:3.24 AS production

RUN apk upgrade --no-cache \
    && apk add --no-cache 'ca-certificates>=20261020-r0' libcap mailcap \
    && update-ca-certificates \
    && mkdir -p /config/caddy /data/caddy /etc/caddy /srv \
    && chmod 1777 /config/caddy /data/caddy

ENV XDG_CONFIG_HOME=/config \
    XDG_DATA_HOME=/data

COPY --from=caddy-build /usr/bin/caddy /usr/bin/caddy
RUN setcap cap_net_bind_service=+ep /usr/bin/caddy

COPY Caddyfile /etc/caddy/Caddyfile
COPY --from=build /app/dist /srv

LABEL org.opencontainers.image.version=v2.11.9 \
      org.opencontainers.image.licenses=Apache-2.0 \
      org.opencontainers.image.source=https://github.com/caddyserver/caddy

WORKDIR /srv
EXPOSE 80 443 443/udp
CMD ["caddy", "run", "--config", "/etc/caddy/Caddyfile", "--adapter", "caddyfile"]
