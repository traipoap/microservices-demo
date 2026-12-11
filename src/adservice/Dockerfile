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

# eclipse-temurin:25.0.4_7-jdk-noble @ sha256:2feab631bffce6236d8bb5261a4abe19a8d6f85bad1c01166f74686c983d011f
FROM --platform=$BUILDPLATFORM eclipse-temurin@sha256:2feab631bffce6236d8bb5261a4abe19a8d6f85bad1c01166f74686c983d011f AS builder

WORKDIR /app

COPY ["build.gradle", "gradlew", "./"]
COPY gradle gradle
RUN chmod +x gradlew
RUN ./gradlew downloadRepos

COPY . .
RUN chmod +x gradlew
RUN ./gradlew installDist

# eclipse-temurin:25.0.4_7-jre-alpine @ sha256:2ca9adf44f5c29d28ecd26cf92d75cc0c66b7f32bfd839a4439e363a8b428af8
FROM eclipse-temurin@sha256:2ca9adf44f5c29d28ecd26cf92d75cc0c66b7f32bfd839a4439e363a8b428af8

# @TODO: https://github.com/GoogleCloudPlatform/microservices-demo/issues/2517
# Download Stackdriver Profiler Java agent
# RUN mkdir -p /opt/cprof && \
#     wget -q -O- https://storage.googleapis.com/cloud-profiler/java/latest/profiler_java_agent_alpine.tar.gz \
#     | tar xzv -C /opt/cprof && \
#     rm -rf profiler_java_agent.tar.gz

WORKDIR /app
COPY --from=builder /app .

# Non-root user; uid/gid 1000 matches runAsUser in kubernetes-manifests.
USER 1000:1000

LABEL org.opencontainers.image.title="adservice" \
      org.opencontainers.image.source="https://github.com/traipoap/microservices-demo" \
      org.opencontainers.image.licenses="Apache-2.0"

EXPOSE 9555
ENTRYPOINT ["/app/build/install/hipstershop/bin/AdService"]
