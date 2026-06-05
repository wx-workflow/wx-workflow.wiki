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

**Note1**: When using **wx-workflow**, users do not need to explicitly run `sbatch`. The workflow manager automatically generates and submits the underlying Slurm jobs on your behalf. User can still use `squeue -u $USER` to monitor the job status.

**Note2**: The same set of storage nodes may be mounted to multiple compute-node clusters. For example, `/scratch3` and `/scratch4` are mounted on both `ursa` and `hera` in NOAA RDHPCS. So although `ursa` and `hera` are different computing systems, they can access the same storage space. Similarly, `/work` and `/work2` are mounted on both `orion` and `hercules` in the MSU HPC systems, enabling access to the same shared disk space from either cluster.  

# 2. What's a workflow?

Running an end-to-end data assimilation and forecasting system requires many different tasks (or jobs), such as:
- Data preprocessing
- Initial and lateral boundary condition (IC/LBC) preparation
- Data assimilation
- Model forecasting
- Post-processing
- Graphics generation
- Archiving
<p align="center">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/6d2f1142-6e82-4db5-bcab-d9129c2ab2c0" />
</p>

In addition, these tasks are not executed just once. They are typically repeated continuously for many forecast cycles over days, weeks, or even months.

It is certainly possible to perform these steps manually, one task at a time. However, this approach is time-consuming, difficult to maintain, and prone to human error. This is why a workflow is used to automate and orchestrate the entire process.

**wx-workflow** connects individual tasks into a logical pipeline, establishes the correct dependencies between tasks, and advances the system from one forecast cycle to the next.

Under the hood, the workflow manager can:
- Generate job scripts
- Submit jobs to the scheduler
- Monitor job status
- Trigger downstream tasks when dependencies are satisfied
- Handle retries and failures
- Advance the workflow to future cycles

Several workflow managers are commonly used in the weather and climate community, including [ecFlow](https://ecflow.readthedocs.io/en/latest/), [Cylc](https://cylc.github.io/), and [Rocoto](https://noaa-gsl.github.io/rocoto/). Currently, rrfs-workflow supports only Rocoto, which is generally well suited for research and development environments.

The workflow will connect different tasks logically, set correct dependencies, roll over from one hour (dubbed cycle) to another hour, one day to another day, etc. It can write a job card under the hood, submit the job, monitor the job status, decide what to do next based on the current situation.

Unlike some workflow managers, Rocoto does not use a continuously running background server. Instead, workflow execution progresses only when the `rocotorun` command is executed. Therefore, users must run `rocotorun` periodically to advance the workflow and submit newly eligible jobs.

In practice, this process can be automated by:
- Using crontab (if available on the HPC system) to run `rocotorun` every few minutes, or
- Using the `bkg_rrun` utility together with a tmux session to repeatedly execute `rocotorun` in the background.

This setup allows the workflow to operate continuously without requiring manual intervention.

# 3. What's qrocoto?

As described earlier, **wx-workflow** currently uses **Rocoto** to orchestrate workflow execution. Users often interact with Rocoto through commands such as:
```
rocotorun -w rrfs.xml -d rrfs.db
rocotostat -w rrfs.xml -d rrfs.db
rocotostat -w rrfs.xml -d rrfs.db -c cycles -t tasks
````
[`qrocoto`](https://github.com/RRFSx/qrocoto/wiki/qrocoto) wraps these commands to make them easier to use. For example, the above commands are simplified to `rrun`, `rstat`, `rstat cycles tasks` etc.

qrocoto is included in wx-workflow. To enable it, simply run the following command from your experiment directory (expdir):
```
source qrocoto/load_qrocoto.sh
```
After loading qrocoto, the simplified commands will be available in your shell environment and ready to use.




