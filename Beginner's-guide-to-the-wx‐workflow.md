_(note: `wx-workflow` is an umbrella name for `rrfs-workflow`, `rtma-workflow`, `ar-workflow`, etc)_

For a beginner with limited experiences with HPC (High Performance Computer) and/or scientific workflow, this wiki page tries to provide some background knowledge to help spin up faster with the overall system and better understand other wiki pages.

# 1. How does HPC work?
HPC has front nodes, computing nodes, storage nodes and service nodes.  

Users log into front nodes, do light tasks, such as compiling, editing, file/directory operations, etc.  

Most tasks run on computing nodes. Users usually don't log into computing nodes directly. Computing nodes don't have internet access. Users submit tasks (or call them jobs) to a job scheduler (Slurm, PBSPro, etc) by providing a job card. Users can monitor the job running status at the front nodes. Users can kill, modify or resubmit a job.

# 2. What's a workflow
To run an end-to-end data assimilation and forecast system, we have to run many different tasks or jobs, for example, preprocess data, prepare IC/LBC, data assimilation, make forecasts, post processing, graphics, archive, etc. We don't run tasks only at one time level, we will run those tasks for multiple days, weeks continuously, etc.

One can definitely do those steps manually one by one. But that's time consuming and error-prone. That's why we need a workflow to orchestra all these steps. 

<p align="center">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/6d2f1142-6e82-4db5-bcab-d9129c2ab2c0" />
</p>

The workflow will connect different tasks logically, set correct dependencies, roll over from one hour (dubbed cycle) to another hour, one day to another day, etc. It can write a job card under the hood, submit the job, monitor the job status, decide what to do next based on the current situation.

There are different workflow manager system (ecflow, cylc, Rocoto). Currently, rrfs-workflow supports only the Rocoto workflow manager, which fits research needs better. 

The Rocoto workflow manager has no background server, so it cannot run continuously.  So one have to manual run the `rocotorun` command repeatedly.  However, we can use crontab (if available in a HPC) or the bkg_rrun + tmux technology to run `rocotorun` every few minutes.