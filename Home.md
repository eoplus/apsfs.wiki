# User guide: apsfs

## Accumulator geometries

The backward Monte Carlo code can accumulate photons that reach the surface in three different geometries that will be appropriate for different conditions being simulated and different intended uses of those simulations.

### Annular geometry

For symmetric problems (e.g., nadir view over a flat Lambertian surface) the contribution of an area element to the diffusely transmitted photons reaching the sensor within the solid angle viewing the target surface depends only on its radial distance to the center of that surface. The result of the simulation is the contribution of each annulus (area integral) to the diffusely transmitted photons reaching the sensor:

<a href="https://www.codecogs.com/eqnedit.php?latex=g_i&space;=&space;2\pi&space;\overline{f(r)r}\Delta&space;r" target="_blank"><img src="https://latex.codecogs.com/gif.latex?g_i&space;=&space;2\pi&space;\overline{f(r)r}\Delta&space;r" title="g_i = 2\pi \overline{f(r)r}\Delta r" /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;g_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;g_i" title="g_i" /></a> is the contribution of annulus <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;i" title="i" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\Delta&space;r" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\Delta&space;r" title="\Delta r" /></a> is the requested resolution and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\overline{f(r)r}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\overline{f(r)r}" title="\overline{f(r)r}" /></a> is the radial weighted average PSF within the annulus. The image below illustrate the annular accumulator geometry, the simulated annular integral PSF and the calculated radial cumulative PSF. Note that for those plots the PSF was normalized to integrate to unity:
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;2\pi\int_0^\infty&space;f(r)rdr=&space;\sum_1^n&space;g_i&space;=&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;2\pi\int_0^\infty&space;f(r)rdr=&space;\sum_1^n&space;g_i&space;=&space;1" title="2\pi\int_0^\infty f(r)rdr= \sum_1^n g_i = 1" /></a>.
<img src="images/annular_geom.png" width="300">

, and is returned as a numeric vector (unidimensional). The break points indicating the limits of each annulus and the mid point of each annulus are also returned. The following convention is used for this geometry: the lower limit is always zero and the first radial distance is half of the requested annular resolution. The next break points are spaced by the requested resolution up to the nearest value lower than the requested radial extent. To this, an upper infinity limit is added, creating an interval that accumulates all photons from surface elements at distances larger than the upper resolved limit (extent).





