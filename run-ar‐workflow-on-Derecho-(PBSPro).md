Running ar-workflow on NCAR's Supercomputer `Derecho` will be the same as doing it on NOAA's RDHPCS in most parts.

But Derecho uses the `PBSPro` job scheduler system instead of Slurm, there are a few differences as noted below:

1. Derecho uses `qsub`, `qstat`, `qdel` to submit, check and delete jobs.   
`qstat -x -f <job_id>` to check the details of a given job.

2. `qrocoto` provides a utility `qq` to facilitate checking job status.   
One needs to first run `source qrocoto/load_qrocoto.sh` to load the qrocoto module and the can run `qq` to check job status.  
Here is an example output:
```
--------------------------------------------------------------------------------------------------------------------
|Job_ID |Job_Name               |S|Queue |Acct    |procs |nodes |Walltime |Queued_time             |stime |run_time
--------------------------------------------------------------------------------------------------------------------
|5311910|d12km_save_for_next_c15|Q|cpu   |UCUC0012|1     |1     |00:50:00 |Sat Mar  7 18:04:06 2026|******|*********
|5311917|d12km_mpassit_g01_c15  |Q|cpu   |UCUC0012|120   |1     |01:00:00 |Sat Mar  7 18:08:35 2026|******|*********
|5311918|d12km_mpassit_g00_c15  |Q|cpu   |UCUC0012|120   |1     |01:00:00 |Sat Mar  7 18:08:35 2026|******|*********
```

3. Set `:MaxUnknowns: 8` in `~/.rocoto/{VERSION}/rocotorc`

Whenever a job is submitted, Derecho's job scheduler takes a little bit time to process it before being able to show it in the `qstat` output. During this period, `qstat` does not return anything about this job. It looks like this job does not exist or the submission fails. But after a few seconds (or minutes), the job will show up.

If `rocotorun` happens to execute 3 times during this period, it will get three `Unknown` status and hence mark a task as `DEAD` but actually it is not.   

If executing `rocotorun` continuously in an interactive mode, one will see error messages similar as:
`03/07/26 11:36:12 MST :: rrfs.xml :: Cycle 202405270000, Task prep_ic, jobid=5310416, in state DEAD (Unknown), giving up because job state could not be determined 3 consecutive times, try=1 (of 1)`

A easy solution is to edit `~/.rocoto/{VERSION}/rocotorc` and change the default `:MaxUnknowns: 3` to `:MaxUnknowns: 8` (8 or larger).

