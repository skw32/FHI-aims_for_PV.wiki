This page contains a guide to using scripts written by <a href="https://scholar.google.com/citations?user=_VfBnZEAAAAJ&hl=en">Will Huhn</a> (with some minor edits) for plotting band structures using outputs from FHI-aims calculations. To generate the output, check the relevant section of the FHI-aims manual for calculating band structures. 

**Note:** The K-path in the reciprocal space for band structure calculations can be obtained from <a href="http://materials.duke.edu/awrapper.html">Aflow-online</a>.

The original scripts can also be found in the utilities folder in the aimsfiles git repository, but for ease, I have also included the current versions here (today being 20.09.17).

# Aligning the VBM with the zero of energy
Here's an example of a plot generated before and after aligning the zero of energy (note that the script shifts only the band structure, not the DOS):
<img src="https://user-images.githubusercontent.com/8959058/30663163-faf1579c-9e06-11e7-9641-d94ebfaba85f.png">
First, run a bash script written by <a href="https://scholar.google.com/citations?user=_VfBnZEAAAAJ&hl=en">Will Huhn</a> to align the zero of energy from your band structure calculates to be the VBM. This can also be found in the utilities folder, appropriately named 'set_band_structure_VBM_to_zero_energy.sh'.

```bash
#!/bin/bash

# This script shifts the band structure output by aims (band****.out) so that the highest occupied state coincides with
# the zero of energy.  This is necessary for comparison between different calculations, as the default zero of energy for
# band structures in aims is taken to be the Fermi level, which will differ from calculation to calculation as parameters
# are tweaked.  Even for metals, this will cause noticeable misalignments.
#
# This script runs in the folder containing the band structure, with no parameters needed.  If you provide a number as a
# parameter, it will shift the band structure by that number instead of zeroing out the highest occupied state.
#
# Note this script will not shift the DOS, because I (WPH) have never needed that functionality.  This should be trivial 
# to add in, if you are so inclined.
#
# While this script is provided without warranty, as always in the utility aims folders, this is a slight modification of
# a script that I have used thousands (yes, thousands) of times for a number of different types of band structures.  
# Spin-polarized, non-spin-polarized, spin-orbit-coupled, non-spin-orbit-coupled, insulating, metallic. I'm pretty sure it 
# works.

if [[ ! -a band1001.out ]] && [[ ! -a band2001.out ]]
then
  echo "Could not find either band1001.out or band2001.out, presuming there are no band structure files, exiting."
  exit -1
fi

if [[ -a band1001.out.original ]]
then
  echo "band1001.out.original already exists in this folder, suggesting that you've already shifted this band structure"
  echo "before.  Cowardly refusing to overwrite the backup band structure."
  exit -1
fi

if [ $# -ne 0 ]
then
  FERMI=$1
else
  FERMI="-999999999999"
  if [[ ! -a band1001.out ]] && [[ ! -a band2001.out ]]
  then
    echo "Could not find either band1001.out or band2001.out, presuming there are no band structure files, exiting."
    exit -1
  fi

  for i in band*.out 
  do
    TEMP_FERMI=$(python -c "
import sys

# This script finds the highest occupied state for a given segment of the band structure.

theFile = open(sys.argv[1],'r').readlines()
currentFermi=-9999999999
fullOcc = float(theFile[0].split()[4]) # The 1s state of the first k-point will always be fully occupied, use it to establish full occupancy.

for line in theFile:
  line = line.split()
  for iter,val in enumerate(line):
    if iter > 3 and (iter - 4) % 2 == 0:
      if float(val) >= fullOcc/2. and float(line[iter+1]) > currentFermi:
        currentFermi = float(line[iter+1])
print \"%20.10f\" % (currentFermi)" $i )

    # Over all segments of the band structure, find the highest value for the highest occupied state
    if [ $(echo "($TEMP_FERMI)>($FERMI)" | bc -l) -eq 1 ]; then
      FERMI=$TEMP_FERMI
    fi
  done
fi

for i in band*.out 
do
  python -c '
import sys

# This script takes in a band*.out and outputs, in an identical fixed format, all bands shifted 
# by some given constant

theFile1 = open(sys.argv[1], "r").readlines()
en1 = float(sys.argv[2])

for i in xrange(len(theFile1)):
  line1 = [float(k) for k in theFile1[i].split()]
  print "%4d%17.7f%15.7f%15.7f" % (line1[0],line1[1],line1[2],line1[3]),
  for j in xrange(len(line1)):
    if j >= 4:
      if (j - 4) % 2 == 0:
        print "%11.5f" % line1[j],
      else:
        print "%14.5f" % (float(line1[j])-en1),
  print' $i $FERMI > temp

  mv $i $i.original
  mv temp $i
done
``` 

