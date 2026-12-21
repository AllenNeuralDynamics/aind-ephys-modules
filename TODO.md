# TODO

## Move container building and versioning here

The modules pin the published `ghcr.io/allenneuraldynamics/<image>:1.5.3` images. Those images are built from
`environment/Dockerfile_*` in [aind-ephys-pipeline](https://github.com/AllenNeuralDynamics/aind-ephys-pipeline):
by its `_build-images.yml` workflow for dev tags, and by `environment/build_all.sh` / `push_all.sh` for releases.
Their Dockerfiles pin only the packages in `environment/package-versions.txt`; pip resolves everything else at build
time.

Each module's `environment.yml` is a lock read back from the published image (below), not the image's source. So
a module change that needs a new package takes two repos: build and tag the image in aind-ephys-pipeline, then bump
`container` and `environment.yml` here.

**Option:** move the recipes here, one folder per image (e.g. `containers/<image>/{Dockerfile,environment.yml}`):

- the Dockerfile installs the lock with `pip install --no-deps`, on its base image pinned by digest. Then the lock
  is what the image is built from, and the modules' `container`, `environment.yml` and scripts change in one PR;
- a CI job builds the images whose folder changed on every PR and pushes from `main` or release tags (fork PRs
  can't push to ghcr). It can reuse aind-ephys-pipeline's `_build-images.yml`;
- the images get their own versions instead of the pipeline's (e.g. a tag per image, bumped when its folder
  changes); aind-ephys-pipeline then stops building images;
- base and nwb are plain pip on Python, so they could instead come from Wave (`community.wave.seqera.io`) built
  from `environment.yml`, as in nf-core. Only the GPU sorters (Kilosort 2.5 with MATLAB, Kilosort 4, DARTsort)
  need Dockerfiles. Catch: base uses the CPU build of torch, from the PyTorch index, which `environment.yml` can't
  express.

Before moving: check whether other repos (the Code Ocean step capsules, other pipelines) use these images, since
they would follow the new tags.

A first version of the recipes is in `containers/` at commit `7283be9`: the 1.5.3 locks, with Dockerfiles on the
1.5.3 base images. It was never built.

### Regenerating the `environment.yml` locks after an image release

The lock is the image's `pip list` minus its base image's: every package whose version differs from the base.

```bash
docker run --rm --entrypoint "" ghcr.io/allenneuraldynamics/<image>:<tag> python -m pip list --format=freeze > image.txt
docker run --rm --entrypoint "" <base image from the Dockerfile's FROM> python -m pip list --format=freeze > base.txt
```

Keep `mtscomp` in the base and nwb locks (added on purpose), drop `pip` (pinned as `pip=26.3`), and drop local
version suffixes (`torch==2.6.0+cpu` → `torch==2.6.0`). Check first that the base image is the one the image was
built on: its `docker image inspect --format '{{json .RootFS.Layers}}'` must be the first layers of the image's.
