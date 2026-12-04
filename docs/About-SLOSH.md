---
layout: default
title: About SLOSH
order: 1
---
<!-- About-SLOSH.md                                  Last Change: 2026-12-04 -->

This page details the scientific and operational foundation of the Sea, Lake,
and Overland Surges from Hurricanes (SLOSH) model[^1].

## 1. MODEL PHYSICS AND GRID ARCHITECTURE

SLOSH is a numerical-dynamic tropical storm surge model that solves the
transport equations of motion integrated from the sea floor to the water
surface[^1][^2]. It is designed to compute storm surge heights across
continental shelves, coastlines, and inland water bodies, allowing for inland
routing and the overtopping of barriers such as levees, dunes, and roads[^1].

The model utilizes a polar, elliptical, or hyperbolic Arakawa-B grid system[^2].
This continuously varying grid allows for high spatial resolution in localized
bays and coastlines while stretching to a coarser mesh in deep ocean waters to
minimize computational load[^1][^2]. Water heights are computed at the cell
centers and momentum at the cell corners, and the coarser cells allow larger
time steps, which must still satisfy the CFL (Courant-Friedrichs-Lewy)
stability condition of the differential equations.

**Vertical datum:** Topographic and bathymetric data are referenced to a common
vertical datum. Currently the North American Vertical Datum of 1988 (NAVD-88)
is used for the CONUS basins, while an "Island Datum" is used for all the
island basins (Puerto Rico, U.S. Virgin Islands, Hawaii, Guam, and American
Samoa). Historically SLOSH used the
National Geodetic Vertical Datum of 1929 (NGVD-29), but those basins have been
retired.

**Horizontal datum:** SLOSH uses an Earth with a semi-major axis A of
6,378,294 m and an eccentricity E of 0.082 437 112 686 627. That implies a
semi-minor axis B = A * sqrt(1 - E^2) = 6,356,584 m and an inverse flattening
A / (A - B) = 293.7952. This corresponds closely to the Clarke 1880 ellipsoid,
except for an accidental swap of the tens and ones digits in A (Clarke 1880 has
6,378,249 m). More recently, SLOSH has been moving to the Geodetic Reference
System of 1980 (GRS-80) ellipsoid, with an A of 6,378,137 m and an E of
0.081 819 191 042 815 8. (WGS84 has the same A, but its E is
0.081 819 190 842 621 5.)

SLOSH incorporates various sub-grid scale features, including:

* 1-dimensional flow for rivers and streams[^3].
* Channel flow with chokes and expansions[^3].
* Cuts between barriers[^3].
* Increased wind friction coefficients for dense vegetation such as trees and
  mangroves[^3].

Amongst the more recent developments for SLOSH has been the introduction of
spatially varying bottom friction based on the Manning-n coefficient over land.
This is now done operationally for all regions except south Florida, which
instead uses a constant coefficient based on the basin's original testing[^5].

## 2. METEOROLOGICAL DRIVING FORCES

Because forecasting the exact wind field of a hurricane is highly complex, SLOSH
relies on a simplified parametric wind model to generate surface stresses[^2].
This wind model balances surface forces and is driven by standard forecast
parameters provided by the National Hurricane Center (NHC)[^1][^2]:

* Storm position as a function of time[^2].
* Central pressure[^2].
* Peripheral (ambient) pressure[^2].
* Radius of maximum winds[^2].

A constant drag coefficient is applied to compute the transfer of momentum from
the air to the water, which reduces the model's sensitivity to minor wind speed
errors by creating compensating convergence effects in the wind field[^1][^2].

## 3. ADDITIONAL PHYSICS: TIDES, WAVES AND RIVERS

**Astronomical Tides:**
The model accounts for finite amplitude effects. Historically, SLOSH did not
dynamically calculate astronomical tides; forecasters approximated high tide by
selecting a single constant water level, which could introduce errors if a storm
made landfall at low tide[^4]. Recent operational advancements have resolved
this by coupling a time-varying tidal component directly with the storm
surge[^4].

