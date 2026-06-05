# Wiki

Supplementary and reference material for the [Open Weather Models & Satellites catalog](https://github.com/KnownStormChaser/<repo>).

The **main repository** is the catalog itself: one entry per operational system that
distributes freely downloadable gridded (or structured) data, plus the topic indexes
that slice it ([`AI_MODELS.md`](../blob/main/AI_MODELS.md),
[`STATUS.md`](../blob/main/STATUS.md), [`COPERNICUS.md`](../blob/main/COPERNICUS.md),
[`UFS.md`](../blob/main/UFS.md), [`satellites/README.md`](../blob/main/satellites/README.md)).

This **Wiki** holds the material that supports the catalog but doesn't belong in it:
context, explainers, scope decisions, and reference tables. Nothing here is a catalog
entry, and nothing here implies a system meets the catalog's scope rules — see each
page for what it is.

---

## Pages

- **[Systems Not in the Catalog](Systems-Not-in-the-Catalog)** — specific systems people
  ask about that are out of scope, and *why* each one is (real-time analysis, viewer-only,
  reanalysis, commercial, etc.). The case-by-case companion to the README's
  "What this repository does NOT include" rule.
- **[Cooperative Arrangements & Consortia](Cooperative-Arrangements)** — the partnerships
  and shared-infrastructure projects behind many entries: UWC-West, MetCoOp, the
  ACCORD / ALADIN-HIRLAM lineage, NUOPC, and the NAEFS partnership. Explains who runs what
  with whom; links into the relevant catalog entries rather than duplicating them.
- **[Glossary](Glossary)** — acronyms and terms used across entries (NWP, DA, 4D-Var, EnKF,
  QPE, GRIB2, NOMADS, OPeNDAP, …), kept beginner-friendly.

*(Add pages as they're written.)*

---

## Scope, in one line

The catalog includes a system only if an operating agency distributes freely downloadable
gridded or structured forecast/observation data through an operational channel. Viewer-only
products, research-only runs, reanalyses, and paywalled data are out. Full rules:
[main README](../blob/main/README.md#what-this-repository-does-not-include).
