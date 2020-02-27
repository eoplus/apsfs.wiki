A sensor measuring the upward radiance at any given height above the surface is measuring the radiance of the surface-atmosphere system. The air medium between the surface and the sensor contributes both with a direct signal (backscattered solar radiation) and indirect signals (attenuation of the radiance propagating in a given direction and change in directionality of the light field). If the intent is to observe surface properties, the effects of the atmosphere must be removed in a process commonly called "atmospheric correction" (AC). 

Most of the AC codes available compensate for the direct signal and for the indirect signal of attenuation, but do not compensate for the directionality effect of atmospheric scattering. The scheme below illustrate the problem:

<img src="images/adjacency_scheme.png">

This component is called adjacency effect or atmospheric blurring, causing loss of contrast on the image from the contamination of the signal from a given surface area with a fraction of the signal of a nearby surface area ("spill over").
 
### Definition of a Point Spread Function

The Point Spread Function (PSF) is a convolution filter that describes the loss of contrast on an imaging system. The Wikipedia entry on the [PSF](https://en.wikipedia.org/wiki/Point_spread_function) is 