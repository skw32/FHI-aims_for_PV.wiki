This page contains a python script (written by <a href="https://scholar.google.com/citations?user=aV9L5CIAAAAJ&hl=en">Tong Zhu</a>) for calculating the effective mass (m*) tensor from curve fits to the band extrema at the VBM and CBM. If you use this methodology to calculate effective masses, please cite the following paper (I would also recommend the paper for more information on the method):
>I2–II–IV–VI4 (I = Cu, Ag; II = Sr, Ba; IV = Ge, Sn; VI = S, Se): Chalcogenides for Thin-Film Photovoltaics<br>
Tong Zhu, William P. Huhn, Garrett C. Wessler, Donghyeop Shin, Bayrammurad Saparov, David B. Mitzi, and Volker Blum<br>
>Chemistry of Materials Article ASAP<br>
>DOI: 10.1021/acs.chemmater.7b02638

# Obtaining outputs for m* fits
**Note:** The K-path in the reciprocal space for band structure calculations can be obtained from <a href="http://materials.duke.edu/awrapper.html">Aflow-online</a>.

Once a band structure has been calculated, additional band structures need to be calculated with a denser kgrid over the region close to the band extrema within 0.1 bohr-1. This is a little easier if your band extrema are at high symmetry points, but if not a little guesswork/ trial and error may need to calculate a denser band structure just in the correct region along the k-path. An example of selecting k-paths for m* calculations is given below.
<img src="https://user-images.githubusercontent.com/8959058/30667210-0788575a-9e14-11e7-8eb2-bf3bdf02b93e.png">

