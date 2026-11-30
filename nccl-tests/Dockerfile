ARG BASE_IMAGE

FROM $BASE_IMAGE

ARG OPENMPI_VERSION
ARG LD_LIBRARY_PATH

# Install dependencies
RUN apt-get update && \
    apt -y install \
        git  \
        build-essential \
        wget \
        libpmix-dev

ARG NCCL_TESTS_VERSION
# Build binaries
RUN cd /usr/src && \
    git clone --branch v${NCCL_TESTS_VERSION} --depth 1 https://github.com/NVIDIA/nccl-tests.git && \
    cd nccl-tests && \
    make && \
    make MPI=1 MPI_HOME=/usr/mpi/gcc/openmpi-${OPENMPI_VERSION} CUDA_HOME=/usr/local/cuda BUILDDIR=build_mpi && \
    for f in build_mpi/*_perf; do mv "$f" "${f}_mpi"; done && \
    mv build_mpi/*_mpi build

################################################################
# RESULT
################################################################
# /usr/src/nccl-tests/build/all_gather_perf
# /usr/src/nccl-tests/build/all_reduce_perf
# /usr/src/nccl-tests/build/alltoall_perf
# /usr/src/nccl-tests/build/broadcast_perf
# /usr/src/nccl-tests/build/gather_perf
# /usr/src/nccl-tests/build/hypercube_perf
# /usr/src/nccl-tests/build/reduce_perf
# /usr/src/nccl-tests/build/reduce_scatter_perf
# /usr/src/nccl-tests/build/scatter_perf
# /usr/src/nccl-tests/build/sendrecv_perf

# /usr/src/nccl-tests/build/all_gather_perf_mpi
# /usr/src/nccl-tests/build/all_reduce_perf_mpi
# /usr/src/nccl-tests/build/alltoall_perf_mpi
# /usr/src/nccl-tests/build/broadcast_perf_mpi
# /usr/src/nccl-tests/build/gather_perf_mpi
# /usr/src/nccl-tests/build/hypercube_perf_mpi
# /usr/src/nccl-tests/build/reduce_perf_mpi
# /usr/src/nccl-tests/build/reduce_scatter_perf_mpi
# /usr/src/nccl-tests/build/scatter_perf_mpi
# /usr/src/nccl-tests/build/sendrecv_perf_mpi
################################################################

# Create tar.gz archive with NCCL-tests binaries
RUN cd /usr/src/nccl-tests/build && \
    tar -czvf nccl-tests-perf-$(uname -m).tar.gz *_perf*
