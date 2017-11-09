# Under construction
<a href="https://github.com/pylada/pylada-defects">pylada framework</a> + FHI-aims manual, S4.12: Formation energies of charged defects

Theory for finite size corrections is outlined <a href="http://iopscience.iop.org/article/10.1088/0965-0393/17/8/084002/meta">here</a>.

Methodology of the pylada framework is outlined <a href="https://arxiv.org/abs/1611.00825">here</a>.

* Potential alignment: shift of core states from pDOS plot?
* Image-charge correction: control.in key word `charge` for ionized defects, key word `DFPT dielectric` + pylada Ewald solver
* Band-filling correction for shallow defects: from calculated band structure?

>**Aside:** For running geometry relaxations of large structures (like defect supercells!) the following keywords for the FHI-aims control.in file may be useful (thanks to Aron Walsh for advice here):<br>
>KS_method scalapack_fast <br>
>collect_eigenvectors .false. <br>
>use_local_index .true. <br>

## Calculating dielectric constants
* `epsilon = epsilon_electronic + epsilon_ionic`
* Obtain epsilon_electronic using keyword `compute_dielectric` to calculate this using the RPA (check the FHI-aims manual)
* Obtain epsilon_dielectric using keyword `DFPT dielectric` (again check the FHI-aims manual)
* In the current version of FHI-aims (current date 23.10.17), the source code can be edited (as outlined below) to speed up calculations for `DFPT dielectric`, if this is the only parameter you wish to calculate. This will later be a flag option in the code. With thanks to Nathaniel Raimbault for advice here.

> DFPT_dielectric/cpscf_solver_dielectric.f90, and look for the following lines:<br>
> logical, parameter :: calculate_Born_effective_charges = .false.<br>
> logical, parameter :: test_Born_effective_charges_by_print_force = .false.<br>
> logical, parameter :: test_Born_effective_charges_at_every_coord = .false.<br>
