Welcome to the MeshmerizeMe wiki!

# Summary 
MeshmerizeMe is a software for the creation of geometry files for use with IB2d and IBAMR. As input, the software uses an input2d file formatted in the IB2d style as well as an svg file with paths designating the desired boundaries. MeshmerizeMe will parse these files and write a *.vertex file that describes that same geometry.

This repository also includes software to view the created vertices with Python's matplotlib. This can be used to check that the vertices were created as desired.


# Usage
1. Open the repository folder with a terminal emulator. At the prompt, type
    ```
    $python MeshmerizeMe.py
    ```
    and hit enter to start the program.  

1. Click on "Open Files" to load the input2d and svg files.

The software then proceeds automatically to generate the vertex file.