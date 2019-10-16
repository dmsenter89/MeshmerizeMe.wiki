# Usage

ContourizeMe is a GUI script that is invoked from the command line. The main argument to ContourizeMe is the path to the image file the user would like to detect edges in.  

```
usage: ContourizeMe [-h] [--movie MOVIE] [--scale SCALE] image

allows the user to slide to a values for 8-bit pixel thresholding

positional arguments:
  image

optional arguments:
  -h, --help     show this help message and exit
  --movie MOVIE
  --scale SCALE
```

# The GUI

When invoked, ContourizeMe will open two windows - the main window through which you can interact with ContourizeMe, as well as a preview window which will display the chosen image as well as the detected contour in bright green.

## Main Window
The main window when started looks like this:

![Main Window](img/ct_Main.png)

The top part of the GUI contains a total of six sliders used for threshhold selection. Their usage depends on the selected parameterization. The labels will update depending on the selected parameterization.

- Grayscale (default): only the two left-most sliders will be active. They represent the lower and upper threshhold bounds, respectively.
- RGB: the left two sliders represent the lower and upper red-scale bounds, the middle two represent the green-scale bounds, and the right two sliders represent the blue-scale bounds.
- HSV: the left two sliders represent the lower and upper hue-scale bounds, the middle two represent the saturation-scale bounds, and the right two sliders represent the value-scale bounds.