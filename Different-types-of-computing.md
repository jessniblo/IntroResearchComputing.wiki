### What is a computer? 

Before getting into cluster-specific terms, it helps to break down what a computer actually is, since you'll be requesting different resources when running jobs.

A computer needs a few basic things to do work:
 - A processor (CPU or GPU): what does the actual computation 
 - Memory (RAM): temporary storage while the CPU/GPU works 
 - Storage: where files live 

---

TODO: CPUs vs GPUs -- insert image

- **CPU** — a small number cores, good at handling varied, sequential steps (general-purpose work).
- **GPU** — thousands of small, simple cores, good at doing the *same* simple calculation across a huge amount of data simultaneously

When to add more resources:
Requesting additional resources won't make your pipeline go faster if the underlying logic can't take advantage of the additional resources. If you request 50 CPUs for a process that only does one task a time, then 49 of them are just sitting around doing nothing. The same is true for many GPU processes; more GPUs doesn't mean an image can be processed faster as most image processing mechanisms don't know how to split the dataset across GPUs. You have to write scripts that take advantage of multi-core resources from the start. If you break your pipeline down into a single iteration of a task then you can have the scheduler take advantage of the resources your request.

Examples:
- **CPU** - If you have a library of 50 different IDRs you want to simulate and there isn't any inter-dependance, you can write your `.sh` to handle just one of those simulations and then pass it a list of the IDRs as a parameter set along with the additional resource request. More on that later.
- **GPU** - If you have 300 images you need processed, again with no inter-dependance, you can write your `.sh` script to process a single image at a time and then request two or three GPUs along with a parameter set to process each image on its own GPU.

Pitfalls / Gotchas:
- Lookout for places where you can 'pause' your analysis and adjust resources. Saving a set of images or files to storage and then kick off another, more specialized process, with more accurate resources is often better and more efficient than trying to do everything all at once
- Requesting to many resources means your job is very unlikely to get picked up or prioritized. Try and request less than 50 CPUs or 2 GPUs at a time, any more and you might wait for longer than your job would have taken to run on less resources.
- With HTC, CPUs and GPUs can only perform one task on them at a time
- 

---

### High Throughput Computing (HTC)

OrangeGrid, SU's HTC system, is built from whatever hardware is available. These can be old servers, some new servers, some with GPUs and some without, and some are even borrowed idle desktop computers. Rather than trying to make all of this hardware identical, OrangeGrid embraces the mismatch: every job you submit gets independently matched to *whichever* node can satisfy what that specific job needs. This enables you to get a ton of independent jobs done fast as opposed to waiting for hours for serial jobs to complete.  (ie: the human proteome has ~20,000 proteins.  Embedding with ESM2 serially takes about 30 hours, but breaking the sequences into smaller jobs makes this happen in ~20 minutes.)

Here's how this works:

```
               HTC CLUSTER — HETEROGENEOUS RESOURCE POOL
 ┌───────────────────────────────────────────────────────────────────────┐
 │  Nodes can be a MIX of hardware (old/new, with/without GPUs,          │
 │  borrowed from idle desktops                                          │
 │                                                                       │
 │                                                                       │
 │   ┌─────────────────┐                                                 │
 │   │  SUBMIT NODE    │  ← where you queue up all your jobs             │
 │   └────────┬────────┘                                                 │
 │            ▼                                                          │
 │   ┌──────────────────────┐                                            │
 │   │  HTCONDOR MATCHMAKER │  ← reads each job's REQUIREMENTS           │
 │   └──────────┬───────────┘                                            │
 │              │  matches job → whichever machine satisfies it          │
 │              ▼                                                        │
 │   ┌────────┐  ┌────────┐  ┌────────┐  ┌─────────┐  ┌────────┐         │
 │   │ NODE A │  │ NODE B │  │ NODE C │  │ NODE D  │  │ NODE E │         │
 │   │ 8 core │  │32 core │  │16 core │  │ 4 core  │  │64 core │         │
 │   │ 16GB   │  │128GB   │  │ 64GB   │  │  8GB    │  │256GB   │         │
 │   │ no GPU │  │2 GPUs  │  │ 1 GPU  │  │ no GPU  │  │4 GPUs  │         │
 │   │ (old   │  │(newer  │  │        │  │(borrowed│  │(GPU    │         │
 │   │ server)│  │ server)│  │        │  │ desktop)│  │ server)│         │
 │   │        │  │        │  │        │  │         │  │        │         │
 │   │ Job 17 │  │ Job 44 │  │ Job 91 │  │ (idle)  │  │ Job 12 │         │
 │   └────────┘  └────────┘  └────────┘  └─────────┘  └────────┘         │
 │                                                                       │
 │   Nodes never need to match each other — only need to individually    │
 │   satisfy whatever job gets sent their way.                           │
 └───────────────────────────────────────────────────────────────────────┘
```

