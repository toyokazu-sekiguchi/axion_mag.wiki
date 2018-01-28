In this page, the relevant output files are described. Note that following description applies only for _DIM=3_.

# Rules of file names
Output files names are in the following format:
> _rootdir/rootname\_key\_%%%.dat_  
* _rootdir_, _rootname_: The keys specified in the parameter file. They are collectively represented by $$$ in the following.
* _key_: The subject of the output variables as listed below.
* %%%: The index of the time slice. 


# $$$_string\_%%%.dat  
These files are created when _id_strings=T_ and _output_strings=T_ are used in the parameter file. They contain the following information associated with the string position identified in the simulation box:
* Position in the lattice units (_x_,_y_,_z_)
* Velocity (_v_x_,_v_y_,v_z_)
* Direction (_n_x_,_n_y_,n_z_)
* Goodness of fit in identification (_chi2_)
* Local string group ID (_ID_loc_)
* Global string group ID (_ID_glo_)

Each column of the file appears like
> _x_  _y_  _z_  _v_x_  _v_y_  _v_z_  _n_x_  _n_y_  _n_z_  _chi2_  _ID_loc_  _ID_glo_

Note that local and global IDs are available only when _grouping_strings=T_ is used in the parameter file.

# $$$_gravspec\_%%%.dat  
These files are created when _grav_spec=T_ is used in the parameter file. They contain the following information associated with the gravitational wave spectrum:
* Conformal time in $\tau_c$ (_t_) 
* Comoving momentum in $\tau_c^{-1}$ (_q_)
* Frequency at present in Hz (_f_)
* Power spectrum of gravitational waves (_Omega_GW_)
* Number of sampled Fourier modes in each momentum bin (_N_samples_)

Each column appears like
> _time_  _q_  _f_  _Omega_GW_  _N_samples_

# $$$\_mask\_%%%-@@@.dat  
These files are created when _spec_est=T_ is used in the parameter file. They contain the grids in the vicinity of the strings identified, which are masked in the calculation of the axion radiation spectrum. At this moment, output of different tasks are not combined and each of these are indicated by @@@.

# $$$\_covariance\_%%%.dat  
These files are created when _spec_est=T_ is used in the parameter file. They contain the covariance matrix between the momentum bins of the axion radiation spectrum. 

# $$$\_spectrum\_%%%.dat  
These files are created when _spec_est=T_ is used in the parameter file. They contain the following information of the axion radiation spectrum:
* Comoving momentum in $\tau_c^{-1}$ (_q_)  
* Energy spectrum of axion radiation reconstructed by the pseudo power spectrum estimator in $\tau_c^{-3}$ (_P_rec_)  
* Energy power spectrum with mask in $\tau_c^{-3}$ (_P_raw_)  
* Number of sampled Fourier modes in each momentum bin (_N_samples_)  

Each column of the files appears like
> _q_  _P_rec_  _P_raw_  _N_samples_