# Basic band structure plot and setting y-axis limit
Below is a python script originally written by <a href="https://scholar.google.com/citations?user=_VfBnZEAAAAJ&hl=en">Will Huhn</a> and edited by <a href="https://scholar.google.co.uk/citations?user=eruLmgUAAAAJ&hl=en">Keith Butler</a> to allow the y-axis limits to be varied using command line options. The original script can be found in the FHI-aim utilities folder as 'aimsplot.py' An example of running the script would be: 

`python aimsplot_edited.py -y -3 3`

```python
#############################################################################
#
# Script modified by Keith T. Butler to allow for command line modification of y-axis range with 'python scriptname.py -y lowerlim upperlim
#
#############################################################################
#
#
#
#  Script to plot band structure and DOS calculated with FHI-aims. Requires the control.in/geometry.in as well as the output
#  of the calculation to be in the same directory ...
#
#  To achieve labelling of the special points along the band structure plot, add two arguments to the "output band"
#  command in the control.in, using the following syntax:
#
#  output band <start> <end> <npoints> <starting_point_name> <ending_point_name>
#
#  Example: to plot a band with 100 points from Gamma to half way along one of the reciprocal lattice vectors, write (in control.in)
#
#  output band 0.0 0.0 0.0 0.5 0.0 0.0 100 Gamma <End_point_name>
#

from pylab import *
from numpy.linalg import *
from numpy import dot,cross,pi

import os,sys
from optparse import OptionParser

parser = OptionParser()
parser.add_option("-y", "--ylim",
                  action="store", type="float", dest="ylim", nargs=2,
                  help="Y limits, in the form 0 1. Default = ene_min ene_max")
(options, args) = parser.parse_args()
ylim = options.ylim
print ylim



########################

print "Plotting bands for FHI-aims!"
print "============================"
print

print "Reading lattice vectors from geometry.in ..."

latvec = []

for line in file("geometry.in"):
    line = line.split("#")[0]
    words = line.split()
    if len(words) == 0:
        continue
    if words[0] == "lattice_vector":
        if len(words) != 4:
            raise Exception("geometry.in: Syntax error in line '"+line+"'")
        latvec += [ array(map(float,words[1:4])) ]

if len(latvec) != 3:
    raise Exception("geometry.in: Must contain exactly 3 lattice vectors")

latvec = asarray(latvec)

print "Lattice vectors:"
for i in range(3):
    print latvec[i,:]
print

#Calculate reciprocal lattice vectors
rlatvec = []
volume = (np.dot(latvec[0,:],np.cross(latvec[1,:],latvec[2,:])))
rlatvec.append(array(2*pi*cross(latvec[1,:],latvec[2,:])/volume))
rlatvec.append(array(2*pi*cross(latvec[2,:],latvec[0,:])/volume))
rlatvec.append(array(2*pi*cross(latvec[0,:],latvec[1,:])/volume))
rlatvec = asarray(rlatvec)

#rlatvec = inv(latvec) Old way to calculate lattice vectors
print "Reciprocal lattice vectors:"
for i in range(3):
    print rlatvec[i,:]
print

########################

print "Reading information from control.in ..."

PLOT_BANDS = False
PLOT_DOS = False
PLOT_DOS_SPECIES = False
PLOT_DOS_ATOM = False

species = []

max_spin_channel = 1
band_segments = []
band_totlength = 0.0 # total length of all band segments

for line in file("control.in"):
    words = line.split("#")[0].split()
    nline = " ".join(words)

    if nline.startswith("spin collinear"):
        max_spin_channel = 2

    if nline.startswith("output band "):
        if len(words) < 9 or len(words) > 11:
            raise Exception("control.in: Syntax error in line '"+line+"'")
        PLOT_BANDS = True
        start = array(map(float,words[2:5]))
        end = array(map(float,words[5:8]))
        length = norm(dot(rlatvec,end) - dot(rlatvec,start))
        band_totlength += length
        npoint = int(words[8])
        startname = ""
        endname = ""
        if len(words)>9:
            startname = words[9]
        if len(words)>10:
            endname = words[10]
        band_segments += [ (start,end,length,npoint,startname,endname) ]

    if nline.startswith("output dos"):
        PLOT_DOS = True

    if nline.startswith("output species_proj_dos"):
        PLOT_DOS = True
        PLOT_DOS_SPECIES = True

    if nline.startswith("output atom_proj_dos"):
        PLOT_DOS = True
        PLOT_DOS_ATOM = True

    if nline.startswith("species"):
        if len(words) != 2:
            raise Exception("control.in: Syntax error in line '"+line+"'")
        species += [ words[1] ]

#######################

if PLOT_BANDS and PLOT_DOS:
    ax_bands = axes([0.1,0.1,0.6,0.8])
    ax_dos = axes([0.72,0.1,0.18,0.8],sharey=ax_bands)
    ax_dos.set_title("DOS")
    setp(ax_dos.get_yticklabels(),visible=False)
    ax_bands.set_ylabel("E [eV]")
    PLOT_DOS_REVERSED = True
elif PLOT_BANDS:
    ax_bands = subplot(1,1,1)
elif PLOT_DOS:
    ax_dos = subplot(1,1,1)
    ax_dos.set_title("DOS")
    PLOT_DOS_REVERSED = False

#######################

if PLOT_BANDS:
    print "Plotting %i band segments..."%len(band_segments)

    ax_bands.axhline(0,color=(1.,0.,0.))

    prev_end = band_segments[0][0]
    distance = band_totlength/30.0 # distance between line segments that do not coincide

    iband = 0
    xpos = 0.0
    labels = [ (0.0,band_segments[0][4]) ]

    for start,end,length,npoint,startname,endname in band_segments:
        iband += 1

        if any(start != prev_end):
            xpos += distance
            labels += [ (xpos,startname) ]

        xvals = xpos+linspace(0,length,npoint)
        xpos = xvals[-1]

        labels += [ (xpos,endname) ]

        prev_end = end
        prev_endname = endname

        for spin in range(1,max_spin_channel+1):
            fname = "band%i%03i.out"%(spin,iband)
            idx = []
            kvec = []
            band_energies = []
            band_occupations = []
            for line in file(fname):
                words = line.split()
                idx += [ int(words[0]) ]
                kvec += [ map(float,words[1:4]) ]
                band_occupations += [ map(float,words[4::2]) ]
                band_energies += [ map(float,words[5::2]) ]
            assert(npoint) == len(idx)
            band_energies = asarray(band_energies)
            for b in range(band_energies.shape[1]):
                ax_bands.plot(xvals,band_energies[:,b],color=' br'[spin])

    tickx = []
    tickl = []
    for xpos,l in labels:
        ax_bands.axvline(xpos,color='k')
        tickx += [ xpos ]
        if len(l)>1:
            l = "$\\"+l+"$"
        tickl += [ l ]
    for x, l in zip(tickx, tickl):
        print "| %8.3f %s" % (x, repr(l))

    ax_bands.set_xlim(labels[0][0],labels[-1][0])
    ax_bands.set_xticks(tickx)
    ax_bands.set_xticklabels(tickl)

#######################

if PLOT_DOS:
    def smoothdos(dos):
        dos = asarray(dos)
        # JW: Smoothing is actually done within FHI-aims...
        return dos
        for s in range(40):  # possible gaussian smoothing
            dos_old = dos
            dos = 0.5*dos_old
            dos[1:,...] += 0.25*dos_old[:-1,...]
            dos[0,...] += 0.25*dos_old[0,...]
            dos[:-1,...] += 0.25*dos_old[1:,...]
            dos[-1,...] += 0.25*dos_old[-1,...]
        return dos

    print "Plotting DOS"

#    if PLOT_DOS_ATOM:
#    elif PLOT_DOS_SPECIES:
    if PLOT_DOS_SPECIES:
        spinstrs = [ "" ]
        if max_spin_channel == 2:
            spinstrs = [ "_spin_up","_spin_down" ]

        energy = []
        tdos = []
        ldos = []
        maxdos = 0.0

        for s in species:
            val_s = []
            for ss in spinstrs:
                f = file(s+"_l_proj_dos"+ss+".dat")
                f.readline()
                mu = float(f.readline().split()[-2])
                f.readline()
                val_ss = []
                for line in f:
                    val_ss += [ map(float,line.split()) ]
                val_s += [ val_ss ]
            val_s = asarray(val_s).transpose(1,0,2)
            energy += [ val_s[:,:,0] ]
            tdos += [ smoothdos(val_s[:,:,1]) ]
            ldos += [ smoothdos(val_s[:,:,2:]) ]
            maxdos = max(maxdos,tdos[-1].max())
        for e in energy:
            for i in range(e.shape[1]):
                assert all(e[:,i] == energy[0][:,0])
        energy = energy[0][:,0]

    else:
        f = file("KS_DOS_total.dat")
        f.readline()
        mu = float(f.readline().split()[-2])
        f.readline()
        energy = []
        dos = []
        if max_spin_channel == 1:
            for line in f:
                e,d = line.split()
                energy += [ float(e) ]
                dos += [ (float(d),) ]
        else:
            for line in f:
                e,d1,d2 = line.split()
                energy += [ float(e) ]
                dos += [ (float(d1),float(d2)) ]
        energy = asarray(energy)
        dos = smoothdos(dos)
        maxdos = dos.max()

    spinsgn = [ 1. ]
    if max_spin_channel == 2:
        spinsgn = [ 1.,-1. ]

    if PLOT_DOS_REVERSED:
        ax_dos.axhline(0,color='k',ls='--')
        ax_dos.axvline(0,color=(0.5,0.5,0.5))

        if PLOT_DOS_SPECIES:
            for sp in range(len(species)):
                for ispin in range(max_spin_channel):
                    ax_dos.plot(tdos[sp][:,ispin]*spinsgn[ispin],energy,linestyle='-',label='%s %s'%(species[sp],['up','down'][ispin]))
                    for l in range(ldos[sp].shape[2]):
                        ax_dos.plot(ldos[sp][:,ispin,l]*spinsgn[ispin],energy,linestyle='--',label='%s (l=%i) %s'%(species[sp],l,['up','down'][ispin]))
        else:
            for ispin in range(max_spin_channel):
                ax_dos.plot(dos[:,ispin]*spinsgn[ispin],energy,color='br'[ispin])

        ax_dos.set_xlim(array([min(spinsgn[-1],0.0)-0.05,1.05])*maxdos)
        if ylim:
            ax_dos.set_ylim(float(ylim[0]),float(ylim[1]))
        else:
            ax_dos.set_ylim(energy[0],energy[-1])
    else:
        ax_dos.axvline(0,color='k',ls='--')
        ax_dos.axhline(0,color=(0.5,0.5,0.5))

        if PLOT_DOS_SPECIES:
            for sp in range(len(species)):
                for ispin in range(max_spin_channel):
                    ax_dos.plot(energy,tdos[sp][:,ispin]*spinsgn[ispin],color='br'[ispin],linestyle='-',label='%s %s'%(species[sp],['up','down'][ispin]))
                    for l in range(ldos[sp].shape[2]):
                        ax_dos.plot(energy,ldos[sp][:,ispin,l]*spinsgn[ispin],color='br'[ispin],linestyle='--',label='%s (l=%i) %s'%(species[sp],l,['up','down'][ispin]))
        else:
            for ispin in range(max_spin_channel):
                ax_dos.plot(energy,dos[:,ispin]*spinsgn[ispin],color='br'[ispin])

        ax_dos.set_xlim(energy[0],energy[-1])
        ax_dos.set_ylim(array([min(spinsgn[-1],0.0)-0.05,1.05])*maxdos)
        ax_dos.set_xlabel(r"$\varepsilon - \mu$ (eV)")
    if PLOT_DOS_SPECIES:
        ax_dos.legend()
else:
    ax_bands.set_ylim(-20,20) # just some random default -- definitely better than the full range including core bands

#######################

def on_q_exit(event):
    if event.key == "q": sys.exit(0)
connect('key_press_event', on_q_exit)
show()

``` 

