Welcome to the MeshmerizeMe wiki!

# Summary 
MeshmerizeMe is a software for the creation of geometry files for use with IB2d and IBAMR. As input, the software uses an input2d file formatted in the IB2d style as well as an svg file with paths designating the desired boundaries. MeshmerizeMe will parse these files and write a *.vertex file that describes that same geometry.

MeshmerizeMe also includes a tool that uses Matplotlib to allow the user to plot the geometry created by MeshmerizeMe.

# Dependencies
MeshmerizeMe is a Python script written for Python 3.x. In addition, it requires the following dependencies to work properly:

- [**PyQt5**](https://www.riverbankcomputing.com/software/pyqt/download5): for the GUI to work.
- [**Svg.Path**](https://pypi.python.org/pypi/svg.path): to parse the SVG paths.
- [**Matplotlib**](http://matplotlib.org/): For the plotting of the created vertices.

Aside from svg.path, the other dependencies are included with the Anaconda installation (recommended for Windows users). The svg.path library can be installed from [pip](https://pypi.python.org/pypi/svg.path) or (for Arch Linux users) from the [AUR](https://aur.archlinux.org/packages/python-svg.path/).



# Usage
1. Open the repository folder with a terminal emulator. At the prompt, type
    ```
    $python MeshmerizeMe.py
    ```
    and hit enter to start the program.  

1. Click on "Open Files" to load the input2d and svg files.

The software then proceeds automatically to generate the vertex file.