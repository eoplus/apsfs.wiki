The code was validate against results from previous studies. We own a lot to them for laying out the path for this application. In this section, we describe our attempts to replicate published results concerning APSFs. To avoid copyright infringement, our reconstruction of the results are presented here, with indication to the original figure numbers and links to the online article.

### Validation 01

This validation attempts to reproduce the results presented by Dieder Tanré, Maurice Herman and Pierre-Yves Deschamps in their study [Influence of the background contribution upon space measurements of ground reflectance](https://www.osapublishing.org/ao/abstract.cfm?uri=ao-20-20-3676) (1981). The the same base data for aerosol size distribution and vertical profile were used for input to Mie calculations and as model atmospheres for Monte Carlo calculations. The phase function and vertical profile are reproduced below (equivalent to Fig. 1 and 2 in the original study). 

<table>
    <tr>
        <td><img src="images/val_tanre81_fig01.png" width="450"></td>
        <td><img src="images/val_tanre81_fig02.png" width="450"></td>
    </tr>
</table>

There is a small difference in the aerosol profile, despite the same source. Our values are reproduced from Table 3 of [McClatchey _et al._ (1971)](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwiq1szbzpLoAhUOPewKHcdxCYMQFjAAegQICBAB&url=https%3A%2F%2Fapps.dtic.mil%2Fdtic%2Ftr%2Ffulltext%2Fu2%2F726116.pdf&usg=AOvVaw1xd868xcFDKe_aTNjt4UKX). Those small differences propagate to the integrated vertical aerosol extinction, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\tau_{\text{a}}(\lambda)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\tau_{\text{a}}(\lambda)" title="\tau_{\text{a}}(\lambda)" /></a> (Table 1). To minimize differences between the studies, our vertical optical thickness profiles, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\tau_{\text{z}}(\lambda)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\tau_{\text{z}}(\lambda)" title="\tau_{\text{z}}(\lambda)" /></a>, were normalized to the same values at surface as in the original study. Those changes are prior to the simulation of the APSFs. Only the standard profiles for 5 and 23 km visibility were used.

<table align="center">
   <caption>Table 1 - Vertical optical thickness calculated from the base data of McClatchey et al. (1971).</caption>
    <tr>
        <td></td>
        <td>Original</td>
        <td>apsfs</td>
        <td>Original</td>
        <td>apsfs</td>
    </tr>
    <tr>
        <td>Wavelength</td>
        <td>MC23</td>
        <td>MC23</td>
        <td>MC05</td>
        <td>MC05</td>
    </tr>
    <tr>
        <td>450</td>
        <td>0.2801</td>
        <td>0.2929</td>
        <td>0.9305</td>
        <td>1.0224</td>
    </tr>
    <tr>
        <td>850</td>
        <td>0.1550</td>
        <td>0.1637</td>
        <td>0.5151</td>
        <td>0.5713</td>
    </tr>
</table>

The following figures are equivalent to the their Fig. 5 and 6, showing the normalized cumulative distribution function of the diffusely transmitted photons with respect to radial distance from point of observation. Results for models MC23 and MC05 include the interaction of Rayleigh and aerosol scattering. 

<table>
    <tr>
        <td><img src="images/val_tanre81_fig05.png" width="450"></td>
        <td><img src="images/val_tanre81_fig06.png" width="450"></td>
    </tr>
</table>

Interestingly, the only clear difference between our results is the Rayleigh curve at 850 nm. In the original work, it reaches 0.5 at 5 km, but since the Rayleigh phase function is not dependent on wavelength, that difference would have to arise from the optical thickness effect alone, which their research show to be minor (in terms of spatial pattern of the APSF). Our values for the vertical Rayleigh optical thickness were the same. It could be an error during the production of the original image.

### Validation 02

The same model used in the previous study was implemented on the radiative transfer code 6SV of Eric F. Vermote, Dieder Tanré, Jean-Luc Deuzé, Maurice Herman and Jean-Jacques Morcrette ([Second Simulation of the Satellite Signal in the Solar Spectrum, 6S: An Overview](https://ieeexplore.ieee.org/abstract/document/581987), 1997). It was implemented as an average aerosol model. The vertical aerosol profile is not specified and the APSFs are computed here with the previous MC23 profile. The objective is to evaluate the effect of sensor altitude and view angle against the figures provided in the [6SV User Manual Part 2](http://6s.ltdri.org/pages/manual.html), section SUBROUTINE ENVIRO.

The images below show the effect of sensor altitude when close to the surface, for Rayleigh (left) and aerosols (right), and are equivalent to Fig. 2 and 3 of the SUBROUTINE ENVIRO section.

<table>
    <tr>
        <td><img src="images/val_6sv_fig02.png" width="450"></td>
        <td><img src="images/val_6sv_fig03.png" width="450"></td>
    </tr>
</table>

The images below show the effect of view angle, for Rayleigh (left) and aerosols (right), and are equivalent to Fig. 4a and 4b of the SUBROUTINE ENVIRO section.
<table>
    <tr>
        <td><img src="images/val_6sv_fig04a.png" width="450"></td>
        <td><img src="images/val_6sv_fig04b.png" width="450"></td>
    </tr>
</table>
