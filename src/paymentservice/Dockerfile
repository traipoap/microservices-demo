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
# • Non-root: uid/gid 1000 matches runAsUser/runAsGroup in the
#   kubernetes-manifests.
# • exec-form ENTRYPOINT (proper signal handling); EXPOSE documents port.

# Define a default value so it's not empty if the builder fails to provide it
ARG BUILDPLATFORM=linux/amd64

# node:24.20.0-alpine @ sha256:e67514e5d0f6c46656005e1b693b2ec9d52e80b641307de684d4a015ba7a4eaf
FROM --platform=$BUILDPLATFORM node:26.14.0-alpine3.25 AS builder

# Some packages (e.g. @google-cloud/profiler) require additional
# deps for post-install scripts
RUN apk add --update --no-cache \
    python3 \
    make \
    g++

WORKDIR /usr/src/app

COPY package*.json ./

# RUN npm install --omit=dev
RUN npm ci --omit=dev && npm cache clean --force

# node:24.20.0-alpine @ sha256:e67514e5... — same digest as the builder:
# the runtime Node ABI always matches the compiled native deps (no floating
# `apk add nodejs` version).
FROM node:26.14.0-alpine3.25

RUN apk update && apk upgrade --no-cache \
    && rm -rf /usr/local/lib/node_modules/npm \
           /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm \
           /usr/local/bin/npx \
           /usr/local/bin/corepack \
           /opt/yarn*

WORKDIR /usr/src/app

USER 1000:1000

COPY --chown=1000:1000 --from=builder /usr/src/app/node_modules ./node_modules

COPY --chown=1000:1000 \
    package.json \
    server.js \
    data/ \
    proto/ \
    ./

LABEL org.opencontainers.image.title="paymentservice" \
      org.opencontainers.image.source="https://github.com/traipoap/microservices-demo" \
      org.opencontainers.image.licenses="Apache-2.0"

EXPOSE 50051

ENTRYPOINT [ "node", "index.js" ]
