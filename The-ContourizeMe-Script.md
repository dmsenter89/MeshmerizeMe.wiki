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

Threshholding is used to identify the OOI in the image. By adjusting the sliders, the user is determining the values that scale values that most closely correspond to the OOI. ContourizeMe then runs edge detection on this OOI. The currently identified OOI is indicated by the bright green line(s) in the image preview window.

### Operations

ContourizeMe implements three main parameterizations (grayscale, RGB, HSV) which can be selected with a drop-down menu. The result of this parameterization can be viewed by clicking *Show transformed image*. In addition to these parameterizations, the user can select various blurring filters using the *Transforms* button. The available filters are 

- [average blur](https://en.wikipedia.org/wiki/Box_blur)
- [Gaussian blur](https://en.wikipedia.org/wiki/Gaussian_blur)
- [median blur](https://en.wikipedia.org/wiki/Median_filter)
- [bilateral filter](https://en.wikipedia.org/wiki/Bilateral_filter).

Each of these can be applied to obscure noise in the source image. Multiple transforms may be applied successively to improve the quality of the source image.

The *Plot* operation will generate a plot of the Bezier curves found by the edge detection algorithm. This gives a preview of the SVG that will be generated. Creating this plot may take a moment, so please be patient after pressing the button.

The SVG is saved by clicking the *Save to SVG* button.