After logging in:

1. You submit your job from the **head node**. This is where your datafiles and submit files live.
2. The **HTCondor matchmaker** determines what resources your submit files specify (see [[Anatomy of a .sub File|Submitting-a-Job#anatomy-of-a-sub-file]]) and decides which node your job is allowed to land on.
3. Whichever node satisfies those requirements picks up your job and runs it, independently of every other node.


#### When do I use HTC (OrangeGrid) resources?
- You have hundreds or thousands of independent jobs that each need a single node/GPU
- Jobs can be paused and restarted on different computer hardware 
- Total throughput time matters more than a single job's speed

---
### High Performance Computing (HPC)

Zest, our HPC system, purposely keeps its nodes **deliberately identical** on every node. That uniformity is what makes it possible for **multiple nodes to work together on a single job**, since Slurm can reserve an interchangeable block of matching nodes without worrying about one node being slower or differently configured than the others. This also helps with compiled programs (Gromacs) that isn't available through conda because we don't need to worry about the job ending up on an incompatible machine. (ie: MD simulations break the calculation into tiny subdomains to increase computational efficiency. Without identical nodes, the some subdomains will fail and the job will die.)


```
                HPC CLUSTER — HOMOGENEOUS RESOURCE POOL
 ┌───────────────────────────────────────────────────────────────────────┐
 │  All nodes are built IDENTICALLY on purpose, because the scheduler    │
 │  (Slurm) needs to reserve a matched block for one cooperative job.    │
 │                                                                       │
 │   ┌─────────────────┐                                                 │
 │   │  LOGIN NODE     │  ← where you type commands / submit jobs        │
 │   └────────┬────────┘                                                 │
 │            ▼                                                          │
 │   ┌─────────────────┐                                                 │
 │   │ SLURM SCHEDULER │  ← finds a block of MATCHING nodes              │
 │   └────────┬────────┘     (same CPU model, same RAM, same GPU type)   │
 │            ▼                                                          │
 │   ┌─────────┬─────────┬─────────┬─────────┐                           │
 │   │ NODE 1  │ NODE 2  │ NODE 3  │ NODE 4  │                           │
 │   │ 64 core │ 64 core │ 64 core │ 64 core │  ← IDENTICAL spec —       │
 │   │ 256GB   │ 256GB   │ 256GB   │ 256GB   │     interchangeable,      │
 │   │ 1 GPU   │ 1 GPU   │ 1 GPU   │ 1 GPU   │     so any node can run   │
 │   └────┬────┴────┬────┴────┬────┴────┬────┘     any part of the job   │
 │        └──────── HIGH-SPEED INTERCONNECT ────────┘                    │
 │                  (optional InfiniBand)                                │
 │                       │                                               │
 │         ┌────────────────────────────┐                                │
 │         │ SHARED PARALLEL FILESYSTEM │  ← all nodes read/write the    │
 │         └────────────────────────────┘     SAME data at the same time │
 └───────────────────────────────────────────────────────────────────────┘
```
After logging in: 

1. You submit your job from the **head node**.
2. The **Slurm scheduler** finds a **matched block** of identical nodes that are all available at the same time.
3. Those nodes are wired together with a **high-speed interconnect** (InfiniBand) that can constantly exchange data mid-computation between nodes.
4. All of them read and write to a **shared parallel filesystem**, allowing the nodes to collaborate on one calculation and pull the results from all the nodes. 


---

#### When do I use HPC (Zest) resources?
- The job needs multiple coordinated nodes simultaneously 
- You need identical hardware for the job to run
- The job is one large computation rather than many small ones

