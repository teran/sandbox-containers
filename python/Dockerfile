# syntax=docker/dockerfile:1
#
# Python 3.15.3 sandbox on a VANILLA ubuntu:26.04 (Resolute Raccoon) base.
# CPython 3.15.3 is compiled from the official source tarball
# https://www.python.org/ftp/python/3.15.3/ into /usr/local (--prefix=/usr/local).
# pip comes from ensurepip, and the linter/quality toolset covers pip-based
# tools (poetry, mypy, black, isort, bandit, pylint, flake8) plus the CLI
# utilities shared with the golang/node sandboxes (uv, ruff, yq, ripgrep, fd).
#
# Principles:
#   * Versions and checksums are pinned as ARG at the top.
#   * CPython is compiled from the official source tarball, verified against
#     the official sha256 published on the python.org release page. The Python
#     source tarball is arch-independent (a single file/checksum for both
#     amd64 and arm64).
#   * Tools distributed as binary releases (uv, ruff, yq, ripgrep, fd) are
#     downloaded from GitHub and verified by pinned checksum before install.
#   * pip tools (poetry, mypy, black, isort, bandit, pylint, flake8) are
#     installed via pip in the build stage (PyPI integrity hashes) and carried
#     to the final stage by copying /usr/local.
#   * Architecture is TARGETARCH (amd64/arm64), matching asset names.
#
# IMPORTANT: ubuntu:26.04 uses the t64 library transition, so the runtime
# packages are libssl3t64 / libreadline8t64 (NOT libssl3 / libreadline8).
#
# Note: --enable-optimizations (PGO) is intentionally NOT used — it would
# roughly double the build time (CPython runs its own test suite twice), which
# risks CI timeouts on the multi-platform arm64 leg under QEMU. PGO is a pure
# runtime-speed optimization, not a correctness requirement, and the sandbox's
# main job (running linters/type-checkers) does not benefit from it.

# ============================================================================
# Versions (deterministic)
# ============================================================================
ARG UBUNTU_VERSION=26.04

ARG PYTHON_VERSION=3.15.3
# Official sha256 of the CPython source tarball (arch-independent; python.org)
ARG PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8

# Python package/tool versions (pip / PyPI)
ARG PIP_VERSION=26.3.1
ARG POETRY_VERSION=2.5.3
ARG MYPY_VERSION=2.5.0
ARG BLACK_VERSION=26.12.0
ARG ISORT_VERSION=9.0.2
ARG BANDIT_VERSION=1.9.4
ARG PYLINT_VERSION=4.2.0
ARG FLAKE8_VERSION=7.5.0

# uv / ruff (GitHub binary releases; glibc builds for the ubuntu base; only
# per-asset .sha256 published -> pinned here)
ARG UV_VERSION=0.13.16
ARG UV_SHA256_AMD64=26978cb79bfc8ce241cbe9d991003bd83a261c4e585d54c8a02901ee4783f806
ARG UV_SHA256_ARM64=749fd234af76f25cbcce0d2d2e9be86e3c0d66fbfe41d8154f29f29b9face1fe

ARG RUFF_VERSION=0.17.7
ARG RUFF_SHA256_AMD64=1dedddb9cf7cf14b1e15192a5b8fc916a0fcab9517ada3a1a861f9cbcdd3a3cf
ARG RUFF_SHA256_ARM64=e89128ab7eee13d3d641b40098146ad7d4171f70bbb11a358838dc019a9dede3

# yq / ripgrep / fd do not publish a sha256sum-compatible checksums.txt
# (yq's `checksums` uses a non-standard multi-hash format; rg ships per-asset
# .sha256 files, fd ships none) -> checksums pinned here, identical to
# golang/Dockerfile.
ARG YQ_VERSION=4.55.1
ARG YQ_SHA256_AMD64=9712220c831772cd6f82598900dafb30542ba525d0345d8b0b7eda5fe7bd12ee
ARG YQ_SHA256_ARM64=8c6ab9c3986a59dc25ae18ae26218e06f8195539879057cc1455acaaf197e9c0

