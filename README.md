# Recovering True Ridge Width from AFM Line Scans

**USC MASC 534 · Materials Characterization · Fall 2026**  
**Author** · Wenshuai Qiu (individual project)  
**GitHub username** · wenshuaiQiu   
**10-minute walkthrough** · [Watch the video](./AFM_Walkthrough_10min.mp4)

## Abstract

A rectangular ridge that is 20 nm wide can appear 32 nm wide in an atomic force microscope (AFM) line scan. How much of that width belongs to the sample? This interactive simulator connects the point where a rounded tip touches the ridge to the width measured at half height. Users can recover a width for a known tip radius or calculate the range of widths compatible with a specified radius interval. All worked examples use simulated data.

## Physical background

A rigid spherical apex of radius $R$ crosses an isolated rectangular ridge of height $h$ and true width $w$ on a flat substrate. The scan runs perpendicular to the ridge. Lengths are in nanometers and $0<h\le R$. As the tip approaches the ridge, the side of the sphere can touch the upper corner while the lowest point of the tip is still outside the true edge [1, 2].

At a recorded height of $h/2$, the sphere center lies $R-h/2$ above the upper corner. If $d$ is the horizontal distance from that corner to the tip centerline, the circle gives

$$
d^2+(R-h/2)^2=R^2. \tag{1}
$$

Both edges contribute to the apparent width $W$. The forward prediction and inverse correction are

$$
W=w+2d,\qquad w=W-2\sqrt{Rh-h^2/4}. \tag{2}
$$

For a fixed measured $W$ and $h$, a larger assumed radius means more broadening to subtract. The largest admissible radius gives the smallest corrected width. The endpoints bound the effect of radius uncertainty alone.

## Running the simulator

Download `index.html` and open it in Chrome with JavaScript enabled. All simulation and plotting code is embedded in the HTML file. No package installation or server is required.

1. **Simulate a scan.** Set $R$, $h$ and $w$. Use **Show edge contact** to distinguish the tip apex from the contact point. Read the two intersections at half height. **Compare tips** shows two scans of the same 20 nm wide, 4 nm high sample.
2. **Recover true width.** Enter $W$ and $h$, or select **Use current scan** to copy these two observations from the single-tip scan. Choose **Known radius** for one estimate or **Radius range** for bounds. The generating value of $w$ is not an input to this calculation.
3. **Explore uncertainty.** Compare **h = 4 nm** and **h = 8 nm**. Each height generates a new scan of a 20 nm wide ridge using a 10 nm tip. The inverse calculation uses the same assumed radii, 8–12 nm, in both cases. Use **Download PNG** or **Download SVG** to save the active figure.

## Results and validation

The forward model samples the apex trajectory and locates the two half-height crossings by linear interpolation. Subtracting their lateral positions yields a numerical width that can be checked against Eq. (2).

**Table 1. Known-radius check for a 20 nm wide ridge. Values are in nm.**

| Tip radius | Ridge height | Width from sampled scan | Analytical width | Recovered width |
|---:|---:|---:|---:|---:|
| 5 | 4 | 28.00 | 28.00 | 20.00 |
| 10 | 4 | 32.00 | 32.00 | 20.00 |
| 10 | 8 | 36.00 | 36.00 | 20.00 |

For the second row, the true edges are at $x=\pm10$ nm and the half-height crossings are at $x=\pm16$ nm. Each edge therefore contributes 6 nm of broadening. Across the three cases in Table 1, the largest absolute difference between the sampled and analytical widths was approximately $3.31 \times 10^{-7}$ nm. This checks the numerical implementation of the ideal geometry. Experimental accuracy requires a separate comparison with a physical sample.

**Table 2. Effect of ridge height with the same 8–12 nm radius interval. The generating radius is 10 nm.**

| Height (nm) | Apparent width (nm) | Corrected width interval (nm) | Interval span (nm) |
|---:|---:|---:|---:|
| 4 | 32.00 | 18.73–21.42 | 2.68 |
| 8 | 36.00 | 18.11–22.14 | 4.03 |

Both intervals contain the 20 nm input width. Doubling the height widens the interval by about 1.35 nm. The span is calculated before the endpoints are rounded. For a taller ridge in this model, the half-height contact geometry makes the inferred width more sensitive to the assumed radius.

## Limitations and future work

The interval assumes exact measurements of $W$ and $h$. It is a range over the chosen radii, with no probability assigned to its endpoints. An asymmetric or worn tip can depart from spherical geometry. Deformation of a soft sample can also change the measured profile. Experimental validation could use a calibrated tip and a ridge of independently known width [3].

AFM supplies a height profile, which lets the user define an edge at $h/2$. A top-view scanning electron microscope (SEM) image locates lateral edges from electron-image contrast. Comparing the reported widths requires stating how each method defines an edge. A next step would be to include uncertainty in the measured height and half-height crossings.

## Contributions and AI use

Wenshuai Qiu selected the ridge-width question and refined the project scope to include inverse correction and radius uncertainty. ChatGPT assisted with brainstorming, the proposal outline and the proposal figure. Codex assisted with simulator implementation and numerical checks.

## References

1. J. S. Villarrubia, “Algorithms for scanned probe microscope image simulation, surface reconstruction, and tip estimation,” *J. Res. Natl. Inst. Stand. Technol.* **102**, 425–454 (1997). [DOI](https://doi.org/10.6028/jres.102.030)
2. J. Canet-Ferrer, E. Coronado, A. Forment-Aliaga, and E. Pinilla-Cienfuegos, “Correction of the tip convolution effects in the imaging of nanostructures studied through scanning force microscopy,” *Nanotechnology* **25**, 395703 (2014). [DOI](https://doi.org/10.1088/0957-4484/25/39/395703)
3. R. G. Dixson, R. A. Allen, W. F. Guthrie, and M. W. Cresswell, “Traceable calibration of critical-dimension atomic force microscope linewidth measurements with nanometer uncertainty,” *J. Vac. Sci. Technol. B* **23**, 3028–3032 (2005). [DOI](https://doi.org/10.1116/1.2130347)
