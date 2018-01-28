This page describes the installation procedure of the ***axion_mag***.

### Prerequisite 
***axion_mag*** requires the following softwares/libraries:
* Intel fortran compiler
* Intel Math Kernel Library (MKL)
* MPI fortran compiler

In addition, FFTW is required for Fourier transformation. There are two options:
* Install the FFTW3 library from [www.fftw.org](http://www.fftw.org).
* (Recommended) Build the wrapper interface of FFTW3 in MKL. See [the webpage of Intel](https://software.intel.com/en-us/mkl-developer-reference-c-fftw3-interface-to-intel-math-kernel-library ).

### Edit the Makefile  
There are several macros that should be set appropriately:
* _DIM_  
The dimension of the simulation. In 3d simulation, _DIM=3_ should be used.
* _USETMP_  
If _USETMP=0_, at runtime code creates temporal output files with random names in the directory specified by the environmental variable $TMP. However, some clusters (including ctpu-crow) not accept $TMP. In that case, one needs to set _USETMP=1_, which will create the output files with an extension .tmp_. 
* _BUILD_  
This specifies the use of MPI. Only _BUILD ?= MPI_ is accepted.
* _F90C_, _MPIF90C_  
One need to specify the fortran and MPI fortran compilers (e.g. _F90C=ifort_ and _MPIF90C=mpiifort_).
* _FFTWL_  
Path for the FFTW3 libraries. If the MKL FFTW3 interface is available, _FFTWL= -L./fftw3x_cdft -lfftw3x_cdft_ilp64_ should work.
* _INCLUDE_  
You need to include the path to the FFTW3 header files. If the MKL FFTW interface is available, _INCLUDE= -I$(MKLROOT)/include/fftw_ works.

### Do make
> make clean  
> make  

This will create the executable file **axion_3d** in the parent directory of **src/**.