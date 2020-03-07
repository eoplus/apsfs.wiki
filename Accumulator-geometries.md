The backward Monte Carlo code can accumulate photons that reach the surface in three different geometries that will be appropriate for different conditions being simulated and different intended uses of those simulations.

Regardless of the accumulator, all simulations also return the direct transmission (contribution from photons that were not scattered between the surface and the sensor). The default is to simulate with an infinitesimal FOV (directional sensor) such that direct transmission occurs only at {0,0} and in absence of scattering events. Note that there is no relation between the Instantaneous Field of View (IFOV, the surface area projection of the FOV) and the resolution and geometry of the accumulator. For finite FOVs, direct transmittance occur from surface elements within the IFOV for photons that were not scattered between the surface and the sensor. That is, the diffuse transmission of photons is followed even over surface elements within the IFOV. 

### Annular geometry

For symmetric problems (e.g., nadir view over a flat Lambertian surface) the contribution of an area element to the diffusely transmitted photons reaching the sensor within the solid angle viewing the target surface depends only on its radial distance to the center of that surface. The result of the simulation is the contribution of each annulus (area integral) to the diffusely transmitted photons reaching the sensor:

<a href="https://www.codecogs.com/eqnedit.php?latex=g_i&space;=&space;2\pi&space;\int_{r}^{r&plus;\Delta&space;r}&space;f(r)rdr&space;=&space;2\pi&space;\overline{f(r)r}\Delta&space;r," target="_blank"><img src="https://latex.codecogs.com/gif.latex?g_i&space;=&space;2\pi&space;\int_{r}^{r&plus;\Delta&space;r}&space;f(r)rdr&space;=&space;2\pi&space;\overline{f(r)r}\Delta&space;r," title="g_i = 2\pi \int_{r}^{r+\Delta r} f(r)rdr = 2\pi \overline{f(r)r}\Delta r," /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;g_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;g_i" title="g_i" /></a> is the contribution of annulus <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;i" title="i" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\Delta&space;r" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\Delta&space;r" title="\Delta r" /></a> is the requested resolution and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\overline{f(r)r}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\overline{f(r)r}" title="\overline{f(r)r}" /></a> is the average radial product with the PSF within the annulus. The image below illustrate the annular accumulator geometry, the calculated radial weighted average density PSF and the calculated radial cumulative PSF. Note that for those plots the PSF was normalized to integrate to unity:
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;2\pi\int_0^\infty&space;f(r)rdr=&space;\sum_{i&space;=&space;1}^n&space;g_i&space;=&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;2\pi\int_0^\infty&space;f(r)rdr=&space;\sum_{i&space;=&space;1}^n&space;g_i&space;=&space;1" title="2\pi\int_0^\infty f(r)rdr= \sum_{i = 1}^n g_i = 1" /></a>.

<table>
    <tr>
        <td><img src="images/annular_geom.png" width="300"></td>
        <td><img src="images/annular_average_psf.png" width="300"></td>
        <td><img src="images/annular_cumulative_psf.png" width="300"></td>
    </tr>
</table>

The break points indicating the limits of each annulus and the mid point of each annulus are also returned. The following convention is used for this geometry: the lower limit is always zero and the first radial distance is half of the requested annular resolution. The next break points are spaced by the requested resolution up to the nearest value lower than the requested radial extent. To this, an upper infinity limit is added, creating an interval that accumulates all photons from surface elements at distances larger than the upper resolved limit (extent).

### Sectorial geometry

When the conditions of the simulation are not symmetrical, but include a directional component (e.g., non-nadir viewing angles over Lambertian surfaces) the annuli can be subdivided in constant sectors. The simplest configuration is when the arcs formed by the sector boundaries subtend the same angles over consecutive annuli and with constant angular spacing. The result of the simulation is the contribution of each annulus sector (area integral) to the diffusely transmitted photons reaching the sensor:

