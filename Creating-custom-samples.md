Samples need to made in a particular way for use with the ray tracing simulation. Instructions here outline how to use Autodesk Inventor to create a sample and use it in a simulation, other 3D CAD software can be used provided that an .stl file output can be generated. Regardless of what software package is used the following points should be the same as shown here:

1. The sample should be drawn on the appropriate plane, the xz plane with the sample extruded in the positive y direction.
2. The sample should have a base with a flat bottom.
3. The output file should be a binary STL file.
4.Care must be taken with the units, the ray tracing works in mm and if you want to preserve the size of your sample the output from CAD should also be in mm.

## Create a sample base

The first stage of sample creation is drawing a 'base' that the interesting part of the sample can be drawn upon. This could be considered to be representative of the sample mounting stub. Samples can be used without a standard base, but that will require manual sample positioning, using a standardised base allows automatic sample positioning making the simulation process smoother (slight adjustment to the position can be made and are much simpler than completely manual placement. 

Choose the x-z plane to draw the base of the sample on, this is important, if another plane is chose the sample will not be imaged with the simulation. This is due to the coordinate system of the simulation that uses the y axis as the direction normal to the pinhole plate.

[[https://github.com/slambrick/SHeM-Ray-Tracing-Simulation/blob/master/documentation_images/Annotation_2020-05-26_160335.png|alt=Selecting the correct face]]

The base should be thicker the depth of the deepest feature on the sample. If the shape of the base is unimportant then creating a square base (over a circular one) will results in faster simulations. The face pointing in the positive y direction should be chosen to draw your sample on. Keep the base as a plane that is extruded creating a solid that has flat and parallel top and bottom.

[[https://github.com/slambrick/SHeM-Ray-Tracing-Simulation/blob/master/documentation_images/Annotation_2020-05-26_160413.png|alt=Selecting the correct face]]

## Drawing the sample

Once a base has been created the sample can be drawn on the top of. Make sure to draw the sample on the *positive y* side of the sample base. 

The sample may be drawn using any of the 3D tools, but it should be remembered that overly complex samples will result in slow computation and that curved surfaces will not be rendered accurately without using many triangles to represent them.

[[https://github.com/slambrick/SHeM-Ray-Tracing-Simulation/blob/master/documentation_images/Annotation_2020-05-26_160130.png|alt=Selecting the correct face]]

## Saving the sample

To export the sample for simulation (also save in the native CAD format for later editing) select an STL file and then selection 'options' and make sure a binary output with mm units is chosen. You may change the 'resolution' of the triangulation: this is relevant where curved surfaces are present, 'Low' is recommended for a first simulation.

| table | table column 2 |
| ----- | -------------- |
| something | something else |
| ![[https://github.com/slambrick/SHeM-Ray-Tracing-Simulation/blob/master/documentation_images/Annotation_2020-05-26_160148.png|alt=Selecting the correct face]] | ![[https://github.com/slambrick/SHeM-Ray-Tracing-Simulation/blob/master/documentation_images/Annotation_2020-05-26_160227.png|alt=Selecting the correct face]] |

## Importing the sample into Matlab