# Dual-Band Microstrip Patch Antenna for 4G and 5G Applications

## Project Overview

This project presents the design, CST Studio Suite simulation,
fabrication, and experimental validation of a dual-band microstrip patch
antenna intended for 4G LTE and sub-6 GHz 5G wireless communication
applications.

The antenna uses a symmetrical aperture-loaded radiating patch. The
etched slots modify the surface-current paths and create two resonant
operating bands while maintaining a compact antenna footprint.

## Design Specifications

  -----------------------------------------------------------------------
  Parameter                           Specification
  ----------------------------------- -----------------------------------
  Antenna type                        Dual-band aperture-engineered
                                      microstrip patch antenna

  Substrate material                  FR4

  Relative permittivity               4.4
  (`\u0`{=tex}3b5r)                   

  Substrate thickness                 1.6 mm

  Overall substrate dimensions        40 mm `\u0`{=tex}0d7 30 mm

  Feed impedance                      50 `\u0`{=tex}3a9

  Simulation software                 CST Studio Suite
  -----------------------------------------------------------------------

## Operating Frequencies and Simulation Results

The research paper reports simulated resonances at approximately **2.6
GHz** and **4.45 GHz**.

  Performance parameter                       Lower band   Upper band
  ----------------------------------------- ------------ ------------
  Simulated resonant frequency                 \~2.6 GHz   \~4.45 GHz
  Simulated S`\u2`{=tex}081`\u2`{=tex}081       \~-20 dB     \~-60 dB
  VSWR                                           Below 2      Below 2

The paper also reports: - Far-field realized gain in the range of
approximately 2`\u2`{=tex}0135 dB. - Nearly omnidirectional H-plane and
dipole-like E-plane radiation characteristics. - Experimental resonances
near 2.7 GHz and in the 4.5`\u2`{=tex}0135 GHz range. - Measured
S`\u2`{=tex}081`\u2`{=tex}081 below -10 dB at both operating bands.

Small differences between simulated and measured results are discussed
in the paper in connection with fabrication tolerances, FR4 material
variations, connector parasitics, and soldering.

## Design and Analysis Workflow

1.  Define the antenna geometry and FR4 substrate.
2.  Create the aperture-loaded patch and 50 `\u0`{=tex}3a9 microstrip
    feed in CST Studio Suite.
3.  Refine the geometry, feedline, and ground-plane dimensions.
4.  Run electromagnetic simulations and inspect S-parameters.
5.  Evaluate VSWR at the resonant bands.
6.  Analyze far-field radiation patterns, directivity, and realized
    gain.
7.  Compare simulated results with the fabricated antenna measurements.

## Repository Contents

``` text
Dual-Band-4G-5G-Antenna-Design/
\u251c\u2500\u2500 CST_Project/
\u2502   \u2514\u2500\u2500 antenna3.cst
\u251c\u2500\u2500 Documentation/
\u2502   \u2514\u2500\u2500 Antenna.pdf
\u251c\u2500\u2500 Results/
\u2502   \u251c\u2500\u2500 S11_Results.png
\u2502   \u251c\u2500\u2500 VSWR_Results.png
\u2502   \u251c\u2500\u2500 Radiation_Pattern.png
\u2502   \u2514\u2500\u2500 Antenna_Design.png
\u2514\u2500\u2500 README.md
```

Add the CST project file, documentation, and result images to the
corresponding folders. The filenames in this tree are suggested names;
use the actual filenames you upload.

## Software and Tools

-   CST Studio Suite
-   Electromagnetic simulation and antenna optimization
-   RF and microwave engineering analysis

## Research Publication

**Title:** Dual-Band Microstrip Patch Antenna for 4G and 5G
Applications\
**Journal:** International Journal of Scientific Research in Engineering
and Management (IJSREM)\
**Publication:** Volume 10, Issue 05, May 2026\
**DOI:** [10.55041/IJSREM64249](https://doi.org/10.55041/IJSREM64249)

The paper lists **Tejaswini Shelake** as a student co-author, along with
the other authors and faculty contributors.

## Author

**Tejaswini Shelake**\
Electronics and Telecommunication Engineering

------------------------------------------------------------------------

*This README summarizes the design specifications and results reported
in the project documentation and research paper. Refer to the
publication for the complete methodology, figures, and experimental
discussion.*