ARG RIPGREP_VERSION=16.0.0
# ripgrep 16.0.0 ships musl builds for both amd64 and arm64; we use the musl
# (statically linked) builds for both arches.
ARG RIPGREP_SHA256_AMD64=54268ab4643c00a290a29b0086066d64b3f56236dd805ec64629a86f9bd29fd0
ARG RIPGREP_SHA256_ARM64=374f1886be881e8e8683d7107278f7af1b6017fda75eb97de71f5783f42b0110

ARG FD_VERSION=10.5.2
ARG FD_SHA256_AMD64=985e24041e9ef6e9a38e9e088743405dde23d7220aa96740f091862167d9ff28
ARG FD_SHA256_ARM64=4b144f38bd7352cd4c95020b58e8e575476e60edcdf1dc5e0733e3d01efba6dd

# ============================================================================
# build stage: download + verify tools, compile CPython from source
# ============================================================================
FROM ubuntu:${UBUNTU_VERSION} AS build
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
ARG TARGETARCH
ARG PYTHON_VERSION
ARG PYTHON_SHA256
ARG PIP_VERSION
ARG POETRY_VERSION
ARG MYPY_VERSION
ARG BLACK_VERSION
ARG ISORT_VERSION
ARG BANDIT_VERSION
ARG PYLINT_VERSION
ARG FLAKE8_VERSION
ARG UV_VERSION
ARG UV_SHA256_AMD64
ARG UV_SHA256_ARM64
ARG RUFF_VERSION
ARG RUFF_SHA256_AMD64
ARG RUFF_SHA256_ARM64
ARG YQ_VERSION
ARG YQ_SHA256_AMD64
ARG YQ_SHA256_ARM64
ARG RIPGREP_VERSION
ARG RIPGREP_SHA256_AMD64
ARG RIPGREP_SHA256_ARM64
ARG FD_VERSION
ARG FD_SHA256_AMD64
ARG FD_SHA256_ARM64

# CPython build dependencies (from source) + HTTPS download tools.
# xz-utils is required because the Python source ships as .tar.xz (unlike the
# .tar.gz used by the golang/node images).
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        tar \
        xz-utils \
        pkg-config \
        zlib1g-dev \
        libssl-dev \
        libffi-dev \
        libbz2-dev \
        liblzma-dev \
        libreadline-dev \
        libsqlite3-dev \
        libncurses-dev \
    ; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /build

# --- CPython 3.15.3 (official source tarball, verified sha256) ---------------
# Arch-independent source tarball: a single sha256 covers both arches.
RUN set -eux; \
    asset="Python-${PYTHON_VERSION}.tar.xz"; \
    curl -fsSL -o "/tmp/${asset}" "https://www.python.org/ftp/python/${PYTHON_VERSION}/${asset}"; \
    echo "${PYTHON_SHA256}  /tmp/${asset}" | sha256sum -c -; \
    tar -C /tmp -xJf "/tmp/${asset}"; \
    rm "/tmp/${asset}"; \
    cd "/tmp/Python-${PYTHON_VERSION}"; \
    ./configure --prefix=/usr/local; \
    make -j"$(nproc)"; \
    make install; \
    cd /; \
    rm -rf "/tmp/Python-${PYTHON_VERSION}"; \
    /usr/local/bin/python3 --version

# --- pip (ensurepip) + pip-installed toolset (build stage -> carried to final)
RUN set -eux; \
    /usr/local/bin/python3 -m ensurepip --upgrade; \
    /usr/local/bin/python3 -m pip install --no-cache-dir "pip==${PIP_VERSION}"; \
    /usr/local/bin/python3 -m pip install --no-cache-dir \
        "poetry==${POETRY_VERSION}" \
        "mypy==${MYPY_VERSION}" \
        "black==${BLACK_VERSION}" \
        "isort==${ISORT_VERSION}" \
        "bandit==${BANDIT_VERSION}" \
        "pylint==${PYLINT_VERSION}" \
        "flake8==${FLAKE8_VERSION}"

