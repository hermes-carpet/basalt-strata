# basalt-strata

Standalone build pipeline for [dunkman/Basalt-Ampere](https://github.com/dunkman/Basalt-Ampere) (`ampere-sm86`) — Ampere **sm_86** (RTX 3090/3080, RTX 30-series) **CUDA 13.5.1** Linux binaries.

This repo holds **no source**. It is home to one GitHub Actions workflow:

- **`.github/workflows/autobuild.yml`** — daily poll of upstream `ampere-sm86`; when it moves (or on a forced dispatch) it clones upstream, builds `bin/basalt` (+ `basalt-bench`, `basalt-device`, `basalt-vision`) with **all models and all Ampere optimizations on**, and publishes a GitHub Release with the `package_release.py` archive.

`.github/upstream-sha` tracks the last published upstream commit (the build job clones upstream directly — it never uses this repo's tree as source).

## Why a separate repo

Same pattern as [`hermes-carpet/llamampere-build`](https://github.com/hermes-carpet/llamampere-build) and [`hermes-carpet/UnbiasedStrata`](https://github.com/hermes-carpet/UnbiasedStrata): upstream's own `release.yml` is tag-driven, CUDA 13.0.2, and ships Windows too. This repo polls `ampere-sm86` daily and builds the sm_86-only, CUDA 13.5.1, all-models variant for 2× RTX 3090 (96 GB DDR5, PCIe x8/x8, no P2P) — the DeepSeek-V4.1-Flash-1214 setup from the `research-ds-v4.1-1214` session.

## Build: all optimizations on

- `CMAKE_BUILD_TYPE=Release`, `BASALT_MODELS=all` (all 11 builtin models, incl. `deepseek41`)
- `CMAKE_CUDA_ARCHITECTURES=86-real` — single SASS target, no PTX/JIT, no sm_120/sm_89/sm_80 fat binary
- `BASALT_NVTX=ON` (default), `BUILD_TESTING=OFF`, `BASALT_PYTHON_ENV=OFF` (archive ships `pyproject.toml` + `uv.lock`; `uv sync` at unpack, as upstream), `BASALT_CUDA_RUNPATH=ON` — the build accepts `CUDA_PATH` (and `CUDAToolkit_ROOT`) as an env var, as upstream does, and bakes that toolkit's `lib64` into RUNPATH so `dlopen` finds cuBLAS there
- `PEER_ADA=OFF`, `PEER_AMPERE=OFF` — those compile sm_120 (Blackwell) as the *main* card with Ampere as peer tier; for an sm_86 main card they are off by design (see `AGENTS.md` in upstream). `BASALT_BOLT`/`BASALT_PGO` stay OFF: BOLT needs `llvm-bolt` and PGO needs a profile run — neither is AOT-safe.
- `ccache`, `-j 4`, 4 G swap safety net (same as llamampere-build)

Structural checks (no GPU on runners): SASS is `sm_86` only, `builtin_models.inc` registers every model, and the binaries carry the runtime optimization flag strings (`--gpu-mode`, `--spec`, `--ple-io`, `dspark`, `deepseek41`).

## Run (DeepSeek-V4.1-Flash-1214, from the research session)

```sh
tar xzf basalt-strata-<label>-linux-x64-sm86-cuda13.5.tar.gz   # top dir: basalt-v<version>-linux-x64
cd basalt-v*-linux-x64
uv sync                                   # Python 3.12+, 9 pinned deps, ~85 MiB .venv (or apt, below)
bin/basalt doctor
# XBY Uncensored UD-IQ1_M Basalt pack (~260 GB, DSpark drafter included):
bin/basalt serve DeepSeek-V4.1-Flash-1214-XBY-Uncensored-UD-IQ1_M.basalt \
  --gpu 0,1 --gpu-mode split
```

`--gpu-mode split` (not `peer`) — the dual-3090 run measured ~2,000 prefill / 46 decode at `UD-Q2_K_XL` with 256 GB RAM; on 96 GB / x8/x8 expect roughly 800–1,500 prefill / 25–45 decode with DSpark. Keep the `.basalt` pack on NVMe; the Python server is a thin HTTP shim over the native C++/CUDA engine (no PyTorch/Transformers/Triton).

The archive carries no CUDA libs of its own — a separate launcher script points Basalt at the CUDA lib location (`libcublas.so.13`/`libcublasLt.so.13`) at run time.

**Skip uv/venv (Debian 13, system Python):** `/usr/bin/python3` is apt's `python3-minimal` (3.13.5, `EXTERNALLY-MANAGED`). The shim is light — `bin/basalt` uses `.venv/bin/python` if present, else `python3` (`--python` overrides), and `serve/` only imports `jinja2`/`psutil` always (`PIL`/`pypdf` lazily for vision/PDF). `basalt doctor` already tolerates version drift for an externally-managed interpreter (only missing packages fail), so:

```sh
sudo apt-get install -y python3 python3-jinja2 python3-psutil python3-pil python3-pypdf \
  python3-numpy python3-yaml python3-tqdm python3-regex python3-markupsafe
bin/basalt doctor && bin/basalt serve ...
```
