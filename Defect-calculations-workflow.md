# Under construction

# Geometry relaxation procedure

1. Relax the volume of your unit cell using the same functional and species defaults (e.g. 'tight') as you intend to use for your defect supercell. Add the following keywords to your control.in `relax_geometry bfgs 5.e-3` and `relax_unit_cell full`, but do also refer to the FHI-aims manual under 'Tag: relax_geometry'. Ensure that you use calculation settings (species defaults and kgrid density) for converged total energies.

2. Construct a supercell from this unit cell. This can be performed using Transformer (see script below, example usage would be: `python Transformer_supercell.py -i geometry.in -f aims -x 2 -y 2 -z 2`, which takes 'geometry.in' as the input file, the format being for FHI-aims and here you produce a 2x2x2 simple cubic supercell of this input structure) or <a href="https://wiki.fysik.dtu.dk/ase/tutorials/defects/defects.html">ase libraries</a>. Aim for the largest and most isotropic (most similar size for all three lattice vectors) supercell that is computationally feasible.

** Currently testing script **
```python
# For command line arguments
from optparse import OptionParser

# Routines from Transformer
from Transformer.IO.AIMS import ReadAIMSGeometryFile;
from Transformer.IO.VASP import ReadPOSCARFile;
from Transformer.Framework.BatchIO import ExportResultSet;
from Transformer.Framework.Core import AtomicSubstitutions;
from Transformer.Constants import AtomicNumberToSymbol;

parser = OptionParser()
parser.add_option("-i",
                  action="store", type="string", dest="input_file", default="geometry.in",
                  help="The filename for the unit cell geometry file. Default is geometry.in.")
parser.add_option("-f",
                  action="store", type="string", dest="format", default="aims",
                  help="Set the format of geometry files to either vasp or aims. Default is aims.")
parser.add_option("-x",
                  action="store", type="int", dest="x_dim", default=1,
                  help="x-dimension of supercell you wish to generate. Default set to 1.")
parser.add_option("-y",
                  action="store", type="int", dest="y_dim", default=1,
                  help="y-dimension of supercell you wish to generate. Default set to 1.")
parser.add_option("-z",
                  action="store", type="int", dest="z_dim", default=1,
                  help="z dimension of supercell you wish to generate. Default set to 1.")
(options, args) = parser.parse_args()

# Reading in command line inputs
geom_file = options.input_file
geom_format = options.format
xdim = options.x_dim
ydim = options.y_dim
zdim = options.z_dim

if (geom_format == "aims"):
  structure = ReadAIMSGeometryFile(geom_file);
else:
  structure = ReadPOSCARFile(geom_file);

supercell = structure.GetSupercell((xdim, ydim, zdim));
if (geom_format == "aims"):
  supercell_file = "supercell_geometry.in";
else:
  supercell_file = "supercell_POSCAR";
WriteStructure(supercell, supercell_file, fileFormat = geom_format, atomicSymbolLookupTable = None);

```

3. Optimise the geometry of this perfect supercell, with the volume fixed. For this omit this keyword from your control.in: `relax_unit_cell full`, but still use this keyword: `relax_geometry bfgs 5.e-3`. Note that as you increase the size of your system when constructing a supercell, your kgrid density scales inversely. For example, if you used a 4x4x4 kgrid for the unit cell, for a 2x2x2 supercell of this unit cell you can expect the same convergence for a 2x2x2 kgrid. Depending on the size of your system it may only be possible to perform the geometry relaxation at the gamma point (1x1x1 kgrid), but then you will want to perform a single calculation with a denser kgrid. For this, you also comment out the keyword `# relax_geometry bfgs 5.e-3`, and perform a single calculation using your optimised geometry.

>**Aside:** For running geometry relaxations of large structures (like defect supercells!) the following keywords for the FHI-aims control.in file may be useful (with thanks to Aron Walsh for advice here):<br>
>KS_method scalapack_fast <br>
>collect_eigenvectors .false. <br>
>use_local_index .true. <br>

4. Generate defects using your optimised perfect supercell using Transformer, as outlined <a href="https://github.com/skw32/FHI-aims_for_PV/wiki/Generating-defect-supercells-with-Transformer">here</a>.

5. Optimise the geometry of your defective supercells. First optimise with 'light' species defaults, then with 'tight' species defaults? Again this may have to first be done at the gamma point.

6. Perform a single calculation (`#relax_geometry bfgs 5.e-3` and `#relax_unit_cell full` commented out) with the denser kgrid (and maybe +SOC?), also add keywords to output the DOS, pDOS and to perform a Mulliken analysis: `output dos -18.  5.  3000  0.1`, `output species_proj_dos -18 5 3000 0.1` and `output mulliken`. This will be used when performing finite-size corrections for the supercells. Do this for all optimised defect supercells and the perfect supercell.

7. Apply finite-size corrections, as outlined below.

# Finite-size corrections for charged defect supercells

## Image-charge corrections
Should be performed first?

Charge of defect in dielectric continuum. Use calculated dielectric constant and Ewald solver (in-built in aims?)

### Calculating dielectric constants
* `epsilon = epsilon_electronic + epsilon_ionic`
* Obtain epsilon_electronic using keyword `compute_dielectric` to calculate this using the RPA (check the FHI-aims manual)
* Obtain epsilon_dielectric using keyword `DFPT dielectric` (again check the FHI-aims manual)


## Potential alignment
For this we use the Mulliken analysis we outputted at the end of our geometry relaxation procedure. 

Python script for extracting core states of specific species, taking the difference between perfect and defect supercells, then averaging over the differences.

Car will need to be taken to ensure same atoms are compared when some site indices will be changed when generating defects - will need to track this with Transformer.


***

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
