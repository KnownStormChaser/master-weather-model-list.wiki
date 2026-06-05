# Glossary

Plain-language definitions of the acronyms and terms that recur across catalog entries.
Aimed at newcomers — if you've hit a term in an entry and want a quick, jargon-light
explanation, it should be here.

For the names of **consortia and partnerships** (ACCORD, COSMO, UWC, RC LACE, NUOPC, …),
see [Cooperative Arrangements & Consortia](Cooperative-Arrangements) rather than this page.

---

## Forecasting basics

- **NWP (Numerical Weather Prediction)** — Forecasting weather by solving the physical
  equations of the atmosphere on a computer. Almost every system in this catalog is an NWP
  system.
- **Analysis** — A model's best estimate of the *current* state of the atmosphere, produced
  by data assimilation. It is the starting point ("initial condition") for a forecast.
- **Deterministic forecast** — A single "best estimate" forecast run. Contrast with an
  ensemble.
- **Ensemble / EPS (Ensemble Prediction System)** — Many slightly different forecast runs
  ("members") used to express forecast *uncertainty* as a range of outcomes rather than one
  answer.
- **Lead time / forecast length** — How far into the future a forecast extends (e.g., +48 h).
- **Cycle / cycling** — A scheduled forecast run, named by its start hour in UTC (the
  "00 UTC cycle", "12Z run"). Cycling = repeating data assimilation + forecast at regular
  intervals.
- **UTC / "Z"** — Coordinated Universal Time. Model cycles are always labelled in UTC
  (00Z = 00:00 UTC), so they mean the same thing everywhere.
- **Nowcasting** — Very-short-range prediction, roughly the 0–6 hour window, often blending
  observations with rapid model updates. See [the nowcasting models category](../blob/main/models/nowcasting_models/).
- **Reanalysis** — A consistent reconstruction of *past* weather using one fixed modern
  model + assimilation system. **Out of scope** for this catalog: it looks backward rather
  than producing a forward forecast.

## Model design & resolution

- **LAM (Limited-Area Model)** — A model covering only a region, at higher resolution than a
  global model. It needs lateral boundary conditions from a larger driving model.
- **Lateral boundary conditions (LBCs)** — The data fed into the edges of a limited-area
  model, supplied by a coarser global or regional "parent" model.
- **Nesting** — Running a finer-resolution model inside a coarser one. *One-way*: the parent
  drives the child. *Two-way*: the two interact (as in ICON Global / ICON-EU).
- **Dynamical core** — The part of a model that solves the fundamental fluid-dynamics
  equations of the atmosphere, as distinct from the physics parameterizations.
- **Hydrostatic vs non-hydrostatic** — Whether the model assumes vertical pressure balance
  (hydrostatic — fine at coarse scales) or solves vertical motion explicitly
  (non-hydrostatic — needed at convective, kilometre scales).
- **Convection-allowing / convection-permitting** — Resolution fine enough (roughly ≤ 4 km)
  that thunderstorms and showers are simulated *directly* rather than approximated. The two
  terms are used interchangeably.
- **Parameterization** — Representing a process too small to resolve on the grid (individual
  clouds, turbulence, convection at coarse scales) with an approximate scheme instead of
  solving it directly.
- **Resolution** — Grid spacing: *horizontal* (e.g., 2.5 km), *vertical* (number of levels),
  or *temporal* (output interval). Finer means more detail and far more computing cost.
- **Vertical levels / model top** — How many atmospheric layers the model uses, and the
  height of the highest one.
- **Spectral vs grid-point** — Two ways of representing fields: as wave components
  (spectral, e.g., IFS/ARPEGE) or as values on a grid (grid-point, e.g., ICON). Some models
  distribute output on a different grid than they compute on.

## Data assimilation & observations

- **Data assimilation (DA)** — Blending observations with a short model forecast to produce
  the best estimate of the current state (the analysis) to start the next forecast from.
- **3D-Var / 4D-Var** — Variational DA methods. 3D-Var fits observations at a single time;
  4D-Var fits them across a time window, accounting for how the atmosphere evolves within it.
- **EnVar / 4DEnVar / hybrid** — DA methods that use an *ensemble* to estimate
  flow-dependent background errors. "Hybrid" blends the ensemble estimate with a static one.
- **EnKF / LETKF** — Ensemble Kalman Filter / Localized Ensemble Transform Kalman Filter:
  ensemble-based assimilation schemes.
