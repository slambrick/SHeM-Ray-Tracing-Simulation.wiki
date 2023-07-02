There are a number of scattering distributions built into the ray tracing. Given here are a list of those implemented along with the parameters they require. A [separate page](https://github.com/slambrick/SHeM-Ray-Tracing-Simulation/wiki/Adding-a-new-scattering-distribution) discusses how to add a new scattering distribution.

Scattering distributions are ultimately coded in `scatteringDistributions3D.c`, where the 'function' is defined. Any sample, or part of a sample, has a 'material' associated with it. That 'material' states which of the distribution functions should be used. In the sample data structure each element of the sample is given a 'composition', and the sample overall has a list of materials associated with it. The 'composition' is a string which identifies which of the 'materials' the element is composed of. 

# The sample data structure

Samples (and sometimes pinhole plates) in the ray tracing simulation are defined using the `TriagSurface` Matlab class. 

...

# Diffuse scattering

The 'default' distribution, and the most common distribution for technological surfaces. No parameters are required for this distribution. The outgoing direction is independent of the incident direction. The outgoing direction has a probability weighting of $\cos(\theta)$ where $\theta$ is the angle to the surface normal (the solid angle is also taken into account, giving 

$$I\propto\cos(\theta)\sin(\theta).$$

![cosine distriution](pics/cosine.png)

The function used by diffuse scattering is called `cosine`. The standard material used for diffuse scattering is termed `diffuse`, this may be set in `ray_tracing_parameters.txt`.

# Uniform scattering

Uniform scattering also has the outgoing direction independent of the incident direction, however it dispenses with the cosine term, thus making every outgoing direction equally likely. This is not a distribution that models any physical process in atom scattering, but is useful for testing geometries and accounting for geometric factors in detection probabilities.

$$I \propto \mathrm{d}\Omega\propto \sin\theta$$

The function used by uniform scattering is called `uniform`. The standard material used for uniform scattering is termed `uniform`, this may be set in `ray_tracing_parameters.txt`.

# Broad specular scattering

# Diffractive scattering

# Debye-Waller scattering

## Debye-Waller specular

## Debye-Waller diffraction