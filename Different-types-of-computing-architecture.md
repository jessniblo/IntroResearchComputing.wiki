### What is a computer? 

Before getting into cluster-specific terms, it helps to break down what a computer actually is, since you'll be requesting different resources when running jobs.

A computer needs a few basic things to do work:
 - A processor (CPU or GPU): what does the actual computation 
 - Memory (RAM): temporary storage while the CPU/GPU works 
 - Storage: where files live 
 


Every cluster is built from a series of 
#### When do I use HPC (Zest) resources?
- The job needs multiple coordinated nodes simultaneously 
- You need identical hardware for the job to run
- The job is one large computation rather than many small ones

#### When do I use HTC (OrangeGrid) resources?
- You have hundreds or thousands of independent jobs that each need a single node/GPU
- Jobs can be paused and restarted on different computer hardware 
- Total throughput time matters more than a single job's speed