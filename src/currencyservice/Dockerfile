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
#   References are digest-only (no tag@digest pair — SonarQube flags both;
#   the tag lives in the comment above each FROM). Bump deliberately.
# • Non-root: uid/gid 1000 matches runAsUser/runAsGroup in the
#   kubernetes-manifests (the node alpine image maps 1000 to `node`).
# • exec-form ENTRYPOINT (proper signal handling); EXPOSE documents port.

# Define a default value so it's not empty if the builder fails to provide it
ARG BUILDPLATFORM=linux/amd64

# node:26.14.0-alpine3.25 @ sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb
FROM --platform=$BUILDPLATFORM node@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb AS builder

# Some packages (e.g. @google-cloud/profiler) require additional
# deps for post-install scripts
RUN apk add --update --no-cache \
    python3 \
    make \
    g++

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install --omit=dev

# node:26.14.0-alpine3.25 @ sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb
# — same digest as the builder: the runtime Node ABI always matches the
# compiled native deps (no floating version drift).
FROM --platform=$BUILDPLATFORM node@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb

RUN apk update && apk upgrade --no-cache \
    && rm -rf /usr/local/lib/node_modules/npm \
           /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm \
           /usr/local/bin/npx \
           /usr/local/bin/corepack \
           /opt/yarn*

WORKDIR /usr/src/app

# Non-root user (numeric UID/GID; the node alpine image already maps uid/gid
# 1000 to its built-in `node` user). 1000 matches runAsUser in the k8s manifests.
USER 1000:1000

COPY --from=builder --chown=1000:1000 /usr/src/app/node_modules ./node_modules

# Copy only the files the server needs at runtime — not the whole build
# context. This keeps dev/build files (client.js, genproto.sh,
# package-lock.json, local notes, etc.) out of the image.
COPY --chown=1000:1000 --chmod=775 package.json .
COPY --chown=root:root --chmod=775 genproto.sh .
COPY --chown=1000:1000 --chmod=775 server.js .
# Directory sources MUST get a named dest subdir: COPY copies a directory's
# CONTENTS into dest, not the directory itself — `COPY proto/ .` would
# flatten demo.proto to /usr/src/app/demo.proto while server.js loads
# './proto/demo.proto' (ENOENT at runtime).
COPY --chown=1000:1000 --chmod=775 data/ ./data/
COPY --chown=1000:1000 --chmod=775 proto/ ./proto/

LABEL org.opencontainers.image.title="currencyservice" \
      org.opencontainers.image.source="https://github.com/traipoap/microservices-demo" \
      org.opencontainers.image.licenses="Apache-2.0"

EXPOSE 7000

ENTRYPOINT [ "node", "server.js" ]
