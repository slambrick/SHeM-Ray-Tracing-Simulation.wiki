### Interpreteting and processing results

After a simulation is run an object called `simulationData` is created and
saved to a `.mat` file in the specified simulation directory. This object will be
of one of the three classes `SinglePixelInfo`, `LineInfo`, or `RectangleInfo`
depending on if a single pixel simulation, line scan, or a full 2D scan was
undertaken. This object will have all the results in a reasonably logical
fashion. In the cases of a single pixel or line scan simulation some of the data
will also be saved to a text `.csv` file in the same directory, if analysis or
plotting wants to be performed in external software.

For the `SinglePixelInfo` and `LineScanInfo` classes there methods that can
produce some basic plots of the results, neither of them automatically save the
plots. For the line scan `producePlots` creates two graphs of the number of
detected rays as a function of the line scan position, one with just the total
number of rays and another seperating the results into single scattering,
multiple scattering, and effuse beam contributions. For a single pixel
simulation `scatteringHistogram` produces a histogram of the number of detected
rays that had undergone 1,2,3... number of sample scattering events.

For 2D simulations a series of images are automatically produced and saved in
the simulation directory. One of the single scattering contribution, one of the
multiple scattering contribution, one of the effuse contribution, one of the
total without the effuse beam, and one of the total; a contour plot of the image
is also produced. All of the images are saved as `.png` files with axes in mm,
and the contour plot is saved as an `.eps` file. There are a series of methods
for `RectangleInfo` that allow different types of image to be easily
constructed.

There is an `.R` script in the simulations directory that produces plots for line
scans, running this script specifying where the results files are and which
which direction the line scan was in produces a series of plots in the directory
of simulation results. The script makes use of packages in the 'tidyverse'. MATLAB also produces line plots.