<a href="https://www.codecogs.com/eqnedit.php?latex=g_{i,j}&space;=&space;\int_{\theta}^{\theta&plus;\Delta&space;\theta}&space;\int_{r}^{r&plus;\Delta&space;r}&space;f(r,\theta)rdrd\theta&space;=&space;\overline{f(r,&space;\theta)r}\Delta&space;r&space;\Delta&space;\theta," target="_blank"><img src="https://latex.codecogs.com/gif.latex?g_{i,j}&space;=&space;\int_{\theta}^{\theta&plus;\Delta&space;\theta}&space;\int_{r}^{r&plus;\Delta&space;r}&space;f(r,\theta)rdrd\theta&space;=&space;\overline{f(r,&space;\theta)r}\Delta&space;r&space;\Delta&space;\theta," title="g_{i,j} = \int_{\theta}^{\theta+\Delta \theta} \int_{r}^{r+\Delta r} f(r,\theta)rdrd\theta = \overline{f(r, \theta)r}\Delta r \Delta \theta," /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;g_{i,j}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;g_{i,j}" title="g_{i,j}" /></a> is the contribution of sector <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;j" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;j" title="j" /></a> of annulus <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;i" title="i" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\Delta&space;r" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\Delta&space;r" title="\Delta r" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\Delta&space;\theta" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\Delta&space;\theta" title="\Delta \theta" /></a> are the requested radial and azimuthal resolutions, respectively, and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\overline{f(r,\theta)r}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\overline{f(r,\theta)r}" title="\overline{f(r,\theta)r}" /></a> is the average radial product with the PSF within the annulus sector. The image below illustrate the sectorial accumulator geometry, the calculated weighted average density PSF and the calculated bidimensional cumulative PSF. Note that for those plots the PSF was normalized to integrate to unity:
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\int_0^{2&space;\pi}\int_0^\infty&space;f(r,\theta)r&space;dr&space;d\theta&space;=&space;\sum_{i&space;=&space;1}^n\sum_{j&space;=&space;1}^m&space;g_{i,j}&space;=&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\int_0^{2&space;\pi}\int_0^\infty&space;f(r,\theta)r&space;dr&space;d\theta&space;=&space;\sum_{i&space;=&space;1}^n\sum_{j&space;=&space;1}^m&space;g_{i,j}&space;=&space;1" title="\int_0^{2 \pi}\int_0^\infty f(r,\theta)r dr d\theta = \sum_{i = 1}^n\sum_{j = 1}^m g_{i,j} = 1" /></a>.


<table>
    <tr>
        <td><img src="images/sectorial_geom.png" width="300"></td>
        <td><img src="images/sectorial_average_psf.png" width="300"></td>
        <td><img src="images/sectorial_cumulative_psf.png" width="300"></td>
    </tr>
</table>