- **VarBC (Variational Bias Correction)** — Automatic correction of systematic biases in
  observations (especially satellite radiances) inside the assimilation.
- **Observation cut-off time** — The deadline, after the nominal cycle time, by which
  observations must arrive to be used. Later-arriving data is dropped so the run can start
  on schedule.

### Common observation types

- **SYNOP** — Standard surface weather-station reports.
- **TEMP / radiosonde** — Upper-air profiles from weather balloons.
- **AMDAR / Mode-S** — Aircraft-based wind and temperature observations.
- **AMV (Atmospheric Motion Vectors)** — Winds inferred by tracking cloud or water-vapour
  features across successive satellite images.
- **Radiance** — Raw satellite-measured radiation, assimilated directly to infer temperature
  and humidity.

## Post-processing & derived products

- **MOS (Model Output Statistics)** — Statistical post-processing that corrects and
  translates raw model output to specific points (e.g., station forecasts). **Point MOS
  products are out of scope** — they are statistical post-processing, not gridded forecasts.
- **Bias correction** — Adjusting forecasts to remove known systematic errors, often using
  past performance.
- **Calibration** — Adjusting an ensemble so its spread reflects true forecast uncertainty.
- **Time-lagging / time-lagged ensemble** — Combining several recent consecutive cycles to
  build a larger effective ensemble.
- **QPE (Quantitative Precipitation Estimate)** — A gridded estimate of precipitation
  *amount*, typically merging radar, gauges, and satellite. This is an analysis/observation
  product, not a forecast — which is why QPE systems (e.g., MRMS) are
  [out of scope](Systems-Not-in-the-Catalog).

## Data formats

- **GRIB / GRIB2 (GRIdded Binary)** — The WMO-standard compact binary format for gridded
  meteorological data. By far the most common format in this catalog.
- **NetCDF (Network Common Data Form)** — A self-describing scientific format widely used for
  gridded and multidimensional data.
- **BUFR** — The WMO binary format for *observational* data.
- **ASCII** — Plain text. Human-readable but bulky; used by some lightweight or station-based
  products.

## Data access & licensing

- **Open data** — Data freely available to download and reuse. Freely downloadable gridded
  (or structured) data through an operational channel is this catalog's core requirement.
- **NOMADS** — NOAA Operational Model Archive and Distribution System; NOAA's gridded-data
  distribution service.
- **Datamart** — The Meteorological Service of Canada's open-data distribution service.
- **OPeNDAP** — A protocol for accessing and *subsetting* remote datasets over the web
  without downloading whole files.
- **THREDDS** — A data server (often paired with OPeNDAP) for cataloguing and serving
  scientific datasets.
- **CC BY / CC BY-SA** — Creative Commons licences. **BY** requires attribution; **BY-SA**
  adds a "share-alike" obligation (derivatives must keep the same licence).

## Organizations & standards

- **WMO (World Meteorological Organization)** — UN body that sets data standards (GRIB,
  BUFR) and coordinates global data exchange between national met services.
- **GISC (Global Information System Centre)** — A WMO data-exchange hub (e.g., GISC Tokyo).
  Note that access to some GISC services is restricted to national-met-service staff — see
  [Systems Not in the Catalog](Systems-Not-in-the-Catalog).
- **ECMWF (European Centre for Medium-Range Weather Forecasts)** — Intergovernmental centre
  that runs the IFS global model and its ENS ensemble.
- **EUMETSAT** — The European operational satellite agency.

## Common model systems & cores

*Brief pointers for names that appear constantly across entries. The catalog entries
themselves carry the full detail.*

- **IFS** — ECMWF's Integrated Forecasting System; the global model whose boundary
  conditions drive many European limited-area models.
- **GFS / GEFS** — NOAA's Global Forecast System and its Global Ensemble Forecast System.
- **ICON** — The DWD / Max Planck icosahedral non-hydrostatic model; also the COSMO
  consortium's successor model in Limited-Area Mode (ICON-LAM).
- **UM (Unified Model)** — The UK Met Office's model, used across timescales from
  nowcasting to climate, and by partner agencies worldwide.
- **AROME / HARMONIE-AROME / ALADIN / ALARO** — The convection-scale and synoptic-scale
  models of the [ACCORD](Cooperative-Arrangements) family.

---

## Related

- [Home](Home)
- [Cooperative Arrangements & Consortia](Cooperative-Arrangements) — consortium names
- [Systems Not in the Catalog](Systems-Not-in-the-Catalog) — scope decisions referenced above