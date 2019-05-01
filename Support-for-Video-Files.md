Paths to movie files are loaded by `unpackExperiment` when data is initially loaded into Bento. When a trial is selected for viewing, movies are opened for reading by `loadMovie`.

Movies are read as follows:
* **.seq format** movies are accessed using [Piotr's Toolbox](https://pdollar.github.io/toolbox/).
* **All other formats** are accessed using Matlab's `VideoReader`. Video formats supported will depend on your system, but typically include avi, mov, mp4, mpg, wmv, and others. To determine which formats are supported on your computer, call `VideoReader.getFileFormats()` from the Matlab command line.

Bento can load and display multiple movies per trial; to do so, enter multiple filenames in the [Experiment Manager](https://github.com/annkennedy/bento/wiki/Creating-Your-First-Experiment), sparated by semicolons.
* `movie_1.avi;movie_2.avi` stacks movies vertically
* `movie_1.avi;;movie_2.avi` displays movies side-by-side
