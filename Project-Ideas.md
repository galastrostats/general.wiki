Team projects should:
*  * cross chapter boundaries in the Ivezic text
*  * compare methods for at least one analysis step, one method per team member
*  * employ Bayesian methods at some point
*  * employ cross validation at some point
*  * consider one or more "real data" issues -- errors, outliers, limits, or missing data
*  * demonstrate good data display strategies in the final ipython notebook

{| border="1" align="center" style="text-align:center;"
! Project Number    
! Brief Description  
! Status  
! Useful Information  
|-
| 1        
| measure gas-star formation relation in presence of upper limits/missing data        
| TBD
| try kernel regression, cross validation, etc.
|-
| 2 
| perform SED classification by PCA then either compare with galaxy shape/morphology or use to analyze population statistics (e.g. mass function) by class
| TBD
| for shape/morphology: generate classes OR use existing classes or continuous params; for MF: try kernel density estimation
|-
| 3
| perform AGN classification or possibly photo-z refinement using KDA (sect. 9.3.5)
| TBD
|
|-
| 4
| compare PCA and rival techniques/iterative approaches to optimize identification of physically meaningful drivers of color gradients
| TBD
|
|-
| 5 
| fill in missing SDSS spectra using existing spectra as training set
| TBD
|
|-
| 6 
| apply KDA to classify galaxies as AGN or not (use external catalog crossmatch for training set)
| TBD
|
|-
| 7
| determine 3D environmental density using KDE adapted to non-spherical problem
| TBD
| 
|-
| 8
| compute and compare correlation functions for different subpopulations of galaxies selected by different criteria (e.g. evidence of recent star formation of varying timescale/intensity), assess spatial extent of common star formation histories in cosmic web
| TBD
| 
|-
| 9
| use the observed axial ratios of galaxies to determine their intrinsic 3D shapes
| TBD
| involves Bayesian and Monte Carlo modeling, number of shape families can be tested with cross validation
|-
| 10
| examine the mass-radius-color gradient relation 
| TBD
|
|-
| 11
| use mean shift classification to train H_2 prediction and apply to predict H_2 masses for RESOLVE
| TBD
| good to show off failure of PCA because H_2 relations are non-linear
|-
| 12
| assess group velocity dispersions and gaussianity by various methods
| TBD
| compare to Figs. 5.5, 5.7, could use 5.8.5
|-
| 13
| assess shape of baryonic and stellar mass functions using KDE and optimal width/Bayesian block histograms (5.7.2)
| TBD
| compare vs. methods in Eckert et al. 2016
|}