The APSFs calculated in grid geometry are ready to be applied for sensors that match the spatial resolution of the simulations. This means that every sensor or band at a different resolution would require its own grid simulation. This is despite the fact that the underlying density PSF is the same for a given set of conditions differing only on the spatial resolution of the simulation grid. 

The APSFs differ between different spatial resolutions because the APSFs for real sensors (finite resolution) are discrete functions: they are the integrals of the density PSF over the grid cell areas. If it is possible to retrieve the underlying density PSF, the APSF can be reconstructed at any spatial resolution. 

This chapter describe the methods necessary to retrieve the density APSF and to perform the reconstruction. 

### Fitting annular geometry simulations

Annular geometries represent a problem that can be simplified to a single dimension. An example is the symmetrical condition represented by a nadir viewing sensor over a flat Lambertian surface. Recall from the accumulator geometries section that for this condition the APSF depends only on radius and can be described as:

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

where pressure is the atmospheric pressure at the surface (mbar), <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_2" title="c_2" /></a> to <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_6" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_6" title="c_6" /></a> are fitted parameters and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_1" title="c_1" /></a> is the total fraction of diffusely transmitted photons (will equal 1 if APSF is normalized). Note that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;c_2^{'}&space;&plus;&space;c_4^{'}&space;&plus;&space;c_6^{'}&space;=&space;c_1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;c_2^{'}&space;&plus;&space;c_4^{'}&space;&plus;&space;c_6^{'}&space;=&space;c_1" title="c_2^{'} + c_4^{'} + c_6^{'} = c_1" /></a>. This model can be fitted with the function `fit_annular` and solved at requested radial positions with the function `predict_annular` (unidimensional) or `predict_grid` (bidimensional).

The predictions can be of three types: (1) `"cpsf"` solves for the cumulative of the PSF; (2) `"dpsf"` solves for the numeric derivative of the cumulative distribution to retrieve the density PSF; and (3) `"psf"` uses the density PSF and the quadrature rule to calculate the integral density PSF over the annulus (or grid cell) area (discrete PSF).

The unidimensional predictions are presented below:

```r
data(asim)
psfl  <- asim["con"] # Note that input to fit_annular must be a list!
fit   <- fit_annular(psfl, norm = TRUE, nstart = 30)

par(mar = c(5, 5, 3, 2), mfcol = c(2, 2))

# Check visually that the optimization found a global minimum if
# the sorted statistics (Mean Absolute Relative Error) reaches a stable
# minima:
plot(fit$mare_seq, xlab = "Iteration", ylab = "MARE", type = "o")

# Compare data and model for the cumulative PSF:
x     <- asim[["con"]]$bin_brks
est   <- predict_annular(x, fit, type = "cumpsf")
plot(x, cum_psf(asim[["con"]]), xlab = "Radius (km)", ylab = "CDF", 
  xaxs = "i", yaxs = "i")
lines(x, est,  lwd = 2, col = "red")
legend("bottomright",  "Model fit", lty = 1, col = "red", bty = "n")

# Predict the density PSF (1/km2):
x     <- asim[["con"]]$bin_brks
est   <- predict_annular(x, fit, type = "dpsf")
plot(x, est, xlab = "Radius (km)", ylab = expression(density~PSF~(km^-2)), 
  xlim = c(0, 5), ylim = c(5e-4, 1e2), xaxs = "i", yaxs = "i", log = "y", 
  type = "l", col = "red", lwd = 2)
legend("topright",  "Calculated from model", lty = 1, col = "red", bty = "n")

# Predict discrete PSF and compare to data:
x1    <- asim[["con"]]$bin_brks
x2    <- asim[["con"]]$bin_mid
y     <- (asim[["con"]]$bin_phtw / sum(asim[["con"]]$bin_phtw))
est   <- predict_annular(x1, fit, type = "psf")
plot(x2[-1], y[-1], xlab = "Radius (km)", ylab = "APSF (unitless)", 
  xlim = c(0, 5), ylim = c(5e-5, 1e-2), xaxs = "i", yaxs = "i", log = "y")
lines(x2[-1], est[-1],  lwd = 2, col = "red")
legend("topright",  "Calculated from model", lty = 1, col = "red", bty = "n")
```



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
