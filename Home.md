Welcome to the MeshmerizeMe wiki!

# Summary 
MeshmerizeMe is a software for the creation of geometry files for use with IB2d and IBAMR. As input, the software uses an input2d file formatted in the IB2d style as well as an svg file with paths designating the desired boundaries. MeshmerizeMe will parse these files and write a *.vertex file that describes that same geometry.

MeshmerizeMe also includes a tool that uses Matplotlib to allow the user to plot the geometry created by MeshmerizeMe.

This is an early prototype of the software. Handling of various SVG files will be improved in the future. I'm also looking into writing the application in C++ for increased speed.

# Dependencies
MeshmerizeMe is a Python script written for Python 3.x. It requires the following external dependencies to work properly:

- [**PyQt5**](https://pypi.python.org/pypi/PyQt5/5.8.2): for the GUI to work.
- [**Matplotlib**](https://pypi.python.org/pypi/matplotlib/2.0.2): For the plotting of the created vertices.
- [**Numpy**](https://pypi.python.org/pypi/numpy/1.13.0): Uses linspace.
- [**Svg.Path**](https://pypi.python.org/pypi/svg.path): to parse the SVG paths.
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
For detailed usage, check out [[Detailed Usage]].