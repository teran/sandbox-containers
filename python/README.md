# python-sandbox — Python 3.15.3 sandbox on a vanilla ubuntu:26.04

A sandbox from the image set, built on a **vanilla `ubuntu:26.04`**
(Resolute Raccoon, LTS): CPython 3.15.3 is compiled from the official source
tarball into `/usr/local`, pip comes from `ensurepip`, and the linter/quality
toolset covers both pip-based tools (poetry, mypy, black, isort, bandit,
pylint, flake8) and the CLI utilities shared with the golang/node sandboxes
(uv, ruff, yq, ripgrep, fd).

## Image registry

This image is built and published by CI to GitHub Container Registry under
the full name:

```
ghcr.io/teran/sandbox-containers/python
```

On every merge to `master` the image is built for **linux/amd64** and
**linux/arm64** and pushed with the following tags:

| Tag | Example |
|---|---|
| Python version | `3.15.3` |
| Python version + commit SHA | `3.15.3-<short-sha>` |
| Python version + commit SHA + timestamp | `3.15.3-<short-sha>-<yyyyMMddHHmmss>` |

The Python version tag is extracted automatically from the `Dockerfile`
(`ARG PYTHON_VERSION=...`), so it always stays in sync with the build.
On every pull request the same image is built (multi-platform) but **not**
pushed, and the `Dockerfile` is linted with hadolint — see
`.github/workflows/`.

## Contents and versions

| Tool | Version | Installation | Checksum verification |
|---|---|---|---|
| Python (CPython) | 3.15.3 | official source tarball → `/usr/local` (compiled) | ✅ official sha256 (python.org) |
| pip | 26.3.1 | `ensurepip --upgrade` + pinned upgrade | ✅ PyPI integrity hashes |
| uv | 0.13.16 | GitHub binary release (glibc) | ✅ pinned sha256 (per-asset `.sha256` only) |
| poetry | 2.5.3 | `pip install` | ✅ PyPI integrity hashes |
| ruff | 0.17.7 | GitHub binary release (glibc) | ✅ pinned sha256 (per-asset `.sha256` only) |
| mypy | 2.5.0 | `pip install` | ✅ PyPI integrity hashes |
| black | 26.12.0 | `pip install` | ✅ PyPI integrity hashes |
| isort | 9.0.2 | `pip install` | ✅ PyPI integrity hashes |
| bandit | 1.9.4 | `pip install` | ✅ PyPI integrity hashes |
| pylint | 4.2.0 | `pip install` | ✅ PyPI integrity hashes |
| flake8 | 7.5.0 | `pip install` | ✅ PyPI integrity hashes |
| yq | 4.55.1 | GitHub binary release | ✅ pinned sha256 (non-standard checksums format) |
| ripgrep (rg) | 16.0.0 | GitHub binary release (musl) | ✅ pinned sha256 (per-asset `.sha256` only) |
| fd | 10.5.2 | GitHub binary release | ✅ pinned sha256 (per-asset `.sha256` only) |
| jq | apt (universe) | apt package | ✅ apt-managed |
| shellcheck | apt (universe) | apt package | ✅ apt-managed |

Release sources:
- Python tarball: https://www.python.org/ftp/python/3.15.3/Python-3.15.3.tar.xz
- uv: https://github.com/astral-sh/uv/releases/tag/0.13.16
- ruff: https://github.com/astral-sh/ruff/releases/tag/0.17.7
- poetry: https://pypi.org/project/poetry/
- mypy: https://pypi.org/project/mypy/
- black: https://pypi.org/project/black/
- isort: https://pypi.org/project/isort/
- bandit: https://pypi.org/project/bandit/
- pylint: https://pypi.org/project/pylint/
- flake8: https://pypi.org/project/flake8/
- yq: https://github.com/mikefarah/yq/releases/tag/v4.55.1
- ripgrep: https://github.com/BurntSushi/ripgrep/releases/tag/16.0.0
- fd: https://github.com/sharkdp/fd/releases/tag/v10.5.2

## Official sha256 of the CPython 3.15.3 source tarball

The Python source tarball is **arch-independent** — a single file (and a
single sha256) covers both amd64 and arm64:

| File | sha256 |
|---|---|
| `Python-3.15.3.tar.xz` | `56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8` |

Source: https://www.python.org/ftp/python/3.15.3/

## Build from source (why and how)

CPython is **compiled** from the official source tarball rather than using a
distro package, for the same reason the Go/Node runtimes use official
tarballs: full control over the version, reproducibility, and no dependency
on the distro's patch set. The build stage installs the `-dev` dependencies;
the final stage installs only the matching runtime libraries.

Configure is deliberately kept simple — `./configure --prefix=/usr/local`.
CPython auto-detects the system libraries present in the build stage
(openssl, zlib, libffi, sqlite3, etc.).

> **`--enable-optimizations` (PGO) is intentionally NOT used.** It runs
> CPython's own test suite twice during the build, roughly doubling build
> time and risking CI timeouts on the multi-platform `arm64` leg under QEMU.
> PGO is a pure runtime-speed optimization (not a correctness requirement),
> and the sandbox's main job — running linters/type-checkers — does not
> benefit from it.

Because CPython is built **without `--enable-shared`**, `libpython` is linked
statically into the `python3` binary, so the final stage needs no `ldconfig`
step and no separate `libpython` runtime dependency.

`tkinter` is **deliberately not built** (no `tk-dev`): a headless sandbox has
no use for an X11 GUI toolkit.

## Environment (ENV)