An alternative representation can be made if the sectors are projected (disk to plane) such that the abscissa is the azimuth and the ordinate is the radius. This is the actual internal geometry of the accumulator and the output format for sectorial geometry. It is more convenient, since the bidimensional cumulative distribution on the disk is a surface between an [helicoid](https://en.wikipedia.org/wiki/Helicoid) and a [tangent developable](https://en.wikipedia.org/wiki/Tangent_developable).

<table>
    <tr>
        <td><img src="images/sectorial_grid_geom.png" width="300"></td>
        <td><img src="images/sectorial_grid_average_psf.png" width="300"></td>
        <td><img src="images/sectorial_grid_cumulative_psf.png" width="300"></td>
    </tr>
</table>

Note that the axis of the planar projection of the disk were chosen such as to make indexing of the data simpler. The first element of the first column is at the first mid point for the average density PSF and at the first break point for the cumulative PSF.

The break points indicating the limits of each annulus and the mid point of each annulus are also returned, but the break points and mid points of the azimuths are not returned since they are fixed: the sectorial geometry subdivide the annuli in constant spacing of 1&deg;, from 0&deg; to 360&deg;. The other conventions used for this geometry are the same as for the annular geometry.

### Grid geometry

A more general geometry for simulation is a regular grid in metric distances. The simplest configuration is when the the spacing in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;x" title="x" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;y" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;y" title="y" /></a> are equal and constant. The result of the simulation is the contribution of each grid cell (area integral) to the diffusely transmitted photons reaching the sensor:

<a href="https://www.codecogs.com/eqnedit.php?latex=g_{i,j}&space;=&space;\int_{y}^{y&plus;\Delta&space;y}&space;\int_{x}^{x&plus;\Delta&space;x}&space;f(x,y)dxdy&space;=&space;\overline{f(x,&space;y)}&space;\Delta&space;x&space;\Delta&space;y," target="_blank"><img src="https://latex.codecogs.com/gif.latex?g_{i,j}&space;=&space;\int_{y}^{y&plus;\Delta&space;y}&space;\int_{x}^{x&plus;\Delta&space;x}&space;f(x,y)dxdy&space;=&space;\overline{f(x,&space;y)}&space;\Delta&space;x&space;\Delta&space;y," title="g_{i,j} = \int_{y}^{y+\Delta y} \int_{x}^{x+\Delta x} f(x,y)dxdy = \overline{f(x, y)} \Delta x \Delta y," /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;g_{i,j}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;g_{i,j}" title="g_{i,j}" /></a> is the contribution of grid cell <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\{i,j\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\{i,j\}" title="\{i,j\}" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\Delta&space;x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\Delta&space;x" title="\Delta x" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\Delta&space;y" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\Delta&space;y" title="\Delta y" /></a> are the requested spatial resolution, and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\overline{f(x,y)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\overline{f(x,y)}" title="\overline{f(x,y)}" /></a> is the average PSF within the grid cell. The image below illustrate the grid accumulator geometry, the simulated grid cell integral PSF and the calculated bidimensional cumulative PSF. Note that for those plots the PSF was normalized to integrate to unity:
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\int_{-\infty}^{\infty}\int_{-\infty}^{\infty}&space;f(x,y)&space;dx&space;dy&space;=&space;\sum_{i&space;=&space;1}^n\sum_{j&space;=&space;1}^m&space;g_{i,j}&space;=&space;1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\int_{-\infty}^{\infty}\int_{-\infty}^{\infty}&space;f(x,y)&space;dx&space;dy&space;=&space;\sum_{i&space;=&space;1}^n\sum_{j&space;=&space;1}^m&space;g_{i,j}&space;=&space;1" title="\int_{-\infty}^{\infty}\int_{-\infty}^{\infty} f(x,y) dx dy = \sum_{i = 1}^n\sum_{j = 1}^m g_{i,j} = 1" /></a>.

<table>
    <tr>
        <td><img src="images/grid_geom.png" width="300"></td>
        <td><img src="images/grid_average_psf.png" width="300"></td>
        <td><img src="images/grid_cumulative_psf.png" width="300"></td>
    </tr>
</table>

Here as well, that the axis were chosen such as to make indexing of the data simpler. The first element of the first column is at the first mid point for the average density PSF and at the first break point for the cumulative PSF.

The break points indicating the limits of each grid cell and the mid point of each cell are also returned, both as single vectors as they are the same for x and y. Other conventions used in this geometry are:
the center cell has limits <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\{-\Delta&space;x/2,&space;\Delta&space;x/2\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\{-\Delta&space;x/2,&space;\Delta&space;x/2\}" title="\{-\Delta x/2, \Delta x/2\}" /></a> such that its center is at {0,0}. From those limits of the center cell, the next limits are spaced by the requested resolution up to the nearest value to the <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\pm" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\pm" title="\pm" /></a>extent. A lower and an upper limit at -infinity and infinity are added at the extremes in each dimension, to capture photons in the area beyond the <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\pm" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\pm" title="\pm" /></a>extent.

### Extent and resolution

The extent defines the spatial limits where the photons will be accumulated in bins defined by the requested resolution. The extent in the radial and sectorial geometries is the radius, while in the grid geometry is the positive limit, and is mirrored in the negative direction. An additional bin is added to all geometries to capture photons arising from surface areas beyond the extent.

The choice of extent depends on the intended application, but 15 km is a reasonable compromise. It will be sufficient to spatially resolve most (> 95 %) of the diffuse contribution from the majority of aerosol models. At further distances, the photon path probabilities become too small, increasing statistical fluctuation (noise) from insufficient sampling, requiring a large increase in the number of simulated photon paths. This problem will be more important at higher spatial resolutions, and in particular for the grid geometry. For the annular and sectorial geometries, constant sectors and annuli radius cause an increase of bin area with distance from the origin, partially compensating for the reduction of per area photon path probabilities. The author has successfully used an extent of 15 km with a spatial resolution of 0.003 km (3 m) for annular geometry and 0.03 km (30 m) for sectorial geometry, following 10^8 photons (6 min in a Pentium i5 machine).

Due to the more isotropic characteristic of the Rayleigh phase function, the spatial scale of the adjacency effect is much larger than for aerosols. When simulating the Rayleigh contribution, 15 km extent will spatially resolve about 70 % of the signal. When combining aerosol and Rayleigh, the fraction of the signal will be between 70 % and 95 %, depending on the relative magnitudes of aerosol diffuse transmittance and Rayleigh and Rayleigh+Aerosol interaction transmittance.

Depending on the desired extent and resolution combination, it may not be feasible to have sufficient random photon paths sampled for regions far from the origin. For those circumstances, it may be better to run annular or sectorial geometries to fit a model that can be reconstructed an in grid geometry, as will be discussed in the last chapter of this manual. 

### Concluding remarks

All example simulations shown here are for the symmetrical condition of nadir view, with the same input parameters. Therefore, the radial cumulative distribution of the annular geometry equals the radial profile at a constant <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\theta&space;=360^{\circ}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\theta&space;=360^{\circ}" title="\theta =360^{\circ}" /></a> on the cumulative distribution of the sectorial geometry. 

Finally, while the grid geometry is great for visualization and ready to use if simulated at sensor resolution, inspection of the cummulative PSF show that that this surface is much harder to model since the PSF are highly peaked at {0,0}. Fitting of the CDF is necessary to calculate the derivative (univariate) or hessian (bidimensional) and generate grids at any sensors resolution. That said, the CDF in grid geometry could potentially be modeled as a bidimensional [generalized logistic function](https://en.wikipedia.org/wiki/Generalised_logistic_function) with a large parameter <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;B" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;B" title="B" /></a> to model the sharp rise after {0,0}. Such model however is not implemented. The recommendation is to use the annular and sectorial geometries if the intent is to have fitted coefficients that can be used to reconstruct the APSF at any sensor resolution and to use the grid geometry if the intent is to create a Look Up Table (LUT) for direct application to a given sensor.

<table>
    <tr>
        <td><b>Previous:</b>  <a href="https://github.com/AlexCast/apsfs/wiki/Atmospheric-profile">Atmospheric profile</a></td>
        <td><b>Next:</b> <a href="https://github.com/AlexCast/apsfs/wiki/Sensor-configuration">Sensor configuration</a></td>
    </tr>
</table>
