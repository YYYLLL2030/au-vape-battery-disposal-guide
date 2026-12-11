# Changelog

All notable updates to the Australia Embedded Lithium Battery & Disposable Vape Safe Disposal Reference Dataset are documented in this file.

## [v2026.2] — 2026-12-11

### Verified & Fixed
- **Live-verified all 8 Australian state/territory EPA & council portals** plus national directories (`B-cycle`, `Planet Ark RecyclingNearYou`) on `2026-12-11`.
- **Fixed broken QLD link (`HTTP 404`)**: replaced retired `qld.gov.au/environment/management/waste/recovery/reduction/ewaste` with live Queensland Government portal `https://www.qld.gov.au/environment/waste-reduction-recycling/recycling`.
- **Fixed migrated VIC link (`ERR_CONNECTION_CLOSED`)**: replaced retired `sustainability.vic.gov.au/.../detox-your-home` with live Victoria DEECA battery & e-waste disposal guidance `https://www.environment.vic.gov.au/household-waste-recycling/ewaste` (and listed DEECA Detox Your Home as secondary household-chemical reference).
- **Normalised NSW canonical URL casing** to match live `epa.nsw.gov.au` response.

### Added
- **`au_disposal_rules_2026.csv`**: Flat RFC-4180 UTF-8 CSV mirror of all 8 Australian jurisdictions for direct spreadsheet, GIS, and council-tool ingestion.
- **`CITATION.cff`**: Standard open-dataset citation file enabling GitHub's native APA/BibTeX "Cite this repository" panel.
- **`LICENSE`**: Explicit dual `CC BY 4.0 / MIT` license file.
- **`au_disposal_rules_2026.json` schema upgrades**: Added `last_verified` timestamps per jurisdiction, `ewaste_landfill_ban` flags, `national_portals` (`B-cycle` & `Planet Ark`), `summer_storage_thresholds` (`40°C` ambient / `50°C` vehicle cabin), and `quit_support_au` (`Quitline 13 7848`).

### Non-Commercial Integrity & Compliance
- Removed all retail storefront `/products/` URLs from `au_nicotine_pouch_strengths_2026.json` and streamlined `README.md` attribution to a single non-promotional interactive lookup link, ensuring this repository remains a 100% non-commercial public-safety dataset suitable for educators, councils, and journalists.

## [v2026.1] — 2026-12-04
- Initial release of 8-state Australian embedded lithium battery disposal JSON dataset and GitHub Pages reference guide.
