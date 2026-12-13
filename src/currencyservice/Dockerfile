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
# • Non-root: numeric uid/gid 1000 (matches runAsUser/runAsGroup in the
#   kubernetes-manifests and the USER 1000:1000 convention used by the other
#   services; the node base image already provides this uid via its `node` user).
# • exec-form ENTRYPOINT (proper signal handling); EXPOSE documents port.

# Define a default value so it's not empty if the builder fails to provide it
ARG BUILDPLATFORM=linux/amd64

# node:26.14.0-alpine3.25 @ sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb
FROM --platform=$BUILDPLATFORM node@sha256:5ad993aa6dbdfde1ee44f2e9d3cfba127e9985815965d4269b7ade77b54a8392 AS builder

# Some packages (e.g. @google-cloud/profiler) require additional
# deps for post-install scripts
RUN apk add --update --no-cache \
    python3 \
    make \
    g++

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install --omit=dev

# node:26.14.0-alpine3.25 @ sha256:454d0b04... — same digest as the builder:
# the runtime Node ABI always matches the compiled native deps (no floating
# `apk add nodejs` version).
FROM --platform=$BUILDPLATFORM node@sha256:5ad993aa6dbdfde1ee44f2e9d3cfba127e9985815965d4269b7ade77b54a8392

WORKDIR /usr/src/app

# Non-root user (numeric UID/GID; the node alpine image already maps uid/gid
# 1000 to its built-in `node` user). 1000 matches runAsUser in the k8s manifests.
USER 1000:1000

COPY --from=builder --chown=1000:1000 /usr/src/app/node_modules ./node_modules

RUN apk update && apk upgrade --no-cache \
    && npm install -g npm@latest && npm cache clean --force

# Copy only the files the server needs at runtime — not the whole build
# context. This keeps dev/build files (client.js, genproto.sh,
# package-lock.json, local notes, etc.) out of the image.
COPY --chown=1000:1000 \
    package.json \
    server.js \
    data/ \
    proto/ \
    ./

LABEL org.opencontainers.image.title="currencyservice" \
      org.opencontainers.image.source="https://github.com/traipoap/microservices-demo" \
      org.opencontainers.image.licenses="Apache-2.0"

EXPOSE 7000

ENTRYPOINT [ "node", "server.js" ]
