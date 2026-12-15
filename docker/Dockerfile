ARG CUDA_VERSION
FROM nvidia/cuda:12.8.2-devel-ubuntu24.04

ENV DEBIAN_FRONTEND=noninteractive

# --- Base packages
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential \
        curl \
        git \
        ca-certificates \
        gnupg2 \
        lsb-release \
        locales \
        python3 \
        python3-pip \
        python3-full \
        python3-dev \
        sudo \
        x11-apps \
        zenity \
        openssh-client \
        wget \
        unzip \
        pkg-config \
        zip \
        libxinerama-dev \
        libxcursor-dev \
        xorg-dev \
        libglu1-mesa-dev \
        libgtk-3-dev \
        vim \
        nano \
        htop \
        ninja-build \
        nasm \
        autoconf \
        autoconf-archive \
        automake \
        libtool \
        software-properties-common && \
    add-apt-repository ppa:ubuntu-toolchain-r/test && \
    apt-get update && \
    apt-get install -y \
        gcc-14 \
        g++-14 \
        gfortran-14 && \
    update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-14 60 && \
    update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-14 60 && \
    update-alternatives --install /usr/bin/gfortran gfortran /usr/bin/gfortran-14 60 && \
    update-alternatives --set gcc /usr/bin/gcc-14 && \
    update-alternatives --set g++ /usr/bin/g++-14 && \
    update-alternatives --set gfortran /usr/bin/gfortran-14 && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

RUN mkdir /lichtfeld
RUN chmod 775 -R /lichtfeld
RUN chown -R :1337 /lichtfeld

# vcpkg before the sources, keyed on vcpkg.json alone: a source change then keeps this checkout,
# and with it the package hashes the vcpkg binary cache (configure step below) is looked up by.
COPY vcpkg.json /tmp/vcpkg.json
RUN git clone https://github.com/microsoft/vcpkg.git /vcpkg && \
    cd /vcpkg && ./bootstrap-vcpkg.sh -disableMetrics

# ENV, not a .bashrc export: RUN steps use a non-interactive /bin/sh that reads no .bashrc
ENV VCPKG_ROOT=/vcpkg
ENV PATH=/vcpkg:$PATH

COPY ./ /lichtfeld/

RUN chmod +x /lichtfeld/docker/entrypoint.sh

WORKDIR /lichtfeld

# .git is left out of the context (.dockerignore), so the submodules (external/libvterm) must
# already be checked out on the host. Fail here rather than minutes later in the configure step.
RUN if [ ! -f external/libvterm/include/vterm.h ]; then \
        echo "external/libvterm is empty: run 'git submodule update --init --recursive' before docker build" >&2; \
        exit 1; \
    fi

# Add the eidoslab group to the image
# not sure it is really needed but ok
RUN addgroup --gid 1337 eidoslab

# This is wandb stuff
RUN mkdir /.config
RUN chmod 775 /.config
RUN chown -R :1337 /.config

RUN mkdir /.lichtfeld
RUN chmod 775 /.lichtfeld
RUN chown -R :1337 /.lichtfeld

RUN mkdir -p /.local/share/wandb/artifacts/staging
RUN chmod 775 -R /.local/share/wandb/artifacts/staging
RUN chown -R :1337 /.local/share/wandb

# For pytorch checkpoints
RUN mkdir /.cache
RUN chmod 775 /.cache
RUN chown -R :1337 /.cache

# General purpose /data folder
RUN mkdir /data
RUN chmod 775 /data
RUN chown -R :1337 /data

# Default mount point for the JSON training config
RUN mkdir /config
RUN chmod 775 /config
RUN chown -R :1337 /config

WORKDIR /lichtfeld

RUN ARCH=$(uname -m) && wget https://github.com/Kitware/CMake/releases/download/v4.0.3/cmake-4.0.3-linux-${ARCH}.sh && \
    chmod +x cmake-4.0.3-linux-${ARCH}.sh && \
    sudo ./cmake-4.0.3-linux-${ARCH}.sh --skip-license --prefix=/usr/local && \
    rm cmake-4.0.3-linux-${ARCH}.sh

# Modified from https://github.com/jmhardison/dockercolorlogo
RUN echo '#!/bin/sh' >> /.docker_whale && \
    echo 'colorred="\033[31m"' >> /.docker_whale && \
    echo 'colorpowder_blue="\033[1;36m"' >> /.docker_whale && \
    echo 'colorblue="\033[34m"' >> /.docker_whale && \
    echo 'colornormal="\033[0m"' >> /.docker_whale && \
    echo 'colorwhite="\033[97m"' >> /.docker_whale && \
    echo 'colorlightgrey="\033[90m"' >> /.docker_whale && \
    echo '' >> /.docker_whale && \
    echo 'printf "                   ${colorred} ##       ${colorlightgrey} .         \n"' >> /.docker_whale && \
    echo 'printf "             ${colorred} ## ## ##      ${colorlightgrey} ==         \n"' >> /.docker_whale && \
    echo 'printf "           ${colorred}## ## ## ##      ${colorlightgrey}===         \n"' >> /.docker_whale && \
    echo 'printf "       /\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\"\\\___/ ===       \n"' >> /.docker_whale && \
    echo 'printf "  ${colorblue}~~~ ${colorlightgrey}{${colorblue}~~ ~~~~ ~~~ ~~~~ ~~ ~ ${colorlightgrey}/  ===- ${colorblue}~~~${colorlightgrey}\n"' >> /.docker_whale && \
    echo 'printf "       \\\______${colorwhite} o ${colorlightgrey}         __/           \n"' >> /.docker_whale && \
    echo 'printf "         \\\    \\\        __/            \n"' >> /.docker_whale && \
    echo 'printf "          \\\____\\\______/               \n"' >> /.docker_whale && \
    echo 'printf "\n${colorwhite}Welcome to LichtFeld-Studio dev container!${colornormal}\n"' >> /.docker_whale && \
    echo "bash \$HOME/.docker_whale" >> ${HOME}/.bashrc
    
