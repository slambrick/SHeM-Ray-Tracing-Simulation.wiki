This file walks through the parameters of the primary simulation: `performScan.m`. Note that 
this does not cover secondary uses of the simulation, e.g. `perofrmScattering.m`.

The parameter file includes comments that are ignored by the parser, these are indicated with
a `%` at the start of the line.

## Your virtual microscope

The first block of parameters specifies key parameters about the virtual microscope
you wish to simulate. The first choice is the model of simulation, one that includes
a CAD model of the pinhole-plate, or a slightly simpler model that is more flexible.
If in doubt go for one of the simpler models unless you want directly quantitatively comparable data.

CAD models:

- `cambridge`, the 'original' Cambridge pinhole-plate design (no longer used after April 2019)
- `angular resolution`, the 1st 'high angular resolution design in Cambridge
- `cambridge new`, 2nd generation Cambridge pinhole-plate (mostly used April 2019-October 2020)
- `normal incidence 3mm`, an plate that adapts the Cambridge A-SHeM for normal incidence, e.g. for 3D reconstructions
- `crude annular`, a conceptual model of a pinhole plate with an 'annular' detector aperture

Additional CAD models may be included by adding to this list by including a new model and an appropriate function to import them.

Simpler models:

- `N circle`, specify a set of N elliptical detectors on a plane with the pinhole. This is specified with the parameters "Detector full axes..' and 'Detector centres...'
- `abstract`, specifies only a list of detection direction and the angle of acceptance, treats these detectors as being at infinity, the sizes are specified by 'Location of abstract detector...' and 'Half cone angle...'

Next the type of scan must be specified: 
 - `rectangular`, A single image centred on the centre of the sample
 - `rectangular_z`, multiple images at a series of z positions
 - `rotations`,  A series of images rotating the sample
 - `line`, A single line scan (specify which axis)
 - `line_rotations`, A series of z scans while rotating the sample

```Matlab
%% Set up your virtual microscope
% Models of the pinhole plate that can be used, for any of the CAD models
% make sure to set the correct design working distance:
% - 'cambridge', WD=2.12
% - 'angular resolution', WD=2
% - 'cambridge new', WD=2.12
% - 'crude annular', WD=3
% - 'normal incidence 3mm', WD=3?
% - 'N circle'
% - 'abstract', specifies a detection direction only
% New models of plate can be added by creating an appropriate CAD file and
% then writing a function in 'functions/pinhole_plate_import/', and adding
% it as an option in 'functions/pinhole_import.m' and 
% 'functions/parsing_functions/parse_pinhole.m' which parses this file. For
%
% Type of scan can be:
%  - 'rectangular', A single image centred on the centre of the sample
%  - 'rectangular_z', multiple images at a series of z positions
%  - 'rotations',  A series of images rotating the sample
%  - 'line', A single line scan (specify which axis)
%  - 'line_rotations', A series of z scans while rotating the sample
Design working distance (mm): 4
Incidence angle (deg): 30
Type of scan: rectangular
Number of detectors: 3
Detector full axes (x1,y1,x2,y2,...): (0.69, 0.6, 0.69, 0.6, 0.69, 0.6)
Detector centres (x1,y1,x2,y2,...): (2.31, 0, )
Rotation angles (only needed for 'rotations'/'line_rotations'): (0, 72, 144, 216, 288)
%Z to use (only needed if 'rectangular_z' scan used): (-1, -, 0.5, -, 2) <- TODO
STL pinhole model: N circle
Location of abstract detector (theta, phi): (70, 0)
Half cone angle of detector: 10 
```


## Beam/source parameters

With the exception of the number of rays the source parameters are only important if you wish to model the finite size of the beam spot, the spread of the beam, or the contribution of the effusive beam.

The main models of the source are:
- `Uniform`, which assumes a uniform density of rays emanating from a circle (i.e. a skimmer)
- `Gaussian`, which assumes a Gaussian distribution of rays at the source
- `Infinite`, this treats the incoming beam as a single ray and thus ignores the source size. **If in doubt default to this option**

Note that an effusive beam may also be modelled, this is a cosine shaped beam coming out of the pinhole and acts as a background signal in many SHeM experiments.

```Matlab
%% Set up your source
% There are three models of the source, 'Uniform' source at the skimmer, or a
% 'Gaussian', finally the source may be 'Infinite' which gives the initial
% beam as a single ray with the rest of the rays generated upon the first
% scattering event. In the first case provide the maximum angular value, in the second
% case provide the angular standard deviation. A cosine effuse beam may also be
% modelled coming from the pinhole.
Number of Rays: 5000
Pinhole radius (mm): 0.0005
Source model: Uniform
Angular source size (rad): 0.0005
Source standard deviation (rad): 0.02
Effuse beam: Off
Effuse size (relative to the direct beam): 5
```

---

## Your sample

Some basic options of test sample are built into the code, e.g. `sphere`, `flat`, `circle`. Or you may specify a custom sample from a CAD file, see the [page on generating custom samples](/Creating-custom-samples) for how to create your `.stl` file.

You may also specify the scattering distribution for your sample here, more details on the [scattering distributions page](Scattering-distributions) and instructions also [exist to add new scattering distributions](Adding-a-new-scattering-distribution).

The only inbuilt sample that isn't simply a flat object. Any number of spheres can be specified by giving their radii and there position on the surface.

Note that for CAD based samples automatic alignment will take place (more information in [creating custom samples](Creating-custom-samples)), if you wish to manually align your sample set 'Manual alignment' to `yes`. **Advanced feature**

```Matlab
%% Set up your sample
% There are a few inbuilt samples or you can provide your own stl/obj file of a
% sample, options are: 'flat', 'sphere', 'custom', 'photoStereo', 'circle'
%  - If you are using the 'sphere' option specify the radius of sphere.
%  - If using the 'flat' option specify the size of the flat square sample.
%  - If using the 'circle' option specify the radius of the flat circular sample
%  - If specifying your own sample specify the name and path to the stl file,
%    please use a file name and path without spaces
% In general it is advised to avoid manual alignment of the sample
What type of sample are you useing: sphere
Scattering: cosine
Reflectivity: 0.5
Standard deviation (deg): 0.1
Sample description: Write something here
Working distance to place the sample at: 4.4
Sphere radii (r1, r2, ...) (mm): (0.025, 0.025, 0.025, 0.025)
Sphere centres (x1, y1, x2, y2, ...) (mm): (0, 0, 0.05, 0.035)
Circle radius (mm): 2
Length of side of flat sample: 8
Custom sample stl file: samples/alternative_design_test_sample.stl
Manual alignment: no
```
---

## Scan parameters

Two sets of scan parameters exist, one for a 2D scan and one for a 1D scan. These are largely self explanatory, however note that for a 1D scan the `y` direction represents what is normally termed a 'z scan'.

```Matlab
%% Set up your scan
% This assumes you are doing a 2D rectangular scan centering on the
% middle on the sample.     
Pixel seperation (mm): 0.08
Scan range x (mm): 10
Scan range y (mm): 10
Ignore incidence angle in scan pattern: no

% This assumes you are doing a 1D scan
Scan direction: y
Scan min (mm): -3
Scan max (mm): 3
Pixel seperation (mm): 0.05
```

## Other parameters

Finally there are a couple of general parameters, first is the label for the output directory (all directories will be automatically numbered). Second is the option to force a recompile of the C code, usually this can be left `false`, turn it to `true` if you have made edits to the C code or have downloaded a new version of the code to the same folder.

```Matlab
%% Other parameters
Label for the output directory (no spaces please): B-SHeM_spheres
Sould the C code be recompiled: false
```