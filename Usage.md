This page briefly describe the usage procedure of the code.

### Create a symbolic link to the storage disk  
The code may create snapshot files for restart runs. The files can be even larger than hundred GB, which should not be located in the home directory. Therefore, before running the code, it is recommended to 1) first create a output directory in the storage disk of the system; 2) then create the symbolic link to that directory in the working directory (i.e. directory where **axion_mag** is installed).

### Edit the parameter files
The parameter file (default:_test/test.ini_) specifies the variety of parameters for the simulation. The role of the keys inside are as follows:
  * _rootdir_: Directory where all the output files are written.
  * _rootname_: Rootname for the simulation run.
  * _tmpdir_: Directory where snapshot files are written. Leave it blank since this has only obsolete functionality.
  * _ss_: Seed for the random number generation used only for thermal initial condition. If blank, seed is set by the system clock. Leave it blank if not in need.  
  * _ngrid_: The number of grids in each locus. On ctpu-crow, the maximum is probably 128.
  * _n_chk_: The number of time slices when output (e.g. energy density) is written.
  * _num_bin_: The number of bins in the spectrum. If this is too large, the number of k modes par bin in the spectrum estimation becomes zero, and the program fails.
  * _dry_run_: If _dry_run_=T_, the code quits before entering the simulation part. This is useful to validate the parameters. For normal run, use _dry_run_=F_.
  * _FAxion_: The decay constant of the axion in GeV.
  * _alpha_: The dimensionless constant in the anomalous coupling of the axion with the hidden photons.
  * _gstar_: The effective degrees of freedom in the radiation background. We assume radiation dominated Universe.
  * _mass_: The mass of axion in GeV.
  * _temp_: This specifies the critical temperature in GeV that determines the normalization of the scale factor. In other words, **a_QCD** is set to the scale factor at this temperature. If 0, **a_QCD** is set automatically so that critical time is take to be the time of $3H=m_a$. Just leave it 0 if not in need.
  * _slope_: The temperature dependence of the mass above the critical temperature. Leave it 0 if not in need.
  * _switchoff_expansion_: If this is **T**, cosmic expansion is switched off. Leave it **F** if not in need.
  * _ThetaStart_: The initial misalignment angle of the axion.
  * _RStart_: The scale factor R at the start of the simulation.
  * _REnd_: The scale factor R at the end of the simulation.
  * _eps_dtau_: The ratio of the time step in units of lattice spacing divided by 2pi. This should be sufficiently small; otherwize fields blows up and simulation fails due to the numerical instability. Typically 1e-3, but can be even smaller.
 * _boxsize_: The ratio of size of the comoving simulation box to the conformal time at the critical time. 

### Sample of the parameter file
> rootdir = test/  
> rootname = test16  
> tmpdir =   
>   
> ss =   
>   
> ngrid = 16  
> n_chk = 20000  
> num_bin = 5  
>   
> dry_run = F  
>   
> FAxion = 2e17  
> alpha = 100  
> gstar = 3.5  
> mass = 1.e-30  
> temp = 0  
> slope = 0  
>   
> switchoff_expansion = F  
>   
> ThetaStart = 1.04707  
> RStart = 0.1  
> REnd = 40  
> eps_dtau = 5e-3  
> boxsize = 5e-1  


### Execute  
Basic usage is as follows:
> ./axion_3d_leapfrog test/test.ini -b _MEMORY_ -t _TIME_ -n _IDX_  

In addition to the parameter file, three keys are specified:
* -b _MEMORY_: The available memory per task.  
* -t _TIME_: The available wall time for single run.  
* -n _IDX_: The suffix (optional; useful for multiple realizations).  

### Batch job script  
For computer clusters where the Sun Grid Engine is available (e.g. ctpu-crow), a typical batch script for job submission is as follows:
>#!/bin/bash  
>#$ -S /bin/bash  
>#$ -N test 
>#$ -cwd  
>#$ -o /home/USER/axion_mag/test/test.out  
>#$ -e /home/USER/axion_mag/test/test.err  
>#$ -l h_vmem=32.0G  
>#$ -V  
>#$ -pe mpich 240  
>#$ -q all.q@compute-*  
>  
>cd /home/USER/axion_mag   
>mpirun -n 240 -ppn 24 ./axion_3d_leapfrog test/test.ini -t 1. -b 32.  

NB: _USER_ is the user name of you.  

The job will use 240 cores which are distributed over 10 nodes.