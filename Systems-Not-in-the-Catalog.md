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

*Last reviewed: June 2026.*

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

---

## No known open distribution channel

The agency runs operational models, but no reliable, openly accessible source for the
gridded data has been identified — either none is published, or the only channel that
exists is restricted to a vetted group rather than the general public.

- **Korea Meteorological Administration (KMA)** — KMA runs operational systems (including
  the Korean Integrated Model, KIM), but no known reliable open data source distributes
  the gridded output to the public.
- **Japan Meteorological Agency (JMA)** — see the dedicated note below; the GSM entry is
  being removed for this reason.

### JMA (and the removal of the GSM entry)

JMA runs major operational models (GSM, MSM, and others), and a **GSM entry currently
exists in the catalog**. It is being **removed**, because the only public distribution
channel JMA points to is the **WMO GISC Tokyo** service, and access to it is restricted to
**employees of a National Meteorological and/or Hydrological Service** — not the general
public. A vetted-eligibility gate of this kind is an approval gate under the scope rules,
so it does not count as open access. Open-Meteo, which serves JMA model output, likewise
confirms the underlying data is not openly accessible despite the model being usable
through their service.

> **Flag for the README:** the main README currently lists *"JMA's GISC Tokyo service"*
> among free-registration examples that are *not* paywalls. Given the NMHS-employee
> restriction, that line is inconsistent with this determination and should be revised —
> GISC Tokyo is an eligibility-gated channel, not simple free registration. Worth confirming
> before the README is next updated.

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

## Related

- [Main README — scope rules](../blob/main/README.md#what-this-repository-does-not-include)
- [Cooperative Arrangements & Consortia](Cooperative-Arrangements) — context on MetCoOp,
  UWC-West, and other partnerships referenced above