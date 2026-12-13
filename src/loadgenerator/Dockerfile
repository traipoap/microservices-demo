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

ARG BUILDPLATFORM=linux/amd64

FROM --platform=$BUILDPLATFORM python:3.12.16-alpine3.25 AS base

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
    && rm -rf /var/cache/apk/*

WORKDIR /loadgen

USER 1000:1000

COPY --chown=root:root --chmod=775 --from=builder /install /usr/local

# Add application code.
COPY --chown=root:root --chmod=775 locustfile.py .
COPY --chown=root:root --chmod=775 entrypoint.sh .
COPY --chown=1000:1000 --chmod=775 requirements.in .

# enable gevent support in debugger
ENV GEVENT_SUPPORT=True

LABEL org.opencontainers.image.title="loadgenerator" \
      org.opencontainers.image.source="https://github.com/traipoap/microservices-demo" \
      org.opencontainers.image.licenses="Apache-2.0"

ENTRYPOINT ["/bin/sh", "/loadgen/entrypoint.sh"]
