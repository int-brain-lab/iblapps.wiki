## Loading in data
### IBL users

Upon launching, the GUI automatically finds subjects within the IBL that have probe tracing completed. To select a subject, click on the subject drop down list in the top right hand corner and scroll through to find the subject of interest ([see figure below](ephys_gui)). A list of sessions for the chosen subject and previous alignments associated with each session will then be loaded into the second and third drop down menus respectively. If this is the first time an alignment is being conducted for a session the only alignment option will be _original_. If, however, the session has been previously aligned, it is possible to initiate the GUI from the previous alignment. Once the drop down options have been chosen, click on the **Get Data** button to download the data. The GUI automatically downloads all data necessary and once loaded plots should appear.

For issues regarding loading data into the GUI please refer to the [troubleshooting section]

### External users
Once the GUI has launched you will see a button in top right hand corner with the symbol **...** (note this will be in place of the subject drop down list indicated in the layout figure below). Click on this button and navigate to the folder where the input data is stored. Once you have selected the folder click the **Get Data** to load the data into the GUI.

## Overview of Layout
The GUI comprises four main figure areas.

### Figure 1### Layout
The GUI comprises four main figure areas. 

![ephys_gui](https://github.com/int-brain-lab/iblapps/tree/master/atlaselectrophysiology/ephys_atlas_image.png)

#### Figure 1 - Ephys Figure
The first figure contains three panels which display electrophysiology data in the form of:

* Image Plots (2D representation of data in image or scatter plots)
* Line Plots (1D representation of data in a line plot)
* Probe Plots (2D representation of data as a heatmap overlaid on the Neuropixel 3B geometry)
 
 Different types of data can be viewed in each of the panels and the available options can be seen by clicking on the **Image Plots**, 
 **Line Plots** and **Probe Plots** menu bar. The display in each panel can be changed by clicking through the options in each menu bar or 
 by using the shortcut Alt+ 1, Alt + 2, Alt + 3, for the image, line and probe plots respectively.
 
 The order of the panels can also be rearranged by changing the view (under the **Display Options** menu bar) or by
 pressing, Shift + 1, Shift + 2 or Shift + 3.
 
 #### Figure 2 - Histology  Figure
 The second figure displays the brain regions through which the traced probe track passes (the trajectory). It is split into 
 three panels, which display, from left to right,
 * Scaled brain regions
 * Scale factor applied to brain regions - represented as heatmap
 * Original (unscaled) brain regions - for reference

The black dotted lines on the left and right panels indicated the location along the trajectory of the first and last
electrode. The labels overlaid on the brain regions can be toggled on and off using Shift + L

The actual scale factor value is displayed in the title of the colorbar (top of figure) when hovering over a region on
the scale factor plot.
 
 #### Figure 3 - Slice Figure
The third figure displays a tilted slice through the brain. The tilt of the slice displayed is determined by the line
of best fit through the traced points. Overlaid on the slice is a black line linking the traced points (the trajectory) 
and the location of the electrodes on the Neuropixel probe along this trajectory (red points). When reference lines are added
to the Ephys and Histology figures, they are displayed as black dotted lines perpendicular to the local trajectory.
The collection of lines and points overlaid on the slice figure can be toggled on and off using Shift + C.

There are three options for the tilted slice displayed (changed using Alt+ 4):
* Slice taken from red channel of histology image
* Slice taken from allen brain atlas
* Slice taken from allen brain atlas annotation

The intensity of the slice images can be changed using the intensity scale bar located on the right hand side of the figure.

#### Figure 4 - Fit Figure
The fourth figure provides a 2D representation of the scaling applied along the depth of the trajectory. Coordinates
are relative to the location of the most ventral electrode. Three lines are displayed in this figure
* Reference line (black dotted line) - reference for when no fit/scaling is applied
* Fit line (blue solid line) - piecewise fit along depth of trajectory
* Linear fit line (red dotted line) - linear fit along depth of trajectory (only present when two or more reference lines
are implemented) 
### Figure 2
### Figure 3
### Figure 4

## Alignment
### Reference Lines
### One reference line
### Two reference lines
### Three or more reference lines
### Deleting reference lines

## Completion