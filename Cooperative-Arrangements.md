# Cooperative Arrangements & Consortia

Many systems in the catalog aren't run by a single agency in isolation. They come out of
international partnerships — agencies that share model code, share operational production
on common hardware, or combine independent forecasts into a joint product.

This page explains those partnership structures: who's in them, what is actually shared,
and what they produce. **It does not re-document the products** — where a partnership
yields a catalog entry, this page links to it. Technical specifications (resolution,
ensemble configuration, assimilation) live in the entries.

Three broad patterns of cooperation appear in the catalog, and the pattern determines how
the products are filed:

- **Shared operational production** — partners run *one* model on shared hardware, then
  each redistributes its own slice. One model run → several catalog entries, one per
  distributing agency. *(UWC: MetCoOp, UWC-West; C-LAEF AlpeAdria, where only one partner
  distributes openly.)*
- **Shared model code / development consortia** — partners share a common codebase but each
  runs its *own* configuration on its *own* hardware. Many independent models, related by
  lineage. *(ACCORD, the Unified Model Partnership.)*
- **Combined-product partnerships** — independent operational systems are statistically
  combined into a single downstream product. Several inputs → one catalog entry for the
  combined product. *(NAEFS, NUOPC / 557th WW GEPS.)*

---

## Shared operational production

### United Weather Centres (UWC)

UWC is an operational partnership of European national met services that run **shared
HARMONIE-AROME production** — a single model run, on shared hardware, redistributed by
each partner under its own open-data platform. It currently operates as **two regional
clusters**, both targeting a common unified UWC NWP production by **~2027**.

**MetCoOp** — the Nordic/Baltic cluster:
- Members: MET Norway, SMHI (Sweden), FMI (Finland), ESTEA (Estonia, joined 2020),
  LEGMC (Latvia, joined 2024)
- Produces **MEPS** (the MetCoOp Ensemble Prediction System), plus the **MNWC** nowcasting
  system and the **MECaS** calibrated ensemble
