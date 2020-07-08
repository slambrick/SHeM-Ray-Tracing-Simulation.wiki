The C ray tracing library is used to build up simulations of a particular set-up with fixed 3D geometries and many rays. There are a number of simulations that are built, each as a separate `mexfunction` in the 'mexFiles' directory, each mex files has a corresponding gateway function in 'mexFiles/interface_functions' that parse inputs/outputs all call the C code, these are the functions that should then be called when creating higher level experiments. Each one of the simulation files is discussed in it's own section here, they are broadly separated into C and Matlab generation of the rays.

# Matlab generation of rays

## With a CAD model of the pinhole plate

*Currently not updated.*

## With a simple model of the pinhole plate

*Currently not updated.*

## 3D scattering

## 2D scattering

## Binning function

# C generation of rays

## With a CAD model of the pinhole plate

*Currently not updated.*

## With a simple model of the pinhole plate