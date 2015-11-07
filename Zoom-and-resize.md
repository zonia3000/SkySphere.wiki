## Zoom

There are 2 zoom functions:

* <code>sky.zoom(zoomFactor)</code>: zoom the sphere multiplying the current radius to the zoomFactor;
* <code>sky.absoluteZoom(zoomFactor)</code>: zoom the sphere relying on its initial radius.

## Canvas resize

Canvas and its content can be resized using:

<pre>sky.setContainerSize(width, height, resize, paddingPercentage)</pre>

Parameters:

* **width**: new width of the container in pixel;
* **height**: new height of the container in pixel;
* **resize**: optional boolean to indicate if we want to adapt the sphere to the container size after container resizing.
* **paddingPercentage** percentage (from 0 to 1) of canvas size to leave empty between sphere and container border.

**WARNING**: to avoid problems with canvas use always this function to resize it and don't set its dimensions by css. For more info read [this stackoverflow.com question](http://stackoverflow.com/questions/2588181/canvas-is-stretched-when-using-css-but-normal-with-width-height-properties).