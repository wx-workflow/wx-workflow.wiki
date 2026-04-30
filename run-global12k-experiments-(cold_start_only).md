We use `ar-workflow` to run global or AR-PS experiments.    

`ar-workflow` is a close fork of `rrfs-workflow` but contains a few global-specific or AR-PS-specific changes to facilitate running global or AR-PS experiments out-of-the-box as smoothly as possible.    

For global or AR-PS developers, most PRs should still be submitted to `rrfs-workflow` and then the code managers syncs the updates to `ar-workflow`.

`ar-workflow` provides extra global or AR-PS exp setup files, uses ADASApp (a close fork of RDASApp) for JEDI data assimilation, and have a different README.md.

### 1. clone and build ar-workflow
```
which git-lfs 2>/dev/null ||  module load git-lfs
GIT_LFS_SKIP_SMUDGE=1 git clone --recursive https://github.com/AR-PS/ar-workflow
cd ar-workflow/src
./build.all noda
```
Note: 
1. The first command is to make sure `git-lfs` is loaded as it is required for cloning ADASApp
2. `GIT_LFS_SKIP_SMUDGE=1` is to skip downloading git-lfs binary data used by JEDI ctests, which is NOT needed by ar-workflow.  
   This will avoid intermittent RDASApp checkout failures when JCSDA repositories exceed their LFS budget.
3. `./build.all noda` is to build all components except JEDI executables which take a much longer time to complete.

# 2. Setup and run experiments:
### 2.1. copy and modify exp.setup
```
cd workflow
cp exp/exp.global2km exp.global12km_coldstartonly
vi exp.global12km_coldstartonly # modify as needed; usually need to change OPSROOT, ACCOUNT, QUEUE, PARTITION
```
In retro runs, for simplicity, `OPSROOT` provides a top directory for `COMROOT`, `DATAROOT` and `EXPDIR`. But this is NOT a must and you may set them separately without a shared top directory.
    
### 2.2 setup_rocoto.py
```
./setup_rocoto.py exp.global12km_coldstartonly
```   
    
This Python script creates an experiment directory (i.e. `EXPDIR`), writes out a runtime version of `exp.setup` under EXPDIR, and  then copies runtime config files to `EXPDIR`.  

If you get any errors when running `setup_rocoto.py`, it is mostly because the currently loaded Python does not have required packages (such as 'dateutil').    
You can use the Python environment included in ar-workflow by running
```
source ../workflow/tools/load_bokeh.sh
```
and then run `setup_rocoto.py` again.  
If the above source command fails to load a working Python environment, it usually means there is a module conflict. You may do `module purge` and/or start over from a clean terminal window.
       
### 2.3 run and monitor experiments
Currently, ar-workflow supports the [`rocoto`](https://christopherwharrop.github.io/rocoto/) workflow management system. All tasks are defined in the `arps.xml` file under `EXPDIR`, which is created in the previous step.    
There are two ways to run `arps.xml` and monitor its progress. Use either one based on your preference.    

#### 2.3.1 Use the `qrocoto` utilities (recommended for retro runs)
The [`qrocoto`](https://github.com/RRFSx/qrocoto/wiki/qrocoto) utilities are included in ar-workflow and ready to use under `EXPDIR/qrocoto`.    

Go to `EXPDIR`,    
(a) load the `qrocoto` module    
```
source qrocoto/load_qrocoto.sh
```    
(b) Enter `rrun` to launch the experiment (i.e., submit jobs)        
We will need to execute `rrun` continously every a while to proceed from one task to the next task, one cycle to the next cycle.   

To reduce manual effort, we can execute `bkg_rrun` at the command line instead. This utility will execute the `rrun` command continuously every 1 minute. _(Bonus: we may put `bkg_rrun` in a [TMUX](https://github.com/tmux/tmux/wiki) or a [SCREEN](https://www.gnu.org/software/screen/manual/screen.html) window so that `bkg_rrun` continues to run even we lose network connection or close the terminal)_     

(c) Execute `rstat` to check workflow status, `rcheck YYYYMMDDHH task` to check details of a given task (such as why a task has not been submitted), `taskinfo YYYYMMDDHH task` to quickly get the location of the corresponding log file, STMP and COMROOT directories of a task.    

**NOTE:**
- Check [README.md](../workflow/tools/qrocoto/README.md) or [detailed instructions](https://github.com/rrfsx/qrocoto/wiki/qrocoto) for more information about `qrocoto`.
- If you get an error message, such as `Lmod has detected the following error...` or `...command not found...`, it means the rocoto module is NOT available in your current environment. Check [this page](https://github.com/AR-PS/ar-workflow/wiki/build-and-run-AR%E2%80%90PS-experiments#231-use-the-qrocoto-utilities-recommended-for-retro-runs) on how to resolve this issue. 


#### 2.3.2 Use `run_rocoto.sh` and crontab
We can also use `./run_rocoto.sh` to launch the experiment.    
Add a crontab entry similar to the following to run the experiment continuously.
```
*/5 * * * * /home/role.rtrr/AR-PS/1.0.1/global12km/run_rocoto.sh
```
# 3. Others
The workflow depends on the environmental variables. If your environment defines and exports ar-workflow-specific environmental variables in an unexpected way or your environment is corrupt, the setup step may fail or generate incorrect `arps.xml`. Starting from a fresh terminal or `module purge` usually solves the problem.
