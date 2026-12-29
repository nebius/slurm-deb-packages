ARG BASE_IMAGE

FROM $BASE_IMAGE AS builder

ARG TARGETARCH
ARG CUDA_SAMPLES_VERSION
ARG DEBIAN_FRONTEND=noninteractive

RUN echo 'deb [trusted=yes] https://repo.goreleaser.com/apt/ /' > /etc/apt/sources.list.d/goreleaser.list && \
    apt-get update && apt-get install -y build-essential git cmake nfpm

RUN git clone --depth 1 --branch "v${CUDA_SAMPLES_VERSION}" https://github.com/NVIDIA/cuda-samples.git /tmp/cuda-samples

ENV TESTS="cpp/1_Utilities/deviceQuery cpp/0_Introduction/simpleMultiGPU cpp/0_Introduction/vectorAdd"

RUN set -eu; \
    if [ "$TARGETARCH" = "amd64" ]; then \
        TESTS="$TESTS cpp/0_Introduction/simpleP2P"; \
    fi; \
    mkdir -p /tmp/cuda-samples/build && cd /tmp/cuda-samples/build && mkdir -p /usr/src/cuda-samples && \
    cmake -DCMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc .. && \
    for SRC in $TESTS; do \
        BIN=$(basename "$SRC"); \
        make -C "/tmp/cuda-samples/build/$SRC" -j"$(nproc)"; \
        cp "/tmp/cuda-samples/build/$SRC/$BIN" "/usr/src/cuda-samples/$BIN"; \
    done

################################################################
# RESULT
################################################################
# /usr/src/cuda-samples/deviceQuery
# /usr/src/cuda-samples/simpleMultiGPU
# /usr/src/cuda-samples/simpleP2P (amd64 only)
# /usr/src/cuda-samples/vectorAdd
################################################################

WORKDIR /usr/src
RUN mkdir /artifacts && \
    tar -czf "/artifacts/cuda-samples-$(uname -m).tar.gz" \
        cuda-samples -C /tmp cuda-samples/LICENSE

ARG CUDA_VERSION
ARG CUDA_SAMPLES_VERSION_RELEASE=1
COPY cuda-samples/config/nfpm.yaml .
RUN nfpm package -p deb -t /artifacts && \
    dpkg-deb --contents /artifacts/*.deb

FROM scratch
COPY --from=builder /artifacts/ /
