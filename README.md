# basalt-strata

Build pipeline (no source) for [dunkman/Basalt-Ampere](https://github.com/dunkman/Basalt-Ampere).

- **`.github/workflows/autobuild.yml`** — daily poll of upstream; when it moves
  (or on a forced dispatch) it clones upstream, builds the Linux binaries with
  all optimizations on, and publishes a GitHub Release.
- Same pattern as [`hermes-carpet/llamampere-build`](https://github.com/hermes-carpet/llamampere-build)
  and [`hermes-carpet/UnbiasedStrata`](https://github.com/hermes-carpet/UnbiasedStrata):
  upstream's own release is tag-driven and ships other platforms, so this
  repo polls the branch and builds the Linux-only variant.

## Build

```bash
gh workflow run autobuild.yml -f force=true
```

## Run

```bash
tar xzf basalt-strata-<label>-linux-x64.tar.gz
cd basalt-strata-<label>-linux-x64
bin/basalt doctor
bin/basalt serve <pack> --gpu 0,1 --gpu-mode split
```

A separate launcher script points Basalt at the CUDA library location at
run time; the archive ships binaries only.
