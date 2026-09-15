## All about Research Computing 
This wiki and repo introduces the high-performance and high-throughput resources available to researchers at Syracuse University.

## What is high-performance and high-throughput resources? 
These resources are groups of many computers, networked together, that you can run jobs on remotely instead of using your own laptop. You'll see them called: 

- HPC (high-performance computing)
- HTC (high-throughput computing)
- clusters

## When should I start using computing resources? 

It's time to start using computing resources when:
 - You have many independent jobs (ie: many non-related simulations, analysis of many images, running nardini on thousands of sequences)
 - A single job needs more cores, memory, or a GPU than your laptop has
 - You can't turn your computer off because a job is running 

## Different types of computing 
Research computing splits into two broad categories: 
 - **high-performance computing (HPC)**, built for large coordinated jobs on identical hardware
 - **high-throughput computing (HTC)**, built for pushing many independent jobs through opportunistically-available machines.


#### When do I use HPC (Zest) resources?
- The job needs multiple coordinated nodes simultaneously 
- You need identical hardware for the job to run
- The job is one large computation rather than many small ones

#### When do I use HTC (OrangeGrid) resources?
- You have hundreds or thousands of independent jobs that each need a single node/GPU
- Jobs can be paused and restarted on different computer hardware 
- Total throughput time matters more than a single job's speed

 