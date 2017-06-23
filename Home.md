Welcome to the MeshmerizeMe wiki!

# Summary 
MeshmerizeMe is a software for the creation of geometry files for use with IB2d and IBAMR. As input, the software uses an input2d file formatted in the IB2d style as well as an svg file with paths designating the desired boundaries. MeshmerizeMe will parse these files and write a *.vertex file that describes that same geometry.

MeshmerizeMe also includes a tool that uses Matplotlib to allow the user to plot the geometry created by MeshmerizeMe.

# Dependencies
MeshmerizeMe is a Python script written for Python 3.x. In addition, it requires the following dependencies to work properly:

- [**PyQt5**](https://pypi.python.org/pypi/PyQt5/5.8.2): for the GUI to work.
- [**Matplotlib**](https://pypi.python.org/pypi/matplotlib/2.0.2): For the plotting of the created vertices.
- [**Numpy**](https://pypi.python.org/pypi/numpy/1.13.0): Uses linspace.
- [**Svg.Path**](https://pypi.python.org/pypi/svg.path): to parse the SVG paths.
- [**Tqdm**](https://pypi.python.org/pypi/tqdm/4.14.0): for the progress bar when making vertices.


## For Linux Users
Try your package manager or pip to install the dependencies.

## For Windows Users
All but two of the libraries used are included with Anaconda. To install the remaining use `conda`, e.g.
```
conda install tqdm
```
The `svg.path` library needs to be installed with pip:
``` 
pip install svg.path
```

# Usage
1. Open the repository folder with a terminal emulator. At the prompt, type
    ```
    $python MeshmerizeMe.py
    ```
    and hit enter to start the program.  

1. Click on "Load SVG" to load the svg file you'd like to process. The corresponding `input2d` file must be in the same folder as the SVG and will be found and loaded automatically.

1. The software then proceeds to automatically generate the vertex file in the same folder as the svg and input2d files.

1. The created geometry can be viewed by clicking `File->View Geometry`. The user then selects the `*.vertex` file to be plotted. The input2d file corresponding to that vertex file should be in the same folder. A matplotlib window will open with the vertex points plotted on a window sized according to the settings in the input2d file.