In this page, the relevant output files are described. Note that following description applies only for _DIM=3_.

# Rules of output filenames
Output filenames are in the following format:
> _rootdir/rootname\_key.txt_  
* _rootdir_, _rootname_: The keys specified in the parameter file **params.ini**. They are collectively represented by $$$ in the following.
* _key_: The subject of the output variables as listed below.

# $$$_constraint.txt   
The residue of the constraint equations **div E** and **div B** are written in this file. The filecontains four columns:
> tau R divE divB  

where
* tau: conformal time **tau** in units of **axion_mass** times the scale factor at the critical time, **a_QCD** (See [Usage](https://github.com/toyokazu-sekiguchi/axion_mag/wiki/Usage) for the definition of **a_QCD** at the critical time)
* R: scale factor normalized to unity at the critical time.
* divE: divergence of the hidden electric field.
* divB: divergence of the hidden magnetic field.

**divE** and **divB** are in units of $F_a^2 m_a^2 a_QCD^2$.

# $$$_energy.txt  
Energy densities of simulated field are written in this file. The file contains sixteen columns:
> tau R kin_0 pot_0 kin_tot grad_tot pot_tot E_x E_y E_z B_x B_y B_z B_x^EM B_y^EM B_z^EM  

where
* tau: conformal time
* R: scale factor
* kin_0, pot_0: kinetic and potential energy densities of the axion zero mode  
* kin_tot, grad_tot, pot_tot: kinetic, gradient and potential energy densities of the axion field including both zero and nonzero modes  
* E_x, E_y, E_z: energy density of the hidden electric field  
* B_x, B_y, B_z: energy density of the hidden magnetic field
* B_x^SM, B_x^SM, B_x^SM: energy density of the SM magnetic field  
All the energy densities are in units of $F_a^2 m_a^2 a_QCD^2$.

# $$$\_momentum.txt  
Relevant comoving momenta related to tachyonic instabilities are rewritten in this file. The file contains:
> tau R k_low k_high k_kin_0 k_pot_0 k_kin_tot k_grad_tot k_pot_tot
where
* tau: conformal time
* R: scale factor
* k_low, k_high: lowest and highest momenta of the simulation grids. They are determined by the box size and the lattice spacing, respectively.
* k_kin_0, k_pot_0: $dphi^{0}/dt/F_a$ and $a m_a phi^{0}/F_a$ where $\phi^{0}$ is the axion zero mode.
* k_kin_tot, k_grad_tot, k_pot_tot: average of $dphi/dt/F_a$ and $grad phi/F_a$ $a m_a phi/F_a$.

momentum is in units of $a_QCD*m_a$.

# $$$\_spectrum.txt   
Energy spectra of axion and gauge fields are written in this file. Between the time slices, there are two blank lines are inserted. The file contains fifteen columns:
> tau R k kin grad_pot E_x E_y E_z B_x B_y B_z B_x^SM B_y^SM B_z^SM num_k

where
* tau: conformal time
* R: scale factor
* k: wave number in units of $a_QCD*m_a$.
* kin: kinetic energy of axion
* grad_pot: sum of gradient and potential energies of axion
* E_x, E_y, E_z: electric energy of the hidden photon
* B_x, B_y, B_z: magnetic energy of the hidden photon
* B_x^SM, B_y^SM, B_z^SM: magnetic energy of the SM photon
* num_k: number of k modes in the bin

Energy densities are in units of $F_a^2*m_a^2$.


# $$$\_number.txt   
Number (and energy) densities of axion and gauge fields are written in this file. They are computed by integrating the energy spectra written in **$$$_spectrum.txt**. The file contains twelve columns:
> tau R num_kin ene_kin num_grad_pot kin_grad_pot num_E ene_E num_B ene_B num_B^SM ene_B^SM

where
* tau: conformal time
* R: scale factor
* num_kin, ene_kin: number and energy densities computed from the axion kinetic energy spectrum
* num_grad_pot, ene_grad_pot: number and energy densities computed from the sum of axion gradient and potential energy spectra
* num_E, ene_E: number and energy densities computed from the electric energy spectrum of the hidden photon
* num_B, ene_B: number and energy densities computed from the magnetic energy spectrum of the hidden photon
* num_E, ene_E: number and energy densities computed from the magnetic energy spectrum of the SM photon

Number and energy densities are in units of $F_a^2*m_a$ and $F_a^2*m_a^2$, respectively.