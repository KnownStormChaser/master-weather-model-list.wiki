# Systems Not in the Catalog

This page lists operational forecast **models** that are *not* included in the catalog,
and the specific reason for each. Every system here would otherwise be a reasonable
candidate by type — these are real operational NWP systems — but each fails the
catalog's core requirement: **freely downloadable gridded (or structured) data through
an open operational channel.**

This is the case-by-case companion to the README's categorical rule
([What this repository does NOT include](../blob/main/README.md#what-this-repository-does-not-include)).
The README states *which kinds* of things are out of scope; this page records *which
specific systems* have been evaluated and set aside, so the same questions don't have to
be re-litigated each time someone asks "why isn't X in here?"

**This list is not final.** Open-data access changes over time — agencies launch open
portals, change licensing, or retire restricted channels. If access opens up, a system
moves from this page into the catalog. **If you know of an open, downloadable data source
for any system listed here, please [open an issue](../issues)** — corrections are exactly
how this list stays accurate.

*Last reviewed: December 2026.*

---

## Paywalled or commercially licensed

Data exists and is downloadable, but only behind a fee, commercial licence, or usage-cost
structure. This fails the scope rule regardless of data quality.

- **Bureau of Meteorology (Australia)** — the ACCESS family (ACCESS-G global,
  ACCESS-C/CE regional) is distributed under paid/commercial-licensing arrangements
  rather than as open data.
- **Swedish Meteorological and Hydrological Institute (SMHI)** — SMHI's own standalone
  model products appear to be paid-only. *Note:* SMHI is a member of the **MetCoOp**
  consortium, and the joint **MEPS** output it co-produces *is* in the catalog — filed
  under MET Norway (see [`meps.md`](../blob/main/models/nwp_models/regional/norway/meps.md)).
  What is excluded here is SMHI's separately distributed data, not its MetCoOp contribution.
- **Earth Sciences New Zealand (formerly NIWA)** — raw gridded output from the NWP systems
  previously run under the NIWA brand (NZCSM, NZLAM and related systems) can be supplied,
  but only on a **commercial basis**, and likely at significant cost; NWP data is sold
  commercially in New Zealand. NIWA merged with GNS Science to form Earth Sciences New
  Zealand in July 2025. *Confirmed by direct inquiry to the agency (2026).*
- **MetService (New Zealand)** — MetService runs its own WRF configurations for New
  Zealand. The output is available **only under a fee-based commercial contract**, whether
  or not the intended use is commercial. None of the WRF output is released under an open
  licence or made free for non-commercial use. *Confirmed by direct inquiry to the agency
  (2026).*
- **LVĢMC (Latvia)** — the Latvian Environment, Geology and Meteorology Centre does **not
  run a separate NWP model of its own**. Its short-range forecasts are based on **MetCoOp**
  (LVĢMC is a member), and its medium- and longer-range forecasts mainly on ECMWF output,
  all post-processed locally. What it publishes on Latvia's Open Data Portal
  ([data.gov.lv](https://data.gov.lv/dati/lv/organization/lvgmc)) under the EU Open Data
  Directive is **post-processed spatial and point forecasts in CSV**, not raw model output.
  Georeferenced forecast data in other formats is available only under commercial
  agreements. *Note:* the MetCoOp **MEPS** output that LVĢMC's short-range forecasts are
  based on *is* in the catalog, filed under MET Norway (see
  [`meps.md`](../blob/main/models/nwp_models/regional/norway/meps.md)). *Confirmed by
  direct inquiry to the agency (2026).*

---

## Approval-gated or restricted distribution

Data may exist, but it is not freely downloadable — access requires individual approval,
per-request handling, or membership of a restricted group, and may carry fees. A gate of
this kind fails the scope rule even when no money changes hands.

- **SENAMHI (Peru)** — the National Meteorology and Hydrology Service runs WRF- and
  ETA-based configurations, but distribution is **internal-only**; any external access is
  granted case-by-case on approval and may involve fees. No open, permanent download channel
  exists. *Confirmed by direct inquiry to the agency (2026).*
- **Korea Meteorological Administration (KMA)** — KMA runs operational systems (including
  the Korean Integrated Model, KIM). Its open-data portal, the **KMA API Hub**, requires
  identity verification with a **South Korean phone number** to register, so users outside
  South Korea cannot create an account or download data. An eligibility gate of this kind
  is a restricted channel under the scope rules, not open access. *Confirmed by direct
  inquiry to the agency (2026).*
- **University of Washington — Pacific Northwest WRF (UW WRF-GFS)** — the UW Atmospheric
  Sciences regional WRF forecasts are run for the **Northwest Modeling Consortium**, and
  gridded output is available **only to consortium members**. The BUFKIT files and
  on-the-fly tools also require credentials. The forecast graphics are publicly viewable,
  but graphics alone are out of scope. *Confirmed by direct inquiry to the model
  developers (2026).*

---

## No known open distribution channel

The agency runs operational models, but no reliable, openly accessible source for the
gridded data has been identified — either none is published, or the only channel that
exists is restricted to a vetted group rather than the general public.

- **Japan Meteorological Agency (JMA)** — see the dedicated note below; the GSM entry was
  removed for this reason.
- **Meteorological Service Singapore (MSS)** — MSS runs **SINGV**, a limited-area
  configuration of the Met Office Unified Model developed with the Met Office. Raw gridded
  SINGV output is **not publicly provided**, and there are **no current plans** to provide
  it. *Note:* the Centre for Climate Research Singapore's **V3 downscaled climate
  projections** (produced with SINGV-RCM for the Third National Climate Change Study) are a
  separate product. They are distributed as daily and monthly NetCDF through a beta portal
  with free registration and a monthly download quota, under the Singapore Open Data
  Licence v1. They are climate projections, not SINGV forecast output, and are not covered
  by this entry. *Confirmed by direct inquiry to the agency (2026).*

### JMA (and the removed GSM entry)

JMA runs major operational models (GSM, MSM, and others). A **GSM entry was previously
included in the catalog and has now been removed**, because the only public distribution
channel JMA points to is the **WMO GISC Tokyo** service, and access to it is restricted to
**employees of a National Meteorological and/or Hydrological Service** — not the general
public. A vetted-eligibility gate of this kind is an approval gate under the scope rules,
so it does not count as open access. Open-Meteo, which serves JMA model output, likewise
confirms the underlying data is not openly accessible despite the model being usable
through their service.

If JMA publishes (or already publishes) a genuinely public open-data channel for GSM/MSM
gridded output, this decision should be revisited — please open an issue.

---

## Viewer or graphics only (no downloadable data)

The agency produces forecasts, but distributes them only as maps, charts, or web viewers.
With no downloadable gridded or structured data, there is nothing for the catalog to point
to, regardless of how good the forecasts are.

- **Hong Kong Observatory (HKO)** — forecast output is provided as visual graphics only;
  no downloadable data files have been identified.
- **National Meteorological Institute of Costa Rica (IMN — Instituto Meteorológico
  Nacional)** — forecast output is provided as visual graphics only; no downloadable data
  files have been identified.

---

## Open access in progress

These services do not currently distribute open data, but have indicated — in direct
correspondence — some intent or movement toward it. They are listed here for transparency
and will be **moved into the catalog if and when a permanent open channel goes live**,
rather than being treated as settled exclusions. Inclusion here is not a guarantee that
open access will materialize.

- **ANM (Romania)** — the National Meteorological Administration runs the ACCORD-family
  ALADIN / ALARO models. ANM confirmed that open access is **not yet available but actively
  in progress**. Pending the launch of that channel; revisit at the next review.
  *Per direct inquiry to the agency (2026).*
- **DMC (Chile)** — the Dirección Meteorológica de Chile runs WRF-based operational
  forecasts but **currently has no platform or technical infrastructure** to distribute the
  gridded output (GRIB, NetCDF, or equivalent) for download or automated processing. DMC
  indicated it **hopes to advance initiatives** toward greater availability to the research
  and development community in future, but gave no commitment or timeline. *Per direct
  inquiry to the agency (2026).*
- **HNMS (Greece)** — the Hellenic National Meteorological Service runs the ICON-GR
  limited-area model at 2.5 km. HNMS confirmed that its forecast data is **not yet publicly
  available in machine-readable form**, but arrangements for public dissemination are being
  developed, taking Commission Implementing Regulation (EU) 2023/138 (high-value datasets)
  into account. Some model data is **anticipated to become public during 2027**; licensing
  and access terms will be announced once finalised. The planned scope covers current
  forecasts rather than an archive of past runs. *Per direct inquiry to the agency
  (December 2026).*
- **SMN (Mexico)** — the Servicio Meteorológico Nacional runs **WRF v4.2 at 7 km**
  in-house. There is currently **no API, FTP server, or dedicated download site** for the
  raw model output (NetCDF or GRIB). SMN said it is **developing an API** to give access to
  its numerical products in future, but gave no timeline. For now, the only gridded product
  SMN publishes is a set of **24-hour accumulated precipitation rasters for the next 5
  days**, free to download from the
  [SMN raster page](https://smn.conagua.gob.mx/es/modelos-de-pronostico-numerico/raster).
  The only licence condition is crediting "Servicio Meteorológico Nacional (SMN) - México".
  *Per direct inquiry to the agency (2026).*

---

## Related

- [Main README — scope rules](../blob/main/README.md#what-this-repository-does-not-include)
- [Cooperative Arrangements & Consortia](Cooperative-Arrangements) — context on MetCoOp,
  UWC-West, and other partnerships referenced above