# No GPU is visible during docker build, so the host passes the compute capability to build for:
#   --build-arg LFS_CUDA_COMPUTE_CAP=$(nvidia-smi --query-gpu=compute_cap --format=csv,noheader | head -n1)
# Python stubs are off because generating them imports the module, which needs libcuda.so.1
# from the driver; the driver is only mounted when the container runs. The stubs are only for IDEs.
# The BuildKit cache mount keeps vcpkg's built packages across builds (it is not part of the image),
# so a rebuild restores them instead of compiling them again. `docker builder prune` clears it.
ARG LFS_CUDA_COMPUTE_CAP
RUN --mount=type=cache,target=/var/cache/vcpkg,sharing=locked \
    if [ -z "$LFS_CUDA_COMPUTE_CAP" ]; then \
        echo "LFS_CUDA_COMPUTE_CAP is not set: pass" \
             "--build-arg LFS_CUDA_COMPUTE_CAP=\$(nvidia-smi --query-gpu=compute_cap --format=csv,noheader | head -n1)" >&2; \
        exit 1; \
    fi && \
    VCPKG_DEFAULT_BINARY_CACHE=/var/cache/vcpkg \
    cmake -B build -DCMAKE_BUILD_TYPE=Release -G Ninja -DLFS_CUDA_COMPUTE_CAP="$LFS_CUDA_COMPUTE_CAP" \
        -DBUILD_PYTHON_STUBS=OFF

RUN cmake --build build -- -j12

# CUDA forward compatibility: LichtFeld needs CUDA 12.8 (driver >= 570). On data-center GPUs
# (A40, A100, ...) these 12.8 user-space driver libs also run on an older driver such as 535.
# The libs must sit in /usr/local/cuda/compat, where the entrypoint script below (and the NVIDIA
# container runtime) look for them; link that path to wherever the package put them.
RUN apt-get update && \
    apt-get install -y --no-install-recommends cuda-compat-12-8 && \
    rm -rf /var/lib/apt/lists/* && \
    compat_lib=$(find /usr -name 'libcuda.so.1' -not -path '*/stubs/*' 2>/dev/null | head -n1) && \
    if [ -z "$compat_lib" ]; then \
        echo "cuda-compat-12-8 installed no libcuda.so.1; its files:" >&2; \
        dpkg -L cuda-compat-12-8 >&2; \
        exit 1; \
    fi && \
    echo "CUDA compat libcuda: $compat_lib" && \
    { [ -e /usr/local/cuda/compat/libcuda.so.1 ] || ln -sfn "$(dirname "$compat_lib")" /usr/local/cuda/compat; } && \
    ls -l /usr/local/cuda/compat/

# The image's entrypoint (/opt/nvidia/nvidia_entrypoint.sh) sources entrypoint.d/*.sh before it
# runs the command. Use the compat libs only on a host whose driver is older than them: with a
# newer driver they would make CUDA fail.
COPY <<'EOF' /opt/nvidia/entrypoint.d/60-cuda-compat.sh
_lfs_compat_major=$(basename "$(readlink -f /usr/local/cuda/compat/libcuda.so.1 2>/dev/null)" | sed -n 's/^libcuda\.so\.\([0-9]*\)\..*/\1/p')
# The NVIDIA runtime mounts the host's libcuda.so.<driver version> whenever CUDA is usable;
# nvidia-smi is there only with the "utility" capability.
_lfs_host_major=$(ls /usr/lib/*-linux-gnu/libcuda.so.*.* 2>/dev/null | sed -n 's/.*libcuda\.so\.\([0-9]*\)\..*/\1/p' | head -n1)
[ -z "$_lfs_host_major" ] && _lfs_host_major=$(nvidia-smi --query-gpu=driver_version --format=csv,noheader 2>/dev/null | head -n1 | cut -d. -f1)
if [ -n "$_lfs_compat_major" ] && [ -n "$_lfs_host_major" ] && [ "$_lfs_host_major" -lt "$_lfs_compat_major" ]; then
    export LD_LIBRARY_PATH="/usr/local/cuda/compat${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
    echo "CUDA forward compatibility: on (host driver $_lfs_host_major, compat $_lfs_compat_major)"
else
    echo "CUDA forward compatibility: off (host driver ${_lfs_host_major:-unknown}, compat ${_lfs_compat_major:-missing})"
fi
unset _lfs_compat_major _lfs_host_major
EOF


# docker build -t eidos-service.di.unito.it/catalano/lichtfeld:latest -f docker/Dockerfile --build-arg LFS_CUDA_COMPUTE_CAP=$(nvidia-smi --query-gpu=compute_cap --format=csv,noheader | head -n1) . --progress=plain
# submit -g 1 -n gaussians eidos-service.di.unito.it/catalano/lichtfeld:latest /lichtfeld/build/LichtFeld-Studio --headless --config /scratch/gaussians/stairs/config.json -d /scratch/gaussians/stairs -o /scratch/gaussians/stairs/output --export ply