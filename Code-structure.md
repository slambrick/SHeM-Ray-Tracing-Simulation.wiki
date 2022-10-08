## Structure of the simulation

Note some of this information may be out of date [08/10/2022]

A main `.m` script `performScan.m` contains the specification of the parameters
for the simulation and when run calls functions that perform the simulation.
Lower level functions call `.c` MEX files that perform the core ray tracing.

A series of other functions and MATLAB classes assist in the set-up of the
simulation and in the processing of the output. Custom classes contain the
results of simulations, one for each type of scan. More information is retained
in the case of a single pixel simulation than in the other two options. The only
parameter that is not totally specified within `performScan.m` is the 3D model
of the sample. These are placed within the simulation results directory and the
file name is then specified in `performScan.m`.

## Subdirectories

Each subdirectory in the main simulation directory (the current one) contains
components of the simulation. All scripts to be run are found in the main
directory. `.m` code is found in the *functions* and *classes* folders, the
files therin contain what would be expected. `README.md` files in those folders
detail what those functions and classes do. The `.c` code that makes up the MEX
files that perform the core ray tracing are found in the *mexFiles* folder.

The folder *simulations* is where simulation results are placed. Each simulation
performed should go in its own folder within simulations, e.g. *001_example*.
The folder *pinholePlates* contains binary `.stl` files containing models of the
Cambridge SHeM pinhole plate, the orginal design along with three accuracies
of a simplified model to be used in the simulation. The simplest `.stl` file
should suffice for the simulations.

### Included libraries

This repeats some of the information in the "prerequisit software" page

## Simulation files

### Scripts

Note this list is out of date [08/10/2022]

In the main directory in addition to the main simulation script there are two
other scripts, these are used for testing scattering distribution and how the
pinhole beam spreads when a directional distribution is placed on the initial
rays.

`performScan.m` is the main simulation script, it is run from within MATLAB
to perform the SHeM simulation.

`test_cosineDist.m` tests the sampling of the cosine scattering distribution
as it is done from within the simulation. The script is self explanitory and
uses its own MEX gateway function. It can be adapted to test the sampling
of a different scattering function by modification of the gateway function.

`beam_spread.m` explores the spread of the pinhole beam as it travels away from
the pinhole, given a directional spread from the pinhole. In the SHeM
simulation thera are two basic models of the pinhole beam. The one that is in
use in the `performScan.m` as it is proivided uses a perfectly collimated beam
that has been given a density, a 2D Gaussian is used. The other model is to
assume a unifrom density across the pinhole and to vary the direction of rays
that come out of the pinhole. Details of the moddeling of the pinhole beam in
such a way are given below.

### Classes

Note this list is out of date [08/10/2022]

Four classes are used in the SHeM simulation. Three of them contain the results
of simulations, the fourth, `TriagSurface`, contains the triangulation of a
surface. This class is created by the inport function `inputSample.m` and is
used for both the sample and the pinhole plate. It is possible to plot such an
object of `TriagSurface` with `exampleSurface.patchPlot()`.

The following classes are used to contain simulation results:

 - `SinglePixelInfo`
 - `LineScanInfo`
 - `RectangleInfo`

### `.m` functions

A number of functions written in `.m` code are to be found in *functions*, these
functions are used to set up the simulation, then provided useful wrappers of
MEX functions to perform the main types of simulation easily, and finally do
analysis of the results and save the data.

### MEX files

Note this list is out of date [08/10/2022]

There are a series of MEX files that perform parts of the simulation, and some
small `.c` libraries. The core ray tracing is performed using the function/file
`tracingMex.c`, two other MEX functions, `binMyWayMex.c` and `cosineMex.c`
perform smaller parts of the simulation. More details of these functions can be
found in the `README.md` in *MexFiles*.
