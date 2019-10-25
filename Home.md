Welcome to the MeshmerizeMe wiki!

# Summary 
MeshmerizeMe is a software for the creation of 2D geometry files for use with [IB2d](https://github.com/nickabattista/IB2d) and [IBAMR](https://github.com/IBAMR/IBAMR). The software comes with two main scripts that will be installed into your system's path:

- ContourizeMe: provides a graphical interface to automatically extract contours from an image into an SVG file based on adjustable parameters.
- MeshmerizeMe: creates *.vertex files describing the geometry of SVG images at the appropriate resolution according to an IB2d style `input2d` file. This script can also plot the resulting vertices for visual verification of their accuracy.

## Usage:
To convert image files into the intermediate SVG format, call the 
`ContourizeMe` script. It will start a GUI for extracting contours. 

```
usage: ContourizeMe [-h] [--movie MOVIE] [--scale SCALE] image

allows the user to slide to values for 8-bit pixel thresholding

positional arguments:
  image

optional arguments:
  -h, --help     show this help message and exit
  --movie MOVIE
  --scale SCALE
```

Call the `MeshmerizeMe` script to mesh the resulting SVG files.

```
usage: MeshmerizeMe [-h] [-i | -p] [fname [fname ...]]

Welcome to MeshmerizeMe. MeshmerizeMe is a Python script intended to assist
with creating geometries for fluid simulations using IBAMR and IB2d. It uses a
user-supplied SVG file and input2d file to create .vertex files, and can plot
the same.

positional arguments:
  fname             Path to file(s) for processing. If omitted, program will
                    run in batch-processing mode.

optional arguments:
  -h, --help        show this help message and exit
  -i, --input-file  Mesh SVG file(s). Default option. Exclusive with plot.
  -p, --plot        Plot existing .vertex file(s). Exclusive with input-file.

Note that the file argument is optional. If no file is specified on the
commandline the program will start in batch mode. If the user supplies the
path to one or more file(s) on the commandline, MeshmerizeMe will proceed to
process them.
```
