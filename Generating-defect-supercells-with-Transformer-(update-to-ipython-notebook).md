**Under construction:** ipython notebook for defect calculation setup (See: https://github.com/skw32/FHI-aims_for_PV/tree/master/defects_workflow)

***

**UPDATE:** Consider adding 3rd step to distort structure slightly around defect site to prevent defect structure being constrained to higher-symmetry than true ground state?? - ase 'rattle'?

***


This is a guide for generating geometry files for point defect calculations using the supercell method. This guide involves using a python script for a defect supercell generation workflow that makes use of [Transformer](https://github.com/JMSkelton/Transformer) libraries written by J. M. Skelton.

The libraries are used the identify all symmetry-inequivalent point defects of a particular type within a supercell. For example, in Cu2ZnSnS4 (CZTS) there are two crystallographically distinct Cu sites within the primitive unit cell. Therefore, an antisite on a Cu site would have two unique locations where you could replace a Cu ion. 

**Currently, this setup may only be used to set up supercells for vacancies and antisites (i.e. just not interstitials currently).**

>**Aside:** For running geometry relaxations of large structures (like defect supercells!) the following keywords for the FHI-aims control.in file may be useful (with thanks to Aron Walsh for advice here):<br>
>KS_method scalapack_fast <br>
>collect_eigenvectors .false. <br>
>use_local_index .true. <br>

# Getting Started
To use this setup, you just need to install the Transformer libraries, as explained [here](https://github.com/JMSkelton/Transformer) (NumPy and spglib libraries are also needed) and then use the python script described in the next section. To see a progress bar during calculations install the tqdm module using `sudo pip install tqdm`. Also, make sure you have the most up to date version of numpy, if not, use `sudo pip install --upgrade numpy`.

Note that you may also get an error message if you don't have an icc compiler, but this isn't necessary for Transformer. Any uses of Cython (C) extensions can fall back on NumPy routines, the former is more important for speed up very large systems and larger numbers of defects than point defects.

# Using the python script workflow

## Step 1: Check the structure
This first step allows you to check that spglib (libraries used by Transformer) recognises the correct space group for your input structure. Transformer recognises inequivalent defects based on the symmetry of the crystal structure, so if you have a relaxed input geometry, it is important that Transformer still picks up the correct space group for the structure. It may be necessary to adjust the tolerance until the correct space group has been identified. If the tolerance needed to recognise the correct symmetry is less than the default of this script (1.0e-5), then this must be added as a command line option when running the script in step 2.

This first script also outputs the number of inequivalent species of each kind identified by Transformer with the selected tolerance. This is useful to know for step 2 since, for example, the number of unique sites of Cu would tell us how many something-on-Cu antisite defects or Cu vacancies to expect for the structure. An example of running the script is given below.

`python3 check_structure.py -i CZTS.in -s 82 -f aims -t 5.0e-5`

The output will check the space group against the number you enter as a command line option and then print the number of each symmetry equivalent instance of each species, where the degeneracy is given in brackets.

### check_structure.py
```python
### User inputs
# -i specifies name of geometry file of unit cell, default is geometry.in
# -f sets format as vasp or FHI-aims, options are vasp or aims, default is aims
# -s sets expected space group of input unit cell (number) so we can check that spglib recognises the correct symmetry for the input file (if left blank the script doesn't check the symmetry with spglib)
# -t sets the tolerance for recognising the symmetry of the structure, default is 1.0e-5

# ----------------------------------------------------------------------------------------------------------
# Imports
# ----------------------------------------------------------------------------------------------------------

# For command line arguments
from optparse import OptionParser

# Routines from Transformer
from Transformer.IO.AIMS import ReadAIMSGeometryFile;
from Transformer.IO.VASP import ReadPOSCARFile;
from Transformer.Framework.BatchIO import ExportResultSet;
from Transformer.Framework.Core import AtomicSubstitutions;
from Transformer.Constants import AtomicNumberToSymbol;

# ----------------------------------------------------------------------------------------------------------
# Read in and store user command line options
# ----------------------------------------------------------------------------------------------------------

parser = OptionParser()
parser.add_option("-i",
                  action="store", type="string", dest="input_file", default="geometry.in",
                  help="The filename for the unit cell geometry file. Default is geometry.in.")
parser.add_option("-f",
                  action="store", type="string", dest="format", default="aims",
                  help="Set the format of geometry files to either vasp or aims. Default is aims.")
parser.add_option("-s",
                  action="store", type="int", dest="input_spacegroup", default=1000,
                  help="The spacegroup number of the input crystal structure if you wish to check that spglib")
parser.add_option("-t",
                  action="store", type="float", dest="symm_tolerance", default=1.0e-5,
                  help="The tolerance for recognising the symmetry of the crystal structure.")
(options, args) = parser.parse_args()

# Reading in command line inputs
geom_file = options.input_file
geom_format = options.format
spacegroup = options.input_spacegroup
tolerance = options.symm_tolerance

# ----------------------------------------------------------------------------------------------------------
# Read input geometry file and check symmetry of input file is recognised by spglib
# ----------------------------------------------------------------------------------------------------------

if (geom_format == "aims"):
  structure = ReadAIMSGeometryFile(geom_file);
else:
  structure = ReadPOSCARFile(geom_file);

sgNumber, sgString = structure.GetSpacegroup(tolerance = tolerance);

print("");

# If spacegroup is not default value of 1000, assume user wishes to check the symmetry for the spacegroup they entered
if (spacegroup != 1000):
  if (sgNumber != spacegroup):
    print("Outcome of your symmetry check...");
    print("Oh dear, spglib has recognised {0} as the spacegroup of your input structure, but you entered {1}. Maybe you should double check your structure? Or try reducing the tolerance a little using '-t'. Maybe 5.0e-5?".format(sgNumber, spacegroup));
  else:
    print("Outcome of your symmetry check...");
    print("Good news, spglib has recognised your input structure spacegroup as {0}, you're good to go!".format(spacegroup));

# ----------------------------------------------------------------------------------------------------------
# Outputting number of inequivalent sites for each species
# ----------------------------------------------------------------------------------------------------------

print("");

indices, counts = structure.GetUniqueAtomIndices(tolerance);
atomTypeNumbers = structure.GetAtomTypeNumbers();

print("Unique atoms (site degeneracy):");

for index, count in zip(indices, counts):
    print("{0: >2} ({1: >2})".format(AtomicNumberToSymbol(atomTypeNumbers[index]), count));
```


## Step 2: Generate those defects!
Below is a python script workflow for generating defect supercells using symmetry. The script makes use of different command line arguments as options for the user, each of which are explained towards the top of the script. There are also some default values set so that you do not have to enter the information every time you run the script. You can change these to suit your needs (and save yourself some typing!).

Transformer can be used to generate a supercell from a unit cell, to set the dimensions use the -x, -y, -z flags. The default, however, is set to a 1x1x1 supercell, i.e. not generating a supercell from the input at all. Transformer can also be used to generate defect supercell structures from geometry files in the format of vasp or FHI-aims, this can be set by the flag '-f. 

An example of running the below python script would be:

`python3 generate_defects.py -i CZTS.in -f aims -x 2 -y 2 -z 2 -a As -b Cu`

This would firstly generate a 2x2x2 supercell of the input file and then all symmetry inequivalent As-on-Cu antisites in the CZTS supercell. But note that some of the flags in this example were actually not necessary given the default settings currently in the python script below. This may save you some typing if you're generating a lot of structures!

### generate_defects.py
```python
# A workflow for setting up supercell geometry files for defect calculations with either vasp or FHI-aims (currently only for vacancies or antisites)
# Transformer libraries by J. M. Skelton
# Workflow python script by S. K. Wallace

### User inputs:
# -i specifies name of geometry file of unit cell, default is geometry.in
# -f sets format as vasp or FHI-aims, options are vasp or aims, default is aims
# -t sets the tolerance for recognising the symmetry of the structure, default is 1.0e-5 (same as in step 1)
# -x, y, z sets desired supercell dimensions, if not specified default is set to 1x1x1
# -v specifies type of vacancy the user wishes to generate, e.g. '-v S' would be sulfur vacancies
# -a specifies the species to place into the lattice as an antisite
# -b specifies the species to be replaced in the lattice when forming an antisite defect, e.g. '-a Cu -b Zn' would create Cu-on-Zn antisites

### Outputs:
# The code will produce a directory containing either your vacancy or antisite defects, in a tar format, with sub directories for structures with different space groups
# The first tar file (the one containing 'DefectType_001_...' is always the perfect supercell, then each subsequent are all possible defective supercells for each new lower symmetry space group
# The space group of the supercell is contained in the files in each directory, i.e. 'FormulaOfSupercell_SG_SpaceGroupNumber_...'

# ----------------------------------------------------------------------------------------------------------
# Imports
# ----------------------------------------------------------------------------------------------------------

# For command line arguments
from optparse import OptionParser

# Routines from Transformer
from Transformer.IO.AIMS import ReadAIMSGeometryFile;
from Transformer.IO.VASP import ReadPOSCARFile;
from Transformer.Framework.BatchIO import ExportResultSet;
from Transformer.Framework.Core import AtomicSubstitutions;
from Transformer.Constants import AtomicNumberToSymbol;

# ----------------------------------------------------------------------------------------------------------
# Read in and store user command line options
# ----------------------------------------------------------------------------------------------------------

parser = OptionParser()
parser.add_option("-i",
                  action="store", type="string", dest="input_file", default="geometry.in",
                  help="The filename for the unit cell geometry file. Default is geometry.in.")
parser.add_option("-f",
                  action="store", type="string", dest="format", default="aims",
                  help="Set the format of geometry files to either vasp or aims. Default is aims.")
parser.add_option("-t",
                  action="store", type="float", dest="symm_tolerance", default=1.0e-5,
                  help="The tolerance for recognising the symmetry of the crystal structure.")
parser.add_option("-x",
                  action="store", type="int", dest="x_dim", default=1,
                  help="x-dimension of supercell you wish to generate. Default set to 1.")
parser.add_option("-y",
                  action="store", type="int", dest="y_dim", default=1,
                  help="y-dimension of supercell you wish to generate. Default set to 1.")
parser.add_option("-z",
                  action="store", type="int", dest="z_dim", default=1,
                  help="z dimension of supercell you wish to generate. Default set to 1.")
parser.add_option("-v",
                  action="store", type="string", dest="vac", default="no_vacancy",
                  help="Specify the species to remove from the structure when creating vacancies.")
parser.add_option("-a",
                  action="store", type="string", dest="anti_in", default="no_antisite",
                  help="Specify the species to add into the crystal when forming an antisite.")
parser.add_option("-b",
                  action="store", type="string", dest="anti_out", default="no_antisite",
                  help="Specify the species to be replaced from the crystal when forming an antisite.")
(options, args) = parser.parse_args()

# Reading in command line inputs
geom_file = options.input_file
geom_format = options.format
tolerance = options.symm_tolerance
xdim = options.x_dim
ydim = options.y_dim
zdim = options.z_dim
vacancy = options.vac
antisite_in = options.anti_in
antisite_out = options.anti_out

# ----------------------------------------------------------------------------------------------------------
# Generate supercell and defects requested by user
# ----------------------------------------------------------------------------------------------------------

if (geom_format == "aims"):
  structure = ReadAIMSGeometryFile(geom_file);
else:
  structure = ReadPOSCARFile(geom_file);

supercell = structure.GetSupercell((xdim, ydim, zdim));

# Generating vacancies if requested by user
if (vacancy != "no_vacancy"):
  substitutions = [(vacancy, None)];
  # Use the AtomicSubstitutions convenience function to generate the defective structures.
  _, resultSet = AtomicSubstitutions(
    supercell, substitutions, tolerance = tolerance
    );
  # Export the results.
#  ExportAtomicSubstitutionResultSet(
#      resultSet, prefix = "V-{0}".format(vacancy), workingDirectory = r"VacancySupercells", fileFormat = geom_format
#      );
  # Export the results with updated Transformer functions (09.08.17)
  ExportResultSet(
      resultSet, prefix = "V-{0}".format(vacancy), workingDirectory = r"VacancySupercells", fileFormat = geom_format
      );

# Generating antisite if requested by user
if (antisite_in != "no_antisite"):
   substitutions = [(antisite_out, antisite_in)];
   # Use the AtomicSubstitutions convenience function to generate the defective structures.
   _, resultSet = AtomicSubstitutions(
    supercell, substitutions, tolerance = tolerance
    );
   # Export the results.
   ExportResultSet(
      resultSet, prefix = "{0}-{1}".format(antisite_in, antisite_out), workingDirectory = r"AntisiteSupercells", fileFormat = geom_format
      );
```


# Outputs
The python script will generate a directory, either 'AntisiteSupercells' or 'VacancySupercells', depending on which type of defect the user requested when running the script. Within this directory there are then compressed directories (open with `tar -xvf directory_name`). The directory with '001' in the name, is always the perfect supercell without any defects for reference. All subsequent directories then contain defect supercells. Within these directories, the supercell geometries are of the same space group and contain the space group in their filename, after 'SG_'. Transformer only outputs the symmetry inequivalent defect structures, so to ensure you have calculated the formation energy of all possible defects of a specified type, you need to run calculations for all of the geometries outputted by Transformer.

## Locating defects
In large supercells for complex systems, it can be difficult to locate defects by eye, especially intrinsic defects. An easy way to help here is to run another instance of the defect generation, but with an antisite of a very easy-to-see extrinsic species, below I show an example of using an As-on-Cu antisite in CZTS. Transformer treats generating a vacancy as the same as an 'empty antisite', so whatever defect locations are identified by symmetry for an extrinsic antisite defect, will be the same as that for an intrinsic defect, vacancy or antisite.

![image](https://user-images.githubusercontent.com/8959058/28570861-fe583046-7137-11e7-9855-29269e648797.png)