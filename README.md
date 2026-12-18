# Slurm Debian Package Builder

This repository automates the process of building Debian packages for [Slurm](https://www.schedmd.com/slurm/why-slurm/) and [NVIDIA NCCL](https://github.com/NVIDIA/nccl). It also builds binary files for running [NCCL tests](https://github.com/NVIDIA/nccl-tests).

Slurm is built using default options, with support for some additional libraries, such as [OpenPMIx (v5)](https://github.com/openpmix/openpmix).

The `Build slurm packages` workflow builds only the Nebius Slurm release
`26.05.6-nebius-1`. The build and release matrices are listed in
[`slurm_packages.yml`](.github/workflows/slurm_packages.yml). The Nebius source
comes from the [Nebius Slurm fork](https://github.com/nebius/slurm) and uses an
immutable release of the form `slurm-<major>-<minor>-<micro>-nebius-<N>`.

Ubuntu 24.04 packages use
`cr.nebius.cloud/ml-containers/training:13.4.3-ubuntu24.04-20261215091510`.
Ubuntu 26.04 packages use
`cr.nebius.cloud/ml-containers/training:13.5.0-ubuntu26.04-20261127105648`.
Both distributions are built for amd64 and arm64.

Slurm source and Debian package versions are separate. The source archive stays
at `26.05.6-nebius-1`; `source.package_version` in both workflow matrices is
`26.05.6-nebius-1+build1`. Before building, the Dockerfile adds a changelog entry
with that package version. Artifact names and GitHub release tags include it.
Increment `+buildN` explicitly when changing the build environment or packaging;
rerunning a workflow does not increment it. Existing release assets are never
overwritten.

For TeamCity, set `SLURM_VERSION=26.05.6-nebius-1+build1` when using the release
download scripts: the tag is
`slurm-packages-ubuntu${UBUNTU_VERSION}-${SLURM_VERSION}`. This is the package
version used to select the release, not the source archive version.
Update Pyxis's `apt_version` to the same full package version after a revision
bump. Its Slurm source version remains unchanged.

The Pyxis workflow builds the SPANK plugin against every supported Slurm
development package. Both Ubuntu 24.04 and Ubuntu 26.04 currently build against
`26.05.6-nebius-1+build2`, for amd64 and arm64. The full Slurm package version
is included in the Pyxis package version and release tag. The matrix uses a
separate `image_tag` with `-build2` because Docker tags cannot contain `+`.
Add each Nebius Slurm release to the Pyxis matrix as well,
using its exact Debian version. Other ancillary
packages built in this repository do not compile or link against Slurm.
Run the Slurm package workflow and wait for those packages to reach the public
APT repository before starting Pyxis, which installs the exact listed version.

## Overview

Slurm is a highly scalable cluster management and job scheduling system for Linux clusters. To facilitate its installation and integration into Debian-based systems, this repository provides automated scripts to build `.deb` packages for Slurm and some of its key dependencies, including OpenPMIx and NCCL.

Additionally, binary files for running NCCL tests are built to verify and benchmark the performance of the NCCL library in various configurations.

### Installing packages from the Nebius public repository

1. **Add the public key and repository**

   ```bash
   sudo curl -fsSL https://dr.nebius.cloud/public.gpg -o /usr/share/keyrings/nebius.gpg.pub

   echo "deb [signed-by=/usr/share/keyrings/nebius.gpg.pub] https://dr.nebius.cloud/ stable main" | \
     sudo tee /etc/apt/sources.list.d/nebius.list > /dev/null
2. **Install the package**

    ```bash
    sudo apt update
    sudo apt install slurm-smd
    ```


### Dependencies

The build process includes the following components:
- **Slurm**: A workload manager that facilitates resource management and scheduling in HPC environments.
- **OpenPMIx**: The Open Process Management Interface for Exascale, which provides a set of interfaces for managing the execution of applications at large scales.
- **NVIDIA NCCL**: NVIDIA's collective communication library optimized for multi-GPU and multi-node systems.
- **NCCL tests**: A suite of tests provided by NVIDIA to validate and benchmark the performance of the NCCL library across different hardware configurations.


## Download packages

To explore and download available packages, go to the [Releases page](https://github.com/nebius/slurm-deb-packages/releases) in this GitHub repository.
