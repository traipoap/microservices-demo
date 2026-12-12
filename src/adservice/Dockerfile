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

# The builder stage must use a glibc-based image (not alpine/musl): the
# protoc-gen-grpc-java native plugin downloaded by the protobuf Gradle plugin is
# a glibc-linked Linux binary, so it cannot be executed on a musl (alpine) base.
# The final runtime stage stays on alpine JRE, which is fine because the native
# plugin is only needed at build time (generateProto), not at runtime.
FROM --platform=$BUILDPLATFORM eclipse-temurin:27.0.1.1_4-jdk AS builder

WORKDIR /app

COPY ["build.gradle", "gradlew", "./"]
COPY gradle gradle

RUN apt update -y && apt upgrade -y

RUN chmod +x gradlew
# Cache the Gradle home (wrapper distribution + resolved dependencies) in a
# BuildKit cache mount so repeated builds don't re-download everything from
# Maven Central, which can trigger HTTP 429 "Too Many Requests" rate limiting.
RUN --mount=type=cache,target=/root/.gradle ./gradlew downloadRepos

COPY . .
RUN chmod +x gradlew
RUN --mount=type=cache,target=/root/.gradle ./gradlew installDist

FROM eclipse-temurin:27.0.1.1_4-jre-alpine-3.24

# @TODO: https://github.com/GoogleCloudPlatform/microservices-demo/issues/2517
# Download Stackdriver Profiler Java agent
# RUN mkdir -p /opt/cprof && \
#     wget -q -O- https://storage.googleapis.com/cloud-profiler/java/latest/profiler_java_agent_alpine.tar.gz \
#     | tar xzv -C /opt/cprof && \
#     rm -rf profiler_java_agent.tar.gz

RUN apk update && apk upgrade --no-cache
# Non-root user (distroless has no user DB => numeric UID); 1000 matches runAsUser in kubernetes-manifests.
USER 1000:1000


WORKDIR /app
COPY --chown=1000:1000 --from=builder /app .

EXPOSE 9555
ENTRYPOINT ["/app/build/install/hipstershop/bin/AdService"]
