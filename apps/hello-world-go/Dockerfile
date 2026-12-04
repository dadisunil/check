# The Go standard library is compiled INTO the binary, so the toolchain version decides which stdlib CVEs ship.
FROM golang:1.26-alpine AS build
WORKDIR /src
COPY go.mod main.go ./
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /hello .

# Chainguard base: minimal, no shell, runs non-root (approved-base policy)
# Pinned by digest (Chainguard's free tier only publishes :latest); refresh the digest deliberately
FROM cgr.dev/chainguard/static@sha256:218b3cb8fca3cd3a092905bf31228eaa4f1f9e5c3034ebfb3939e2661b2fec44
COPY --from=build /hello /hello
USER 65532:65532
EXPOSE 8080
ENTRYPOINT ["/hello"]
