# syntax=docker/dockerfile:1
#
# aind-ephys-spikesort-dartsort: DARTsort spike sorting (GPU) -- DARTSORT_SPIKESORT
#
# Build (context = this directory):
#   docker build --platform linux/amd64 -t ghcr.io/allenneuraldynamics/aind-ephys-spikesort-dartsort:<tag> containers/aind-ephys-spikesort-dartsort
#
# spikeinterface/dartsort-base:0.5.34_cuda-12.9.2 (CUDA 12.9, Python 3.12, torch 2.13 + its CUDA wheels,
# tbb and dartsort 0.5.34), pinned to the digest the published 1.5.3 image was built on
FROM spikeinterface/dartsort-base:0.5.34_cuda-12.9.2@sha256:3a64632db4beb33edd3dd5a362ba0119a7b19eb1fa02a5ae4a943b1b6c096e64

ARG DEBIAN_FRONTEND=noninteractive

# Ubuntu 24.04 marks system Python as externally managed (PEP 668); fine to override in a container.
ENV PIP_BREAK_SYSTEM_PACKAGES=1

# 1. Install Python packages as root so they land in the system site-packages,
#    accessible to any user regardless of UID at runtime.
#    environment.yml is the exact lock of what the image adds to its base (spikeinterface, aind-data-schema):
#    install its pip section as-is
COPY environment.yml /tmp/environment.yml
RUN awk '/^ *- pip:/{p=1; next} p && /^ *- /{sub(/^ *- /, ""); print}' /tmp/environment.yml > /tmp/requirements.txt \
    && pip install --no-deps -r /tmp/requirements.txt \
    && rm /tmp/requirements.txt /tmp/environment.yml

# 2. Redirect numba's JIT cache to a writable location (see containers/aind-ephys-pipeline-base/Dockerfile for context).
ENV NUMBA_CACHE_DIR=/tmp/numba_cache
ENV NUMBA_THREADING_LAYER=tbb

# 3. Create non-root user for runtime, with home dir writable by any UID
#    (see containers/aind-ephys-pipeline-base/Dockerfile for context).
RUN userdel -r ubuntu && \
    useradd -m -u 1000 pipelineuser && chmod 777 /home/pipelineuser
ENV HOME=/home/pipelineuser

# 4. Setup work area
WORKDIR /home/pipelineuser

# 5. Switch to non-root user
USER pipelineuser