# 2-step fitting procedure with the python script
To fit to the band extrema, you firstly need the outputs for the band structure along the denser k-path as described above (i.e. the band100#.out files), but you also need the eigenstate number for the VBM and CBM found in the aims output. For this, search for the number of the highest energy eigenstate that is occupied and for the lowest energy eigenstate that is unoccupied. These will need to be inputted into the python script when you fit to each band extrema in turn. I have named this '**EIGEN_NUM**' in the script below, but note that the '-1' needs to be left as it is. Also make sure to put in the correct band filename 'band100#.out' for the k-path you wish to fit to.

## Step 1
The first step is just to get a good guess for the value of '**FIT_PARAM**', and to determine a suitable number for 'dimfit' so that the fitting range is within 0.01 bohr-1. So just use a guess for **FIT_PARAM** and increase dimfit from 3 until the `k-point distance of fitting points` range written to the terminal is just under +/- 0.01. Note that **FIT_PARAM** is set twice in the script.

## Step 2
This step obtains the fit for m* using the settings obtained from the first step. It is always worth looking at 'fitting_check.png' to ensure you got a sensible fit to the band extrema data. If not... see below for guidance of fitting to non-parabolic bands! Below is an example of a good (left) and bad (right) fitting_check.png. Note that you may need to shift the plotting range for the fitting check, this is at the bottom of the script.

<img src="https://user-images.githubusercontent.com/8959058/30667410-adf300e0-9e14-11e7-88bc-ac5e7faf9881.png">

```python
# -*- coding: utf-8 -*-
"""
Created on Fri Feb 26 14:33:45 2016

@author: tong
"""

import numpy as np
import matplotlib.pyplot as plt 
from scipy.optimize import curve_fit


# Unit conversion 
bohr = 1.88973     # Angstrom to Bohr 
Hartree = 0.0367493  # eV to Hartree 


#--------------------------------------------------------------------------------------------------------------------------
# Varible you should change for different case 

# reciprocal lattice of the calculation cell, obtained from aimsplot easily. in (A^-1)
# I jsut copy paste there, for your convenicen, you may change that to an input arguments.
a = np.array([ 0.84610629 , 0.        ,  0.          ])/bohr
b = np.array([ 0.         ,0.9738202  ,0.     ])/bohr
c = np.array([0.          ,0.         , 1.01948456   ])/bohr
             
             
#parameters for fitting procedure 
BN = EIGEN_NUM - 1    #band need to calculated e.g. the band number you want to calculate effective mass
                #e.g: I want to calculate the first valence band, which is 738 band in FHI-AIMS, I set BN= 738-1
ymax = FIT_PARAM  #0.48403 # ymax: the maximum of minimum of that band in the direction you want to fit.
dimfit = 3 # number of points to fit : 3 is good enough, 
#ymax2 =  -1.10295  #0.64169
def func(x,a):       # function used to fit
    return  FIT_PARAM +a*x**2    # I manually changes the maximum values here, you can set an arguments here

def func2(x,a,b,c):
    return  a + b*(x+c)**2     # for the extrema not in the specialy k -point, should using these one to do the fitting
 
#def func3(x,b,c):
#    return -1.26346+b*x+c*x**2
   
# begin point and direction you want to calculate 
BK = 11 - 1        #the begin point : The specific point you want to calculate,  
                 # Usually the extrema point in the band output. BK = 11 -1 means the 11th k point in the band output file. 
                 
                 
                 
                 
                 
                 
#dire = 1                  # for example, in Band100*.file in (G-A direction), you set 21 segments in band calculation. 
                  # you can set BK=1, to stands for Gamma, and dire = 1 for G-A direction
                  # or you can set BK = 21, to stands for A, and dire= -1 for A-G direction 
                  # or you can set BK = 10 (if VBM at 10 points in G-A direction) and dire = 1 for G-A direction 


#Varible you should change for different case 
#--------------------------------------------------------------------------------------------------------

# Read the band energy files from FHI-AIMS
b1 = np.loadtxt('band1003.out')

                      ## The following parameter is that you need to set before calculation.
dim1 = b1.shape[0]
dim2 = b1.shape[1]

dim_real = (dim2-4)/2  # The real energy values, obtained becasue FHI-AIMS format, 
                       # k-point number, kx, ky, kz, occ, energy, occ, energy, 





#setting the values for parabolic fitting, Energies BE, k-points coordinates. 
BE = np.zeros([dim1,dim_real])
K =  np.zeros([dim1,3])



#Given the numbers because of FHI-AIMS format k-point number, kx, ky, kz, occ, energy, occ, energy
for i in range(dim1):
    for j in range(int(dim_real)):
        BE[i][j] = b1[i][5+2*j]
        K[i][0]= b1[i][1]
        K[i][1]=b1[i][2]
        K[i][2]=b1[i][3]
        
#-----------------------------------------------------------------------------------------------------
#setting the values for specific parabokic fittings. 
# print the fitting points k-distance and value to check the fitting range (k-point distance) and ymax value 
number = 2*dimfit+1
x=np.zeros([number])   # k-point distance at parabolic fitting points #i
y=np.zeros([number])   # energies at parabolic fitting points #i
xv = np.zeros([3])     # used to calculate the k-point distance
for i in range(number):
    BY = BK-dimfit+i  # BY: the fitting point number in the files 
    xv[0]= (K[BY][0]*a[0]+K[BY][1]*b[0]+K[BY][2]*c[0]) - (K[BK][0]*a[0]+K[BK][1]*b[0]+K[BK][2]*c[0])
    xv[1]= (K[BY][0]*a[1]+K[BY][1]*b[1]+K[BY][2]*c[1]) - (K[BK][0]*a[1]+K[BK][1]*b[1]+K[BK][2]*c[1])
    xv[2]= (K[BY][0]*a[2]+K[BY][1]*b[2]+K[BY][2]*c[2]) - (K[BK][0]*a[2]+K[BK][1]*b[2]+K[BK][2]*c[2])
    '''
    x[i]=np.sqrt(K[BY][0]**2+K[BY][1]**2-2.0*K[BY][0]*K[BY][1]*(-cos2a)+K[BY][2]**2)-np.sqrt(K[BK][0]**2+K[BK][1]**2-2.0*K[BK][0]*K[BK][1]*(-cos2a)+K[BK][2]**2)
    y[i]=BE[BY][BN]
    x[i]=np.sqrt(k[By][0]*a1)
    '''
    x[i]=np.sqrt(xv[0]**2+xv[1]**2+xv[2]**2)
    y[i]=BE[BY][BN]  #BN: the band number of that fitting points
    if i < dimfit :
        x[i]= -x[i]
print ("k-point distance of fitting points:", x)    # print the k distance value of fitting points #i 
print ("Energies of BN of fitting points:", y)    # print the band(BN) energies value of fitting points #i at By an         

#-------------------------------------------------------------------------------------------------------


#-----------------------------------------------------------------------------------------------------
#setting the values for specific parabokic fittings for func2 case. 
# print the fitting points k-distance and value to check the fitting range (k-point distance) and ymax value 
number_c = dimfit
x_c=np.zeros([number_c])   # k-point distance at parabolic fitting points #i
y_c=np.zeros([number_c])   # energies at parabolic fitting points #i
xv_c = np.zeros([3])     # used to calculate the k-point distance
for i in range(number_c):
    BY = BK+i  # BY: the fitting point number in the files 
    xv_c[0]= (K[BY][0]*a[0]+K[BY][1]*b[0]+K[BY][2]*c[0]) - (K[BK][0]*a[0]+K[BK][1]*b[0]+K[BK][2]*c[0])
    xv_c[1]= (K[BY][0]*a[1]+K[BY][1]*b[1]+K[BY][2]*c[1]) - (K[BK][0]*a[1]+K[BK][1]*b[1]+K[BK][2]*c[1])
    xv_c[2]= (K[BY][0]*a[2]+K[BY][1]*b[2]+K[BY][2]*c[2]) - (K[BK][0]*a[2]+K[BK][1]*b[2]+K[BK][2]*c[2])
    '''
    x[i]=np.sqrt(K[BY][0]**2+K[BY][1]**2-2.0*K[BY][0]*K[BY][1]*(-cos2a)+K[BY][2]**2)-np.sqrt(K[BK][0]**2+K[BK][1]**2-2.0*K[BK][0]*K[BK][1]*(-cos2a)+K[BK][2]**2)
    y[i]=BE[BY][BN]
    x[i]=np.sqrt(k[By][0]*a1)
    '''
    x_c[i]=np.sqrt(xv_c[0]**2+xv_c[1]**2+xv_c[2]**2)
    y_c[i]=BE[BY][BN]  #BN: the band number of that fitting points
#    if i < dimfit :
#        x[i]= -x[i]
print ("k-point distance of fitting points for correction:", x_c)    # print the k distance value of fitting points #i 
print ("Energies of BN of fitting points for correction case:", y_c)    # print the band(BN) energies value of fitting points #i at By an         

#-------------------------------------------------------------------------------------------------------




# --------------------------------------------------------------------------------------------- || 
# plot the whole point in the real calculation in red circle point to check the parabole shape. 

dimfit2 = 10
number2 = 2*dimfit2+1
x2=np.zeros([number2])   # k-point distance at parabolic fitting points #i
y2=np.zeros([number2])   # energies at parabolic fitting points #i
xv2 = np.zeros([3])     # used to calculate the k-point distance
for i in range(number2):
    BY = BK-dimfit2+i  # BY: the fitting point number in the files 
    xv2[0]= (K[BY][0]*a[0]+K[BY][1]*b[0]+K[BY][2]*c[0]) - (K[BK][0]*a[0]+K[BK][1]*b[0]+K[BK][2]*c[0])
    xv2[1]= (K[BY][0]*a[1]+K[BY][1]*b[1]+K[BY][2]*c[1]) - (K[BK][0]*a[1]+K[BK][1]*b[1]+K[BK][2]*c[1])
    xv2[2]= (K[BY][0]*a[2]+K[BY][1]*b[2]+K[BY][2]*c[2]) - (K[BK][0]*a[2]+K[BK][1]*b[2]+K[BK][2]*c[2])
    '''
    x[i]=np.sqrt(K[BY][0]**2+K[BY][1]**2-2.0*K[BY][0]*K[BY][1]*(-cos2a)+K[BY][2]**2)-np.sqrt(K[BK][0]**2+K[BK][1]**2-2.0*K[BK][0]*K[BK][1]*(-cos2a)+K[BK][2]**2)
    y[i]=BE[BY][BN]
    x[i]=np.sqrt(k[By][0]*a1)
    '''
    x2[i]=np.sqrt(xv2[0]**2+xv2[1]**2+xv2[2]**2)
    y2[i]=BE[BY][BN]  #BN: the band number of that fitting points
    if i < dimfit2 :
        x2[i]= -x2[i]

#---------------------------------------------------------------------------------------------------||

# --------------------------------------------------------------------------------------------- || 
# plot the whole point in the real calculation in red circle point to check the parabola shape. 
BN=367-1
dimfit3 = 10
number3 = 2*dimfit3+1
x3=np.zeros([number3])   # k-point distance at parabolic fitting points #i
y3=np.zeros([number3])   # energies at parabolic fitting points #i
xv3 = np.zeros([3])     # used to calculate the k-point distance
for i in range(number3):
    BY = BK-dimfit3+i  # BY: the fitting point number in the files 
    xv3[0]= (K[BY][0]*a[0]+K[BY][1]*b[0]+K[BY][2]*c[0]) - (K[BK][0]*a[0]+K[BK][1]*b[0]+K[BK][2]*c[0])
    xv3[1]= (K[BY][0]*a[1]+K[BY][1]*b[1]+K[BY][2]*c[1]) - (K[BK][0]*a[1]+K[BK][1]*b[1]+K[BK][2]*c[1])
    xv3[2]= (K[BY][0]*a[2]+K[BY][1]*b[2]+K[BY][2]*c[2]) - (K[BK][0]*a[2]+K[BK][1]*b[2]+K[BK][2]*c[2])
    '''
    x[i]=np.sqrt(K[BY][0]**2+K[BY][1]**2-2.0*K[BY][0]*K[BY][1]*(-cos2a)+K[BY][2]**2)-np.sqrt(K[BK][0]**2+K[BK][1]**2-2.0*K[BK][0]*K[BK][1]*(-cos2a)+K[BK][2]**2)
    y[i]=BE[BY][BN]
    x[i]=np.sqrt(k[By][0]*a1)
    '''
    x3[i]=np.sqrt(xv3[0]**2+xv3[1]**2+xv3[2]**2)
    y3[i]=BE[BY][BN]  #BN: the band number of that fitting points
    if i < dimfit3 :
        x3[i]= -x3[i]

#---------------------------------------------------------------------------------------------------||



#print (K[BK][2]*c[2])
# Fitting procedure begins here . 
param = curve_fit(func,x,y)
#print (param)  # print the parameter array
print ("effective mass value in free electron mass of fitting points:", 1.0/(2.0*param[0][0]*Hartree))   # print the effective mass value here 

            
# variables to plot the actual fitting points and fitting curve to used to check 

#xfit2 = np.linspace(x2[0],x2[number2-1],100)
#yfit2 = func(xfit2,param[0][0])

#param2 = curve_fit(func2,x_c,y_c)
#yfit3 = func2(xfit2,param2[0][0],param2[0][1],param2[0][2])
#print ("effective mass value in free electron mass of fitting points for no position extrema:", 1.0/(2.0*param2[0][1]*Hartree))   # print the effective mass value here 



#plt.tick_params(axis='x',which='both',labelbottom='off') 
#plt.tick_params(axis='y',which='both',labelleft='off')# labels along the bottom edge are off
#plt.xlim([-0.06,0.06])
#plt.xticks(np.arange(-0.02, 0.024, 0.02))
#plt.ylim([-0.04,0.0005])
#plt.yticks(np.arange(-0.012,0.0005,0.006))
#plt.ylim([-0.0005,0.012])
#plt.yticks(np.arange(0.,0.0122,0.006))

#plt.ylim([-0.02,0.001])
#plt.yticks(np.arange(-0.02,0.001,0.01))
#plt.ylim([-0.08,0.005])
#plt.yticks(np.arange(-0.08,0.001,0.04))


xfit = np.linspace(-0.045,0.045,100)
#yfit = func2(xfit,param2[0][0],param2[0][1],param2[0][2])
yfit2 = func(xfit,param[0][0])
#yfit_c = func2(xfit,param2[0][0],param2[0][1],param2[0][2])

print ("actual fitting points and fitting plot for check ")
#plt.plot(x4,y4-ymax2,'or',markersize=13)

plt.plot(x2,y2-ymax,'or',label = 'fit point',markersize=13)  # atually fitting points 
#plt.plot(x3,y3-ymax,'ob',label = 'fit point',markersize=13)
plt.plot(xfit,yfit2-ymax,'-g',label='fit curve two',linewidth=3.5)  # fitting curve by fitting procedure
#plt.plot(xfit2,poly1(xfit2)-ymax,'-g',label='fit curve two')

#plt.plot(xfit3,yfit5,'-b')
plt.tick_params(axis='both', which='major', labelsize=25)
#plt.tick_params(axis='x',which='both',labelbottom='off') 
#plt.tick_params(axis='y',which='both',labelleft='off')# labels along the bottom edge a
plt.xlim([-0.045,0.045])
plt.xticks(np.arange(-0.04, 0.042, 0.04))
#plt.ylim([-0.02,0.001])
plt.yticks(np.arange(-0.002,0.001,0.01))
plt.ylim([-0.004,0.06])
#plt.yticks(np.arange(0.0,0.061,0.03))
plt.savefig('fitting-check',dpi=600) #

```




# For non-parabolic bands
When the standard fitting script is unable to find a good fit, use the script below. This uses an alternative 'func2' fit where we do not input a guess for **FIT_PARAM**, we instead let the function find this. Note that when using this script the number for the VBM or CBM state (BN in the script) must be set twice. This first instance is either the VBM or CBM state number, the second instance is either this number minus 1 (for the VBM) or plus one (for the CBM). An example of a correct fit using this second method is shown below.

<img src="https://user-images.githubusercontent.com/8959058/30667413-b1c18df4-9e14-11e7-9a25-704c5a24e952.png">

```python
# -*- coding: utf-8 -*-
"""
Created on Fri Feb 26 14:33:45 2016

@author: tong
"""

import numpy as np
import matplotlib.pyplot as plt 
from scipy.optimize import curve_fit


# Unit conversion 
bohr = 1.88973     # Angstrom to Bohr 
Hartree = 0.0367493  # eV to Hartree 


#--------------------------------------------------------------------------------------------------------------------------
# Varible you shold change for different case 

# reciprocal lattice of the calculation cell, obtained from aimsplot easily. in (A^-1)
# I jsut copy paste there, for your convenicen, you may change that to an input arguments.
a = np.array([ 0.84610629 , 0.        ,  0.          ])/bohr
b = np.array([ 0.         ,0.9738202  ,0.     ])/bohr
c = np.array([0.          ,0.         , 1.01948456   ])/bohr
             
             
#parameters for fitting procedure 
BN = 368 - 1    #band need to calculated e.g. the band number you want to calculate effective mass
                #e.g: I want to calculate the first valence band, which is 738 band in FHI-AIMS, I set BN= 738-1
ymax = -1.04111  #0.48403 # ymax: the maximum of minimum of that band in the direction you want to fit.
dimfit = 8 # number of points to fit : 3 is good enough, 
#ymax2 =  -1.10295  #0.64169
def func(x,a):       # function used to fit
    return  -1.04111+a*x**2    # I manually changes the maximum values here, you can set an arguments here

def func2(x,a,b,c):
    return  a + b*(x+c)**2     # for the extrema not in the specialy k -point, should using these one to do the fitting
 
#def func3(x,b,c):
#    return -1.26346+b*x+c*x**2
   
# begin point and direction you want to calculate 
BK = 11 - 1        #the begin point : The specific point you want to calculate,  
                 # Usually the extrema point in the band output. BK = 11 -1 means the 11th k point in the band output file. 
                 
                 
                 
                 
                 
                 
#dire = 1                  # for example, in Band100*.file in (G-A direction), you set 21 segments in band calculation. 
                  # you can set BK=1, to stands for Gamma, and dire = 1 for G-A direction
                  # or you can set BK = 21, to stands for A, and dire= -1 for A-G direction 
                  # or you can set BK = 10 (if VBM at 10 points in G-A direction) and dire = 1 for G-A direction 


#Varible you shold change for different case 
#--------------------------------------------------------------------------------------------------------

# Read the band energy files from FHI-AIMS
b1 = np.loadtxt('band1002.out')

                      ## The following parameter is that you need to set before calculation.
dim1 = b1.shape[0]
dim2 = b1.shape[1]

dim_real = (dim2-4)/2  # The real energy values, obtained becasue FHI-AIMS format, 
                       # k-point number, kx, ky, kz, occ, energy, occ, energy, 





#setting the values for parabolic fitting, Energies BE, k-points coordinates. 
BE = np.zeros([dim1,dim_real])
K =  np.zeros([dim1,3])



#Given the numbers because of FHI-AIMS format k-point number, kx, ky, kz, occ, energy, occ, energy
for i in range(dim1):
    for j in range(int(dim_real)):
        BE[i][j] = b1[i][5+2*j]
        K[i][0]= b1[i][1]
        K[i][1]=b1[i][2]
        K[i][2]=b1[i][3]
        
#-----------------------------------------------------------------------------------------------------
#setting the values for specific parabokic fittings. 
# print the fitting points k-distance and value to check the fitting range (k-point distance) and ymax value 
number = 2*dimfit+1
x=np.zeros([number])   # k-point distance at parabolic fitting points #i
y=np.zeros([number])   # energies at parabolic fitting points #i
xv = np.zeros([3])     # used to calculate the k-point distance
for i in range(number):
    BY = BK-dimfit+i  # BY: the fitting point number in the files 
    xv[0]= (K[BY][0]*a[0]+K[BY][1]*b[0]+K[BY][2]*c[0]) - (K[BK][0]*a[0]+K[BK][1]*b[0]+K[BK][2]*c[0])
    xv[1]= (K[BY][0]*a[1]+K[BY][1]*b[1]+K[BY][2]*c[1]) - (K[BK][0]*a[1]+K[BK][1]*b[1]+K[BK][2]*c[1])
    xv[2]= (K[BY][0]*a[2]+K[BY][1]*b[2]+K[BY][2]*c[2]) - (K[BK][0]*a[2]+K[BK][1]*b[2]+K[BK][2]*c[2])
    '''
    x[i]=np.sqrt(K[BY][0]**2+K[BY][1]**2-2.0*K[BY][0]*K[BY][1]*(-cos2a)+K[BY][2]**2)-np.sqrt(K[BK][0]**2+K[BK][1]**2-2.0*K[BK][0]*K[BK][1]*(-cos2a)+K[BK][2]**2)
    y[i]=BE[BY][BN]
    x[i]=np.sqrt(k[By][0]*a1)
    '''
    x[i]=np.sqrt(xv[0]**2+xv[1]**2+xv[2]**2)
    y[i]=BE[BY][BN]  #BN: the band number of that fitting points
    if i < dimfit :
        x[i]= -x[i]
print ("k-point distance of fitting points:", x)    # print the k distance value of fitting points #i 
print ("Energies of BN of fitting points:", y)    # print the band(BN) energies value of fitting points #i at By an         

#-------------------------------------------------------------------------------------------------------


#-----------------------------------------------------------------------------------------------------
#setting the values for specific parabokic fittings for func2 case. 
# print the fitting points k-distance and value to check the fitting range (k-point distance) and ymax value 
number_c = dimfit
x_c=np.zeros([number_c])   # k-point distance at parabolic fitting points #i
y_c=np.zeros([number_c])   # energies at parabolic fitting points #i
xv_c = np.zeros([3])     # used to calculate the k-point distance
for i in range(number_c):
    BY = BK+i  # BY: the fitting point number in the files 
    xv_c[0]= (K[BY][0]*a[0]+K[BY][1]*b[0]+K[BY][2]*c[0]) - (K[BK][0]*a[0]+K[BK][1]*b[0]+K[BK][2]*c[0])
    xv_c[1]= (K[BY][0]*a[1]+K[BY][1]*b[1]+K[BY][2]*c[1]) - (K[BK][0]*a[1]+K[BK][1]*b[1]+K[BK][2]*c[1])
    xv_c[2]= (K[BY][0]*a[2]+K[BY][1]*b[2]+K[BY][2]*c[2]) - (K[BK][0]*a[2]+K[BK][1]*b[2]+K[BK][2]*c[2])
    '''
    x[i]=np.sqrt(K[BY][0]**2+K[BY][1]**2-2.0*K[BY][0]*K[BY][1]*(-cos2a)+K[BY][2]**2)-np.sqrt(K[BK][0]**2+K[BK][1]**2-2.0*K[BK][0]*K[BK][1]*(-cos2a)+K[BK][2]**2)
    y[i]=BE[BY][BN]
    x[i]=np.sqrt(k[By][0]*a1)
    '''
    x_c[i]=np.sqrt(xv_c[0]**2+xv_c[1]**2+xv_c[2]**2)
    y_c[i]=BE[BY][BN]  #BN: the band number of that fitting points
#    if i < dimfit :
#        x[i]= -x[i]
print ("k-point distance of fitting points for correction:", x_c)    # print the k distance value of fitting points #i 
print ("Energies of BN of fitting points for correction case:", y_c)    # print the band(BN) energies value of fitting points #i at By an         

#-------------------------------------------------------------------------------------------------------




# --------------------------------------------------------------------------------------------- || 
# plot the whole point in the real calculation in red circle point to check the parabole shape. 

dimfit2 = 10
number2 = 2*dimfit2+1
x2=np.zeros([number2])   # k-point distance at parabolic fitting points #i
y2=np.zeros([number2])   # energies at parabolic fitting points #i
xv2 = np.zeros([3])     # used to calculate the k-point distance
for i in range(number2):
    BY = BK-dimfit2+i  # BY: the fitting point number in the files 
    xv2[0]= (K[BY][0]*a[0]+K[BY][1]*b[0]+K[BY][2]*c[0]) - (K[BK][0]*a[0]+K[BK][1]*b[0]+K[BK][2]*c[0])
    xv2[1]= (K[BY][0]*a[1]+K[BY][1]*b[1]+K[BY][2]*c[1]) - (K[BK][0]*a[1]+K[BK][1]*b[1]+K[BK][2]*c[1])
    xv2[2]= (K[BY][0]*a[2]+K[BY][1]*b[2]+K[BY][2]*c[2]) - (K[BK][0]*a[2]+K[BK][1]*b[2]+K[BK][2]*c[2])
    '''
    x[i]=np.sqrt(K[BY][0]**2+K[BY][1]**2-2.0*K[BY][0]*K[BY][1]*(-cos2a)+K[BY][2]**2)-np.sqrt(K[BK][0]**2+K[BK][1]**2-2.0*K[BK][0]*K[BK][1]*(-cos2a)+K[BK][2]**2)
    y[i]=BE[BY][BN]
    x[i]=np.sqrt(k[By][0]*a1)
    '''
    x2[i]=np.sqrt(xv2[0]**2+xv2[1]**2+xv2[2]**2)
    y2[i]=BE[BY][BN]  #BN: the band number of that fitting points
    if i < dimfit2 :
        x2[i]= -x2[i]

#---------------------------------------------------------------------------------------------------||

# --------------------------------------------------------------------------------------------- || 
# plot the whole point in the real calculation in red circle point to check the parabole shape. 
BN=367-1
dimfit3 = 10
number3 = 2*dimfit3+1
x3=np.zeros([number3])   # k-point distance at parabolic fitting points #i
y3=np.zeros([number3])   # energies at parabolic fitting points #i
xv3 = np.zeros([3])     # used to calculate the k-point distance
for i in range(number3):
    BY = BK-dimfit3+i  # BY: the fitting point number in the files 
    xv3[0]= (K[BY][0]*a[0]+K[BY][1]*b[0]+K[BY][2]*c[0]) - (K[BK][0]*a[0]+K[BK][1]*b[0]+K[BK][2]*c[0])
    xv3[1]= (K[BY][0]*a[1]+K[BY][1]*b[1]+K[BY][2]*c[1]) - (K[BK][0]*a[1]+K[BK][1]*b[1]+K[BK][2]*c[1])
    xv3[2]= (K[BY][0]*a[2]+K[BY][1]*b[2]+K[BY][2]*c[2]) - (K[BK][0]*a[2]+K[BK][1]*b[2]+K[BK][2]*c[2])
    '''
    x[i]=np.sqrt(K[BY][0]**2+K[BY][1]**2-2.0*K[BY][0]*K[BY][1]*(-cos2a)+K[BY][2]**2)-np.sqrt(K[BK][0]**2+K[BK][1]**2-2.0*K[BK][0]*K[BK][1]*(-cos2a)+K[BK][2]**2)
    y[i]=BE[BY][BN]
    x[i]=np.sqrt(k[By][0]*a1)
    '''
    x3[i]=np.sqrt(xv3[0]**2+xv3[1]**2+xv3[2]**2)
    y3[i]=BE[BY][BN]  #BN: the band number of that fitting points
    if i < dimfit3 :
        x3[i]= -x3[i]

#---------------------------------------------------------------------------------------------------||



#print (K[BK][2]*c[2])
# Fitting procedure begins here . 
param = curve_fit(func,x,y)
#print (param)  # print the parameter array
print ("effective mass value in free electron mass of fitting points:", 1.0/(2.0*param[0][0]*Hartree))   # print the effective mass value here 

            
# variables to plot the actuall fitting points and fitting curve to used to check 

#xfit2 = np.linspace(x2[0],x2[number2-1],100)
#yfit2 = func(xfit2,param[0][0])

param2 = curve_fit(func2,x_c,y_c)
#yfit3 = func2(xfit2,param2[0][0],param2[0][1],param2[0][2])
print ("effective mass value in free electron mass of fitting points for no position extrema:", 1.0/(2.0*param2[0][1]*Hartree))   # print the effective mass value here 



#plt.tick_params(axis='x',which='both',labelbottom='off') 
#plt.tick_params(axis='y',which='both',labelleft='off')# labels along the bottom edge are off
#plt.xlim([-0.06,0.06])
#plt.xticks(np.arange(-0.02, 0.024, 0.02))
#plt.ylim([-0.04,0.0005])
#plt.yticks(np.arange(-0.012,0.0005,0.006))
#plt.ylim([-0.0005,0.012])
#plt.yticks(np.arange(0.,0.0122,0.006))

#plt.ylim([-0.02,0.001])
#plt.yticks(np.arange(-0.02,0.001,0.01))
#plt.ylim([-0.08,0.005])
#plt.yticks(np.arange(-0.08,0.001,0.04))


xfit = np.linspace(-0.045,0.045,100)
#yfit = func2(xfit,param2[0][0],param2[0][1],param2[0][2])
yfit2 = func(xfit,param[0][0])
yfit_c = func2(xfit,param2[0][0],param2[0][1],param2[0][2])

print ("actual fitting points and fitting plot for check ")
#plt.plot(x4,y4-ymax2,'or',markersize=13)

plt.plot(x2,y2-ymax,'or',label = 'fit point',markersize=13)  # atually fitting points 
plt.plot(x3,y3-ymax,'ob',label = 'fit point',markersize=13)
#plt.plot(xfit,yfit2-ymax,'-g',label='fit curve two',linewidth=3.5)  # fitting curve by fitting procedure
plt.plot(xfit,yfit_c-ymax,'-g',label='fit curve two',linewidth=3.5)  # fitti
#plt.plot(xfit2,poly1(xfit2)-ymax,'-g',label='fit curve two')

#plt.plot(xfit3,yfit5,'-b')
plt.tick_params(axis='both', which='major', labelsize=25)
#plt.tick_params(axis='x',which='both',labelbottom='off') 
#plt.tick_params(axis='y',which='both',labelleft='off')# labels along the bottom edge a
plt.xlim([-0.045,0.045])
plt.xticks(np.arange(-0.04, 0.042, 0.04))
plt.ylim([-0.02,0.001])
plt.yticks(np.arange(-0.02,0.001,0.01))
#plt.ylim([-0.004,0.06])
#plt.yticks(np.arange(0.0,0.061,0.03))
plt.savefig('fitting-check',dpi=600) #

```
