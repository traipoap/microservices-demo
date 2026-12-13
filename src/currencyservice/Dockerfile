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

# Define a default value so it's not empty if the builder fails to provide it
ARG BUILDPLATFORM=linux/amd64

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

FROM --platform=$BUILDPLATFORM node:26.14.0-alpine3.25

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
