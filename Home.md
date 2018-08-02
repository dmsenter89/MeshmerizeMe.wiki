Welcome to the MeshmerizeMe wiki!

# Summary 
MeshmerizeMe is a software for the creation of 2D geometry files for use with [IB2d](https://github.com/nickabattista/IB2d) and [IBAMR](https://github.com/IBAMR/IBAMR). The software comes with two main scripts that will be installed into your system's path:

- ContourizeMe: read in an image file and use automatic edge detection to extract contours of interest into an SVG file.
- MeshmerizeMe: processes SVG files and IB2d style `input2d` files to create *.vertex files describing the geometry of the SVG file at the appropriate resolution.

The MeshmerizeMe script also includes a tool that uses Matplotlib to allow the user to plot the geometry created by MeshmerizeMe to visually verify. 

# Dependencies
MeshmerizeMe is a Python script written for Python 3.x but also supports Python 2.7.x. It requires the following external dependencies to work properly:

- [**Matplotlib**](https://pypi.python.org/pypi/matplotlib/2.0.2): For the plotting of the created vertices.
- [**Numpy**](https://pypi.python.org/pypi/numpy/1.13.0): Uses linspace.
- **SciKit**
- [**Svgpathtools**](https://pypi.org/project/svgpathtools/): to edit and parse SVG paths.
- [**Tqdm**](https://pypi.python.org/pypi/tqdm/4.14.0): for the progress bar when making vertices.


## For Linux Users
Try your package manager or pip to install the dependencies.

## For Mac and Windows Users
All but two of the libraries used are included with Anaconda. To install tqdm use conda:
```
conda install tqdm
```
The svg.path library needs to be installed with pip:
``` 
pip install svg.path
```

# Basic Usage

```
MeshmerizeMe.py [-h] [--gui] [-i | -p] [fname [fname ...]]

Welcome to MeshmerizeMe. MeshmerizeMe is a Python script intended to assist
with creating geometries for fluid simulations using IBAMR and IB2d. It uses a
user-supplied SVG file and input2d file to create .vertex files, and can plot
the same.

positional arguments:
  fname             Path to file(s) for processing. If omitted, program will
                    run in batch-processing mode.

optional arguments:
  -h, --help        show this help message and exit
  --gui             Start GUI mode. Ignores other parameters.
  -i, --input-file  Mesh SVG file(s). Default option. Exclusive with plot.
  -p, --plot        Plot existing .vertex file(s). Exclusive with input-file.

Note that the file argument is optional. If no file is specified on the
commandline the program will start in batch mode. If the user supplies the
path to one or more file(s) on the commandline, MeshmerizeMe will proceed to
process them.
```
For detailed usage, check out [[The MeshmerizeMe Script]].