# Comparing band structures
For comparing the band structure of different materials on the same plot, it is usually important to align the zero of energy to be the VBM for both materials, as outlined above. Below is another script written by <a href="https://scholar.google.com/citations?user=_VfBnZEAAAAJ&hl=en">Will Huhn</a> for generating this plot and it can also be found in the FHI-aims utilities folder as 'aimsplot_compare.py'. Will has also added in a feature for publication quality plots, these are options that can be commented in or out at the top of the script. 

This is an example of an old plot I generated, without the nice publication quality settings Will has added into the script:
<img src="https://user-images.githubusercontent.com/8959058/30663713-cf92bfa8-9e08-11e7-8b47-e46a45d68093.png">

To use this script you need a couple of command line arguments, an example is given below:

`python aimsplot_compare.py 2 outputs_directory1 "title1" 0 optional_energy_range outputs_directory2 "title2" 0 optional_energy_range`

Here the first command line argument (after 'aimplot_compare.py') is the number of band structures you want to plot together. The next is the name of the directory containing the outputs for the first band structure you want to plot, then the title to go on the legend for the plot. The 0 here is the offset, which is zero if you have already aligned the zero of energy to be the VBM as discussed earlier. The last command line argument for this plot is the option to set the energy range for the plot. You do not have to set this one. The next command line arguments are then the same things, but for the second plot you wish to generate.

