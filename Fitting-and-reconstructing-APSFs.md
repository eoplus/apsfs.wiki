The APSFs calculated in grid geometry are ready to be applied for sensors that match the spatial resolution of the simulations. This means that every sensor or band at a different resolution would require its own grid simulation. This is despite the fact that the underlying density PSF is the same for a given set of conditions differing only on the spatial resolution of the simulation grid. 

The APSFs differ between different spatial resolutions because the APSFs for real sensors (finite resolution) are discrete functions: they are the integrals of the density PSF over the grid cell areas. If it is possible to retrieve the underlying density PSF, the APSF can be reconstructed at any spatial resolution. This chapter describe the methods necessary to retrieve the density APSF and to perform the reconstruction. 

### Fitting annular geometry simulations

Annular geometries represent a problem that can be simplified to a single dimension. An example is the symmetrical condition represented by a nadir viewing sensor over a flat Lambertian surface. In that condition the APSF depends only on radius and can be described as:




The reason those APSFs are different at different spatial is because the PSF is an integrated value 

This can be a waste of storage space and computational time. For a given set of conditions differing only on the spatial resolution of the simulation grid, the underlying density PSF is the same