_(note: `wx-workflow` is an umbrella name for `rrfs-workflow`, `rtma-workflow`, `ar-workflow`, etc)_

For a beginner with limited experiences with HPC (High Performance Computer) and/or scientific workflow, this wiki page provides background knowledge to help get started with the wx-workflow system and better understand the other wiki pages.

# 1. How does HPC work?
The following video provides a good introduction to several foundational HPC concepts:    
https://www.youtube.com/watch?v=zZeATTq2p_o    

An HPC system typically consists of login (front-end) nodes, compute nodes, storage nodes, and service nodes. These are separate physical computers connected through a high-speed network.

Users log in to the front-end nodes to perform lightweight tasks such as:
- Reading and editing files
- Compiling code
- Copying, moving, and deleting files and directories
- Managing jobs and workflows

Actual computational workloads run on compute nodes. Users typically do not log in to compute nodes directly. In most HPC systems, compute nodes also do not have internet access.

To run computations, users submit jobs to a job scheduler (such as [Slurm](https://slurm.schedmd.com/overview.html), PBS Pro, etc.) using a job script. The job script specifies information such as:
- Number of nodes and CPU cores required
- Memory requirements
- Project account to charge
- Queue or partition to use
- Wall-clock time limit 
  
Using Slurm as an example, the following job script (job.fcst) prints "Hello, World!":
```
#!/bin/sh
#SBATCH -o job.log
#SBATCH --job-name=fcst
#SBATCH --account=wrfruc
#SBATCH --qos=batch
#SBATCH -t 2:00:00
#SBATCH --nodes=1

echo "Hello, World!"
```
Users submit the job with `sbatch job.fcst`.     

Slurm places the job in a queue and schedules it when the requested resources become available. The job is then executed on one or more compute nodes. After the job completes, Slurm performs cleanup and releases the allocated resources so they can be used by other jobs.

Users can monitor their jobs with `squeue -u $USER`. This command displays the status of the user's jobs, including which jobs are running and which are waiting in the queue.

**Note**: When using **wx-workflow**, users do not need to explicitly run sbatch. The workflow manager automatically generates and submits the underlying Slurm jobs on your behalf.

# 2. What's a workflow?
To run an end-to-end data assimilation and forecast system, we have to run many different tasks or jobs, for example, preprocess data, prepare IC/LBC, data assimilation, make forecasts, post processing, graphics, archive, etc. We don't run tasks only at one time level, we will run those tasks for multiple days, weeks continuously, etc.

One can definitely do those steps manually one by one. But that's time consuming and error-prone. That's why we need a workflow to orchestra all these steps. 

<p align="center">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/6d2f1142-6e82-4db5-bcab-d9129c2ab2c0" />
</p>

The workflow will connect different tasks logically, set correct dependencies, roll over from one hour (dubbed cycle) to another hour, one day to another day, etc. It can write a job card under the hood, submit the job, monitor the job status, decide what to do next based on the current situation.

There are different workflow manager system (ecflow, cylc, Rocoto). Currently, rrfs-workflow supports only the Rocoto workflow manager, which fits research needs better. 

The Rocoto workflow manager has no background server, so it cannot run continuously.  So one have to manual run the `rocotorun` command repeatedly.  However, we can use crontab (if available in a HPC) or the bkg_rrun + tmux technology to run `rocotorun` every few minutes.