```dockerfile
ENV PYTHON_VERSION=3.15.3
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/sbin:/usr/bin:/sbin:/bin
ENV PIP_CACHE_DIR=/cache/pip
ENV UV_CACHE_DIR=/cache/uv
```

`python3`, `pip` and all tools land in `/usr/local/bin` (already on the base
PATH).

### Non-root user (UID/GID 1000)

The image runs as an unprivileged user with **UID/GID 1000** (`USER 1000:1000`).
`ubuntu:26.04` already ships an `ubuntu` account with uid/gid 1000, so creation
is idempotent: the `user` group/user is created only if uid/gid 1000 are not
already taken. `USER` is numeric so the image does not depend on the name of
the existing account.

Tools are installed as root during the build, but the runtime (CMD
`python3 --version`) and commands run as the unprivileged user. The pip/uv
caches under `/cache` are owned by uid 1000, and the user's home
(`/home/user`, created by `useradd --create-home`) hosts project work, so
`pip install`, `uv`, and the package caches all work without root.

### Volumes (VOLUME)

Volumes for temp files and package caches are declared so they can be reused
across container runs (useful for recurring installs/linters):

| Volume | Purpose |
|---|---|
| `/tmp` | temp files |
| `/cache` | pip cache (`PIP_CACHE_DIR=/cache/pip`) + uv cache (`UV_CACHE_DIR=/cache/uv`) |

### System packages

The final stage installs **runtime libraries only** (no build toolchain). On
`ubuntu:26.04`:

- base set: `ca-certificates curl wget git openssh-client`
- sandbox toolset: `jq`, `shellcheck`
- CPython runtime libs: `zlib1g` (zlib), `libssl3t64` (_ssl), `libffi8`
  (_ctypes), `libsqlite3-0` (_sqlite3), `libreadline8t64` (readline),
  `libbz2-1.0` (_bz2), `liblzma5` (_lzma), `libncursesw6` (_curses),
  `libtinfo6` (ncurses dep), `libexpat1` (pyexpat)
- on `arm64` additionally: `binutils-gold`

> **t64 transition:** Ubuntu 26.04 renames the OpenSSL and readline runtime
> packages to `libssl3t64` and `libreadline8t64`. The old names `libssl3` /
> `libreadline8` do **not** exist as installable packages in 26.04.

The corresponding `-dev` packages are used only in the build stage and are
discarded.

## How checksum verification is implemented

**CPython tarball** — downloaded from
`https://www.python.org/ftp/python/3.15.3/Python-3.15.3.tar.xz` and verified
against the official sha256, then compiled into `/usr/local`:

```dockerfile
asset="Python-${PYTHON_VERSION}.tar.xz"
curl -fsSL -o "/tmp/${asset}" "https://www.python.org/ftp/python/${PYTHON_VERSION}/${asset}"
echo "${PYTHON_SHA256}  /tmp/${asset}" | sha256sum -c -
tar -C /tmp -xJf "/tmp/${asset}"
```

**uv / ruff / yq / ripgrep / fd** — these projects do not publish a file that
`sha256sum -c` can consume directly (uv/ruff/yq ship only per-asset `.sha256`
or non-standard checksums; rg/fd ship per-asset `.sha256`). Their `sha256`
values are pinned in the `Dockerfile` as `<TOOL>_SHA256_AMD64/ARM64` ARGs
(yq/rg/fd identical to the golang image) and verified before installation:
`echo "${expected}  ${asset}" | sha256sum -c -`.

**pip / poetry / mypy / black / isort / bandit / pylint / flake8** — installed
via `pip install <pkg>==<version>`; integrity is verified by pip's PyPI
integrity hashes.

**jq / shellcheck** — installed from Ubuntu's `universe` repository via `apt`;
integrity is managed by apt (Debian package signing).

## Build

```bash
cd python
docker build -t python-sandbox:3.15.3 .
# explicit platform
docker build --platform linux/amd64 -t python-sandbox:3.15.3 .
docker build --platform linux/arm64 -t python-sandbox:3.15.3 .
```

## Run

```bash
docker run --rm python-sandbox:3.15.3 \
  sh -c 'python3 --version && pip --version && uv --version && poetry --version'

# lint + typecheck a project (as user UID 1000)
docker run --rm -u 1000:1000 -v "$PWD":/work -w /work python-sandbox:3.15.3 \
  sh -c 'pip install -e . && ruff check . && black --check . && mypy .'

# interactive session
docker run --rm -it -u 1000:1000 -v "$PWD":/work -w /work python-sandbox:3.15.3 bash
```

## Conflicts / decisions

1. **glibc vs musl for uv/ruff:** the base is vanilla `ubuntu:26.04` (glibc),
   so the `-unknown-linux-gnu` builds of uv/ruff are used (not the musl ones).
   ripgrep keeps its statically-linked musl build, as in golang/.
2. **Python source tarball is arch-independent** — a single sha256 covers both
   amd64 and arm64 (unlike the per-arch Go/Node tarballs).
3. **t64 transition** — the final runtime packages are `libssl3t64` and
   `libreadline8t64`, not `libssl3`/`libreadline8`.
4. **`xz-utils` is needed in the build stage** to extract the `.tar.xz`
   source (golang/node use `.tar.gz`).
5. **`--enable-optimizations` (PGO) omitted** to keep the multi-platform CI
   build fast (see the "Build from source" section).
6. **pip tools installed in the build stage** (carried to the final image via
   `COPY --from=build /usr/local`), so the final image is minimal and there is
   no second network install in the final stage.

## Structure

```
python/
├── Dockerfile
├── README.md
└── .dockerignore
```
