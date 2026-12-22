# aind-ephys-modules

Nextflow modules and subworkflows for extracellular electrophysiology, shared by the AIND ephys pipelines (ephys,
chronic, hybrid, curation). They follow the [nf-core module specifications](https://nf-co.re/docs/guidelines/components/modules),
with the organisation name `aind`, so pipelines install and update them with nf-core tools.

## Contents

| Component | Process | Image |
|---|---|---|
| `ephys/jobdispatch` | `EPHYS_JOBDISPATCH` | `aind-ephys-pipeline-base` |
| `ephys/preprocessing` | `EPHYS_PREPROCESSING` | `aind-ephys-pipeline-base` |
| `spykingcircus2/spikesort`, `lupin/spikesort` | `SPYKINGCIRCUS2_SPIKESORT`, `LUPIN_SPIKESORT` | `aind-ephys-pipeline-base` |
| `kilosort25/spikesort` | `KILOSORT25_SPIKESORT` | `aind-ephys-spikesort-kilosort25` |
| `kilosort4/spikesort` | `KILOSORT4_SPIKESORT` | `aind-ephys-spikesort-kilosort4` |
| `dartsort/spikesort` | `DARTSORT_SPIKESORT` | `aind-ephys-spikesort-dartsort` |
| `ephys/postprocessing`, `ephys/curation`, `ephys/visualization` | `EPHYS_POSTPROCESSING`, `EPHYS_CURATION`, `EPHYS_VISUALIZATION` | `aind-ephys-pipeline-base` |
| `ephys/qualitycontrol`, `ephys/qccollector` | `EPHYS_QUALITYCONTROL`, `EPHYS_QCCOLLECTOR` | `aind-ephys-pipeline-base` |
| `ephys/metadata` | `EPHYS_METADATA` | `aind-ephys-pipeline-base` |
| `nwb/lfp`, `nwb/ecephys`, `nwb/units` | `NWB_LFP`, `NWB_ECEPHYS`, `NWB_UNITS` | `aind-ephys-pipeline-nwb` |
| subworkflow `spikesort` | `SPIKESORT`: runs the chosen sorter's module | |

Each module is a folder `modules/aind/<tool>/<step>/`:

- `main.nf`: the process;
- `resources/usr/bin/`: the step's Python script and the helpers it imports (e.g. `utils.py`, the logging setup and
  exit codes), run as module binaries;
- `environment.yml`: the packages of the step's image, for Conda;
- `meta.yml`: the inputs, outputs and tools;
- `tests/main.nf.test`: nf-test tests.

The modules pin the 1.5.3 images (`ghcr.io/allenneuraldynamics/<image>`), built from `environment/` in
[aind-ephys-pipeline](https://github.com/AllenNeuralDynamics/aind-ephys-pipeline) (see [TODO.md](TODO.md)).

## Using the modules in a pipeline

```bash
# a pipeline's modules.json tracks each installed module and its commit
nf-core modules --git-remote git@github.com:AllenNeuralDynamics/aind-ephys-modules.git install ephys/preprocessing
nf-core subworkflows --git-remote git@github.com:AllenNeuralDynamics/aind-ephys-modules.git install spikesort
# pick up new versions
nf-core modules --git-remote git@github.com:AllenNeuralDynamics/aind-ephys-modules.git update --all
```

A pipeline that uses them needs:

- **Module binaries enabled:** `nextflow.enable.moduleBinaries = true`. Nextflow makes `resources/usr/bin` available
  to the task only with a local or shared work directory, or with Wave on cloud executors (AWS Batch, so Code
  Ocean): without Wave there, the scripts are not found.
- **The resource labels** the modules use: `process_single`, `process_single_memory`, `process_low`, `process_medium`,
  `process_high`, `process_visualize` and `process_gpu` (GPU sorters).
- **Each step's parameters as JSON text**, the `step_params` input: the step's sections of the pipeline parameters
  (and `global_job_kwargs` and `logging`), which the module writes to `params.json` for its script.
- Optionally, the `data_process` topic (each step's AIND data process record, gathered by `EPHYS_METADATA`) and the
  `versions` topic.

Extra options for a step's script can be passed with `ext.args`. Every script takes `--acquisition-name`, the
session's name in its log-schema records (`logging.package: log-schema`); without it, `logging.acquisition_name`, else
`unknown`. nf-core modules can't read custom `meta` keys, so pass it from the pipeline's config, e.g.:

```groovy
process {
    withName: 'EPHYS_.*|NWB_.*|.*_SPIKESORT' {
        ext.args = { "--acquisition-name '${meta.acquisition}'" }
    }
}
```

## Tests and CI

The tests are stub tests (`-stub`) on placeholder inputs (`tests/data/`). They still need each module's image,
because the `versions` outputs are read from it:

```bash
nf-test test --profile docker modules/aind/ephys/preprocessing
nf-core modules lint --all --registry ghcr.io
nf-core subworkflows lint --all
```

CI (`.github/workflows/ci.yml`) runs `nextflow lint` and the nf-core lint, and the tests with one job per image. A test
without a snapshot creates one on the runner: CI uploads the new snapshots as an artifact (`snapshots-<image>`), to
commit; nf-core lint fails until every test has its snapshot.

## Differences from nf-core

- The images are on `ghcr.io`: lint them with `--registry ghcr.io`.
- Some resource labels are not nf-core's (`process_gpu`, `process_visualize`, `process_single_memory`): nf-core lint
  warns about them.
- `environment.yml` installs with pip what each 1.5.3 image adds on top of its base image; the images are not built
  from it. The sorters themselves (Kilosort 2.5 with MATLAB, Kilosort 4, DARTsort, and their torch/CUDA) come from
  those base images and are not in `environment.yml`: run the sorter modules with a container, not conda.
