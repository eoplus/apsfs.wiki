The code allows the user to specify three properties of the sensor: its vertical position, Field of View (FOV) and view angle. 

### Position

Vertical position is specified in km above the surface. As an example, [COMS](https://en.wikipedia.org/wiki/Chollian) is at an altitude of 35.786 km, [Sentinel-2](https://en.wikipedia.org/wiki/Sentinel-2) at 786 km, [Landsat 8](https://en.wikipedia.org/wiki/Landsat_8) is at 705 km, and the cubesats of the Planet Labs [Flock constellation](https://en.wikipedia.org/wiki/Planet_Labs) fly at about 475 km. Horizontal position cannot be set directly by the user. The PSF as a convolution filter by definition requires that the observation target be at the center of the geometry. Therefore, when viewing at directions away from nadir, the sensor horizontal position is automatically shifted as necessary to point to the origin of the coordinate system.

### Field of View

The default configuration is to simulate a sensor with an infinitesimal [FOV](https://en.wikipedia.org/wiki/Field_of_view) (directional sensor). Finite (conical) FOVs can have any value in the interval [0,<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;2\pi" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;2\pi" title="2\pi" /></a>). Note that FOV is used here a full angle definition and is centered on the viewing direction. It is assumed that the angular response of the sensor is constant within its FOV and photons are initiated in a random direction with uniform probability within the FOV. 

### View angle

The view zenith angle can be specified to any value in the interval [0,<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\pi" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\pi" title="\pi" /></a>) and is defined from nadir. This definition is not equal to the view incident angle commonly reported for remote sensors (reference to the local zenith) due to Earth's curvature. As an example, the [Operational Land Imager](https://en.wikipedia.org/wiki/Operational_Land_Imager) (OLI) onboard Landsat 8 has a cross-track view angle range of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\pm" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\pm" title="\pm" /></a>7.15°, while the [Multispectral Instrument](https://en.wikipedia.org/wiki/Sentinel-2) (MSI) onboard Sentinel-2 has a cross-track viewing angle range of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\pm" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\pm" title="\pm" /></a>11.9°. [CHRIS](https://en.wikipedia.org/wiki/PROBA) onboard PROBA-1 acquires imagery at 5 (scene center) view angles (-55°, -36°, 0°, 36° and 55°) and [Pléiades](https://en.wikipedia.org/wiki/Pleiades_(satellite)) has pointing capabilities with maximum (scene center) view angle of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\pm" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\pm" title="\pm" /></a>47°.

The view azimuth angle of the simulation cannot be changed by the user and is defined along the abscissa (90° from north). However, sectorial geometry can be rotated during reconstruction to any azimuth and grid geometry can be projected at the desired azimuth rotation.

If in combination with a finite FOV, the initial random photon direction within its FOV is projected from the viewing reference frame.

<table>
    <tr>
        <td><b>Previous:</b>  <a href="https://github.com/AlexCast/apsfs/wiki/Accumulator-geometries">Accumulator geometries</a></td>
        <td><b>Next:</b> <a href="https://github.com/AlexCast/apsfs/wiki/Fitting-and-reconstructing-APSFs">Fitting and reconstructing APSFs</a></td>
    </tr>
</table>