- Catalog entry: [[MEPS](https://claude.ai/blob/main/models/nwp_models/regional/norway/meps.md)](../blob/main/models/nwp_models/regional/norway/meps.md) — filed
  under MET Norway, which is the practical reason it sits in `norway/` despite being a
  five-nation production

**UWC-West** — the western cluster, running the **DINI** domain
(**D**enmark–**I**celand–**N**etherlands–**I**reland):
- Members: DMI (Denmark), Icelandic Met Office (Veðurstofa Íslands), KNMI (Netherlands),
  Met Éireann (Ireland)
- Runs on the **"Aurora"** supercomputer at the Icelandic Met Office data centre in
  Reykjavík (operational 2024; DMI owns the machine, IMO operates the site)
- Produces the deterministic **DINI** forecast and the **DINI-EPS** ensemble. The *same*
  model run is repackaged independently by each partner — differing in distribution grid,
  retained variables, and GRIB encoding, but identical in underlying model state
- Catalog entries (all the same DINI run, distributed four ways):
  [[HARMONIE-AROME Ireland (Met Éireann)](https://claude.ai/blob/main/models/nwp_models/regional/ireland/harmonie-arome-ireland.md)](../blob/main/models/nwp_models/regional/ireland/harmonie-arome-ireland.md),
  [[HARMONIE (DMI)](https://claude.ai/blob/main/models/nwp_models/regional/denmark/harmonie-dmi.md)](../blob/main/models/nwp_models/regional/denmark/harmonie-dmi.md),
  and the KNMI HARMONIE entries

> **Note on apparent duplication:** the UWC-West entries are *not* independent forecasts of
> the same area. They are repackagings of one shared model run. They're documented
> separately because each agency distributes its own slice through its own channel — which
> is what catalog users actually need to know to find the data.

### C-LAEF AlpeAdria (GeoSphere Austria – ARSO – DHMZ)

**C-LAEF AlpeAdria** is a 1 km AROME-based convection-permitting ensemble for the extended
Alpine and Alps–Adriatic region. It is **jointly developed and jointly operated** by three
national services as a single shared production. It became operational in 2026, replacing
GeoSphere Austria's 2.5 km C-LAEF ensemble and AROME-Aut deterministic model.

- Partners: **GeoSphere Austria**, **ARSO** (Slovenia), and **DHMZ** (Croatia). All three are
  ACCORD members and RC LACE partners.
- Shared element: one ensemble (16 perturbed members + 1 control) on a common domain. Each
  partner's national suite stays separate. The system is reported to run on ECMWF's Atos
  HPC facility rather than on any partner's own machine.
- Distribution: unlike the UWC clusters, the shared run is **not** redistributed by each
  partner. Only **GeoSphere Austria** publishes it as open data, through its Data Hub. ARSO's
  and DHMZ's own open channels carry their national ALADIN suites, not [C-LAEF AlpeAdria](https://claude.ai/blob/main/models/ensemble_models/regional/austria/c-laef-alpeadria.md).
- Catalog entries (one run, distributed once, as two products):
  [C-LAEF AlpeAdria](../blob/main/models/ensemble_models/regional/austria/c-laef-alpeadria.md)
  (ensemble) and
  [[C-LAEF AlpeAdria deterministic](https://claude.ai/blob/main/models/nwp_models/regional/austria/c-laef-alpeadria-deterministic.md)](../blob/main/models/nwp_models/regional/austria/c-laef-alpeadria-deterministic.md)
  (the control member, published separately). Both are filed under `austria/` because
  GeoSphere is the distributing agency, despite the three-nation production. MEPS sits in
  `norway/` for the same reason.
- Partner national suites (separately operated, not part of this production):
  [[ALADIN Slovenia](https://claude.ai/blob/main/models/nwp_models/regional/slovenia/aladin-slovenia.md)](../blob/main/models/nwp_models/regional/slovenia/aladin-slovenia.md) and
  [[ALADIN-HR (Croatia)](https://claude.ai/blob/main/models/nwp_models/regional/croatia/aladin-hr.md)](../blob/main/models/nwp_models/regional/croatia/aladin-hr.md).

---

## Shared model code / development consortia

### ACCORD

**ACCORD** ("A Consortium for COnvection-scale modelling Research and Development") is the
European consortium that develops and maintains the shared **AROME / HARMONIE-AROME /
ALADIN / ALARO** codebase. It was formed on **1 January 2021** by merging the former
**ALADIN** and **HIRLAM** consortia together with the **RC LACE** Central European
cooperation.

Unlike UWC, ACCORD members do **not** run a shared production — each national service runs
its *own* configuration of the common code, on its *own* domain and hardware. The shared
element is the science and the codebase, which is why the catalog contains many
independent ACCORD-family models that are clearly related but separately operated.

**Full members (26 national met services):** Algeria, Austria, Belgium, Bulgaria, Croatia,
Czech Republic, Denmark, Estonia, Finland, France, Hungary, Iceland, Ireland, Lithuania,
Morocco, Netherlands, Norway, Poland, Portugal, Romania, Slovakia, Slovenia, Spain, Sweden,
Tunisia, and Turkey.

**Observing member:** Latvia\* (since 2023).

> \*Observing member, not a full member.

- **Lineage note:** the HIRLAM consortium **dissolved at the end of 2025**. The reference
  architecture role for HARMONIE-AROME passed to the **UWC** consortium from **2026**
  onward — so the development lineage (ACCORD/UWC) and the operational-production lineage
  (UWC) now overlap.
- **RC LACE** remains the Central European sub-cooperation; it also runs shared services
  such as **OPLACE** (observation pre-processing) for partner data assimilation.
- Catalog entries in the ACCORD family include (non-exhaustive):
  [[AROME France](https://claude.ai/blob/main/models/nwp_models/regional/france/arome-france.md)](../blob/main/models/nwp_models/regional/france/arome-france.md),
  [[AROME Hungary](https://claude.ai/blob/main/models/nwp_models/regional/hungary/arome-hungary.md)](../blob/main/models/nwp_models/regional/hungary/arome-hungary.md),
  [[AROME-Arctic](https://claude.ai/blob/main/models/nwp_models/regional/norway/arome-arctic.md)](../blob/main/models/nwp_models/regional/norway/arome-arctic.md),
  [[ALADIN (CHMI)](https://claude.ai/blob/main/models/nwp_models/regional/czechia/chmi-lam.md)](../blob/main/models/nwp_models/regional/czechia/chmi-lam.md),
  [[ALADIN-HR (Croatia)](https://claude.ai/blob/main/models/nwp_models/regional/croatia/aladin-hr.md)](../blob/main/models/nwp_models/regional/croatia/aladin-hr.md),
  [[ALARO Belgium](https://claude.ai/blob/main/models/nwp_models/regional/belgium/alaro-belgium.md)](../blob/main/models/nwp_models/regional/belgium/alaro-belgium.md),
  [[ALADIN Slovenia](https://claude.ai/blob/main/models/nwp_models/regional/slovenia/aladin-slovenia.md)](../blob/main/models/nwp_models/regional/slovenia/aladin-slovenia.md),
  plus the UWC HARMONIE-AROME productions and C-LAEF AlpeAdria above (which are
  ACCORD-family *and* shared production).

### COSMO

**COSMO** ("Consortium for Small-scale MOdelling"), formed in **October 1998**, is the
consortium that developed and maintained the **COSMO** non-hydrostatic limited-area model.
Like ACCORD, members run their own configurations rather than a shared production — but
COSMO is now in a managed wind-down: the COSMO model has reached **end of life** (final
version **v3.0, December 2021**) and the consortium has shifted development to **ICON**
("ICOsahedral Nonhydrostatic") in its **Limited-Area Mode (ICON-LAM)**. Member services are
migrating their operational suites from COSMO to ICON at different stages.

**Members (national met services, in order of joining):**
- **DWD** (Germany) — founding member, 1998
- **MeteoSwiss** (Switzerland) — founding member, 1998
- **Italy** (national meteorological service) — founding signatory, 1999
- **HNMS** (Greece) — founding signatory, 1999
- **IMGW** (Poland) — 2002
- **NMA** (Romania) — 2006
- **Roshydromet** (Russia) — 2009; **currently suspended from COSMO activities**
- **IMS** (Israel) — 2017

Various regional and military services within member states, and a number of academic
groups, also use the model.

- **Catalog connection:** because the consortium has pivoted to ICON, the openly distributed
  products from COSMO members now appear in the catalog as the **ICON family** — led by
  DWD's open-data suite, e.g.
  [[ICON Global](https://claude.ai/blob/main/models/nwp_models/global/germany/icon-global.md)](../blob/main/models/nwp_models/global/germany/icon-global.md),
  [[ICON-EU](https://claude.ai/blob/main/models/nwp_models/regional/germany/icon-eu.md)](../blob/main/models/nwp_models/regional/germany/icon-eu.md), and
  [[ICON-D2](https://claude.ai/blob/main/models/nwp_models/regional/germany/icon-d2.md)](../blob/main/models/nwp_models/regional/germany/icon-d2.md), which replaced the
  corresponding COSMO products (COSMO-D2 → ICON-D2 on 10 February 2021).
- ICON itself is jointly developed by **DWD** and the **Max Planck Institute for
  Meteorology**; the COSMO consortium contributes to its limited-area (ICON-LAM)
  development.

### Unified Model (UM) Partnership

The **Unified Model** is the Met Office's NWP and climate codebase, also run operationally
by partner agencies worldwide under a code-sharing partnership. As with ACCORD, partners
run their *own* configurations rather than a shared production.

- Catalog entries (all Met Office): 
  [[UKMO Global](https://claude.ai/blob/main/models/nwp_models/global/uk/ukmo-global.md)](../blob/main/models/nwp_models/global/uk/ukmo-global.md),
  [[MOGREPS-G](https://claude.ai/blob/main/models/ensemble_models/global/uk/mogreps-g.md)](../blob/main/models/ensemble_models/global/uk/mogreps-g.md),
  [[UKV](https://claude.ai/blob/main/models/nwp_models/regional/uk/ukv.md)](../blob/main/models/nwp_models/regional/uk/ukv.md), MOGREPS-UK, and
  [[GloWave](https://claude.ai/blob/main/models/wave_models/global/uk/ukmo-wave.md)](../blob/main/models/wave_models/global/uk/ukmo-wave.md)
- **Partner models that are *not* in the catalog:** the **Australian Bureau of
  Meteorology** (ACCESS family) and the **Korea Meteorological Administration** both run UM
  configurations, but neither is included — on **access grounds**, not lineage. See
  [[Systems Not in the Catalog](https://claude.ai/chat/Systems-Not-in-the-Catalog)](Systems-Not-in-the-Catalog) for the specific reasons.

---

## Combined-product partnerships

### NAEFS — North American Ensemble Forecast System

A trinational partnership combining two independent national ensembles into a single
bias-corrected "grand ensemble," operational since **November 2004** (the longest-running
operational multi-center ensemble in NWP).

- Partners: **NWS** (USA), **MSC / ECCC** (Canada), and **NMSM / SMN** (Mexico, a full
  governance partner that does not run its own contributing ensemble)
- Combines the U.S. [[GEFS](https://claude.ai/blob/main/models/ensemble_models/global/usa/gefs.md)](../blob/main/models/ensemble_models/global/usa/gefs.md) and the
  [[Canadian GEPS](https://claude.ai/blob/main/models/ensemble_models/global/canada/geps.md)](../blob/main/models/ensemble_models/global/canada/geps.md)
- One catalog entry for the combined product:
  [[NAEFS](https://claude.ai/blob/main/models/ensemble_models/global/usa/naefs.md)](../blob/main/models/ensemble_models/global/usa/naefs.md) — filed under `usa/`
  because the bias-correction/combination runs on NCEP infrastructure and the gridded
  output is distributed through NOAA NOMADS

### NUOPC / 557th WW GEPS

A multi-center statistical ensemble combining **three** national ensembles, distributed by
the U.S. Air Force's 557th Weather Wing. Conceptually extends the NAEFS approach by adding
a third contributor; the underlying framework is the **National Unified Operational
Prediction Capability (NUOPC)**.

- Contributing centers: **NCEP** (USA, GEFS-based), **FNMOC** (U.S. Navy, NAVGEM-based),
  and **CMC** (Canada, Canadian GEPS-based) — 63 members total (21 each)
- One catalog entry for the combined product:
  [[557th WW GEPS](https://claude.ai/blob/main/models/ensemble_models/global/usa/557wg-geps.md)](../blob/main/models/ensemble_models/global/usa/557wg-geps.md)

> **Acronym collision:** "GEPS" refers to two unrelated systems — the U.S. Air Force
> *Global Ensemble Prediction **Suite*** (this combined product) and Canada's *Global
> Ensemble Prediction **System*** (one of its inputs). The disambiguation is noted in both
> entries.

---

## Related

- [[Systems Not in the Catalog](https://claude.ai/chat/Systems-Not-in-the-Catalog)](Systems-Not-in-the-Catalog) — covers BoM and KMA, two UM
  Partnership members excluded on access grounds
- [[Main README — repository structure](https://claude.ai/blob/main/README.md)](../blob/main/README.md)