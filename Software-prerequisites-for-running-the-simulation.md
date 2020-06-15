## MATLAB

The simulation is written largely in MATLAB `.m` code, the current version has successfully been run on R2019b.

The simulation makes use of the [Parallel Computing Toolbox](https://uk.mathworks.com/products/parallel-computing.html), the [Image Processing Toolbox](https://uk.mathworks.com/products/image.html), the [Instrument Control Software](https://uk.mathworks.com/products/instrument.html), and the [Phased Array System Toolbox](https://uk.mathworks.com/products/phased-array.html). However, dependence on these can easily be removed and the simulation will still work (though slower and there will be no method for displaying the results for 2D simulations).

## Compiling MEX files

The core ray tracing element of the simulation is performed using C code that must be compiled for the particular system being used. The compilation is achieved using MEX. The GNU scientific library (GSL) is also used, in particular the random number generator library, `gsl/gsl_rng.h`. In order to run the simulation the GSL for C must be installed, for compilation the development library for the GSL must also be installed (the development packes are needed for compiling code that uses the GSL). In Ubuntu 17.10 the development packages is called `libgsl-dev` and the non-development packages are dependent on it.

Compilation has been tested successfully using:

 - Windows 10 with the [MATLAB Support for MinGW-w64 C/C++ Compiler](https://uk.mathworks.com/matlabcentral/fileexchange/52848-matlab-support-for-mingw-w64-c-c-compiler) Add-On
 - Fedora 31 with gcc 9.3.1
 - Ubuntu 18.04 with gcc 7.5.0
 - 

It should be noted that only only some gcc versions are officially supported with MATLAB and MEX,this has not been found to be an issue with the simulation.

## Libraries and software packages used

A few libraries and external codes are used along with the ray tracing simulation. 

### Mersenne twister libaray

A small pure C library is used for the random number generation [mtwister](https://github.com/ESultanik/mtwister). The use of a pure C library makes the code portable between operating systems.

### Parfor progress bar

### Reading of stl files 

## Hardware requirements

The simulation is CPU intensive, though will run on any CPU that can run MATLAB. RAM usage will vary significantly depending on the simulation being run. Increasing the complexity of the sample or increasing the number of rays used per pixel will increase the RAM usage. As a ballpark I recommend there being 2GB of RAM per core being used to run the simulation, and would recommend at least 8GB of RAM on the computer being used.

## GNU Octave

The simulation cannot be run in GNU Octave 'as is', there are a number of features used that are not available.

 - The use of `parfor` is not compatible (there are other ways of parallelising code in Octave).
 - The Octave Forge 'statistics' package is needed.
 - The simulation only tries to display figures when run from a graphical window, the function `feature()` that is used to determine whether a graphical window is being used does not exist in Octave, those sections of code must be edited.
 - The package `liboctave-dev` needs to be install (Debian based systems) for compilation of the MEX files.
 - The option `CFLAGS="\$CFLAGS -ffast-maths` does not work when used in Octave.
 - The code that generates the progress bar for the simulation need to be disabled.
 - A number of warnings are shown when the MEX files are executed.
 - The results classes are set to be immutable' using the code `(SetAccess = immutable)`, this needs to be removed.
 - AN alternative method of saving the results must be used `save('results.mat')` doesn't work.
 - The simulation runs slower than it would using MATLAB.
