Here is a brief description of the source files.

### inifile.f90
This modules contains mainly subroutines used in reading the parameter file. This is diverted from the publicly available code **[CAMB](http://camb.info )**, as it is declared as in the public domain.

### utils.f90
This module contains global parameters subroutines controlling MPI tasks.

### subroutines.f90
This contains parameters and subroutines related to 
1. Matrix inversion
2. Random number generator.

### potential.f90
This module contains parameters/functions/subroutines associated to the axion-hidden photon model as well as cosmological ones. Some relevant model parameters are read from the parameter file **params.ini** and can be specified at runtime. However, one may need to change the hardcoded parameters/functions/subroutines in this module when one wants to change physical/cosmological models fundamentally.

### settings.f90  
This module contains the most of relevant global variables quoted in the other modules. In addition, it contains subroutines for the following processes:
* Reading the parameter file and initializing the simulation
* Validation of the parameters
* Finalization of the simulation

### initial.f90  
This module contains subroutines for following functions
* Allocation and deallocation of the allocatable array ***data*** that stores the field value of the PQ scalar
* Generation of initial configuration with two options: 
 1. loop configuration based on the scheduled Jacobi over-relaxation method (see for refs http://www.sciencedirect.com/science/article/pii/S0021999114004173 and http://www.sciencedirect.com/science/article/pii/S002199911630198X)
 2. thermal distribution at the PQ phase transition with random gaussian realization in the Fourier space.

### evolve.f90  
This module contains subroutines for time-evolution of the PQ scalar field. They perform
* Evolving the scalar fields based on the leap-frog method 
* Calling the subroutines performing the spectrum estimation and string/wall identification
* Reading/writing the snapshot files for restarting.

### defect\_3d.f90 
This module contains subroutines for the string/wall identification in 3-dim simulations. They perform
* Initialization and finalization for the identification process
* Finding strings/walls
* Position and velocity identification of strings/walls
* Grouping of strings/walls
* Outputting the identified string/wall positions, velocity etc.
* Outputting masked grids (used in spectrum.f90).


### defect\_2d.f90 
defect\_2d.f90 is the correspondence to defect\_3d.f90 in 2-dim simulations. Grouping of strings/walls is not supported yet. 

### spectrum.f90
This module contains subroutines for the estimation of the energy spectrum of axion radiation. They perform  
* Preprocessing for the pseudo power spectrum estimation (e.g. making the look-up table for the kernel used in the mask deconvolution)
* Reading masked grids from $$$_mask_%%%-@@@.dat created in defect\_3d.f90
* Estimating the energy spectrum using the pseudo power spectrum estimator
* Outputting.

### grav_waves.f90
This module contains subroutines used in calculation of the gravitational wave spectrum.


### main.f90  
This contains only the main program.

 