### **Under Construction, To-do:**

Link to docs/ papers for calculating defect formation energies (but just give eqns here)

Link to CoFFEE and charged defect corrections notebook


# 1. Full relaxation of unit cell geometry
Relax the volume of your unit cell using the same functional and species defaults (e.g. 'tight') as you intend to use for your defect supercell. Add the following keywords to your control.in `relax_geometry bfgs 5.e-3` and `relax_unit_cell full`, but do also refer to the FHI-aims manual under 'Tag: relax_geometry'. Ensure that you use calculation settings (species defaults and kgrid density) for converged total energies.

# 2. Defect supercell construction
There are a number of different possible ways to construct supercells and to then introduce point defects into that supercell. The latter can be done manually by visual inspection of the crystal structure, however, to create the full set of all symmetrically inequivalent defects for multicomponent semiconductors can be a very involved process. The workflow outlined below is still partially under construction and being tested, but allows for the construction of all symmetrically inequivalent defects and sets up calculation directories for relaxing the defect supercells with FHI-aims.

Use the relaxed unit cell from step 1 and [Transformer](https://github.com/JMSkelton/Transformer) libraries to generate the largest, most isotropic supercell you can from your unit cell. First install the Transformer library and then generate the perfect supercell (this is your reference that will later be used to compute defect formation energies). Transformer can then be used to generate all symmetry inequivalent antisites and vacancies. An ipython notebook workflow to do this is shown [here](https://github.com/skw32/FHI-aims_for_PV/blob/master/defects_workflow/defects_workflow_test.ipynb) and can be downloaded by putting the following into a terminal:

`curl -O https://github.com/skw32/FHI-aims_for_PV/blob/master/defects_workflow/GenerateDefectSupercells/defects_workflow_test.ipynb` 

(if you do not have curl wget may be used similarly)

Note that the syntax of the functions in the Transformer library may have been updated since the above workflow was written. Unfortunately the above workflow doesn't currently include setting up interstitials. This will have to be done manually from visual inspection to find unique pores in the crystal structure or by using external tools if any are now available.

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

## 4a. Compute phase diagram:
### To obtain chemical potential range for phase stability

## 4b. Neutral defects, dH_q=0
Add eqn. for charge neutral defects

## 4c. Calculate electronic and ionic dielectric constants:
### For corrections to charged supercells
Needed for corrections to charged defects

## 4d. Charged defects, dH_q
Link to [CoFFEE](https://www.sciencedirect.com/science/article/pii/S0010465518300158) and add download link for ipython notebook for CoFFEE charged defect processing with Tong's pa script.

A workflow to aid in processing a large set of defects is currently under construction and can be found [here](https://github.com/skw32/FHI-aims_for_PV/tree/master/defects_workflow/ChargedDefectCorrections/NotebookScripter) or downloaded using:

`curl -O https://github.com/skw32/FHI-aims_for_PV/blob/master/defects_workflow/ChargedDefectCorrections/NotebookScripter/DefectCorrectionsNotebook.ipynb`