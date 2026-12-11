# syntax=docker/dockerfile:1
# Copyright 2020 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

# ── Hardened build ─────────────────────────────────────────────────────────
# • Base images pinned by digest (multi-arch list, fetched 2026-12-11).
#   Bump deliberately — a moved tag silently breaks reproducibility.
# • References are digest-only (no tag@digest pair — SonarQube flags both;
#   the tag lives in the comment above each FROM).
# • Static binary: CGO_ENABLED=0 cross-compile, -trimpath + -buildvcs=false
#   (no local paths / git metadata baked in), -ldflags="-s -w".
# • Distroless runtime: no shell, no package manager, no libc — nothing at
#   the OS layer to patch; minimal attack surface.
# • Non-root: uid/gid 1000 matches runAsUser/runAsGroup in the
#   kubernetes-manifests (distroless has no user DB => numeric IDs).
# • exec-form ENTRYPOINT (proper signal handling); EXPOSE documents port.

# Define a default value so it's not empty if the builder fails to provide it
ARG BUILDPLATFORM=linux/amd64

# golang:1.27.4-alpine3.24 @ sha256:70bd7ddea8b6cbe5d6943cde279d6b67feb10cc924fb9100d1d8757c1575b280
# (unified with the other Go services — static builds are libc-agnostic)
FROM --platform=$BUILDPLATFORM golang@sha256:70bd7ddea8b6cbe5d6943cde279d6b67feb10cc924fb9100d1d8757c1575b280 AS builder
ARG TARGETOS=linux
ARG TARGETARCH=amd64
WORKDIR /src

# restore dependencies
COPY go.mod go.sum ./
RUN go mod download
COPY . .

# Skaffold passes in debug-oriented compiler flags
ARG SKAFFOLD_GO_GCFLAGS
RUN GOOS=${TARGETOS} GOARCH=${TARGETARCH} CGO_ENABLED=0 go build \
        -trimpath -buildvcs=false \
        -ldflags="-s -w" -gcflags="${SKAFFOLD_GO_GCFLAGS}" \
        -o /go/bin/frontend .

# gcr.io/distroless/static:nonroot @ sha256:8ce6dd87e9823c5b48dcfb2c8604714ccb351ce59607327bcc4957448da279b5
# Pinned by digest (fetched 2026-12-11) for reproducible builds; bump
# deliberately when a new distroless release lands. The :nonroot variant
# ships the same packages with a non-root default user; USER below keeps
# uid/gid 1000 to match the k8s manifests.
FROM gcr.io/distroless/static@sha256:8ce6dd87e9823c5b48dcfb2c8604714ccb351ce59607327bcc4957448da279b5

# Non-root user (distroless has no user DB => numeric UID); 1000 matches runAsUser in kubernetes-manifests.
USER 1000:1000
WORKDIR /src
COPY --chown=1000:1000 --from=builder /go/bin/frontend /src/server
COPY --chown=1000:1000 ./templates ./templates
COPY --chown=1000:1000 ./static ./static

LABEL org.opencontainers.image.title="frontend" \
      org.opencontainers.image.source="https://github.com/traipoap/microservices-demo" \
      org.opencontainers.image.licenses="Apache-2.0"

# Definition of this variable is used by 'skaffold debug' to identify a golang binary.
# Default behavior - a failure prints a stack trace for the current goroutine.
# See https://golang.org/pkg/runtime/
ENV GOTRACEBACK=single

EXPOSE 8080
ENTRYPOINT ["/src/server"]
