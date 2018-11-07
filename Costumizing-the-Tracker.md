MWT was designed to have an open implementation that can be easily costumized. This can is done by expanding functions according to the user's needs.

### Data Input
Our dataset is formatted in a costum dataformat, binary `.dat` files. Rather than converting these files to standard video formats, the function `LoadFrame` has a switch statment for `.dat` files so that data conversion is not necessary. Another dataset of ours had another costum format, wherein the videos were saved in matlab structs.

To include other data formats, simply expand the switch statement with a new entry, that would load a frame from the new dataset as a 2D (gray-scale) array.

The tracker further needs metadata like the number of frames, frame width and frame heigth. These are loaded in the function `getMetaData`. The meta-properties are inherent to standard video objects, but not to our format. Which is why the function is set to load an external file containing the necessary information. When extending the function `LoadFrame` to read new formats, make sure the function `getMetaData` will read the required information properly as well.

### Background extraction
Video background (environmental objects) are extracted by the function `ObjectDetection`, which samples the video at a preset number of times and uses a preset threshold to extract the background (as set in `ParameterSetup`). In our case, the setup is defined by a gap, which by definition has no objects in it. To account for this, the function `CostumBackground` detects the gap and cleans the space in between. 
Use this function to optimise background extraction before tracking (can be accessed trough `ParameterSetup`).

### Post processing
After raw tracking is done, the data is saved in `#_Annotations_Tracker.mat`. For our data several post-processing steps were desired; Trace filtering based on distance to nose, Polynomial fitting to the raw traces gathering metadata and manual annotations. To this end, the function `compiledata` can take in several arguments to combine all available data and prepare it for analysis. See it's description for usage.