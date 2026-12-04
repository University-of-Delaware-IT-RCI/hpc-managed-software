# UD IT-RCI Managed Software, Caviness

All changes to the software maintained by IT RCI on the caviness.hpc.udel.edu HPC cluster will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).  Primary headings are the nominal date of the changes (with optional time) in the format of `YYYY-MM-DD{ HH:MM}`.  Secondary headings are **Added**, **Modified**, or **Removed**.  All top-level list items are either:

- A package id followed by a sub-list keyed on version id(s)
    - Each sub-list item is `«version-id»{ -- «string»}` with an optional sub-list of informational strings
- A versioned package id as `«versioned-pkg-id»{ -- «string»}` with an optional sub-list of informational strings

## 2026-12-04

### Added
- python
  - 3.15.2

## 2026-09-22

### Added
- apptainer
    - 1.5.4
- buildkit
    - 0.33.0
    - 0.33.0 → default

## 2026-01-23

### Added
- miniforge
    - 25.11.0-1
    - 25.11.0-1 → default

## 2025-06-12

### Added
- apptainer
    - 1.4.1
    - 1.4.1 → default

## 2025-03-14

### Added
- go
    - 1.24.1
    - 1.24.1 → default

## 2025-03-09

### Modified
- r-studio-server
    - script fragment added to create database, run, and log directories under temp storage to be mounted in the container for server-generated state files etc.
    - Singularity options in `SINGULARITY_OPTS` augmented with appropriate bind mounts and container environment values

## 2025-03-05

### Added
- miniconda
    - 25.1.1.2 

## 2025-02-12

### Added
- comsol
    - 6.3
        - Runs in a RockyLinux 9.4 container (native glibc version too old for X11 libs)
        - Multinode MPI parallelism should not be used
- matlab
    - r2024b:container
        - Runs in a RockyLinux 9.4 container (native glibc version too old for X11 libs)

## 2025-01-13

### Added
- julia
    - 1.11.2
    - 1.11.2 → default

## 2024-11-04

### Added
- quantum-atk
    - 2023.12
        - Embedded Intel MPI library is used
    - 2023.12:system-mpi
        - User must add an MPI library to the environment

## 2024-10-23

### Added
- apptainer
    - 1.3.4
- gcc
    - 14.2.0:openacc
        - OpenACC
    - 14.2.0:nvidia,openacc
        - OpenACC with CUDA offload

## 2024-07-18

### Added
- intel-oneapi
    - 2024.2.0.634
        - BaseKit
        - HPCKit
        - intelpython3
    - 2024.2.0.634:no-mpi
        - BaseKit
        - HPCKit (no Intel MPI loaded)
        - intelpython3
    - 2024.2.0.634:aitools
        - BaseKit
        - HPCKit
        - intelpython3
        - AITools
- intel-mkl-oneapi
    - 2024.2.0.634

### Modified
- intel-oneapi
    - 2024 -- alias to 2024.2.0.634


## 2024-07-17

### Added
- anaconda/2024.02

