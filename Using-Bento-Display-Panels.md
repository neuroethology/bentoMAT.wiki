Bento displays data in a set of synchronized Panels, whose visibility can be turned on/off by selecting `Toggle object visibility` from the `Display` menu, or pressing <kbd>Ctrl</kbd>+<kbd>v</kbd>.

![Panel visibility demo](https://github.com/annkennedy/bento/blob/master/docs/panels_demo.gif?raw=true)

The list of available panels will depend on what data is loaded into Bento, but can include the following:

* **fineAnnot**: annotations in all channels in a window around the current frame (off by default).
* **scatter**: enabled when you create a [2D projection](https://github.com/annkennedy/bento/wiki/Plotting-2D-projections-of-neural-data) of your neural data (off by default).
* **audio**: a spectrogram of linked audio data (on by default).
* **features**: displays user-specified features extracted from tracking data (off by default).
* **tracker**: displays the estimated poses of tracked animals, superimposed on the current movie frame (on by default).
* **traces**: traces of recorded neural activity (on by default).
* **legend**: annotated behavior names, colors, and hotkeys for the current annotation channel (on by default).
* **annot**: toggles display of annotations in all other panels (on by default).
* **movie**: the current frame of one or more behavior movies (on by default).
