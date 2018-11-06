### **Under Construction**

To-do:

Update description in defect relaxtions (inc. key words for charge corrections)

Link to docs for calculating defect formation energies

Link to CoFFEE and charged defect corrections notebook


# 1. Full relaxation of unit cell geometry
Relax the volume of your unit cell using the same functional and species defaults (e.g. 'tight') as you intend to use for your defect supercell. Add the following keywords to your control.in `relax_geometry bfgs 5.e-3` and `relax_unit_cell full`, but do also refer to the FHI-aims manual under 'Tag: relax_geometry'. Ensure that you use calculation settings (species defaults and kgrid density) for converged total energies.

# 2. Defect supercell construction
Use the relaxed unit cell from step 1 and [Transformer](https://github.com/JMSkelton/Transformer) libraries to generate the largest, most isotropic supercell you can from your unit cell. First install the Transformer library and then generate the perfect supercell (this is your reference that will later be used to compute defect formation energies). Transformer can then be used to generate all symmetry inequivalent antisites and vacancies. An ipython notebook workflow to do this is shown [here](https://github.com/skw32/FHI-aims_for_PV/blob/master/defects_workflow/defects_workflow_test.ipynb) and can be downloaded by putting the following into a terminal:

`curl -O https://raw.githubusercontent.com/skw32/FHI-aims_for_PV/master/defects_workflow/defects_workflow_test.ipynb` 

(if you do not have curl wget may be used similarly)

Note that the syntax of the functions in the Transformer library may have been updated since the above workflow was written. Unfortunately the above workflow doesn't currently include setting up interstitials. This will have to be done manually from visual inspection to find unique pores in the crystal structure or by using external tools if any are now available.

# 3. Relaxation of supercell geometries
Optimise the geometry of your defective supercells. First optimise with 'light' species defaults, then with 'tight' species defaults? Again this may have to first be done at the gamma point.
3. Optimise the geometry of this perfect supercell, with the volume fixed. For this omit this keyword from your control.in: `relax_unit_cell full`, but still use this keyword: `relax_geometry bfgs 5.e-3`. Note that as you increase the size of your system when constructing a supercell, your kgrid density scales inversely. For example, if you used a 4x4x4 kgrid for the unit cell, for a 2x2x2 supercell of this unit cell you can expect the same convergence for a 2x2x2 kgrid. Depending on the size of your system it may only be possible to perform the geometry relaxation at the gamma point (1x1x1 kgrid), but then you will want to perform a single calculation with a denser kgrid. For this, you also comment out the keyword `# relax_geometry bfgs 5.e-3`, and perform a single calculation using your optimised geometry.

>**Aside:** For running geometry relaxations of large structures (like defect supercells!) the following keywords for the FHI-aims control.in file may be useful (with thanks to Aron Walsh for advice here):<br>
>KS_method scalapack_fast <br>
>collect_eigenvectors .false. <br>
>use_local_index .true. <br>

**+ See Tong's docs and add keywords needed for charged defect corrections**

# 4. Compute defect formation energies

## 4a. Compute phase diagram to obtain chemical potential range for phase stability

## 4b. Neutral defects
Add eqn. for charge neutral defects 

## 4c. Calculate electronic and ionic dielectric constant
Needed for corrections to charged defects

## 4d. Charged defects
Link to CoFFEE and add download link for ipython notebook for CoFFEE icc (inc. automated setup of 'in' file?) and Tong's pa script