# --- uv (astral-sh/uv) (per-asset .sha256 only -> pinned) --------------------
RUN set -eux; \
    case "${TARGETARCH}" in \
      amd64) target="x86_64"; expected="${UV_SHA256_AMD64}" ;; \
      arm64) target="aarch64"; expected="${UV_SHA256_ARM64}" ;; \
      *) echo "Unsupported arch: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    asset="uv-${target}-unknown-linux-gnu.tar.gz"; \
    curl -fsSL -o "${asset}" \
      "https://github.com/astral-sh/uv/releases/download/${UV_VERSION}/${asset}"; \
    echo "${expected}  ${asset}" | sha256sum -c -; \
    tar -xzf "${asset}"; \
    install -m 0755 "uv-${target}-unknown-linux-gnu/uv" /usr/local/bin/uv; \
    install -m 0755 "uv-${target}-unknown-linux-gnu/uvx" /usr/local/bin/uvx; \
    rm -rf "${asset}" "uv-${target}-unknown-linux-gnu"

# --- ruff (astral-sh/ruff) (per-asset .sha256 only -> pinned) ----------------
RUN set -eux; \
    case "${TARGETARCH}" in \
      amd64) target="x86_64"; expected="${RUFF_SHA256_AMD64}" ;; \
      arm64) target="aarch64"; expected="${RUFF_SHA256_ARM64}" ;; \
      *) echo "Unsupported arch: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    asset="ruff-${target}-unknown-linux-gnu.tar.gz"; \
    curl -fsSL -o "${asset}" \
      "https://github.com/astral-sh/ruff/releases/download/${RUFF_VERSION}/${asset}"; \
    echo "${expected}  ${asset}" | sha256sum -c -; \
    tar -xzf "${asset}"; \
    install -m 0755 "ruff-${target}-unknown-linux-gnu/ruff" /usr/local/bin/ruff; \
    rm -rf "${asset}" "ruff-${target}-unknown-linux-gnu"

# --- yq (mikefarah/yq) (no sha256sum-compatible checksums file -> pinned) --
RUN set -eux; \
    case "${TARGETARCH}" in \
      amd64) expected="${YQ_SHA256_AMD64}" ;; \
      arm64) expected="${YQ_SHA256_ARM64}" ;; \
      *) echo "Unsupported arch: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    asset="yq_linux_${TARGETARCH}.tar.gz"; \
    curl -fsSL -o "${asset}" \
      "https://github.com/mikefarah/yq/releases/download/v${YQ_VERSION}/${asset}"; \
    echo "${expected}  ${asset}" | sha256sum -c -; \
    tar -xzf "${asset}"; \
    install -m 0755 "yq_linux_${TARGETARCH}" /usr/local/bin/yq; \
    rm -rf "${asset}" "yq_linux_${TARGETARCH}" yq.1 install-man-page.sh

# --- ripgrep (BurntSushi/ripgrep) (per-asset .sha256 only -> pinned) -------
RUN set -eux; \
    case "${TARGETARCH}" in \
      amd64) arch="x86_64"; expected="${RIPGREP_SHA256_AMD64}" ;; \
      arm64) arch="aarch64"; expected="${RIPGREP_SHA256_ARM64}" ;; \
      *) echo "Unsupported arch: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    asset="ripgrep-${RIPGREP_VERSION}-${arch}-unknown-linux-musl.tar.gz"; \
    curl -fsSL -o "${asset}" \
      "https://github.com/BurntSushi/ripgrep/releases/download/${RIPGREP_VERSION}/${asset}"; \
    echo "${expected}  ${asset}" | sha256sum -c -; \
    tar -xzf "${asset}"; \
    install -m 0755 "ripgrep-${RIPGREP_VERSION}-${arch}-unknown-linux-musl/rg" /usr/local/bin/rg; \
    rm -rf "${asset}" "ripgrep-${RIPGREP_VERSION}-${arch}-unknown-linux-musl"

