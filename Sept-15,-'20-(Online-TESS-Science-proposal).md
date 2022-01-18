# Title: Revive the TESS atlas
**Pitched by:** Dan Foreman-Mackey

**Interested participants (add your name!):** Jiayin Dong, Lucy Lu, Nick Saunders, Natalia Guerrero, Soichiro Hattori, Jessie Christiansen, Amogh Desai, Rodrigo Luger, Avi Vajpeyi, Fredi Quispe, you?

**Slack channel (use the “#project-” prefix):** project-tess-atlas

**Other relevant links:** https://github.com/dfm/tess-atlas, https://tess.world/  

## Description:
At the https://tess.science/two meeting we started a project to build an open catalog of transiting exoplanet fits using the https://docs.exoplanet.codes software. The idea is that as new TOIs were discovered, this bot would download the data and automatically run a simple transit fit and publish a Jupyter notebook with the full fit results. Since then, the project has been dormant but it still seems like a nice idea!

## Subprojects (at least 3):
The code needs to be updated (or completely re-written) to work with the current version of exoplanet
Some experiments should be done with recent discoveries (depends on the first)
Generalized to include fits for FFI candidates using eleanor, or something similar (doesn’t need to depend on the others)
Generate links from ExoFOP-TESS to these notebooks? Pull the fits across in some automated way? (If desirable to put them alongside the community and TFOP fits currently hosted).

## Needs help with: 
Reliably fitting transits; using FFI light curve tools like eleanor; experience with exoplanet/PyMC3/probabilistic modeling
