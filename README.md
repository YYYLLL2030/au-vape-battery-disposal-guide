# Australia Embedded Lithium Battery & Disposable Vape Safe Disposal Guide (v2026.2)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25371544.svg)](https://doi.org/10.5281/zenodo.25371544)

Non-commercial, open-source consumer fire-safety reference dataset mapping **state-by-state embedded lithium-ion battery disposal pathways** across all **8 Australian states and territories**, live-verified on **`2026-12-11`** for adult consumers (18+), local councils, sustainability educators, and journalists.

- **Static GitHub Pages viewer:** https://yyylll2030.github.io/au-vape-battery-disposal-guide/
- - **Permanent Zenodo Open Dataset Archive (DOI):** https://doi.org/10.5281/zenodo.25371544 (Concept DOI: 10.5281/zenodo.25371543)
- **Open data downloads:** [`au_disposal_rules_2026.json`](./au_disposal_rules_2026.json) · [`au_disposal_rules_2026.csv`](./au_disposal_rules_2026.csv)
- **Interactive AU 8-State Lookup & Summer Storage Reference (Puffo Australia):** https://www.puffo.store/pages/guide-vape-storage-and-care

---

## Critical Fire-Safety Rule: Never Use Kerbside Bins or Supermarket B-cycle Boxes

1. **Kerbside red landfill & yellow recycling wheelie bins:** Compaction blades inside garbage trucks and Materials Recovery Facilities (MRFs) crush sealed lithium-ion pouch cells, triggering thermal runaway fires across Australia.
2. **Supermarket & hardware B-cycle drop-off boxes (Woolworths, Coles, Aldi, Bunnings, Officeworks):** [B-cycle Australia](https://bcycle.com.au/) handles loose household dry-cell batteries only and **strictly excludes whole disposable vapes and e-cigarettes** due to sealed lithium cells and trapped e-liquid residue.
3. **Never pry open, crush, or puncture** a sealed device housing to remove the battery.

---

## State-by-State Disposal Pathways (Australia · Verified `2026-12-11`)

| State / Territory | Official Disposal Pathway | E-Waste Landfill Ban | Official Reference (Live-Verified `2026-12-11`) |
|---|---|---|---|
| **NSW** | NSW EPA Community Recycling Centres (CRCs) & Household Chemical CleanOut | Check local council | https://www.epa.nsw.gov.au/Your-environment/Recycling-and-reuse/household-recycling-overview/find-crcs-or-hcco |
| **VIC** | DEECA Victoria Batteries & E-Waste Drop-Off / Council Transfer Stations *(Detox Your Home for household chemicals)* | **Yes (since 2019)** | https://www.environment.vic.gov.au/household-waste-recycling/ewaste |
| **QLD** | Queensland Recycling & Local Council Resource Recovery Centres (Hazardous / Embedded Battery Desk) | Check local council | https://www.qld.gov.au/environment/waste-reduction-recycling/recycling |
| **WA** | Waste Authority WA Household Hazardous Waste (HHW) permanent drop-off facilities | Check local council | https://www.wasteauthority.wa.gov.au/programs/view/household-hazardous-waste |
| **SA** | Green Industries SA / Which Bin SA hazardous-waste depots | **Yes** | https://www.whichbin.sa.gov.au/ |
| **TAS** | Local Council Waste Transfer Stations (Rethink Waste Tasmania) | Check local council | https://rethinkwaste.com.au/ |
| **ACT** | ACT NoWaste Resource Management Centres (Mitchell & Mugga Lane hazardous bays) | Check local council | https://www.cityservices.act.gov.au/recycling-and-waste |
| **NT** | Municipal Waste Transfer Stations (e.g. Shoal Bay Waste Management Facility, Darwin) | Check local council | https://www.darwin.nt.gov.au/resident-services/waste-recycling |

*Regional postcodes & updates: Always confirm current desk hours and household quantity caps before travelling using [Planet Ark RecyclingNearYou](https://recyclingnearyou.com.au/), the **Recycle Mate** app, or your local council waste line.*

---

## Dataset Files in This Repository

| File | Format | Contents |
|---|---|---|
| [`au_disposal_rules_2026.json`](./au_disposal_rules_2026.json) | JSON | Structured 8-state/territory disposal rules (`v2026.2`), `2026-12-11` verification dates, B-cycle exclusion flags, landfill-ban flags, and summer heatwave holding thresholds |
| [`au_disposal_rules_2026.csv`](./au_disposal_rules_2026.csv) | CSV | Flat RFC-4180 UTF-8 spreadsheet mirror of all 8 Australian jurisdictions for Excel, Google Sheets, pandas, and council lookup tools |
| [`au_nicotine_pouch_strengths_2026.json`](./au_nicotine_pouch_strengths_2026.json) | JSON | Non-commercial manufacturer-label strength & weight reference (`mg/pouch`, `mg/g`, format) for major European all-white pouch brands (zero product links, zero pricing) |
| [`CITATION.cff`](./CITATION.cff) | CFF | Machine-readable dataset citation metadata (APA & BibTeX via GitHub "Cite this repository") |
| [`CHANGELOG.md`](./CHANGELOG.md) | Markdown | Version history and URL audit trail (`v2026.1` → `v2026.2`) |

---

## Pre-Disposal Safe Holding Checklist (Australian Summer Heatwaves)

1. **Avoid heat >40°C (and parked cars >50°C):** Store intact spent devices upright inside a cool, dry, lidded glass jar or metal tin away from summer sun, parked vehicles, tin sheds, and loose coins/keys.
2. **Keep sealed casings intact & out of reach:** Store strictly away from children and pets (residual liquid contains nicotine, an addictive substance).
3. **Swollen, hissing, hot, or leaking units:** Immediately move the unit outdoors onto a non-combustible surface (concrete/brick) inside dry sand in a metal container and contact your local council hazardous-waste desk.

---

## Attribution, License & Compliance Notice

- **Non-commercial public-safety reference** for **adults 18+ in Australia**. Contains zero retail pricing, zero commercial product links, and zero medical, therapeutic, or cessation claims.
- Maintained by **Puffo Australia Consumer & Battery Safety Notes** (independent of Puffco and Italy's Puff Store).
- **Free Australian quit-smoking support:** Contact **Quitline** on `13 7848` or visit https://www.quit.org.au/ .
- **License:** Dual-licensed under [CC BY 4.0 / MIT](./LICENSE) — free to cite, fork, mirror, or integrate into council, media, and recycling lookup tools with attribution.