```python
#!/usr/bin/env python
#
#  Script to plot band structure and DOS calculated with FHI-aims. Requires the control.in/geometry.in as well as the output
#  of the calculation to be in the same directory ...
#
#  To achieve labelling of the special points along the band structure plot, add two arguments to the "output band"
#  command in the control.in, using the following syntax:
#
#  output band <start> <end> <npoints> <starting_point_name> <ending_point_name>
#
#  Example: to plot a band with 100 points from Gamma to half way along one of the reciprocal lattice vectors, write (in control.in)
#
#  output band 0.0 0.0 0.0 0.5 0.0 0.0 100 Gamma <End_point_name>
#

from pylab import *
from numpy.linalg import *
from numpy import dot,cross,pi
from scipy.interpolate import spline

import os,sys

###########
# OPTIONS #
###########

# The following settings are the "standard" settings:
print_resolution = 250		# The DPI used for printing out images
default_line_width = 1		# Change the line width of plotted bands and k-vectors, 1 is default
font_size = 12                  # Change the font size.  12 is the default.
should_spline = False		# Turn on spline interpolation for band structures
spline_factor = 10		# If spline interpolation turned on, the sampling factor (1 is the original grid)
output_x_axis = True		# Whether to output the x-axis (e.g. the e=0 line) or not
color_array = 'rgbycmk'         # The colors used when outputting multiple band structures, specified as matplotlib.colors builtins
# The following are settings that better suited for publications/presentations:
#print_resolution =  500	 # The DPI used for printing out images
#default_line_width = 3		 # Change the line width of plotted bands and k-vectors, 1 is default
#font_size = 36                  # Change the font size.  12 is the default.
#should_spline = True		 # Turn on spline interpolation for band structures
#spline_factor = 10		 # If spline interpolation turned on, the sampling factor (1 is the original grid)
#output_x_axis = True		 # Whether to output the x-axis (e.g. the e=0 line) or not
#color_array = 'rbycgmk'         # The colors used when outputting multiple band structures, specified as matplotlib.colors builtins

########################

nPlots = int(sys.argv[1])
# This is cumbersome in practice, change to input file?
if len(sys.argv) <=2 or nPlots <= 0:
    print "The format for using aimsplot_compare.py is:"
    print "aimsplot_compare.py N_PLOTS DIRECTORY TITLE ENERGY_OFFSET ... yMin yMax"
    print "where N_PLOTS is the number of band structures to compare (max 7)"
    print "after which each band structure has a triplet DIRECTORY TITLE ENERGY_OFFSET, containing, respectively,"
    print "DIRECTORY - the directory for the aims run of the band structure,"
    print "TITLE - the legend title for the band structure, and"
    print "ENERGY_OFFSET -an energy offset for offseting vertical alignment."
    print "The last two parameters, yMin and yMax, are optional and set the minimum and maximum energy"
    print "values (i.e. y-axis)"
    print "NOTE:  This script assumes all geometry.in and k-path's are the same.  It will still run otherwise, but it will"
    print "likely look ugly."
    sys.exit()
if nPlots > 7:
    print "At max 7 band structures are supported.  No special reason; only seven colors were specified"
    print "by the Google search I did for matplotlib colors." 
    sys.exit()

########################

print "Plotting bands for FHI-aims!"
print "============================"
print

matplotlib.rcParams['lines.linewidth'] = default_line_width

directory = []
plotName = []
energy_offset = []
for i in xrange(nPlots):
    directory.append(sys.argv[3*i+2])
    plotName.append(sys.argv[3*i+3])
    energy_offset.append(float(sys.argv[3*i+4]))

CUSTOM_YLIM = False
if len(sys.argv) >= 4+3*nPlots:
    CUSTOM_YLIM = True
    ylim_lower = float(sys.argv[3*nPlots+2])
    ylim_upper = float(sys.argv[3*nPlots+3])

# Information from the files
PLOT_BANDS = [False for i in xrange(nPlots)]
PLOT_SOC = [False for i in xrange(nPlots)]  # This is needed because there will only be one "spin" channel output,
                           # but collinear spin may (or may not) be turned on, so the "spin 
		           # collinear" setting needs to be overridden
latvec = [[] for i in xrange(nPlots)]
species = [[] for i in xrange(nPlots)]
max_spin_channel = [1 for i in xrange(nPlots)]
band_segments = [[] for i in xrange(nPlots)]
band_totlength = [0.0 for i in xrange(nPlots)] # total length of all band segments
rlatvec = [[] for i in xrange(nPlots)]
thePlot = []

ax_bands = subplot(1,1,1)
for i in xrange(nPlots):
    print
    print "Reading lattice vectors from " + directory[i] + "/geometry.in ..."

    for line in file(directory[i] + "/geometry.in"):
        line = line.split("#")[0]
        words = line.split()
        if len(words) == 0:
            continue
        if words[0] == "lattice_vector":
            if len(words) != 4:
                raise Exception("geometry.in: Syntax error in line '"+line+"'")
            latvec[i] += [ array(map(float,words[1:4])) ]

    if len(latvec[i]) != 3:
        raise Exception("geometry.in: Must contain exactly 3 lattice vectors")

    latvec[i] = asarray(latvec[i])

    print "Lattice vectors:"
    for j in range(3):
        print latvec[i][j,:]
    print

    #Calculate reciprocal lattice vectors                                                                                                
    volume = (np.dot(latvec[i][0,:],np.cross(latvec[i][1,:],latvec[i][2,:])))
    rlatvec[i].append(array(2*pi*cross(latvec[i][1,:],latvec[i][2,:])/volume))
    rlatvec[i].append(array(2*pi*cross(latvec[i][2,:],latvec[i][0,:])/volume))
    rlatvec[i].append(array(2*pi*cross(latvec[i][0,:],latvec[i][1,:])/volume))
    rlatvec[i] = asarray(rlatvec[i])

    #rlatvec = inv(latvec) Old way to calculate lattice vectors
    print "Reciprocal lattice vectors:"
    for j in range(3):
        print rlatvec[i][j,:]
    print

    ########################

    print "Reading information from " + directory[i] + "/control.in ..."

    for line in file(directory[i] + "/control.in"):
        words = line.split("#")[0].split()
        nline = " ".join(words)

	if nline.startswith("spin collinear") and not PLOT_SOC[i]:
            max_spin_channel[i] = 2

        if nline.startswith("calculate_perturbative_soc") or nline.startswith("include_spin_orbit") or nline.startswith("include_spin_orbit_sc"):
    	    PLOT_SOC[i] = True
            max_spin_channel[i] = 1

        if nline.startswith("output band "):
            if len(words) < 9 or len(words) > 11:
                raise Exception("control.in: Syntax error in line '"+line+"'")
            start = array(map(float,words[2:5]))
            end = array(map(float,words[5:8]))
            length = norm(dot(rlatvec[i],end) - dot(rlatvec[i],start))
            band_totlength[i] += length
            npoint = int(words[8])
            startname = ""
            endname = ""
            if len(words)>9:
                startname = words[9]
            if len(words)>10:
                endname = words[10]
            band_segments[i] += [ (start,end,length,npoint,startname,endname) ]

    #######################

    if PLOT_SOC[i]:
        max_spin_channel[i] = 1    

    #######################

    print "Plotting %i band segments..."%len(band_segments[i])

    if output_x_axis:
        ax_bands.axhline(0,color=(0.,0.,0.),linestyle=":")

    prev_end = band_segments[i][0][0]
    distance = band_totlength[i]/30.0 # distance between line segments that do not coincide

    iband = 0
    xpos = 0.0
    labels = [ (0.0,band_segments[i][0][4]) ]

    for start,end,length,npoint,startname,endname in band_segments[i]:
	iband += 1

        if any(start != prev_end):
            xpos += distance
            labels += [ (xpos,startname) ]

        xvals = xpos+linspace(0,length,npoint)
        xpos = xvals[-1]

        labels += [ (xpos,endname) ]

        prev_end = end
        prev_endname = endname

        for spin in range(1,max_spin_channel[i]+1):
            fname = directory[i] + "/band%i%03i.out"%(spin,iband)
            idx = []
            kvec = []
            band_energies = []
            band_occupations = []
            for line in file(fname):
                words = line.split()
                idx += [ int(words[0]) ]
                kvec += [ map(float,words[1:4]) ]
                band_occupations += [ map(float,words[4::2]) ]
                band_energies += [ map(float,words[5::2]) ]
       		# Apply energy offset (if specified) to all band energies
   		band_energies[-1] = [x - energy_offset[i] for x in band_energies[-1]]
	    maxLength = 0
	    for x in band_energies:
                if maxLength < len(x):
	            maxLength = len(x)
            for x in band_energies:
		for y in xrange(maxLength-len(x)):
		    x.append(x[-1])
            assert(npoint) == len(idx)
            band_energies = asarray(band_energies)
            # Now perform spline interpolation on band structure, if requested
	    if should_spline == True:
                xvals_smooth = np.linspace(xvals.min(),xvals.max(),spline_factor*len(xvals) ) # Interpolated x axis for spline smoothing
		new_band_energies = []
	        for b in range(band_energies.shape[1]): # Spline every band, one by one
		    new_band_energies.append(spline(xvals, band_energies[:,b], xvals_smooth))
                band_energies = asarray(new_band_energies).transpose() # recombine the bands back into the original data format
                xvals_plot = xvals_smooth # and use the interpolated x axis for plotting
            else:
                xvals_plot = xvals # Use the "raw" x axis for plotting

            for b in range(band_energies.shape[1]):
		# Make sure legend entry only appears once
		if b == 0 and iband == 1:
			if max_spin_channel[i] > 1 and spin == 1:
                		ax_bands.plot(xvals_plot,band_energies[:,b],color=color_array[i],label=plotName[i] + " up")
			elif max_spin_channel[i] > 1 and spin == 2:
                		ax_bands.plot(xvals_plot,band_energies[:,b],color=color_array[i],linestyle="--",label=plotName[i] + " dn")
			else:
                		ax_bands.plot(xvals_plot,band_energies[:,b],color=color_array[i],label=plotName[i])
		else:
			if max_spin_channel[i] > 1 and spin == 2:
                		ax_bands.plot(xvals_plot,band_energies[:,b],color=color_array[i],linestyle="--")
			else:
                		ax_bands.plot(xvals_plot,band_energies[:,b],color=color_array[i])

    tickx = []
    tickl = []
    for xpos,l in labels:
        ax_bands.axvline(xpos,color='k',linestyle=':')
        tickx += [ xpos ]
        if len(l)>1:
            l = "$\\"+l+"$"
        tickl += [ l ]
    for x, l in zip(tickx, tickl):
        print "| %8.3f %s" % (x, repr(l))

    ax_bands.set_xlim(labels[0][0],labels[-1][0])
    ax_bands.set_xticks(tickx)
    ax_bands.set_xticklabels(tickl)

#######################

if CUSTOM_YLIM:
    ax_bands.set_ylim(ylim_lower,ylim_upper)
else:
    ax_bands.set_ylim(-20,20) # just some random default -- definitely better than the full range including core bands
legend = ax_bands.legend()
if legend:
    frame = legend.get_frame()
    frame.set_linewidth(default_line_width)

#######################

matplotlib.rcParams['savefig.dpi'] =  print_resolution
matplotlib.rcParams['font.size'] = font_size

print
print "The resolution for saving figures is set to ", matplotlib.rcParams['savefig.dpi'], " dpi." 

if should_spline:
	print
	print "Spine interpolation has been used on the band structure, with an interpolation factor of ", spline_factor
	print "You should check this band structure against the un-interpolated version, as splining may cause some small artifacts not present in the original band structure." 

def on_q_exit(event):
    if event.key == "q": sys.exit(0)
connect('key_press_event', on_q_exit)

show()

``` 