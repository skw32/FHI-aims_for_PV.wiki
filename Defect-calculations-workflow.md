# Introduction (under construction)
A brief overview of some components of the workflow for performing defect calculations with the supercell method with periodic DFT with the FHI-aims software package.

# 1. Full relaxation of unit cell geometry
Relax the volume of your unit cell using the same functional and species defaults (e.g. 'tight') as you intend to use for your defect supercell. Add the following keywords to your control.in `relax_geometry bfgs 5.e-3` and `relax_unit_cell full`, but do also refer to the FHI-aims manual under 'Tag: relax_geometry'. Ensure that you use calculation settings (species defaults and kgrid density) for converged total energies.

# 2. Defect supercell construction
There are a number of different possible ways to construct supercells and to then introduce point defects into that supercell. The latter can be done manually by visual inspection of the crystal structure, however, to create the full set of all symmetrically inequivalent defects for multicomponent semiconductors can be a very involved process. Some defect calculation software packages may make use of symmetry for constructing defect supercells, for example check: pylada-defects, pyCDT.


# 3. Relaxation of supercell geometries
Using the geometry files outputted from Transformer, optimise the geometry of the perfect supercell and all defect supercells in all possible charge states with the **volume fixed** (this setting is more relevant when trying to simulate defects in the dilute limit). For this omit this keyword from your control.in: `relax_unit_cell full`, but still use this keyword: `relax_geometry bfgs 5.e-3`. It is often a good idea to 'pre-relax' with light species defaults and to then use the final relaxed structure from light settings to relax again with tight species defaults. The intention here is to reduce the total number of geometry steps needed when running with the tight settings as these are more computationally demanding.

Note that as you increase the size of your system when constructing a supercell, your kgrid density scales inversely. For example, if you used a 4x4x4 kgrid for the unit cell, for a 2x2x2 supercell of this unit cell you can expect the same convergence for a 2x2x2 kgrid. Depending on the size of your system it may only be possible to perform the geometry relaxation at the gamma point (1x1x1 kgrid), but then you will want to perform a single calculation with a denser kgrid. For this, you also comment out the keyword `# relax_geometry bfgs 5.e-3`, and perform a single calculation using your optimised geometry.

For the final one-shots on your relaxed structure, you will also want to include the following keywords to generate outputs that can be used later for performing corrections to charged supercells:
`output on-site esp` and `output realspace esp 100 100 100`.

>**Aside:** For running geometry relaxations of large structures (like defect supercells!) the following keywords for the FHI-aims control.in file may be useful (with thanks to Aron Walsh for advice here):<br>
>KS_method scalapack_fast <br>
>collect_eigenvectors .false. <br>
>use_local_index .true. <br>

# 4. Compute defect formation energies
The equations to compute the formation energies of charged an neutral defects are shown in 4b and 4d. However, additional terms are needed to compute these values. Instructions for how these can be calculated are given in 4a and 4c.

**TODO: add keywords for control.in to output potentials for needed for charged defect correction schemes**

## 4a. Compute phase diagram:
### To obtain chemical potential range for phase stability

## 4b. Neutral defects, dH_q=0
Add eqn. for charge neutral defects

## 4c. Calculate electronic and ionic dielectric constants:
### For corrections to charged supercells
Needed for corrections to charged defects

## 4d. Charged defects, dH_q
For a workflow to aid in the post-processing of charged defects, see here: https://github.com/skw32/DefectCorrectionsNotebook