# --- fd (sharkdp/fd) (per-asset .sha256 only -> pinned) ---------------------
RUN set -eux; \
    case "${TARGETARCH}" in \
      amd64) arch="x86_64"; expected="${FD_SHA256_AMD64}" ;; \
      arm64) arch="aarch64"; expected="${FD_SHA256_ARM64}" ;; \
      *) echo "Unsupported arch: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    asset="fd-v${FD_VERSION}-${arch}-unknown-linux-gnu.tar.gz"; \
    curl -fsSL -o "${asset}" \
      "https://github.com/sharkdp/fd/releases/download/v${FD_VERSION}/${asset}"; \
    echo "${expected}  ${asset}" | sha256sum -c -; \
    tar -xzf "${asset}"; \
    install -m 0755 "fd-v${FD_VERSION}-${arch}-unknown-linux-gnu/fd" /usr/local/bin/fd; \
    rm -rf "${asset}" "fd-v${FD_VERSION}-${arch}-unknown-linux-gnu"

# ============================================================================
# final stage: ubuntu:26.04 + CPython 3.15.3 environment + toolset
# ============================================================================
FROM ubuntu:${UBUNTU_VERSION} AS final
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
ARG PYTHON_VERSION

# Runtime libraries only (no build toolchain). NOTE: ubuntu:26.04 uses the
# t64 transition, so the OpenSSL and readline runtime packages are
# libssl3t64 / libreadline8t64 (libssl3 / libreadline8 do not exist as package
# names in 26.04).
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        wget \
        git \
        openssh-client \
        jq \
        shellcheck \
        zlib1g \
        libssl3t64 \
        libffi8 \
        libsqlite3-0 \
        libreadline8t64 \
        libbz2-1.0 \
        liblzma5 \
        libncursesw6 \
        libtinfo6 \
        libexpat1 \
    ; \
    dpkgArch="$(dpkg --print-architecture)"; \
    if [ "$dpkgArch" = 'arm64' ]; then \
        apt-get install -y --no-install-recommends binutils-gold; \
    fi; \
    rm -rf /var/lib/apt/lists/*

# CPython + site-packages + pip tools + CLI tools (all checksum/integrity
# verified in the build stage). A single COPY carries the whole /usr/local
# tree (bin, lib/python3.15, include, share).
COPY --from=build /usr/local /usr/local

# Environment
ENV PYTHON_VERSION=${PYTHON_VERSION}
ENV PATH="/usr/local/bin:${PATH}"
ENV PIP_CACHE_DIR=/cache/pip
ENV UV_CACHE_DIR=/cache/uv

# Caches live in dedicated volumes (see VOLUME below): reused across runs
RUN mkdir -p /cache/pip /cache/uv

# Smoke test: all tools are installed and run; also import the stdlib modules
# that depend on the final-stage runtime libraries (proves libssl3t64, libffi8,
# libsqlite3-0, libreadline8t64, libbz2-1.0, liblzma5, libncursesw6, libtinfo6,
# libexpat1, zlib1g are all present and loadable).
RUN set -eux; \
    python3 --version; \
    pip --version; \
    uv --version; \
    uvx --version; \
    poetry --version; \
    ruff --version; \
    mypy --version; \
    black --version; \
    isort --version; \
    bandit --version; \
    pylint --version; \
    flake8 --version; \
    yq --version; \
    rg --version; \
    fd --version; \
    jq --version; \
    shellcheck --version; \
    python3 -c 'import ssl, sqlite3, zlib, bz2, lzma, readline, curses, ctypes, sysconfig; print("stdlib-ok")'

# Container runtime user (UID/GID 1000).
# ubuntu:26.04 already ships an account with uid/gid 1000 (the ubuntu user),
# so creation is idempotent. USER is numeric so the image does not depend on
# the name of the existing account.
RUN set -eux; \
    if ! getent group 1000 >/dev/null; then \
        groupadd --gid 1000 user; \
    fi; \
    if ! getent passwd 1000 >/dev/null; then \
        useradd --uid 1000 --gid 1000 --create-home user; \
    fi; \
    mkdir -p /home/user /cache; \
    chown -R 1000:1000 /cache /home/user

USER 1000:1000

# Dedicated volumes: temp files + pip/uv caches, so they can be reused across
# container runs.
VOLUME /tmp
VOLUME /cache

WORKDIR /home/user
CMD ["python3", "--version"]
