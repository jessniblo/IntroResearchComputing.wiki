# Jobs on HTCondor

Submitting a job on HTCondor involves two paired files that split responsibilities:

- A **`.sub` file** (aka the wrapper). It tells HTCondor what executable to run, what resources to reserve, and where to send output.
- A **`.sh` file** (aka the executable). This is where the actual work happens (activating conda, running Python, processing data).

Keeping them separate is intentional:
- The `.sub` file changes often (tuning CPU/memory, excluding a bad node) without touching your actual analysis code.
- The `.sh` file changes when your analysis changes, without needing to touch scheduling logic.

## Anatomy of a .sub File

A `.sub` file (HTCondor submit description file) tells HTCondor **what to run**, **what resources it needs**, and **where to send output**. This page breaks down the common directives.

## Basic Structure

Every submit file needs at minimum an `executable` and a `queue` statement. Everything else configures resources, logging, and how arguments get passed in.

| Directive | Purpose |
|---|---|
| `executable` | Path to the script that HTCondor should run |
| `arguments` | variables passed to the script |
| `environment` | Environment variables set inside the job |
| `request_cpus` | Number of CPU cores to reserve |
| `request_memory` | RAM to reserve |
| `request_disk` | Scratch disk space to reserve |
| `request_gpus` | Number of GPUs to reserve |
| `requirements` | How to restrict which machines can run the job |
| `output` / `error` / `log` | Paths for stdout, stderr, and HTCondor's log |
| `queue` | Submits the job(s) |

## Anatomy of a .sh File


*** Please see [Examples](https://github.com/jessniblo/IntroResearchComputing/tree/main/OrangeGridPipelines) for different pipelines on OrangeGrid ***
