This page briefly describe the usage procedure of the code.

### Create a symbolic link to the storage disk  
The code may create snapshot files for restart runs. The files can be even larger than hundred GB, which should not be located in the home directory. Therefore, before running the code, it is recommended to 1) first create a output directory in the storage disk of the system; 2) then create the symbolic link to that directory in the working directory (i.e. directory where **axion_grav** is installed).

### Edit the parameter files
The parameter file (default:_test/test.ini_) specifies the variety of parameters for the simulation. The role of the keys inside are as follows:
  * _rootdir_: Directory where all the output files are written.
  * _rootname_: Rootname for the simulation run.
  * _tmpdir_: Directory where snapshot files are written. Leave it blank since this has only obsolete functionality.
  * _ss_: Seed for the random number generation used only for thermal initial condition. If blank, seed is set by the system clock. Leave it blank for loop configuration.  
  * _ngrid_: The number of grids in each locus. On ctpu-crow, the maximum is 512.
  * _n_chk_: The number of time slices for snapshot.
  * _n_id_: The number of time slices with identification of the defects. _n_id_ should not be larger than _n_chk_.
  * _n_mod_eps_: The modulo of time slices with spectral calculation in the those with the defects identification. The number of spectral calculation is given by _n_id_/_n_mod_eps_.  
  * _degrade_spec_: The degradation number of the resolution adopted in the calculation of gravitational waves. Use _degrade_spec_=0_ for no degradation.  
  * _num_bin_: The number of bins in the spectrum.
  * _dry_run_: If _dry_run_=T_, the code quits before entering the simulation part. This is useful to validate the parameters. For normal run, use _dry_run_=F_.
  * _initial_loop_: If _initial_loop=T_, a single-loop configuration is adopted. If _initial_loop=F_, thermal initial condition at the PQ phase transition is adopted.
  * _loop_radius_: The ratio of the loop radius to the simulation box. This should be smaller than 0.5.
  * _loop_velocity_: The initial rotational velocity of the loop in units of the speed of light.
  * _loop_velocity_in_: The initial inward velocity of the loop in units of the speed of light.
  * _id_strings_: If _id_strings=T_, string positions are identified in the simulation box.
  * _group_strings_: If _group_string=T_, string positions are grouped based on the friends-of-friends algorithm. Set it to _F_ for the loop configuration.
 * _out_strings_: If _T_, the code outputs identified string positions.
 * _id_walls_: If _id_walls=T_, wall positions are identified. It's still buggy and set it to _F_.
 * _group_walls_: If _group_string=T_, wall positions are grouped. Set it to _F_ for the loop configuration.
 * _out_walls_: If _T_, the code outputs identified wall positions. Set it to _F_.
 * _grav_spec_: If _grav_spec=T_, the gravitational wave spectrum is calculated.
 * _spec_est_: If _spec_est=T_, axion radiation spectrum is calculated. (This may be buggy for the loop config.)
 * _sigma_: The ratio of Peccei-Quinn energy scale to the reduced Planck mass. This determines the string tension.
 * _lambda_: The quartic self-coupling of the PQ scalar. 
 * _g_rel_: The relativistic degrees of freedom. This affects the Hubble expansion rate.
 * _kappa_: The ratio of QCD scale to the PQ scale. This determines the wall tension.
 * _tau_ini_: The initial conformal time in units of the conformal Hubble time at the PQ Phase transition.
 * _tau_fin_: The final conformal time in units of the conformal Hubble time at the PQ Phase transition.
 * _eps_dtau_: The ratio of the time step in units of lattice spacing divided by 2pi. This should be less than 1 to satisfy the CFL condition for the numerical stability.
 * _boxsize_: The ratio of size of the comoving simulation box to the conformal time at the final time. This should be larger than the half of _tau_fin-tau_ini_ in order to avoid unphysical boundary effects.

For the loop configuration, an example is as follows: 
>rootdir = test/  
>rootname = test512  
>tmpdir =   
>ss =   
>  
>ngrid = 512  
>n_chk = 100  
>n_id = 100  
>n_mod_eps = 5  
>degrade_spec=0  
>num_bin = 50  
>  
>dry_run = F  
>  
>initial_loop = T  
>loop_radius = .25  
>loop_velocity = .0  
>loop_velocity_in = .0  
>  
>id_strings = T  
>group_strings = F  
>out_strings = T  
>id_walls = F  
>group_walls = F  
>out_walls = F  
>spec_est = T  
>grav_spec = T  
>  
>sigma = .005  
>lambda = 0.08  
>g_rel = 1000.  
>kappa = .5  
>  
>tau_ini = 10.  
>tau_fin = 10.025  
>eps_dtau = .75  
>boxsize = .025  

### Execute  
Basic usage is as follows:
> ./axion_3d test/test.ini -b _MEMORY_ -t _TIME_ -n _IDX_  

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
>#$ -o /home/USER/axion_grav/test/test.out  
>#$ -e /home/USER/axion_grav/test/test.err  
>#$ -l h_vmem=32.0G  
>#$ -V  
>#$ -pe mpich 240  
>#$ -q all.q@compute-*  
>  
>cd /home/USER/axion_grav  
>mpirun -n 240 -ppn 24 ./axion_3d test/test.ini -t 1. -b 32.  

The job will use 240 cores which are distributed over 10 nodes.