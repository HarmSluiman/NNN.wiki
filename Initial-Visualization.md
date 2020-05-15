# Visualization concepts
Three dimensional views of the system can assist in understanding the interactions within the system. Similar to an MRI, the 3D image view is intended to provide a minimum of 3 perspectives of a "Space" instance. The rendering will simply be a set of 3 2D renderings. Given 3 axis of X, Y and Z, or width, height and depth respectively, and example orientation of a human head, the following are provided. Each is rendered as the accumulation of the locations at a point on the third axis.

![CubeHead](https://github.com/HarmSluiman/NNN/blob/master/design/overview/cubeheadAxis.png)

The front has a width or X axis across horizontal dimension of the face, and height or Y as the vertical dimension. 

The top view uses the same X dimension for width, and the depth or Z axis and the vertical dimension. This places the front at the bottom of the view and the back at the top.

The side view is on the "left" and uses Z as the horizontal axis and Y ans the vertical axis. This places the front on the right, the back on the left, and the top at the top.

In later implementations the visual framework will allow the user to step into the layers of the view.

Locations as noted elsewhere in this wiki, emanate from a 0:0:0 central point on in positive and negative directions on each axis. In all of these views, 0:0:0 may occur anywhere depending on the used locations because at this time the view centers based on the maximum positions in each direction of the axis being viewed. For example if the X dimension values used are -10 and +10 with other values in between the view will be scaled to be 20 increments on that axis, and zero would be in the middle. However if the range is from +10 to +40, the scale would still be 20 and the midpoint would represent 30.

## Grey Matter View
As given in the example above, the grey matter is used as an approximation of the brain. All three of the example views are provided.

## Retinal View
For the retina, it is mainly of interest to observe the stimulating image and the resulting optic nerve stimulation. In this case the structure is arrange in a relatively thin space, because stimulation is received completely on a 2D space and a fixed relatively small number of cell structures bridge to a smaller but still large 2D space that represents the optic nerve stimulation.