Using harmonic constants derived from the high-resolution ADvanced CIRCulation
(ADCIRC)
[ec2015 Tidal database](https://adcirc.org/products/adcirc-tidal-databases/)
and adjusted via the Tidal Constituent And Residual Interpolation (TCARI)
method, predicted tidal water levels are now calculated for each grid cell and
were initially superimposed onto the surge via tide method 1[^4]. While method 1
remains available, we now have method 3 (tidal forcing on the boundary) and the
more commonly used method 2 (addition and subtraction of the tide field from the
total water field every timestep for grid cells with bathymetry deeper than a
configurable depth threshold) to simulate fully dynamic interactions.

**Wind Waves:**
Short-period wind waves are generally omitted from core SLOSH computations to
focus purely on the long-period gravity wave of the storm surge. SLOSH has
historically been coupled to various wave models to account for wave set-up.
SLOSH was first coupled to SWAN; however, that code was not added to operations
due to it taking too long to run. More recently SLOSH has been coupled to a
second-generation wave model from the Great Lakes and that has been placed in
operations. However, because that code is currently unstable, it has also been
omitted from this repository.

**Rivers and Rain:**
SLOSH represents rivers only as sub-grid, one-dimensional flow features (see
section 1). We are experimenting with river flow as a boundary condition at the
point where a river enters a basin. A basin reaches inland to at least the 50
foot contour, so that point is the downstream end of the river. This is not
part of the model in this repository. Rain as a source of water is not
currently modeled.

## 4. OPERATIONAL FORECAST PRODUCTS

SLOSH serves as the foundational model for several critical NWS storm surge
guidance products:

* **Real-Time Forecasting:** SLOSH is run by the NHC when a hurricane threatens
  the coast, providing localized guidance for advisories and warnings[^2].
* **MEOW (Maximum Envelopes of Water):** A composite of the highest surge values
  at each grid location generated from thousands of hypothetical hurricane
  simulations with the same category, forward speed, and direction[^2].
* **MOM (Maximum of the MEOWs):** A composite of the absolute maximum surge
  heights for all simulated hurricanes of a given category, regardless of
  direction and speed[^2]. MOMs are widely used by FEMA and the U.S. Army Corps
  of Engineers for evacuation planning[^2].
* **P-Surge (Probabilistic Storm Surge):** An ensemble of SLOSH forecasts that
  vary the storm's speed, direction, intensity, and size based on historical NHC
  forecast errors to establish the probability of surge heights[^2].
* **P-ETSS (Probabilistic Extra-tropical Storm Surge):** Applies the SLOSH
  shallow-water equations to extra-tropical cyclones[^2]. Instead of the
  parametric wind model, P-ETSS uses 10-meter surface winds and sea level
  pressures generated by the NWS Global Forecast System (GFS), Global
  Ensemble Forecast System (GEFS), and Canadian Global Ensemble Prediction
  System (GEPS)[^2].

## 5. GEOGRAPHIC COVERAGE

SLOSH runs on *basins*. A basin is a grid (see section 1) that covers a stretch
of coast, and it has a short name, such as `NY3` (New York). The basins below
are the ones in the latest implementations: P-Surge v3.2.1 (July 22, 2026) and
P-ETSS v1.4.5 (July 7, 2026). In the maps, each basin is a grey shape labeled
with its name. NHC also shows its own, updated map of the
basins, which it uses for the latest MEOWs and MOMs (see NHC's
<a href="https://www.nhc.noaa.gov/nationalsurge/" target="_blank"
rel="noopener">National Storm Surge Hazard Maps</a> page, and its
<a href="https://www.nhc.noaa.gov/nationalsurge/images/SLOSHOperationalBasins_2025.png"
target="_blank" rel="noopener">basin map</a>, a large image).

## 6. P-SURGE COVERAGE

P-Surge runs on fine-resolution basins along the Atlantic, Gulf, Hawaii, Puerto
Rico, U.S. Virgin Islands, Guam, and American Samoa coasts (Hawaii, Guam and
American Samoa are in the sub-windows on the left):

![P-Surge basins](./images/coverage-psurge.jpg)

<!-- markdownlint-disable MD013 MD033 -->

| (OCONUS) | (Gulf) | (Florida) | (Atlantic) |
| --- | --- | --- | --- |
| <mark>HKW5: Kauai&ast;</mark> | EBR3: Laguna Madre | EPN3: Pensacola Bay | PN2: Penobscot |
| <mark>HHN5: Oahu&ast;</mark> | CR3: Corpus Christi | HPA2: Panama City | PV2: Providence |
| <mark>HMA5: Maui&ast;</mark> | PS2: Matagorda Bay | AP3: Apalachicola Bay | NY3: New York |
| <mark>HHW5: Hawaii&ast;</mark> | EGL3: Galveston Bay | CD2: Cedar Key | DE3: Delaware Bay |
| <mark>HGU5: Guam&ast;&ast;</mark> | EBP3: Sabine Lake | ETP3: Tampa Bay | CP5: Chesapeake Bay |
| <mark>HAS1: American Samoa&ast;&ast;</mark> | LF2: Vermillion Bay | HSFD: SW Florida | HOR3: Norfolk |
| <mark>HSJ3: Puerto Rico&ast;</mark> | MS7: New Orleans | <mark>HSFE: South Florida&ast;</mark> | HT3: Pamlico Sound |
| EVI2: US Virgin Islands | EMO2: Mobile Bay | <mark>HSFF: SE Florida&ast;</mark> | IL3: Wilmington |
| | | <mark>EOK3: Okeechobee&ast;</mark> | HCH2: Charleston |
| | | EJX3: Jacksonville | ESV4: Savannah |

<!-- markdownlint-enable MD013 MD033 -->

\* A basin that P-ETSS does not have (or, for Puerto Rico, a basin with another
name: `HSJ2` in P-ETSS).  
\*\* The Guam and American Samoa basins are experimental.

## 7. P-ETSS COVERAGE

P-ETSS uses the same kind of basins for the contiguous U.S., Puerto Rico and
the U.S. Virgin Islands, with some differences in the Florida basins, plus
basins for Seattle, San Francisco and Alaska. Larger, coarse basins (`NEP`,
`EXM`, `EGLC`, `EGOA`, and `EBBC`) cover the surrounding ocean (Alaska is in the
sub-window on the left):

![P-ETSS basins](./images/coverage-petss.jpg)

<!-- markdownlint-disable MD013 MD033 -->

| <mark>(Coarse)&ast;</mark> | <mark>(AK)&ast;</mark> | (Gulf) | (Florida) | (Atlantic) |
| --- | --- | --- | --- | --- |
| EBBC: Bering Beaufort Chukchi Sea | HSCC: Deadhorse | EBR3: Laguna Madre | EPN3: Pensacola Bay | PN2: Penobscot |
| EGOA: Gulf of Alaska | HAWI: Wainwright | CR3: Corpus Christi | HPA2: Panama City | PV2: Providence |
| NEP: West Coast | HOTZ: Kotzebue | PS2: Matagorda Bay | AP3: Apalachicola Bay | NY3: New York |
| EGLC: Gulf of America | HOME: Nome | EGL3: Galveston Bay | CD2: Cedar Key | DE3: Delaware Bay |
| EXM: East Coast | HAKN: King Salmon | EBP3: Sabine Lake | ETP3: Tampa Bay | CP5: Chesapeake Bay |
| | | LF2: Vermillion Bay | <mark>EFM2: Fort Myers&ast;</mark> | HOR3: Norfolk |
| | <mark><b>(Pacific)&ast;</b></mark> | MS7: New Orleans | HSFD: SW Florida | HT3: Pamlico Sound |
| | HSEA: Seattle | EMO2: Mobile Bay | <mark>EKE2: Florida Bay&ast;</mark> | IL3: Wilmington |
| | HSFO: San Francisco | | <mark>HMI3: Biscayne Bay&ast;</mark> | HCH2: Charleston |
| | | | <mark>PB3: Palm Beach&ast;</mark> | ESV4: Savannah |
| | | | <mark>CO2: Cape Canaveral&ast;</mark> | <mark>HSJ2: Puerto Rico&ast;</mark> |
| | | | EJX3: Jacksonville | EVI2: US Virgin Island |

<!-- markdownlint-enable MD013 MD033 -->

\* A basin that P-Surge does not have (or, for Puerto Rico, a basin with
another name: `HSJ3` in P-Surge).

## 8. MODEL ACCURACY AND VISUALIZATION

When precise meteorological driving parameters (track, intensity, size) are
provided, the SLOSH model predicts significant surge heights to an accuracy of
approximately +/- 20%[^1][^2].

**SLOSH Display Program (SDP)**  
SLOSH model outputs—specifically `rex` files containing time-lapsed snapshots of
surge elevations and wind data—are visualized using the SLOSH Display Program
(SDP)[^3]. To learn how to render these animations, view historical storm data,
and interrogate grid-specific surge heights, please visit the
[SLOSH Display Program (SDP) Documentation](https://noaa-mdl.github.io/sdp/).

---

### References

[^1]: Jelesnianski, C. P., Chen, J., and Shaffer, W. A. (1992). <a href="./papers/SLOSH_TR48.pdf" target="_blank" rel="noopener noreferrer">*SLOSH: Sea, Lake, and Overland Surges from Hurricanes (NOAA Technical Report NWS 48)*</a>. National Weather Service.
[^2]: Glahn, B., Taylor, A., Kurkowski, N., and Shaffer, W. A. (2009). <a href="http://www.nwas.org/digest/papers/2009/Vol33No1/Pg3-Glahn.pdf" target="_blank" rel="noopener noreferrer">*The Role of the SLOSH Model in National Weather Service Storm Surge Forecasting*</a>. National Weather Digest, 33(1), 3–14.
[^3]: NWS Meteorological Development Laboratory. (2006). <a href="./papers/SLOSH-UserTechSoftwareManual_101806_Finalv1.0.pdf" target="_blank" rel="noopener noreferrer">*SLOSH: Sea, Lake, and Overland Surges from Hurricanes User & Technical Software Documentation*</a>.
[^4]: Haase, A., Wang, J., Taylor, A., and Feyen, J. (2011). <a href="https://doi.org/10.1061/9780784412411.00014" target="_blank" rel="noopener noreferrer">*Coupling of Tides and Storm Surge for Operational Modeling on the Florida Coast*</a>. Proc. 12th Int. Conf. on Estuarine and Coastal Modeling, St. Augustine, FL, American Society of Civil Engineers, pp. 230-238. (The ASCE copy is behind a paywall; the <a href="https://slosh.nws.noaa.gov/pubs/data/2011_Haase_ECM12_Nov16.pdf" target="_blank" rel="noopener noreferrer">authors' final draft</a> is free.)
[^5]: Liu, H., A. Taylor, and K. Kang (2023). <a href="https://ams.confex.com/ams/103ANNUAL/mediafile/Manuscript/Paper411861/SLOSH-Manning_AMS_extended_f.pdf" target="_blank" rel="noopener noreferrer">*Including Spatially-Varying Bottom Friction within the SLOSH Model*</a>. 21st Symposium on the Coastal Environment, Denver, CO, Amer. Meteor. Soc., 8.2, 11 pp., https://ams.confex.com/ams/103ANNUAL/mediafile/Manuscript/Paper411861/SLOSH-Manning_AMS_extended_f.pdf

<!-- vim: set norl fdm=marker fmr=[fd],[/fd] spell!: -->