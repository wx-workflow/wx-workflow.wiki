- **static.nc** is based on **grid.nc** but adds 2D static fields.    
- **invariant.nc** is based on **static.nc** but adds the vertical grid.    
- Due to the 2 stream strategy used in a cycling workflow, we use **invariant.nc** instead of an expanded **static.nc** with vertical grid included.    
- **invariant.nc** is different for different INPUT external models (GFS, GEFS, RAP, etc).

# 1. clone and build wx-workflow
Follow [this wiki](https://github.com/wx-workflow/wx-workflow/wiki/run-global12k-experiments-(cold_start_only)) to clone and build wx-workflow.    

# 2. get the grid.nc and graph.info files
There are different methods to generate target `grid.nc` and `graph.info` files, such as downloading from the MPAS-Model website directly, creating global/regional domains using tools (such as [`create_region`, `project_hexes`](https://github.com/wx-workflow/wx-workflow/wiki/Create-a-new-mesh-and-include-it-in-ar%E2%80%90workflow#2-create-a-new-regional-mesh), etc).   
    
This page assumes they are already available, for example `ar3.5km.grid.nc` and `ar3.5km.graph.info`.    
<br>
Copy the files to `wx-workflow/fix` as follows:
```
mkdir -p fix/ar3.5km/graphinfo
cp ar3.5km.grid.nc to fix/ar3.5km
cp ar3.5km.graph.info to fix/ar3.5km/graphinfo
```
### 2.1 Generate grahpinfo files
Follow the following example to generate needed graphinfo partition files to be used in the subsequent steps.
```
source wx-workflow/workflow/tools/load_rrfs.sh
module load metis
gpmetis -minconn -contig -niter=200 ar3.5km.graph.info  80
...
```
Note:    
(1). 80 is the target numbers of PEs, replace with your own target number.    
(2). replace `ar3.5km.graph.info` with your "graph.info" file name.

# 3. Set up an wx-workflow experiment for generating `static.nc` and `ugwp_oro_data.nc`

More details about setting up an wx-workflow experiment can be found in [this wiki](https://github.com/wx-workflow/wx-workflow/wiki/run-global12k-experiments-(cold_start_only)). Here we only provide a brief guidance on the setting part.

### 3.1. start from a template exp file, such as `exp/exp.ar3.5km`
Set `MESH_NAME`, `COLDSTART_CYCS_DO_DA=true` (if generating bumploc.nc) and other variables as needed.    
Then run `setup_rocoto.py` to create an experiment.    

### 3.2. Prepare for the `ic` task
Go to `EXPDIR` created in step 3.1, run one `ungrib_ic` task, e.g. `rboot 202405060000 ungrib_ic`.    
This is to generate the intermediate binary file for the `ic` task (i.e. running `init_atmosphere`)    

After the successful completion of `ungrib_ic`, run the following commands to update `namelist.init_atmosphere`, `streams.init_atmosphere` and `exrrfs_ic.sh`
```
workflow/tools/prep_for_mesh_fixes/static.sh <hrrrv5|mpas_global>
   # mesoscale_reference or convection_permitting may work, but not tested
```
Note: if doing global, need to ensure `config_blend_bdy_terrain = fase` in `namelist.init_atmosphere`.

### 3.3. Run the `ic` task
When the `ungrib_ic` task is completed successfully, reboot the ic task:
```
rboot 202405060000 ic
```

### 3.4. copy `static.nc` and `ugwp_oro_data.nc` out of the IC task run directory
Eg:
```
taskinfo 202405060000 ic  # to get the STMP (i.e. run directory) quickly
cd /gpfs/f6/arfs-gsl/world-shared/gge/AR-PS/ar3.5km/stmp/20240506/arps_ic_00_v2.1.2/det/ic_00
cp static.nc $HOMErrfs/fix/ar3.5km/ar3.5km.static.nc
cp ugwp_oro_data.nc $HOMErrfs/fix/ar3.5km/ar3.5km.ugwp_oro_data.nc
```
Note:    
(1).need to add the leading mesh name (e.g. `ar3.5km`)    
(2) `static.sh` makes some temporary changes under parm/. Users need to revert those temporary changes in order to run regular workflow correctly.

# 4. Generate `invariant.nc`
#### 4.1. Prepare for the `ic` task
We need to update `namelist.init_atmosphere`, `streams.init_atmosphere` and `exrrfs_ic.sh` again for the generation of `invariant.nc`:
```
workflow/tools/prep_for_mesh_fixes/invariant.sh <hrrrv5|mpas_global>
   # mesoscale_reference or convection_permitting may work, but not tested
```
Note: if doing global, need to ensure `config_blend_bdy_terrain = fase` in `namelist.init_atmosphere`.

### 4.2. go to expdir and rewind/reboot the `ic` task
```
rwind 202405060000 ic
rboot 202405060000 ic
```

### 4.3. copy `invariant.nc` out of the IC task run directory
Eg:
```
cd /gpfs/f6/arfs-gsl/world-shared/gge/AR-PS/ar3.5km/stmp/20240506/arps_ic_00_v2.1.2/det/ic_00
cp invariant.nc $HOMErrfs/fix/ar3.5km/ar3.5km.invariant.nc_L60_GFS
```
NOTE:     
(1). need to add the leading mesh name, vertical level (eg. `L60`) and external model (eg, `GFS`, `GEFS`, etc).    
(2). To generate GEFS-based invariant.nc files, one can set `IC_EXTRN_MDL_NAME="GEFS"`, change `gep#gmem#` to `gep01` in the exp file and then run the deterministic `ungrib_ic` and `ic` tasks.    
(3). `invariant.sh` makes some temporary changes under parm/. Users need to revert those temporary changes in order to run regular workflow correctly.

# 5. Generate new bumploc NICAS files
bumploc NICAS files are only needed for data assimilation.

### 5.1. Restore `parm/` changes made in previous steps
```
cd wx-workflow
git checkout parm scripts
```
### 5.2. Tweak the `jedivar` task for the generation of bumploc files 
```
workflow/tools/prep_for_mesh_fixes/bumploc.sh
```

### 5.2. go to expdir, rewind the `ic` task and run the workflow normally up to the first jedivar task
Be sure that `COLDSTART_CYCS_DO_DA` is `true` in arps.xml
```
rwind 202405060000 ic
bkg_rrun 202405060000
```
### 5.3. Copy bumploc files out of the JEDIVAR task run directory
Eg.
```
cd /gpfs/f6/arfs-gsl/world-shared/gge/AR-PS/ar3.5km/stmp/20240506/arps_jedivar_00_v2.1.2/det/jedivar_00
mkdir ar3.5km_L60_800_401km11levels
mv bumploc*.nc ar3.5km_L60_800_401km11levels/
mv ar3.5km_L60_800_401km11levels $HOMErrfs/fix/ar3.5km/bumploc
```

Note: `bumploc.sh` makes temporary changes to `exrrfs_jedivar.sh` and one needs to revert those temporary changes in order to run regular workflow correctly. 