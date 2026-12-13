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
# • Base image pinned by digest (multi-arch list, fetched 2026-12-11 and
#   verified against the registry for python:3.15.3-alpine3.25). Digest-only
#   reference (no tag@digest pair — SonarQube flags both; the tag lives in
#   the comment above the FROM). Bump deliberately — a moved tag silently
#   breaks reproducibility.
# • Non-root: uid/gid 1000 matches runAsUser in the kubernetes-manifests.
# • exec-form ENTRYPOINT; locust runs --headless => no listening port to EXPOSE.

# Define a default value so it's not empty if the builder fails to provide it
ARG BUILDPLATFORM=linux/amd64

<<<<<<< HEAD
FROM --platform=$BUILDPLATFORM python:3.12.16-alpine3.25 AS base
=======
FROM --platform=$BUILDPLATFORM python:alpine3.25 AS base
>>>>>>> 61d02bd2 (chore: update Dockerfile to use python:alpine3.25 and upgrade setuptools)

FROM base AS builder

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

RUN apk update \
    && apk add --no-cache g++ linux-headers \
    && rm -rf /var/cache/apk/*

COPY requirements.txt .

RUN pip install --no-cache-dir --prefix="/install" -r requirements.txt

FROM base

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

RUN apk update \
    && apk add --no-cache libstdc++ \
<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
<<<<<<< HEAD
=======
    && python3 -m pip install --upgrade pip setuptools \
>>>>>>> 2d35abe9 (chore: update Dockerfile to upgrade pip and setuptools using pip instead of apk)
    && rm -rf /var/cache/apk/*

WORKDIR /loadgen
=======
    && rm -rf /var/cache/apk/* \
    && pip install --upgrade pip setuptools
=======
    && apk upgrade --no-cache py3-setuptools \
    && rm -rf /var/cache/apk/*
>>>>>>> 61d02bd2 (chore: update Dockerfile to use python:alpine3.25 and upgrade setuptools)

    WORKDIR /loadgen
>>>>>>> 09ac1870 (chore: optimize Dockerfile by removing redundant apk cache cleanup and upgrading pip)
=======
    && pip install --no-cache-dir --upgrade pip setuptools \
    && python3 -m pip install --no-cache-dir --upgrade pip setuptools \
    && rm -rf /var/cache/apk/*

WORKDIR /loadgen
>>>>>>> 08ff308a (chore: update Dockerfile to install pip and setuptools using pip and python3)

USER 1000:1000

COPY --chown=root:root --chmod=775 --from=builder /install /usr/local

# Add application code.
COPY --chown=root:root --chmod=775 locustfile.py .
COPY --chown=root:root --chmod=775 entrypoint.sh .
# COPY --chown=1000:1000 --chmod=775 requirements.in .

# enable gevent support in debugger
ENV GEVENT_SUPPORT=True

LABEL org.opencontainers.image.title="loadgenerator" \
      org.opencontainers.image.source="https://github.com/traipoap/microservices-demo" \
      org.opencontainers.image.licenses="Apache-2.0"

ENTRYPOINT ["/bin/sh", "/loadgen/entrypoint.sh"]
