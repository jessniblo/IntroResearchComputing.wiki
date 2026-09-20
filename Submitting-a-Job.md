# Jobs on HTCondor

Submitting a job on HTCondor involves two paired files that split responsibilities:

- A **`.sub` file** (aka the wrapper). It tells HTCondor what executable to run, what resources to reserve, and where to send output.
- A **`.sh` file** (aka the executable). This is where the actual work happens (activating conda, running Python, processing data).

Keeping them separate is intentional:
- The `.sub` file changes often (tuning CPU/memory, excluding a bad node) without touching your actual analysis code.
- The `.sh` file changes when your analysis changes, without needing to touch scheduling logic.

## Anatomy of a .sub File

A `.sub` file (HTCondor submit description file) tells HTCondor **what to run**, **what resources it needs**, and **where to send output**. This page breaks down the common directives.

### Basic Structure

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


### Queue Statement Variants

The `queue` line is what actually submits jobs, and it comes in a few forms:

**1. Queue one job with no variables:**
```bash
queue
```

Submits exactly **one** job using whatever is already written in `executable` and `arguments`

**2. Multiple identical copies:**
```bash 
queue 5
```
Submits **5 identical jobs**. Useful if your script has some randomness inside it (e.g. different random seeds each run).

**3. Looping over a SHORT explicit list:**
```bash
queue data in (Dataset1, Dataset2, Dataset3)
```
Submits **3 jobs**, one per item in the list. Inside the `.sub` file, `$(data)` becomes `Dataset1` in job 1, `Dataset2` in job 2, `Dataset3` in job 3.

**4. Looping over a list stored in a separate file:**
```bash
queue protein from protein_list.txt
```
Same idea as #3, but the values live in a separate text file (`protein_list.txt`), one value per line. Better than #3 once your list gets long, or if you want to regenerate the list without editing the `.sub` file itself. 

**5. Looping over multiple variables at once, from a file:**
```bash
queue trial,protein from trials_proteins.txt
```
Same as #4, but each line of the file has **two comma-separated values**, unpacked into **two variables**.  This is how you sweep combinations (e.g. multiple replicates × multiple constructs) without writing out every job by hand. Can expand to as many variables as you wish.

See [CALVADOS example](https://github.com/jessniblo/IntroResearchComputing/tree/main/OrangeGridPipelines/CALVADOS) for how I've set this up. 

**6. Looping over files that match a pattern:**
```bash
queue fasta_file matching to_run/*.fasta
```
Instead of a fixed list, this looks at the **filesystem** and queues one job **per file** that matches the wildcard pattern. If `to_run/` contains `human.fasta`, `mouse.fasta`, and `yeast.fasta`, this queues 3 jobs, with `$(fasta_file)` set to the full path of each matching file in turn.

See [esm example](https://github.com/jessniblo/IntroResearchComputing/tree/main/OrangeGridPipelines/esm_embed) for how I've set this up. 

#### Quick comparison

| Pattern | Use when... |
|---|---|
| `queue` | You just want to run the job once |
| `queue N` | You want N identical copies (e.g. random seeds) |
| `queue var in (...)` | Small, fixed list you're happy to type inline |
| `queue var from file.txt` | Longer list, one value per line, kept in a separate file |
| `queue var1,var2 from file.txt` | Sweeping combinations of 2+ variables together |
| `queue var matching pattern` | You want "one job per file in this folder," no list file to maintain |


### Common issues

- Excluding a bad node (e.g. `Machine != "CRUSH-NODE-10-5-5-5"`) is a good pattern if you find that specific nodes cause failures. You can tell this is happening when jobs finish instantly.  Check the .log file for which node it was on. If that fails, try `condor_history -l <ClusterId>.<ProcId>`. 
- `queue ... matching` submits a job per file at submission time. If you add new files to the directory after submission, you'll need to resubmit to pick them up.
- Log directories must exist before submission, HTCondor won't create the `logs/` folder. 


## Anatomy of a .sh File


*** Please see [Examples](https://github.com/jessniblo/IntroResearchComputing/tree/main/OrangeGridPipelines) for different pipelines on OrangeGrid ***
