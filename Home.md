# User guide: apsfs

## Geometries

The backward Monte Carlo code can accumulate photons that reach the surface in three different geometries that will be appropriate for different conditions being simulated and different intended uses of those simulations.

For symmetric problems (e.g., nadir view over a flat Lambertian surface) the contribution of an area element to the diffusely transmitted photons reaching the sensor within the solid angle of the target surface depends only on its radial distance to the center of the target surface.

![Annular geometry](![annular_geom](https://user-images.githubusercontent.com/3008100/75363629-5f8b9080-5888-11ea-96bf-f16cc2c03fc3.png))