# Under construction
This page gives a guide for calculating the ionisation potential (IP) and electron affinity (EA) of a semiconductor using [MacroDensity](https://github.com/WMD-group/MacroDensity) libraries written by K. T. Butler and with electrostatic potential (esp) cube files outputted from FHI-aims.

This is based on the original tutorial found [here](https://github.com/WMD-group/MacroDensity/blob/master/tutorials/Slab/SlabCalculation.ipynb) using vasp outputs.

And if you're generally interested in band alignments for photovoltaic devices, I'd recommend looking into [ELS](https://github.com/keeeto/ElectronicLatticeMatch
) for screening for candidate contact materials using a database of IPs and EAs for various candidate contact materials.

# Getting started
Firstly, you need to install [MacroDensity](https://github.com/WMD-group/MacroDensity) libraries. Other than that, you need to have performed a bulk calculation of the material you wish to study to obtain the eigenvalue of the VBM and also the band gap (Eg). To obtain the EA from the IP we subtract the calculated band gap from the IP (see image below). You also need to have geometry files for the surface slabs you wish to calculate the IP and EA for. It's also important to make sure that you have a sufficiently large vacuum gap in your slab cell.

<img src="https://user-images.githubusercontent.com/8959058/29928096-fc688d04-8e5f-11e7-8bc4-c6dbd8e09e20.png" width="350">

Image taken from doi: 10.1039/c5mh00160a

***

# Cube files from FHI-aims (New outputs from FHI-aims under construction)

***Update***: Using new FHI-aims keyword to output es_pot_on_even_spaced_grid will be better for this analysis. Currently under development (18.06.18).

First, you need to output the electrostatic potential of your slab from FHI-aims in the format of a cube file: `output cube hartree_potential`. You can also use `cube filename whatever-you-want-to-call-it.cube` to name your outputted cube file.

...considerations for grid when there is a vacuum + default always off by half lattice units w.r.t geometry output in cube file??

May need to set grid due to vacuum gap
cube origin (coordinate)
cube edge (number of steps, vector of edge)

## Notes from FHI-aims manual:
max_radius should not be larger than smallest lattice vector for pbc and radial grid

Expect issues because of vacuum gap and cut off radius of 10 Angstroms???

# Plot the potential across a slab from cube files
To obtain a plot of the macroscopic average of the electrostatic potential across the slab, add your inputs to the python script below. You need to add the name of your input cube file, and the repeating unit in the direction of the finite dimension of your slab as `lattice_vector` and whatever you'd like your output to be called. You can obtain the value for lattice_vector by measuring bond lengths in your slab using <a href="http://jp-minerals.org/vesta/en/">VESTA</a>. An example of this is shown below.
<img src="https://user-images.githubusercontent.com/8959058/31026713-ac6a696a-a504-11e7-904b-c6459c635513.png">
S-S bond length = 3.61625 Angstroms, direction of slab (input when prompted by script below) is z for this example (which is the c-axis shown in vesta). It may be necessary to tune the value set for `lattice_vector` until a flat macroscopic average of the slab potential (orange line in plot below) is obtained.

You will also be prompted to input the direction you want to plot the potential across, this is the finite dimension of your slab.

### PlanarAverage.py:
```python
import macrodensity as md
import math
import numpy as np
import matplotlib.pyplot as plt
import ase.io.cube
from ase.io.cube import read_cube_data

### USER INPUTS ##################################################
input_file = 'hatree_potential.cube'
lattice_vector = 3.61625
output_file = 'planar.dat'
# No need to alter anything after here
#------------------------------------------------------------------
# Get the potential
# This section should not be altered
#------------------------------------------------------------------
#potential, atoms = ase.io.cube.read_cube(input_file,read_data=True)
potential, atoms = read_cube_data(input_file)
vector_a = np.linalg.norm(atoms.cell[1])
vector_b = np.linalg.norm(atoms.cell[1])
vector_c = np.linalg.norm(atoms.cell[2])
NGX = len(potential)
NGY = len(potential[0])
NGZ = len(potential[0][0])
resolution_x = vector_a/NGX
resolution_y = vector_b/NGY
resolution_z = vector_c/NGZ
print NGX,NGY,NGZ
#------------------------------------------------------------------
## POTENTIAL
planar = md.planar_average(potential,NGX,NGY,NGZ)
## MACROSCOPIC AVERAGE
macro  = md.macroscopic_average(planar,lattice_vector,resolution_z)
plt.plot(planar)
plt.plot(macro)
plt.savefig('Planar.eps')
plt.show()
np.savetxt(output_file,planar)
##------------------------------------------------------------------
```
This should generate a plot something like:
<img src="https://user-images.githubusercontent.com/8959058/31027185-8ee12544-a506-11e7-9df5-38dbe43d9467.png">


# Calculating IPs
IP = D_s - epsilon_{VBM}

- IP = ionisation potential
- D_s = surface dipole
- epsilon_{VBM} = eigenvalue of VBM from bulk calculation

To obtain the surface dipole, take the difference between the plateaus in the macroscopic average of the potential across the slab plotting in the script above. The plateaus correspond to the macroscopic average of the potential across the slab and also in the vacuum region close to the slab.


# Calculating EAs
EA = IP - Eg

- EA = electron affinity
- Eg = band gap from bulk calculation