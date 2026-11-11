# StarAberrationDiagnostics

Diagnostics of the optical system from the shapes of the stars across the field - a script for
[PixInsight](https://pixinsight.com/). **[Deutsche Version](DE-Startseite)**

![StarAberrationDiagnostics dialog with the vector map preview](https://raw.githubusercontent.com/wiki/Trickx/StarAberrationDiagnostics/images/StarAberrationDiagnostics.png)

## What it does

- Vector map of every star's elongation, with streamlines and an orientation heatmap
- Sensor tilt from the FWHM across the field (Siril-style quadrants, 11×11 grid, tilt axis, Δz and tilt angle)
- Corrector spacing and field curvature from the radial/tangential pattern at the field edge
- Coma field and coma-free point from the asymmetry of each star, for collimation
- The tracking error shared by all stars, measured and optionally subtracted
- An assessment of the results with suggested corrections, in the order in which to work through them
- A series analysis of frames before and after a meridian flip, including the plate-solve distortion

## Installation in PixInsight

1. Resources > Updates > Manage Repositories
2. Add repository: `https://tricx.de/pi-scripts/StarAberrationDiagnostics/`
3. Run Check for Updates
4. Run via Script > Tricx > StarAberrationDiagnostics

## Handbook: how the diagnostics work

The chapters explain every computation of the script: what each error does to the stars, and how the
script captures it mathematically. They build on each other, but each can be read on its own.

0. [Project status and disclaimer](00-Project-status-and-disclaimer)
1. [Project idea](01-Project-idea)
2. [Stars as a probe of the optics](02-Stars-as-a-probe-of-the-optics)
3. [Finding and measuring the stars](03-Finding-and-measuring-the-stars)
4. [Describing the shape of a star](04-Describing-the-shape-of-a-star)
5. [Tracking and guiding errors](05-Tracking-and-guiding-errors)
6. [The vector map, streamlines and heatmap](06-The-vector-map-streamlines-and-heatmap)
7. [Focus, sensor tilt and field curvature](07-Focus-sensor-tilt-and-field-curvature)
8. [Radial and tangential patterns: corrector spacing](08-Radial-and-tangential-patterns-corrector-spacing)
9. [Coma and collimation](09-Coma-and-collimation)
10. [The assessment and the order of corrections](10-The-assessment-and-the-order-of-corrections)
11. [Series: before and after the meridian flip](11-Series-before-and-after-the-meridian-flip)
12. [Plate-solve distortion (SIP)](12-Plate-solve-distortion-SIP)
13. [Limits and good practice](13-Limits-and-good-practice)

In depth (in German): [Koma - wie sie entsteht](https://tricx.de/pi-scripts/StarAberrationDiagnostics/de/koma.html), how coma arises, with computed ray
traces and a simulator, and [Typische Fehler eines Newton-Teleskops](https://tricx.de/pi-scripts/StarAberrationDiagnostics/de/newton.html), the typical
errors of a Newtonian, with computed star images.
The dialog reference with interactive simulators of the maps: [https://tricx.de/pi-scripts/StarAberrationDiagnostics/dialog/](https://tricx.de/pi-scripts/StarAberrationDiagnostics/dialog/).
