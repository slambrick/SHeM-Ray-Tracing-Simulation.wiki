Samples need to made in a particular way for use with the ray tracing simulation. Instructions here outline how to use Autodesk Inventor to create a sample and use it in a simulation, other 3D CAD software can be used provided that an .stl file output can be generated. Regardless of what software package is used the following points should be the same as shown here:

1. The sample should be drawn on the appropriate plane, the xz plane with the sample extruded in the positive y direction.
2. The sample should have a base with a flat bottom.
3. The output file should be a binary STL file.
4.Care must be taken with the units, the ray tracing works in mm and if you want to preserve the size of your sample the output from CAD should also be in mm.

## Create a sample base

Choose the x-z plane to draw the base of the sample on, this is important, if another plane is chose the sample will not be imaged with the simulation. This is due to the coordinate system of the simulation that uses the y axis as the direction normal to the pinhole plate.

[[https://github.com/slambrick/SHeM-Ray-Tracing-Simulation/tree/master/documentation_images/Annotation_2020-05-26_160335.png|alt=Select the correct face]]

