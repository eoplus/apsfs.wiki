The APSFs calculated in grid geometry are ready to be applied for sensors that match the spatial resolution of the simulations. This means that every sensor or band at a different resolution would require its own grid simulation. This is despite the fact that the underlying density PSF is the same for a given set of conditions differing only on the spatial resolution of the simulation grid. 

The APSFs differ between different spatial resolutions because the APSFs for real sensors (finite resolution) are discrete functions: they are the integrals of the density PSF over the grid cell areas. If it is possible to retrieve the underlying density PSF, the APSF can be reconstructed at any spatial resolution. This would make it possible to use annular and sectorial simulations to reconstruct grids on the fly for any sensor and possibly view angle.

This chapter describe the methods necessary to retrieve the density APSF and to perform the reconstruction. 

### Fitting annular geometry simulations

Annular geometries represent a problem that can be simplified to a single dimension. An example is the symmetrical condition represented by a nadir viewing sensor over a flat Lambertian surface. Recall from the [accumulator geometries](https://github.com/AlexCast/apsfs/wiki/Accumulator-geometries) section that for this condition the APSF depends only on radius and can be described as:

<a href="https://www.codecogs.com/eqnedit.php?latex=g(r_i)&space;=&space;2\pi&space;\int_{r_{i}-\Delta&space;r}^{r_{i}}&space;f(r)rdr&space;=&space;2\pi&space;\overline{f(r)r}\Delta&space;r," target="_blank"><img src="https://latex.codecogs.com/gif.latex?g(r_i)&space;=&space;2\pi&space;\int_{r_{i}-\Delta&space;r}^{r_{i}}&space;f(r)rdr&space;=&space;2\pi&space;\overline{f(r)r}\Delta&space;r," title="g(r_i) = 2\pi \int_{r_{i}-\Delta r}^{r_{i}} f(r)rdr = 2\pi \overline{f(r)r}\Delta r," /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;g(r_i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;g(r_i)" title="g(r_i)" /></a> is the discrete APSFs, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;f(r)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;f(r)" title="f(r)" /></a> is the density PSF and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\overline{f(r)r}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\overline{f(r)r}" title="\overline{f(r)r}" /></a> is the average product of the density PSF and the radius within the annulus <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;i" title="i" /></a>. It can be seen that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;f(r)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;f(r)" title="f(r)" /></a> cannot be isolated directly from the Monte Carlo simulation results. However, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;f(r)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;f(r)" title="f(r)" /></a> can be calculated from the derivative of the cumulative distribution function. The cumulative distribution function, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;F(r_{i})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;F(r_{i})" title="F(r_{i})" /></a>, is:

<a href="https://www.codecogs.com/eqnedit.php?latex=F(r_{i})&space;=&space;2\pi&space;\int_{0}^{r_{i}}&space;f(r)rdr&space;=&space;\sum_{1}^{i}&space;2\pi&space;\overline{f(r)r}\Delta&space;r." target="_blank"><img src="https://latex.codecogs.com/gif.latex?F(r_{i})&space;=&space;2\pi&space;\int_{0}^{r_{i}}&space;f(r)rdr&space;=&space;\sum_{1}^{i}&space;2\pi&space;\overline{f(r)r}\Delta&space;r." title="F(r_{i}) = 2\pi \int_{0}^{r_{i}} f(r)rdr = \sum_{1}^{i} 2\pi \overline{f(r)r}\Delta r." /></a>

And its derivative is:

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{dF(r)}{dr}&space;=&space;2\pi&space;f(r)r&space;\\&space;\therefore&space;\,&space;f(r)&space;=&space;\frac{dF(r)}{2\pi&space;rdr}." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{dF(r)}{dr}&space;=&space;2\pi&space;f(r)r&space;\\&space;\therefore&space;\,&space;f(r)&space;=&space;\frac{dF(r)}{2\pi&space;rdr}." title="\frac{dF(r)}{dr} = 2\pi f(r)r \\ \therefore \, f(r) = \frac{dF(r)}{2\pi rdr}." /></a>

Since the cumulative distribution can be computed only at the radial break points of the Monte Carlo simulation, it is necessary to fit a model for a continuous description of the CDF curve and numerically calculate the derivative. Those relations are presented in graphical format below.

<img src="images/cumintegral_annular_fit_edu.png" width="650">

The model chosen to fit the annular CDF with respect to radius is a modification of the two term exponential function commonly used to fit univariate APSF CDF, including an additional term and pressure dependence. The model is described as:

<a href="https://www.codecogs.com/eqnedit.php?latex=F(r)&space;=&space;c_1^{'}&space;-&space;(c_2^{'}&space;e^{c_3^{'}&space;r}&space;&plus;&space;c_4^{'}&space;e^{c_5^{'}&space;r}&space;&plus;&space;c_6^{'}&space;e^{c_7^{'}&space;r})," target="_blank"><img src="https://latex.codecogs.com/gif.latex?F(r)&space;=&space;c_1^{'}&space;-&space;(c_2^{'}&space;e^{c_3^{'}&space;r}&space;&plus;&space;c_4^{'}&space;e^{c_5^{'}&space;r}&space;&plus;&space;c_6^{'}&space;e^{c_7^{'}&space;r})," title="F(r) = c_1^{'} - (c_2^{'} e^{c_3^{'} r} + c_4^{'} e^{c_5^{'} r} + c_6^{'} e^{c_7^{'} r})," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_1^{'}&space;=&space;c_1&space;=&space;2\pi\int_0^{\infty}f(r)rdr," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_1^{'}&space;=&space;c_1&space;=&space;2\pi\int_0^{\infty}f(r)rdr," title="c_1^{'} = c_1 = 2\pi\int_0^{\infty}f(r)rdr," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_2^{'}&space;=&space;c_2&space;/&space;P," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_2^{'}&space;=&space;c_2&space;/&space;P," title="c_2^{'} = c_2 / P," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_3^{'}&space;=&space;c_3&space;/&space;P," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_3^{'}&space;=&space;c_3&space;/&space;P," title="c_3^{'} = c_3 / P," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_4^{'}&space;=&space;(c_1^{'}-c_2^{'})&space;c_4," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_4^{'}&space;=&space;(c_1^{'}-c_2^{'})&space;c_4," title="c_4^{'} = (c_1^{'}-c_2^{'}) c_4," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_5^{'}&space;=&space;c_5," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_5^{'}&space;=&space;c_5," title="c_5^{'} = c_5," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_6^{'}&space;=&space;(c_1^{'}&space;-&space;c_2^{'})(1&space;-&space;c_4)," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_6^{'}&space;=&space;(c_1^{'}&space;-&space;c_2^{'})(1&space;-&space;c_4)," title="c_6^{'} = (c_1^{'} - c_2^{'})(1 - c_4)," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_7^{'}&space;=&space;c_6," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_7^{'}&space;=&space;c_6," title="c_7^{'} = c_6," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;P&space;=&space;\text{pressure}&space;/&space;1013.25," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;P&space;=&space;\text{pressure}&space;/&space;1013.25," title="P = \text{pressure} / 1013.25," /></a>

where pressure is the atmospheric pressure at the surface (mbar), <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_2" title="c_2" /></a> to <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_6" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_6" title="c_6" /></a> are fitted parameters and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_1" title="c_1" /></a> is the total fraction of diffusely transmitted photons (will equal 1 if APSF is normalized). Note that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_2^{'}&space;&plus;&space;c_4^{'}&space;&plus;&space;c_6^{'}&space;=&space;c_1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_2^{'}&space;&plus;&space;c_4^{'}&space;&plus;&space;c_6^{'}&space;=&space;c_1" title="c_2^{'} + c_4^{'} + c_6^{'} = c_1" /></a>. This model can be fitted with the function `fit_annular` and solved at requested radial positions with the function `predict_annular` (unidimensional).

The predictions can be of three types: (1) `"cpsf"` solves for the cumulative of the PSF; (2) `"dpsf"` solves for the numeric derivative of the cumulative distribution to retrieve the density PSF; and (3) `"psf"` uses the density PSF and the quadrature rule to calculate the integral density PSF over the annulus (or grid cell) area (discrete PSF).

The unidimensional predictions are presented below:
<table>
    <tr>
        <td><img src="images/convergence_annular.png" width="325"></td>
        <td><img src="images/convergence_annular_2.png" width="325"></td>
    </tr>
    <tr>
        <td><img src="images/convergence_annular_4.png" width="325"></td>
        <td><img src="images/convergence_annular_3.png" width="325"></td>
    </tr>
</table>

With the function `predict_grid`, it is possible to reconstruct a discrete PSF grid at any sensor resolution from the annular simulations. In this case, the radial distances are calculated to the grid cell corners and the discrete PSF calculated with bidimensional quadrature. The example below show a reconstruction of a grid PSF at 30 m resolution based on the `fit_annular` model. The Mean Absolute Relative Error (MARE) to a native grid simulation under the same conditions is 0.09.

<table>
    <tr>
        <td><img src="images/demo_annular_grid.png" width="325"></td>
        <td><img src="images/demo_diff_annular_grid.png" width="325"></td>
    </tr>
</table>

### Fitting sectorial geometry simulations

One generalization in two dimensions is to keep the polar coordinates but divide the annuli in sectors (polar grid). Recall from the [accumulator geometries](https://github.com/AlexCast/apsfs/wiki/Accumulator-geometries) section that for this condition the APSF depends on radius and azimuth and can be described as:

<a href="https://www.codecogs.com/eqnedit.php?latex=g(i,j)&space;=&space;\int_{\theta_{j}-\Delta&space;\theta}^{\theta_{j}}&space;\int_{r_{i}-\Delta&space;r}^{r_{i}}&space;f(r,\theta)rdrd\theta&space;=&space;\overline{f(r,&space;\theta)r}\Delta&space;r&space;\Delta&space;\theta," target="_blank"><img src="https://latex.codecogs.com/gif.latex?g(i,j)&space;=&space;\int_{\theta_{j}-\Delta&space;\theta}^{\theta_{j}}&space;\int_{r_{i}-\Delta&space;r}^{r_{i}}&space;f(r,\theta)rdrd\theta&space;=&space;\overline{f(r,&space;\theta)r}\Delta&space;r&space;\Delta&space;\theta," title="g(i,j) = \int_{\theta_{j}-\Delta \theta}^{\theta_{j}} \int_{r_{i}-\Delta r}^{r_{i}} f(r,\theta)rdrd\theta = \overline{f(r, \theta)r}\Delta r \Delta \theta," /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;g(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;g(i,j)" title="g(i,j)" /></a> is the discrete APSF at the polar grid cell <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\{i,j\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\{i,j\}" title="\{i,j\}" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;f(r,\theta)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;f(r,\theta)" title="f(r,\theta)" /></a> is the density PSF and 
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\overline{f(r,\theta)r}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\overline{f(r,\theta)r}" title="\overline{f(r,\theta)r}" /></a> the average product of the density PSF and the radius within the annulus sector. Analogously to the annular geometry, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;f(r,\theta)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;f(r,\theta)" title="f(r,\theta)" /></a> can be calculated from the mixed partial derivative of the bidimensional cumulative distribution function. The bidimensional cumulative distribution function, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;F(r_{i},\theta_{j})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;F(r_{i},\theta_{j})" title="F(r_{i},\theta_{j})" /></a>, is:

<a href="https://www.codecogs.com/eqnedit.php?latex=F(r_{i},\theta_{j})&space;=&space;\int_{0}^{\theta_{j}}&space;\int_{0}^{r_{i}}&space;f(r,\theta)rdrd\theta&space;=&space;\sum_{1}^{j}&space;\sum_{1}^{i}&space;\overline{f(r,\theta)r}\Delta&space;r\Delta&space;\theta." target="_blank"><img src="https://latex.codecogs.com/gif.latex?F(r_{i},\theta_{j})&space;=&space;\int_{0}^{\theta_{j}}&space;\int_{0}^{r_{i}}&space;f(r,\theta)rdrd\theta&space;=&space;\sum_{1}^{j}&space;\sum_{1}^{i}&space;\overline{f(r,\theta)r}\Delta&space;r\Delta&space;\theta." title="F(r_{i},\theta_{j}) = \int_{0}^{\theta_{j}} \int_{0}^{r_{i}} f(r,\theta)rdrd\theta = \sum_{1}^{j} \sum_{1}^{i} \overline{f(r,\theta)r}\Delta r\Delta \theta." /></a>

And its [mixed partial derivative](https://en.wikipedia.org/wiki/Hessian_matrix) is:

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\partial&space;}{\partial&space;r}\left(\frac{\partial&space;F(r,\theta)}{\partial&space;\theta}\right)&space;=&space;\frac{\partial^{2}&space;F(r,\theta)}{\partial&space;r&space;\partial&space;\theta}&space;=&space;f(r,\theta)r&space;\\&space;\therefore&space;\,&space;f(r,\theta)&space;=&space;\frac{\partial^{2}&space;F(r,\theta)}{r&space;\partial&space;r&space;\partial&space;\theta}." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\partial&space;}{\partial&space;r}\left(\frac{\partial&space;F(r,\theta)}{\partial&space;\theta}\right)&space;=&space;\frac{\partial^{2}&space;F(r,\theta)}{\partial&space;r&space;\partial&space;\theta}&space;=&space;f(r,\theta)r&space;\\&space;\therefore&space;\,&space;f(r,\theta)&space;=&space;\frac{\partial^{2}&space;F(r,\theta)}{r&space;\partial&space;r&space;\partial&space;\theta}." title="\frac{\partial }{\partial r}\left(\frac{\partial F(r,\theta)}{\partial \theta}\right) = \frac{\partial^{2} F(r,\theta)}{\partial r \partial \theta} = f(r,\theta)r \\ \therefore \, f(r,\theta) = \frac{\partial^{2} F(r,\theta)}{r \partial r \partial \theta}." /></a>

Since the main objective of the sectorial simulations is to include asymmetry from varying view angle, a more complex model was used for interpolation of the bidimensional cumulative PSF, allowing for a third predictor (e.g., view angle). This model first uses [singular value decomposition](https://en.wikipedia.org/wiki/Hessian_matrix) (SVD) of the PSF polar grid, than fit each component of the u and v structural parameters with polynomial expansions. In its simplest format (without a third predictor) and in vector notation, it can be described as:

<a href="https://www.codecogs.com/eqnedit.php?latex=F(r_{i},\theta_{j})&space;=&space;\sum_{k&space;=&space;1}^{n}&space;\sigma_{k}&space;u_{k,i}&space;v_{k,j}," target="_blank"><img src="https://latex.codecogs.com/gif.latex?F(r_{i},\theta_{j})&space;=&space;\sum_{k&space;=&space;1}^{n}&space;\sigma_{k}&space;u_{k,i}&space;v_{k,j}," title="F(r_{i},\theta_{j}) = \sum_{k = 1}^{n} \sigma_{k} u_{k,i} v_{k,j}," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=u_{k,i}&space;=&space;\sum_{p&space;=&space;0}^{m}&space;c_{u,k,p}r^{p}," target="_blank"><img src="https://latex.codecogs.com/gif.latex?u_{k,i}&space;=&space;\sum_{p&space;=&space;0}^{m}&space;c_{u,k,p}r^{p}," title="u_{k,i} = \sum_{p = 0}^{m} c_{u,k,p}r^{p}," /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=v_{k,j}&space;=&space;\sum_{p&space;=&space;0}^{m}&space;c_{v,k,p}\theta^{p}," target="_blank"><img src="https://latex.codecogs.com/gif.latex?v_{k,j}&space;=&space;\sum_{p&space;=&space;0}^{m}&space;c_{v,k,p}\theta^{p}," title="v_{k,j} = \sum_{p = 0}^{m} c_{v,k,p}\theta^{p}," /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=u_{k}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?u_{k}" title="u_{k}" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=v_{k}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?v_{k}" title="v_{k}" /></a> are the structural parameters of the SVD, <a href="https://www.codecogs.com/eqnedit.php?latex=\sigma_{k}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sigma_{k}" title="\sigma_{k}" /></a> its singular value, and <a href="https://www.codecogs.com/eqnedit.php?latex=c_{u,k,p}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_{u,k,p}" title="c_{u,k,p}" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=c_{v,k,p}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_{v,k,p}" title="c_{v,k,p}" /></a> the fitted polynomial coefficients of order <a href="https://www.codecogs.com/eqnedit.php?latex=m" target="_blank"><img src="https://latex.codecogs.com/gif.latex?m" title="m" /></a> to each component <a href="https://www.codecogs.com/eqnedit.php?latex=k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?k" title="k" /></a> of the structural parameters. This model can be fitted with the function `fit_sectorial` and solved at requested radial and azimuthal positions with the function `predict_sectorial`.

The sectorial predictions at a view angle of 60° are presented below:
<table>
    <tr>
        <td><img src="images/demo_sectorial_cpsf.png" width="325"></td>
        <td><img src="images/demo_sectorial_cpsf_diff.png" width="325"></td>
    </tr>
    <tr>
        <td><img src="images/demo_sectorial_psf.png" width="325"></td>
        <td><img src="images/demo_sectorial_psf_diff.png" width="325"></td>
    </tr>
</table>

As for the annular fit, it is also possible to use the sectorial fit to predict a regular grid. And example is presented below for a view angle of 60°. The Mean Absolute Relative Error (MARE) to a native grid simulation under the same conditions is 0.07.

<table>
    <tr>
        <td><img src="images/demo_sectorial_grid.png" width="325"></td>
        <td><img src="images/demo_diff_sectorial_grid.png" width="325"></td>
    </tr>
</table>

By default the viewing azimuth is set to 90° (from north), but can be changed with parameter `vaz`. Below are reconstructions for a viewing azimuths of 45° and 160°.

<table>
    <tr>
        <td><img src="images/demo_sectorial_grid_rot45.png" width="325"></td>
        <td><img src="images/demo_sectorial_grid_rot160.png" width="325"></td>
    </tr>
</table> 

### Rotating grid simulations

Although at this version no method is provided to fit grid simulations, their direct application is facilitated by rotating the azimuth for the correct viewing azimuth. By default simulations are performed at 90° (from north). The function `rotate_grid` can be used for rotation by specifying the viewing azimuth (`vaz`). Note that there is no extrapolation beyond the PSF convex hull and pixels beyond that limit will receive a value of zero (this is of no consequence to application, but prevents `NA` values that are incompatible with some adjacency correction methods). Below are rotations of grid simulations at 60° for viewing azimuths of 45° and 160°.

<table>
    <tr>
        <td><img src="images/demo_grid_rot45.png" width="325"></td>
        <td><img src="images/demo_grid_rot160.png" width="325"></td>
    </tr>
</table> 

### Concluding remarks

The utility of the model fits are many fold. Model parameters have low storage space and memory requirements, are generic in nature to include any new sensor, allow extrapolation in extent (with care!) and remove the noise fluctuations from insufficient statistical sampling in regions far from the origin, were probabilities are extremely low.

If the sensor view angle range within the swath is lower than 20°, grids reconstructed from annular fits should provide the best representation of the APSF. At higher view angles, sectorial fits with two predictors (radius and azimuth) are the next best representation. Although it is possible to include view angle as a third predictor for the sectorial fit, uncertainties will be higher.

<table>
    <tr>
        <td><b>Previous:</b>  <a href="https://github.com/AlexCast/apsfs/wiki/Sensor-configuration">Sensor configuration</a></td>
        <td><b>Next :</b> <a href="https://github.com/AlexCast/apsfs/wiki/Code-validation">Code validation</a></td>
    </tr>
</table>
