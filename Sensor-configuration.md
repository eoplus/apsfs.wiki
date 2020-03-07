The code allows the user to specify three properties of the sensor: its vertical position, view angle and Field of View (FOV). 

### Position

Vertical position is specified in Km above the surface. As an example, Landsat 8 is at an altitude of 705 Km, Sentinel-2 at 786 km and the Dove cubesats of the Planet Scope Constellation fly at about 475 Km. Horizontal position cannot be set directly by the user. The PSF as a convolution filter by definition requires that the observation target be at the center of the geometry. Therefore, when viewing at directions away from nadir, the senor horizontal position is shifted as necessary to point to the origin of the coordinate system.

### View angle

Any view angle can be specified between [0,90) degrees. note t