To populate these files on Windows:

 - Use a Windows 10 VM with Miniforge installed
 - Get the RMF package from conda-forge with
   `conda create --name=rmf17 python==3.14 rmf==1.7.2`
 - Activate with `conda activate rmf17`
 - Extract from `%CONDA_PREFIX%` the files
   `Library/bin/RMF.dll Lib/site-packages/_RMF*pyd Lib/site-packages/RMF*py`
 - Add any prerequisite DLLs (usually in `Library/bin`)
