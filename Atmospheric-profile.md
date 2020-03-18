Under construction...

The simplification used in this MC code is common on radiative transfer codes to deal with a horizontally homogeneous but vertically stratified medium: the continuous atmosphere profile is treated as discrete intervals with constant properties inside each interval. The constant properties are taken as the average properties inside the interval of the atmosphere layer.

The function `mc_psf` requires an atmospheric profile as a data frame with the following columns:

<table>
  <tr><td>km</td><td>Break points of vertical metric distances from surface (Km)</td></tr>
  <tr><td>tau</td><td>Break points vertical optical distances from sensor (Unitless)</td></tr>
  <tr><td>w0_tot</td><td>Average total single scattering albedo (Unitless)</td></tr>
  <tr><td>b_ray</td><td>Average Rayleigh scattering coefficient of the layer (Unitless)</td></tr>
  <tr><td>b_aer</td><td>Average aerosol scattering coefficient of the layer (Unitless)</td></tr>
  <tr><td>c_tot</td><td>Average total attenuation coefficient of the layer (Unitless)</td></tr>
</table>

The number of rows depends on the distance between the sensor and the surface and on the vertical resolution, but noting that the last row only has values of the km and tau (end break points), with the other columns as `NA` since the break points are `length(nlayers) + 1`. This data frame can be created by the user or with the help of the function `get_opt_atm_prfl`.

<figure>
  <img src="images/workflow_atm_prfl.png">
  <figcaption>Fig.1 - Workflow for generating the atmosphere optical profile. Boxes in blue are values calculated with functions of this package while orange boxes need to be supplied by the user, although the package distribute sample data. Grey boxes are R functions.</figcaption>
</figure>

<br>
<br>
<br>
<table>
    <tr>
        <td><b>Previous:</b>  <a href="https://github.com/AlexCast/apsfs/wiki/Aerosol-properties">Aerosol properties</a></td>
        <td><b>Next:</b> <a href="https://github.com/AlexCast/apsfs/wiki/Accumulator-geometries">Accumulator geometries</a></td>
    </tr>
</table>