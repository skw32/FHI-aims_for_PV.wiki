This page contains a very basic python script to allow for quick and easy conversion between geometry input files for FHI-aims or VASP software packages. Something I have not yet used, but I believe would be a more powerful tool than my script, is <a href="http://openbabel.org/wiki/Main_Page">Open Babel</a>.

## Using Transformer
**Bug?:** Seems to have issues when coordinates are not in Cartesians? (i.e for fractional)

This python script uses [Transformer](https://github.com/JMSkelton/Transformer) libraries written by J. M. Skelton. An example use would be:

### FHI-aims to vasp
`python3 Transformer_convert_geom.py -i geometry.in -f aims -o POSCAR`

### Transformer_convert_geom.py
```python
# For command line arguments
from optparse import OptionParser

# Routines from Transformer
from Transformer.IO.AIMS import ReadAIMSGeometryFile;
from Transformer.IO.VASP import ReadPOSCARFile;
from Transformer.IO.AIMS import WriteAIMSGeometryFile;
from Transformer.IO.VASP import WritePOSCARFile;
from Transformer.Constants import AtomicNumberToSymbol;

parser = OptionParser()
parser.add_option("-i",
                  action="store", type="string", dest="input_file", default="geometry.in",
                  help="The filename for your input geometry file. Default is geometry.in.")
parser.add_option("-f",
                  action="store", type="string", dest="format", default="aims",
                  help="Set the format of geometry files to either vasp or aims. Default is aims.")
parser.add_option("-o",
                  action="store", type="string", dest="output_file", default="POSCAR",
                  help="The filename for your output geometry file. Default is POSCAR.")
(options, args) = parser.parse_args()

# Reading in command line inputs
geom_file = options.input_file
geom_in_format = options.format
output_name = options.output_file

if (geom_in_format == "aims"):
  structure = ReadAIMSGeometryFile(geom_file);
else:
  structure = ReadPOSCARFile(geom_file);

if (geom_in_format == "aims"):
  out_geom_file = WritePOSCARFile(structure, output_name, None);
else:
  out_geom_file = WriteAIMSGeometryFile(structure, output_name, None);
```


***


## Using ase
For this short script, you need to install the [ase](https://wiki.fysik.dtu.dk/ase/install.html) libraries. The script uses command line arguments, examples below convert between vasp and FHI-aims geometry files. Note that you need only specify the format for your input file, the script will automatically assume the other for the output. i.e if you input a geometry file for FHI-aims it will assume you want to write a POSCAR.

**Bug noticed:** Ase script appears to not write species before coordinates when converting from aims to vasp format, just at the top of the file (title line which is read as a comment in vasp).

### vasp to FHI-aims
`python3 convert-geom.py -i CZTS_POSCAR -f vasp -o CZTS.in`

### FHI-aims to vasp
`python3 convert-geom.py -i CZTS.in -f aims -o CZTS_POSCAR`

### convert-geom.py
```python
import ase.io
from optparse import OptionParser

parser = OptionParser()
parser.add_option("-i",
                  action="store", type="string", dest="input_file", default="POSCAR",
                  help="The filename for the input geometry file you wish to convert. Default is POSCAR.")
parser.add_option("-f",
                  action="store", type="string", dest="format", default="vasp",
                  help="Set the format of geometry files to either vasp or aims. Default is vasp.")
parser.add_option("-o",
                  action="store", type="string", dest="output_file", default="geometry.in",
                  help="The filename for the output geometry file you wish to write. Default is geometry.in.")
(options, args) = parser.parse_args()

# Reading in command line inputs
geom_read = options.input_file
geom_format = options.format
geom_write = options.output_file

structure = ase.io.read(geom_read, format=geom_format)
if (geom_format == "aims"):
  format_out = "vasp"
if (geom_format == "vasp"):
  format_out = "aims"
structure.write(geom_write, format=format_out)

```