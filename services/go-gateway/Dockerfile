# syntax=docker/dockerfile:1

FROM golang:1.26-alpine AS builder
WORKDIR /src

ENV CGO_ENABLED=0 \
    GOTOOLCHAIN=auto

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN go build -p 2 -trimpath -ldflags="-s -w" -o /out/go-gateway ./cmd/server

FROM alpine:3.21 AS runtime
RUN apk add --no-cache ca-certificates tzdata wget \
    && adduser -D -u 10001 echocanvas

WORKDIR /app
COPY --from=builder /out/go-gateway /usr/local/bin/go-gateway

USER echocanvas
EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=5 \
    CMD wget -qO- http://127.0.0.1:8080/healthz >/dev/null 2>&1 || exit 1

ENTRYPOINT ["/usr/local/bin/go-gateway"]
