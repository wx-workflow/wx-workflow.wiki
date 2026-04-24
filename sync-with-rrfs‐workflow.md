sync with rrfs-workflow will be done by the repository manager as follows:

### 1. The `rrfs-mpas-jedi` branch
visit https://github.com/AR-PS/ar-workflow/tree/rrfs-mpas-jedi, click `Sync fork` and then done

### 2. The `ar-ps` branch
- **Make sure we sync the "rrfs-mpas-jedi" branch first**
- **Do NOT use the `sync fork` button for this branch**

`ar-ps` is our default branch for AR-PS. It hosts a few AR-PS specific changes.    
To sync with the `rrfs-mpas-jedi` branch, it is recommended to do it under a terminal:
```
git clone git@github.com:ar-ps/ar-workflow
cd ar-workflow
git checkout rrfs-mpas-jedi
git checkout ar-ps
git merge rrfs-mpas-jedi
```
- If the merge is trivial without any conflicts, just `git push` and then done.
- If the merge generates any conflicts, we need to resolve the conflicts first, then `git commit`, `git push` and then done.
