A sensor measuring the upward radiance at any given height above the surface is measuring the radiance of the surface-atmosphere system. The air medium between the surface and the sensor contributes both with a direct signal (backscattered solar radiation) and indirect signals (attenuation of the radiance propagating in a given direction and change in directionality of the light field). If the intent is to observe surface properties, the effects of the atmosphere must be removed in a process commonly called "atmospheric correction" (AC). 

Most of the AC codes available compensate for the direct signal and for the indirect signal of attenuation, but do not compensate for the directionality effect of atmospheric scattering. The scheme below illustrate the problem:

<img src="images/adjacency_scheme.png">

The signal measured when pointing at the target (red line) is contaminated by radiance from surrounding surface area elements that were scattered by the atmosphere into the Field of View (FOV) of the sensor. This component is called "adjacency effect" or "atmospheric blurring", causing loss of contrast. For remote sensing of land surfaces the loss of contrast will deteriorate spectral classifications and visual identification and can be of relevance specially under more turbid atmospheres. For remote sensing over water "near" (< 1 km) the shore, however, the problem can be severe since water typically has much lower reflectance than land, specially for wavelengths larger than 700 nm. 
 
### Definition of a Point Spread Function

The formal definition of the Point Spread Function is an imaging sensor's response to a point source. This is normally evaluated during sensor calibration, representing the combined effect of the optical elements of the assembly, and we need not to dwell on this sensor effect. How does that definition relates to the problem of adjacency effects? It can be 

<img src="images/psf_scheme.png" width = "500">

However, we use the PSF from an alternative perspective


It practice is a convolution filter. The Wikipedia entry on the [PSF](https://en.wikipedia.org/wiki/Point_spread_function) has many interesting information and examples.


**Next**: [Simulating APSFs](https://github.com/AlexCast/apsfs/wiki/Simulating-APSFs)