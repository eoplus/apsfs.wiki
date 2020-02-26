# User guide: apsfs

## Geometries

The backward Monte Carlo code can accumulate photons that reach the surface in three different geometries that will be appropriate for different conditions being simulated and different intended uses of those simulations.

For symmetric problems (e.g., nadir view over a flat Lambertian surface) the contribution of an area element to the diffusely transmitted photons reaching the sensor within the solid angle of the target surface depends only on its radial distance to the center of the target surface. The result of the simulation is the contribution of each annulus (area integral) to the diffuselly transmitted photons reaching the sensor, and is returned as a numeric vector. The break points indicating the limits of each annulus and the mid point of each annulus are also returned.

<img src="/images/annular_geom.png" width="300">
![](/images/annular_geom.png | width = 300)



