ARG BASE_IMAGE

FROM $BASE_IMAGE

ARG DGRCOPY_VERSION

ARG DEBIAN_FRONTEND=noninteractive

# Install dependencies
RUN apt-get update && \
    apt -y install \
        git  \
        build-essential \
        wget \
        devscripts \
        debhelper \
        fakeroot \
        pkg-config \
        dkms

# Download gdrcopy sources
RUN git clone --branch v${DGRCOPY_VERSION} --depth 1 https://github.com/NVIDIA/gdrcopy

# Quilt source packages require a Debian revision, including patch releases.
# Build deb packages
RUN cd gdrcopy/packages && \
    sed -i 's/FULL_VERSION="${VERSION}"/FULL_VERSION="${VERSION}-${DEBIAN_VERSION}"/' build-deb-packages.sh && \
    sed -i 's/gdrdrv-dkms (= @FULL_VERSION@), //g' debian-meta/control && \
    CUDA=/usr/local/cuda ./build-deb-packages.sh && \
    mkdir debs && \
    mv *.deb debs && \
    rm -rf debs/gdrdrv-dkms*.deb && \
    ls -la debs

################################################################
# RESULT
################################################################
# gdrcopy-tests_2.5_amd64.Ubuntu24_04+cuda12.4.deb
# gdrcopy_2.5_amd64.Ubuntu24_04.deb
# libgdrapi_2.5_amd64.Ubuntu24_04.deb
################################################################
