# Jobs on Slurm (Zest)

Slurm jobs only utilize one script to submit and run jobs. This single script contains: 

- **`#SBATCH` directives** — lines at the top that request the necessary resources to reserve. 
- **The actual commands** — module loads (these are packages necessary to run jobs) and the commands to perform your jobs.

This can be split into two files (like in HTCondor), but it's more standard to use Slurm for more coordinated calculations. 

## Anatomy of an `sbatch` Script

At a minimum, submit scripts need `--nodes`, `--ntasks` (or `--cpus-per-task`), `--time`, and something to run.


### Common Directives

| Directive | Purpose |
|---|---|
| `--job-name` | Name shown in the queue |
| `--nodes` | Number of **identical nodes** to reserve |
| `--ntasks` | Total number of tasks (usually MPI ranks) across all nodes |
| `--ntasks-per-node` | Tasks per individual node |
| `--cpus-per-task` | CPU cores per task (for multi-threaded code, e.g. OpenMP) |
| `--mem` or `--mem-per-cpu` | RAM to reserve |
| `--gres=gpu:N` | Number of GPUs per node |
| `--time` | Walltime limit (`D-HH:MM:SS`) — **job is killed if it runs past this** |
| `--partition` | Which queue/node pool to submit to |
| `--output` / `--error` | Paths for stdout / stderr |

### Example `sbatch` Script
TODO 


---

## Common Issues



---
*** Examples coming soon *** 