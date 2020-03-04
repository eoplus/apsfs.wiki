Since the Atmospheric Point Spread Function (APSF) describe the (relative) magnitude of the contribution of each surface area element to the signal received by the sensor, it is necessary to resort to Radiative Transfer theory for its simulation. Radiative transfer deals with the propagation of electromagnetic energy in a scattering medium. 

ADD HERE: theory on the MC integration and environmental signal as in Tanre et al. 1981

But it is important to keep in mind that Monte Carlo methods are based on integration and cannot provide directly the PSF related to the area elements, but the PSF integrated over finite areas. With the area know, it is possible to calculate 



The scheme of the right most figure illustrate how this code simulates the Atmospheric Point Spread Function with Backward Monte Carlo Radiative Transfer simulations, by using yet another symmetry: the photon paths from surface to sensor have the same probability as the reversed paths from sensor to surface. 

To simulate an APSF the primary step is to define the atmospheric properties. The following information are required:

* Aerosol properties:
    * Scattering phase function;
    * Attenuation coefficient;
    * Single scattering albedo;


The function `atm_prfl` helps to build such a matrix. It requires as inputs a atmospheric profile of pressure at specified heights, the aerosol optical thickness at surface, the aerosol scale height in Km, the aerosol single scattering albedo and the Rayleigh optical thickness at surface