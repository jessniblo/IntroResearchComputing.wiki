## All about Research Computing 



## When to use computing resources 

It's time to start using computing resources when:https://github.com/jessniblo/IntroResearchComputing/wiki/_new
 - You have many independent jobs (ie: many non-related simulations, analysis of many images, running nardini on thousands of sequences)
 - A single job needs more cores, memory, or a GPU than your laptop doesn't have

## Different types of computing 
Research computing splits into two broad categories: **high-performance computing (HPC)**, built for large coordinated jobs on identical hardware, and **high-throughput computing (HTC)**, built for pushing many independent jobs through opportunistically-available machines.


### When to use HPC vs HTC
**Use HPC (Zest here at Syracuse)** when:
- The job needs multiple coordinated nodes simultaneously 
- You need identical hardware for the job to run
- The job is one large computation rather than many small ones

**Use HTC (OrangeGrid here  at Syracuse)** when:
- You have hundreds or thousands of independent jobs that each need a single node/GPU
- Jobs can be paused and restarted on different computer hardware 
- Total throughput time matters more than a single job's speed


