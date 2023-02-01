## Welcome to the Electron_transmission wiki!  
  
Electron transmission can be calculated using total elastic scattering cross-section $\sigma_{tot}$ data. These calculations are also described elsewhere [1]. We will use elastic scattering cross-section $\sigma_{el}$ data available from [2].

> :warning: The information given in `TotalCS_SelectedElements.csv` are in units of angstroms squared, which is converted to nanometers in the script, thus thickness inputs should also be in nanometers.

The following relation helps us avoid having to gather inelastic scattering cross-section $\sigma_{inel}$ data, which occur at small scattering angles.

$$\sigma_{tot}=\sigma_{inel} + \sigma_{el}$$

$$\sigma_{inel}=\frac{18 \sigma_{el}}{Z}$$

$$\sigma_{tot}= \frac{18 \sigma_{el}}{Z} + \sigma_{el}$$

We then calculate the total mean free path (total MFP) $\Lambda_{tot}$, which requires the number densities of each element in the compound of interest.

$$\Lambda_{tot}=\frac{1}{\sum N_{j} \sigma_{tot,j}}$$

$$N=\frac{N_{A}\rho}{M}$$

Where $N$ is the number density, and $j$ are the elements in the compound. $N_{A}$ is Avogadro's number, $\rho$ is the density, and $M$ is the moleuclar weight.

To calculate the total MFP is a compound, it is more convenient to write the problem the following way, where $\sigma_{tot}$ should be weighted by the molecular contribution (here X,Y):

$$\Lambda_{tot}=\frac{1}{\sum N_{compound}(X\sigma_{tot,element 1} + Y\sigma_{tot,element 2} + ...)}$$

For example for Si3N4:

$$\Lambda_{tot}=\frac{1}{N_{Si3N4}(3\sigma_{tot,Si} + 4\sigma_{tot,N})}=\frac{1}{\frac{N_{A}\rho_{Si3N4}}{M_{Si3N4}}(3\sigma_{tot,Si} + 4\sigma_{tot,N})}$$

It is convenient to use this formation such that there is no confusion about which densities $\rho$ and molecular weights $M$ are appropriate.

To convert the total MFP to % transmission $T$, the thickness $t$ must be known.

$$T=e^{-t/\Lambda_{tot}}$$


### References

[1] Dwyer, J. R.; Harb, M. Through a Window, Brightly: A Review of Selected Nanofabricated Thin-Film Platforms for Spectroscopy, Imaging, and Detection. Appl Spectrosc 2017, 71 (9), 2051–2075. https://doi.org/10.1177/0003702817715496.  
[2] Riley, M. E.; MacCallum, C. J.; Biggs, F. Theoretical Electron-Atom Elastic Scattering Cross Sections. Atomic Data and Nuclear Data Tables 1975, 15 (5), 443–476. https://doi.org/10.1016/0092-640X(75)90012-1.