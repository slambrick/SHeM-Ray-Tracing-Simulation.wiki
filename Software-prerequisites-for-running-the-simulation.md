## MATLAB

The simulation is written largely in MATLAB `.m` code, the current version has successfully been run on R2019b-R2023a.

The simulation makes use of the [Parallel Computing Toolbox](https://uk.mathworks.com/products/parallel-computing.html), the [Image Processing Toolbox](https://uk.mathworks.com/products/image.html), the [Instrument Control Toolbox](https://uk.mathworks.com/products/instrument.html) (for the parallel progress bar only), and the [Phased Array System Toolbox](https://uk.mathworks.com/products/phased-array.html). However, dependence on these can be removed by a user with the requisite skills and the simulation will still work (though slower and there will be no method for displaying the results for 2D simulations).

## Compiling MEX files

The core ray tracing element of the simulation is performed using C code that must be compiled for the particular system being used. Only standard C libraries are used in the simulation, all other source code is provided, in general the code has been written to conform with the C99 standard and the GCC compiler. The compilation is achieved using MEX.
Compilation has been tested successfully using:

 - Windows 10 with the [MATLAB Support for MinGW-w64 C/C++ Compiler](https://uk.mathworks.com/matlabcentral/fileexchange/52848-matlab-support-for-mingw-w64-c-c-compiler) Add-On. Using Visual C++ will not work.
 - Fedora 31 with gcc 9.3.1
 - Fedora 37 with gcc 12.3.1
 - Ubuntu 18.04 with gcc 7.5.0
 - Ubuntu 22.04 
 - Reported second hand to be working on Mac OS

It should be noted that only only some gcc versions are officially supported with MATLAB and MEX,this has not been found to be an issue with the simulation given the basic range of C features used.

## Libraries and software packages used

A few libraries and external codes are used along with the ray tracing simulation. 

### Python diffraction pattern plotting

The [SHeM Diffraction Analysis](doi.org/10.5281/zenodo.8063178) code is used by a secondary script to plot 2D diffraction patterns. If you are performing 2D diffraction pattern simulations then you will probably want to download [that repository](https://github.com/slambrick/SHeM-diffraction-analysis) into the ray tracing directory on your computer.

### Mersenne twister libaray

A small pure C library is used for the random number generation [mtwister](https://github.com/ESultanik/mtwister). The use of a pure C library makes the code portable between operating systems.

The library has been edited so that all functions return void allowing them to potentially be run as kernels on Nivida CUDA GPUs.

### Parfor progress bar

The progress bar code requires the [Instrument control toolbox](https://www.mathworks.com/products/instrument.html) for Matlab in order to run.

Up to date versions of Matlab may have trouble with the progress bar, I am investigating this, but for now this feature has been disabled.

### Reading of stl files 

The ray tracing code was originally written before stl files could be read into Matlab without 3rd party functions. A specific `stlread.m` function that reads binary stl files is included in the repository (in the `import_3d` folder).

## Hardware requirements

The simulation is CPU intensive, though will run on any CPU that can run MATLAB. RAM usage will vary somewhat depending on the simulation being run, however the main limiter on RAM is the RAM hungry nature of MATLAB: it launches new instances of itself to perform parallel computing. Increasing the complexity of the sample or increasing the number of rays used per pixel will increase the RAM usage. As a ballpark I recommend there being 2GB of RAM per core being used to run the simulation, and would recommend at least 8GB of RAM on the computer being used.

## GNU Octave

The simulation cannot be run in GNU Octave 'as is', there are a number of features used that are not available.

Note this information is out of date and no recent test has been performed [08/10/2022].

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
