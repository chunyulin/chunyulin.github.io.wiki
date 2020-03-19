#  Intro
* DFT(Hohenberg-Kohn them): ground state structure and unique E0 in terms of n(r), instead of n(r1,r2,...rn)

# Cheat sheet
* ISTART: 0-new 1-continuation
* NSW/NELM: # steps of ion and electron.
* EDIFFG/EDIFFG: convergent tolerence of ion/electron run. Set to 0 to fail back to NSW/NELM
* PREC
* LCHARG/LWAVE: Read CHGCAR/WAVECAR
* ISMEAR/SIGMA: Smearing width in eV
* ENCUT: cutoff energy for the planewave basis set in eV.

* NPAR: sqrt(number of cores)
* NSIM: for RMM-DIIS algorithm (IALGO=48) working in blocked mode.
* LPLANE: data distribution in real space done plane-wise (F for fast network)
* LSCALU: ScalaPack



# Calculations
* Binding energy
* Struc opt
* self-consistent field method (SCF)
* Final DoS/band electronic properties
* Level of appro: GenGradA with PBE functional
* DFT-D3 (BJ correction for dispersion interaction.
* Ele structure by PAW formulism with cutoff 400eV 
* For (Climbing-Image-)NEB, BFGS (quasi-Newton) algorithm is an iterative method for solving unconstrained nonlinear optimization problems.

# Misc
* Classical review on the iterative method / pseodu ppotential of DFT: https://doi.org/10.1103/RevModPhys.64.1045
* See VASP wiki
* In "Generalized Neural-Network Representation of High-Dimensional Potential-Energy Surfaces" (PRL98, 146401(2007)), ETH group propose DFT-based PES approximator. The idea is to first transform the atom coor to the symmetric form, each of which then fed into subnet where the energy contribution can be calculated. 
In "Learning Free Energy Landscapes Using ANN (1708.09757)"

