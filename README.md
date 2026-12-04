# Australia Embedded Lithium Battery & Disposable Vape Safe Disposal Guide (2026)

Open-source consumer safety reference dataset mapping **state-by-state embedded lithium-ion battery disposal pathways** across all 8 Australian states and territories, compiled for adult consumers (18+), councils, educators, and sustainability tools.

- **Interactive web guide & storage reference:** [Vape Storage, Battery Care & Safe Disposal in Australia (Puffo Australia)](https://www.puffo.store/pages/guide-vape-storage-and-care)
- **Australian regulatory context:** [Vaping Laws in Australia](https://www.puffo.store/pages/vaping-laws-australia)
- **Nicotine pouch strength reference (JSON included below):** [Nicotine Pouches Australia: Strengths & Formats Guide](https://www.puffo.store/pages/nicotine-pouches-guide-australia)

---

## Critical Safety Rule: Never Put Vapes in Kerbside Bins or Supermarket B-cycle Bins

1. **Kerbside landfill & yellow recycling bins:** Compacting trucks frequently crush lithium-ion cells inside disposable vapes, causing thermal runaway and garbage-truck fires across Australia.
2. **Supermarket B-cycle drop-off boxes (Woolworths, Coles, Aldi, Bunnings):** **B-cycle strictly excludes vapes and e-cigarettes** because they contain embedded lithium batteries sealed alongside e-liquid residue. Do **not** drop whole disposable devices into B-cycle boxes.
3. **Never puncture, crush, or pry open** a sealed disposable housing to extract the battery.

---

## State-by-State Disposal Pathways (Australia, 2026)

| State / Territory | Official Disposal Pathway | Official Reference |
|---|---|---|
| **NSW** | NSW EPA Community Recycling Centres (CRCs) & council Chemical CleanOut events (check local CRC acceptance of embedded-battery e-waste) | https://www.epa.nsw.gov.au/your-environment/recycling-and-reuse/household-recycling-overview/find-crcs-or-hcco |
| **VIC** | Sustainability Victoria Detox Your Home & participating council hazardous/e-waste transfer stations | https://www.sustainability.vic.gov.au/recycling-and-reducing-waste/at-home/dispose-of-household-waste/detox-your-home |
| **QLD** | Local council Resource Recovery Centres / hazardous waste drop-off (check Brisbane, Gold Coast, Sunshine Coast, Townsville council e-waste desks) | https://www.qld.gov.au/environment/management/waste/recovery/reduction/ewaste |
| **WA** | Household Hazardous Waste (HHW) permanent drop-off sites via Waste Authority WA / local councils | https://www.wasteauthority.wa.gov.au/programs/view/household-hazardous-waste |
| **SA** | Green Industries SA / Which Bin SA — council hazardous waste & participating e-waste depots | https://www.whichbin.sa.gov.au/ |
| **TAS** | Local council Waste Transfer Stations (hazardous / embedded battery desk) | https://rethinkwaste.com.au/ |
| **ACT** | ACT NoWaste Resource Management Centres (Mitchell & Mugga Lane hazardous e-waste bays) | https://www.cityservices.act.gov.au/recycling-and-waste |
| **NT** | Local council waste transfer stations (e.g. Shoal Bay Waste Management Facility, Darwin) | https://www.darwin.nt.gov.au/resident-services/waste-recycling |

*Always confirm local acceptance before travelling using [Planet Ark RecyclingNearYou](https://recyclingnearyou.com.au/) or your local council website, as council hazardous-waste handling policies update periodically.*

---

## Dataset Files in This Repository

| File | Format | Contents |
|---|---|---|
| [`au_disposal_rules_2026.json`](./au_disposal_rules_2026.json) | JSON | Structured 8-state/territory Australian disposal pathways, B-cycle exclusion flags, and safe pre-disposal handling steps |
| [`au_nicotine_pouch_strengths_2026.json`](./au_nicotine_pouch_strengths_2026.json) | JSON | Manufacturer-verified nicotine strength reference (`mg/pouch`, `mg/g`, pouch weight, dot tier, heating/cooling sensation) for popular European pouch lines (`ZYN`, `VELO`, `Xtrime`, `Chapo White`) |

---

## Pre-Disposal Safe Handling Checklist

1. Store spent devices upright in a **cool, dry, non-flammable container** away from direct Australian summer sun or hot car dashboards (`>40°C`).
2. Keep spent units **out of reach of children and pets** (residual liquid contains nicotine).
3. If a device is **swollen, hissing, unusually hot, or leaking**, place it outside on a non-combustible surface (concrete/brick) inside a dry sand-lined metal container and contact your local council hazardous-waste line.

---

## Disclaimer & Attribution

- Strictly informational consumer safety reference for **adults 18+ in Australia**. Not legal, medical, or therapeutic advice.
- Maintained as an open consumer reference dataset by **Puffo Australia** (`https://www.puffo.store`, `support@puffo.store`).
- License: CC BY 4.0 / MIT — free to cite, fork, or integrate into sustainability/recycling lookup apps with source attribution.
