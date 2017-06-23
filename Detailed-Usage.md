# TL;DR
The software is a Python script and comes with a shebang line. To create a mesh for the file simple.svg from the script folder (supplied with the repo), simply use one of these commands:
```
$ python MeshmerizeMe.py simple.svg
$ ./MeshmerizeMe.py simple.svg
```
That's it! Just make sure an input2d file is also present (one supplied with the repo for testing purposes).  

# Basic Usage - Command-line
MeshmerizeMe has two main command-line switches: `-i` or `--input-file` and `-p` or `--plot`. If neither is supplied, MeshmerizeMe will assume that you wanted `-i`. The switch is followed by one or more filenames, e.g.
```
$ ./MeshmerizeMe.py -i /home/user/test1/file1.svg /home/user/test2/file2.svg
```
and so forth. MeshmerizeMe also features a batch-processing mode. If the filenames are omitted it will read files from stdin instead. For example, if you have a text file called myfiles.txt which has multiple files and paths (1 per line), you can call MeshmerizeMe as follows:
```
$ ./MeshmerizeMe.py -i < myfiles.txt
```
Both modes function the same if the plotting option (`-p`) is specified. There's only one difference in plotting: if you specify the filenames on the command-line, each plot will be displayed. If you use batch-processing, the plots will be written to a png-file in the same folder as the .vertex files you plotted.

# Basic Usage - GUI
MeshmerizeMe also comes with a simple GUI, which may be deprecated in the future. To invoke the GUI, use the appropriate switch:
```
$ ./MeshmerizeMe.py --gui
```
To create a vertex file, click `File->Load SVG` and select a valid SVG file in the file dialog. To plot a vertex file, use `File->View Geometry (Lag Pts)` and select a valid .vertex file. Simple as that.

# Some Notes
Either give MeshmerizeMe *absolute paths* or paths that are relative to MeshmerizeMe, in which case you want to run the script from the folder in which you have stored the program. 

The script assumes that each svg or vertex file is provided with an input2d, and the output (the .vertex file) will be named after the `string_name` variable in the input2d file. That means that if you have two (or more) svgs that are similar and use the same input2d file, you need to have them in separate folders or the vertex file will be overwritten each time a new SVG is processed. In other words, if your folder looks like this:
```
$ ls
file1.svg file2.svg input2d
```
then after running MeshmerizeMe you would only have *one* .vertex file. Instead, you'd want it to look like this:
```
$ tree
.
├── experiment1
│   ├── file1.svg
│   └── input2d
└── experiment2
    ├── file2.svg
    └── input2d

2 directories, 4 files
```

# Creating a File for Batch Processing
For batch processing, you should generate a file with absolute paths. Suppose you have several folders with svg files in `/home/yourusername/research`. I would recommend the following commands to generate the file:
```
$ cd ~/research/
$ find $PWD -iname "*svg" > /path/to/MeshmerizeMe/myexperiments.txt
```
You can verify that the paths look correct:
```
$ cat /path/to/MeshmerizeMe/myexperiments.txt
/home/yourusername/research/experiment2/file2.svg
/home/yourusername/research/experiment4/file4.svg
/home/yourusername/research/experiment3/file3.svg
/home/yourusername/research/experiment1/file1.svg
```
Then all you need to do to run the experiments is this:
```
$ cd /path/to/MeshmerizeMe/
$ ./MeshmerizeMe.py < myexperiments.txt
```

