# 1. Build
```
which git-lfs 2>/dev/null ||  module load git-lfs
GIT_LFS_SKIP_SMUDGE=1 git clone --recursive https://github.com/wx-workflow/wx-workflow
cd wx-workflow/sorc
./build.all
```
Note: 
1. The first command is to make sure `git-lfs` is loaded as it is required for cloning ADASApp
2. `GIT_LFS_SKIP_SMUDGE=1` is to skip downloading git-lfs binary data used by JEDI ctests, which is NOT needed by wx-workflow.  
   This will avoid intermittent RDASApp checkout failures when JCSDA repositories exceed their LFS budget.
3. If you run cold start forecasts only and don't need data assimilation, run `./build.all noda`.

# 2. Setup and run experiments:
### 2.1. copy and modify exp.setup
```
cd workflow
# find the target exp setup template file, copy it. Here we use exp.rtma as an example:
cp exp/exp.rtma exp.rtma
vi exp.rtma # modify as needed; usually need to change OPSROOT, COMINrrfs, ACCOUNT, QUEUE, PARTITION
```
In retro runs, for simplicity, `OPSROOT` provides a top directory for `COMROOT`, `DATAROOT` and `EXPDIR`. But this is NOT a must and you may set them separately without a shared top directory.
    
### 2.2 setup_rocoto.py
```
# Here we use exp.rtma as an example:
source ../workflow/tools/load_pyDAmonitor.sh
./setup_rocoto.py exp.rtma
```   
    
This Python script creates an experiment directory (i.e. `EXPDIR`), writes out a runtime version of `exp.setup` under EXPDIR, and  then copies runtime config files to `EXPDIR`.  

If the above source command fails to load a working Python environment, it usually means there is a module conflict. You may do `module purge` and/or start over from a clean terminal window.
       
### 2.3 run and monitor experiments
Currently, wx-workflow supports the [`rocoto`](https://christopherwharrop.github.io/rocoto/) workflow management system. All tasks are defined in the `rtma.xml` file under `EXPDIR`, which is created in the previous step.    
There are two ways to run `rtma.xml` and monitor its progress. Use either one based on your preference.    

#### 2.3.1 Use the `qrocoto` utilities (recommended for retro runs)
The [`qrocoto`](https://github.com/RRFSx/qrocoto/wiki/qrocoto) utilities are included in wx-workflow and ready to use under `EXPDIR/qrocoto`.    

Go to `EXPDIR`,    
(a) load the `qrocoto` module    
```
source qrocoto/load_qrocoto.sh
```    
(b) Enter `rrun` to launch the experiment (i.e., submit jobs)        
We will need to execute `rrun` continously every a while to proceed from one task to the next task, one cycle to the next cycle.   

To reduce manual effort, we can execute `bkg_rrun` at the command line instead. This utility will execute the `rrun` command continously every 3 minutes. _(Bonus: we may put `bkg_rrun` in a [TMUX](https://github.com/tmux/tmux/wiki) or a [SCREEN](https://www.gnu.org/software/screen/manual/screen.html) window so that `bkg_rrun` continues to run even we lose network connection or close the terminal)_     

(c) Execute `rstat` to check workflow status, `rcheck YYYYMMDDHH task` to check details of a given task (such as why a task has not been submitted), `taskinfo YYYYMMDDHH task` to quickly get the location of the corresponding log file, STMP and COMROOT directories of a task, `finddirs` to find main `exp, logs, com, stmp` directories.   

**NOTE:**
- Check [README.md](../workflow/tools/qrocoto/README.md) or [detailed instructions](https://github.com/rrfsx/qrocoto/wiki/qrocoto) for more information about `qrocoto`.
- If you get an error message, such as `Lmod has detected the following error...` or `...command not found...`, it means the rocoto module is NOT available in your current environment. A `run_rocoto.sh` script file is created under each `expdir`,  and we can refer to this script to see how to properly load the rocoto module on that platform.

#### 2.3.2 Use `run_rocoto.sh` and crontab
We can also use `./run_rocoto.sh` to launch the experiment.    
Run `crontab -e` and add a crontab entry similar to the following to run the experiment continuously.
```
*/5 * * * * /home/role.rtrr/rtma/1.0.1/dec2025/run_rocoto.sh
```
Note: An example crontab entry is provided in the header comments of the `run_rocoto.sh` script.

#### 2.3.3 Use `run_rocoto.sh` and scrontab on Gaea
Run `scrontab -e` and add a scrontab entry similar to the following to run the experiment continuously.
```
#SCRON --partition=cron_c6
#SCRON --account=wrfruc
#SCRON --time=00:05:00
#SCRON --mem=8G
#SCRON --mail-user=@replace_with_your_email@
#SCRON --dependency=singleton
#SCRON --job-name=scrontab_runrocoto
#SCRON --output=/gpfs/f6/arfs-gsl/world-shared/gge/rtma/OPSROOT/dec2025/exp/rtmadet/log.runrocoto
*/5 * * * * /gpfs/f6/arfs-gsl/world-shared/gge/rtma/OPSROOT/dec2025/exp/rtmadet/run_rocoto.sh no-server
```
Note: An example scrontab entry is provided in the header comments of the `run_rocoto.sh` script.

# 3. Others
The workflow depends on the environmental variables. If your environment defines and exports wx-workflow-specific environmental variables in an unexpected way or your environment is corrupt, the setup step may fail or generate incorrect `rtma.xml`. Starting from a fresh terminal or `module purge` usually solves the problem.


