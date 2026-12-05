
# Hydrographic Variability and Mesoscale Eddy Interactions
### An Investigation of Argo Float 1900857 in the Agulhas Region

An independent oceanographic investigation combining Argo float observations,
satellite altimetry, mesoscale eddy tracking, atmospheric reanalysis, and
exploratory numerical experiments to examine hydrographic variability,
water-mass structure, transformation, and potential transport pathways
in the Agulhas region.

**Author:** Sylvia Hwang  
**Academic background:** B.Sc. Marine Geosciences, Universität Bremen  
**Study period:** 2008–2013  
**Primary investigation:** May 2009–January 2010  
**Study region:** Southwestern Indian Ocean / Agulhas region  
**Argo float:** 1900857  
**Project status:** Completed exploratory investigation  

[View the research portfolio](https://sylvia-marinegeo.github.io/)

## Project Overview

This project began with an unexpected observation in the hydrographic
record of Argo float 1900857.

During cycle 44, on 13 May 2009, the float recorded exceptionally warm,
saline water extending into intermediate depths. The anomaly was
accompanied by a pronounced depression of potential-density surfaces
relative to neighboring profiles.

The initial investigation raised a question:

**Could the anomalous hydrographic structure be explained by an encounter
with an anticyclonic mesoscale eddy?**

Expanding the analysis to the complete float record revealed a second,
more persistent anomaly during late 2009. This ultimately led to the
identification of a satellite-tracked anticyclone and a quantitative
assessment of the float's position relative to its effective boundary.

Having established this spatial association, the investigation shifted
toward understanding the water inside the anticyclone.

Initially, I expected that examining its hydrographic properties would
provide further evidence of its geographical origin. However, the
investigation gradually developed into a broader exploration of physical
oceanography, including vertical displacement, mode-water formation,
seasonal transformation, atmospheric forcing, and ocean transport.

The project also documents the evolving role of generative AI in
independent scientific learning and exploratory research.

## Research Notebooks

### Part I — From Anomaly to Anticyclone

*Following Argo Float 1900857 Through the Agulhas Region*

The first investigation focuses on identifying anomalous hydrographic
observations and evaluating their relationship with mesoscale circulation.

Topics include:

- Hydrographic anomaly detection
- Temperature, salinity, and potential-density structure
- Isopycnal displacement
- Satellite altimetry
- Mesoscale eddy identification and tracking
- Float–eddy proximity and contour containment

[View the Part I computational notebook](notebooks/01ArgoInvestigation.ipynb)

### Part II — Inside the Anticyclone

*Beyond the Search for an Origin*

The second investigation examines the internal hydrographic structure
of the anticyclone and explores potential mechanisms of water-mass
formation, transformation, and transport.

Topics include:

- Heave–spice decomposition
- Density-coordinate hydrographic analysis
- Vertical stratification and potential vorticity
- Mode-water identification and classification
- Regional Argo hydrographic comparisons
- Idealized convective mixing
- Atmospheric surface heat budgets
- Forward and backward Lagrangian particle tracking
- Numerical integration and sensitivity experiments
- Scientific uncertainty and methodological limitations

[View the Part II computational notebook](notebooks/02ArgoWaterMassAnalysis_Github.ipynb)

Embedded animation outputs have been removed from the GitHub publication
copy to reduce file size. The corresponding Python code and static
scientific figures have been retained.

## Research Objectives

1. Identify and characterize unusual hydrographic observations in the
   Argo float record.
2. Evaluate relationships between hydrographic anomalies and mesoscale
   circulation.
3. Quantify the spatial association between the float and identified
   anticyclonic eddies.
4. Distinguish vertical displacement from changes in water-mass
   properties.
5. Characterize the internal stratification and potential mode-water
   structure of the anticyclone.
6. Investigate potential water-mass transformation through seasonal
   cooling and vertical mixing.
7. Explore possible transport pathways using satellite-derived surface
   circulation.
8. Evaluate numerical reliability, methodological limitations, and
   scientific uncertainty.

## Principal Findings

### Part I — Identification of an Anticyclonic Encounter

#### May 2009: An Extreme Hydrographic Anomaly

Argo cycle 44 exhibited exceptionally warm, saline intermediate-depth
water.

At approximately 500 dbar:

| Property | Cycle 43 | Cycle 44 | Cycle 45 |
|---|---:|---:|---:|
| Conservative Temperature (°C) | 6.298 | 13.414 | 6.666 |
| Absolute Salinity (g/kg) | 34.553 | 35.445 | 34.579 |
| Potential Density Anomaly σ₀ (kg/m³) | 27.034 | 26.524 | 27.006 |

Three examined isopycnals were depressed by approximately 316–406 dbar
relative to neighboring-profile means.

The σ₀ = 27.0 kg/m³ isopycnal reached approximately 879 dbar, its
deepest observed position in the float record.

Satellite observations identified a nearby positive sea-level anomaly
and candidate anticyclone. However, the evidence was insufficient to
confirm that the float was enclosed within the eddy.

#### Late 2009: A Persistent Hydrographic Anomaly

A second period of unusually deep isopycnals was identified during
late 2009.

Unlike cycle 44, this anomaly persisted across multiple successive
observations and was associated with an independently tracked
anticyclone.

| Eddy attribute | Value |
|---|---|
| META4.0 track | 477593 |
| Segment | 10 |
| Type | Anticyclonic |
| First catalogued observation | 1 September 2009 |
| Last catalogued observation | 22 January 2010 |
| Daily observations | 144 |

Geographic point-in-polygon analysis established that:

- 13 of 14 examined float positions were inside the corresponding
  satellite-derived eddy contours.
- 11 consecutive observed positions, cycles 59–69, were inside
  the tracked anticyclone.
- These observations spanned approximately 100 days.

The findings support a sustained spatial association between the
float and the anticyclone, without establishing continuous
subsurface trapping.

### Part II — Internal Hydrographic Structure and Water-Mass Evolution

#### Vertical Displacement and Water-Mass Properties

Density-coordinate analysis revealed that much of the observed
intermediate-depth hydrographic anomaly could be attributed to
the downward displacement of isopycnals.

At 500 dbar, relative to the selected reference profiles,
the heave–spice decomposition attributed approximately:

| Property | Fraction attributed to heave |
|---|---:|
| Conservative Temperature anomaly | 88% |
| Absolute Salinity anomaly | 79% |

The results demonstrate why elevated temperature and salinity
at a fixed pressure do not necessarily indicate the presence
of a different water mass.

#### Identification of a Candidate Mode-Water Layer

During cycle 63, on 19 November 2009, the anticyclone exhibited
a remarkably homogeneous layer between approximately 70 and
320 dbar.

| Property | Layer mean |
|---|---:|
| Conservative Temperature | 12.165 °C |
| Absolute Salinity | 35.347 g/kg |
| Potential Temperature | 12.180 °C |
| Practical Salinity | 35.180 |
| Potential Density Anomaly | 26.698 kg/m³ |

Weak vertical stratification and low estimated potential
vorticity were consistent with mode-water characteristics.

However, comparisons with published water-mass classifications
and independent regional Argo observations did not establish
a definitive classification or geographical origin.

#### Potential Water-Mass Transformation

Idealized vertical mixing experiments and ERA5 atmospheric
heat-budget calculations were used to investigate whether
warmer regional precursor waters could have developed
hydrographic properties resembling the observed layer.

The experiments indicated that sufficient atmospheric cooling
was potentially available for some transformation scenarios.

These results support the physical plausibility of seasonal
water-mass modification, but do not establish that the
proposed formation mechanism actually occurred.

#### Potential Transport Pathways

Forward and backward numerical particle tracking experiments
were conducted using satellite-derived surface geostrophic
velocity fields.

The resulting trajectories revealed several possible
transport pathways, but did not establish a convincing
connection between the observed water and a specific
geographical source.

#### Numerical Reliability and Scientific Uncertainty

Comparing numerical integration methods revealed substantial
sensitivity in the reconstructed transport pathways.

| Numerical experiment | Finding |
|---|---|
| Euler versus fourth-order Runge–Kutta | Approximately 316 km separation between backward trajectory endpoints |
| RK4 time-step sensitivity | Central trajectory endpoints differed by less than 0.5 km |
| Nine-particle release experiment | Substantially different transport histories from nearby initial positions |

Although reducing the integration time step produced relatively
consistent endpoints for the central RK4 trajectory, nearby
particle releases followed substantially different pathways.

Numerical convergence alone was therefore insufficient to
establish geographical certainty.

## Scientific Conclusions

The combined investigations support an association between
the late-2009 hydrographic anomaly and an anticyclonic
mesoscale eddy.

The internal hydrographic structure reflects substantial
vertical displacement of density surfaces, together with
a weakly stratified layer exhibiting characteristics
consistent with mode water.

Seasonal cooling, vertical mixing, and regional circulation
provide plausible mechanisms for water-mass transformation
and transport.

However, the available observations and simplified numerical
experiments do not establish a definitive geographical
origin or formation history for the observed water.

The unresolved origin is itself an important outcome of
the investigation, illustrating the difficulty of
reconstructing water-mass histories from limited
observational records.

## Data Sources

| Dataset | Application | Provider |
|---|---|---|
| Argo float 1900857 | Primary hydrographic observations | [International Argo Program](https://argo.ucsd.edu/) |
| Regional Argo profiles | Water-mass comparison and precursor identification | [Argo GDAC](https://doi.org/10.17882/42182) |
| DUACS satellite altimetry | SLA, ADT, and surface geostrophic circulation | [Copernicus Marine](https://doi.org/10.48670/moi-00148) |
| META4.0 | Eddy identification, trajectories, and effective contours | [AVISO+](https://www.aviso.altimetry.fr/) |
| ERA5 hourly single-level data | Atmospheric forcing and surface heat budgets | [Copernicus Climate Data Store](https://doi.org/10.24381/cds.adbb2d47) |

### Satellite Altimetry Dataset

- Product: `SEALEVEL_GLO_PHY_L4_MY_008_047`
- Dataset: `cmems_obs-sl_glo_phy-ssh_my_allsat-l4-duacs-0.125deg_P1D`
- Grid spacing: 0.125°
- Temporal resolution: Daily

### Atmospheric Reanalysis

ERA5 hourly surface energy exchange variables:

- Surface net solar radiation
- Surface net thermal radiation
- Surface sensible heat flux
- Surface latent heat flux

The atmospheric heat-budget investigation focuses on
June–November 2009.

## Tools and Technologies

### Programming and Scientific Computing

- Python
- Jupyter Notebook
- NumPy
- pandas
- xarray
- SciPy
- Matplotlib
- Cartopy

### Oceanographic Calculations

- TEOS-10 seawater thermodynamics
- Gibbs SeaWater (GSW) Oceanographic Toolbox
- Density-coordinate analysis
- Heave–spice decomposition
- Brunt–Väisälä frequency
- Approximate planetary potential vorticity

### Geospatial and Numerical Methods

- Geographic distance calculations
- Eddy trajectory matching
- Point-in-polygon containment testing
- Spatial and temporal interpolation
- Idealized vertical homogenization
- Fixed-depth heat-budget calculations
- Euler numerical integration
- Fourth-order Runge–Kutta integration
- Lagrangian particle tracking
- Numerical sensitivity experiments

### Data Access

- argopy
- Copernicus Marine Toolbox
- Climate Data Store API
- AVISO META4.0

## Generative AI and Independent Scientific Learning

This project began as an opportunity to develop my Python
and oceanographic data analysis skills alongside my
undergraduate studies.

As the investigation progressed, the scientific questions
became increasingly complex and extended beyond the scope
of my current academic training.

The role of generative AI evolved throughout the project:

- Initially, as a computational assistant supporting Python
  programming and data processing.
- Subsequently, as a tutor introducing unfamiliar concepts
  in physical oceanography.
- Eventually, as a methodological guide proposing analytical
  approaches, numerical experiments, and sensitivity tests.

This progression enabled me to explore scientific questions
that I would not yet have been able to investigate independently.

It also highlighted important limitations of AI-assisted
scientific research, particularly the distinction between
generating computational results, understanding their
physical meaning, and independently validating the
methodology used to obtain them.

The later numerical experiments were substantially
AI-guided and have not been independently reviewed
by a specialist in physical oceanography.

The project therefore represents both an exploratory
scientific investigation and a documented learning
experience, rather than a peer-reviewed or independently
validated research study.

## Methodological Limitations

Several limitations are important when interpreting
the results:

- Argo profiles provide discrete observations rather
  than continuous water-column measurements.
- Satellite-derived eddy contours describe surface
  mesoscale structures.
- Float containment does not establish uninterrupted
  subsurface trapping.
- Heave–spice decomposition depends on the selected
  hydrographic reference profiles.
- Hydrographic similarity does not independently
  establish a common geographical origin.
- Simplified heat budgets do not represent the complete
  evolution of the ocean mixed layer.
- Surface geostrophic velocity fields cannot reconstruct
  three-dimensional subsurface water-mass transport.
- Numerical convergence does not establish physical
  validity or eliminate uncertainty associated with
  initial conditions.

## Reproducibility

The investigation uses publicly available oceanographic
and atmospheric datasets.

The computational notebooks document the analytical
workflow, intermediate calculations, methodological
assumptions, scientific visualizations, and exploratory
numerical experiments.

Reproducing the results requires access to the corresponding
Argo profiles, satellite altimetry fields, META4.0 records,
and ERA5 atmospheric reanalysis.

The notebooks are presented as records of an evolving
exploratory investigation rather than as a fully automated
or independently validated research pipeline.

## Scientific Literature

The investigation draws on published research concerning
Agulhas rings, mode-water formation, hydrographic structure,
and water-mass analysis.

Principal references include:

- [Provost et al. (1999)](https://doi.org/10.1029/1999JC900049)
- [Cerovečki et al. (2013)](https://doi.org/10.1175/JPO-D-12-0121.1)
- [Sato & Polito (2014)](https://doi.org/10.1002/2013JC009438)
- [Casanova-Masjoan et al. (2017)](https://doi.org/10.1002/2017JC012969)
- [Laxenaire et al. (2019)](https://doi.org/10.1029/2018JC014426)
- [Zhang et al. (2021)](https://doi.org/10.1175/JPO-D-20-0254.1)

Full bibliographic citations, dataset references, and
descriptions of their applications are provided on the
accompanying research portfolio website.

## Project Status

**Part I — Completed**  
Hydrographic anomaly detection and mesoscale eddy identification.

**Part II — Completed**  
Internal hydrographic structure, water-mass characterization,
transformation, transport, and numerical uncertainty.

Although the exploratory investigation is complete, several
scientific questions remain unresolved and provide directions
for future study.

When I started this investigation, I wanted to find out
where the water came from. In the end, I found myself much
more interested in understanding the processes that made
the water what it was when the float encountered it.

## Acknowledgments and Data Attribution

Argo data are collected and made freely available by the
International Argo Program and contributing national programs.

Satellite altimetry products are provided through the
Copernicus Marine Service.

Mesoscale eddy tracking information is derived from the
AVISO Mesoscale Eddy Trajectory Atlas (META4.0).

ERA5 atmospheric reanalysis is produced by the European
Centre for Medium-Range Weather Forecasts (ECMWF) and
distributed through the Copernicus Climate Change Service.

Users of the underlying datasets should follow the
respective providers' citation and acknowledgment
requirements.

---

*Independent marine geoscience research and learning project
developed using publicly available oceanographic and
atmospheric observations.*
