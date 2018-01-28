In this page, the relevant output files are described. Note that following description applies only for _DIM=3_.

# Rules of output filenames
Output filenames are in the following format:
> _rootdir/rootname\_key.txt_  
* _rootdir_, _rootname_: The keys specified in the parameter file **params.ini**. They are collectively represented by $$$ in the following.
* _key_: The subject of the output variables as listed below.

# $$$_constraint.txt   
The residue of the constraint equations **div E** and **div B** are output in this file. The filecontains four columns:
> tau R divE divB
where
* tau: conformal time **tau** in units of **axion_mass** times the scale factor at the critical time, **a_QCD** (See [Usage](https://github.com/toyokazu-sekiguchi/axion_mag/wiki/Usage) for the definition of **a_QCD** at the critical time)
* R: scale factor normalized to unity at the critical time.
* divE: divergence of the hidden electric field in units of **F_a^2 m_a a_QCD**
* divB: divergence of the hidden magnetic field in units of **F_a^2 m_a a_QCD**

# $$$_energy.txt  
Energy densities of simulated field are written in this file. The file contains eleven columns:
> tau R kin_0 pot_0 kin_tot grad_tot pot_tot E_x E_y E_z B_x B_y B_z B_x^EM B_y^EM B_z^EM
where
* tau: conformal time
* R: scale factor
* kin_0, pot_0: kinetic and potential energy densities of the axion zero mode  
* kin_tot, grad_tot, pot_tot: kinetic, gradient and potential energy densities of the axion field including both zero and nonzero modes  
* E_x, E_y, E_z: energy density of the hidden electric field  
* B_x, B_y, B_z: energy density of the hidden magnetic field
* B_x^SM, B_x^SM, B_x^SM: energy density of the SM magnetic field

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