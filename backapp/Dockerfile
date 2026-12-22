# builder stage
FROM golang:1.26.12-alpine3.24 AS builder

WORKDIR /app

# Prefer Takumi Guard for public Go modules, but fall back when it is unavailable.
# `|` retries on any proxy error (including HTTP 500); `,` retries only on 404/410.
ENV GOPROXY=https://golang.flatt.tech|https://proxy.golang.org,direct

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux go build -mod=mod -o /app/server ./cmd/server/main.go

# final stage
FROM alpine:3.24

WORKDIR /app

RUN apk upgrade --no-cache \
    && apk add --no-cache mysql-client \
    && addgroup -S app \
    && adduser -S -D -H -G app app \
    && mkdir -p /app/uploads /app/test-run-snapshots \
    && chown -R app:app /app

COPY --from=builder --chown=app:app /app/server ./server

EXPOSE 8080

USER app

CMD ["./server"]
