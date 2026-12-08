# data/

The contents of this folder are **not tracked by git** (see `.gitignore`).
Raster files are too big for GitHub, and anyone can download them again from the source.

## Sources

- **ESA CCI Biomass**: above-ground biomass (AGB) maps, about 100 m resolution.
  Get it from the CEDA Archive: https://catalogue.ceda.ac.uk/ (search "ESA CCI Biomass").

v7.0, year 2024, tiles N40W010 + N50W010, downloaded 2026-12-03. Santoro, M.; Cartus, O. (2026): ESA Biomass Climate Change Initiative (Biomass_cci): Global datasets of forest above-ground biomass for the years 2005-2012 and 2015-2024, v7.0. NERC EDS Centre for Environmental Data Analysis, 21 May 2026. doi:10.5285/6429d1aafe1e43b9b414e4a5a7f8b903. https://dx.doi.org/10.5285/6429d1aafe1e43b9b414e4a5a7f8b903

Mainland Portugal border: https://geodata.ucdavis.edu/gadm/gadm4.1/gpkg/gadm41_PRT.gpkg

GADM v4.1, level 0, downloaded 2026-12-05

COS2025v1, Series 2, DGT, CC BY 4.0, downloaded 2026-12-06: https://snig.dgterritorio.gov.pt/rndg/srv/por/catalog.search#/metadata/2034ca91-1752-44e6-b1b0-74146640fcfc

APA NFAP 2021-2025 (rev. Jan 2020), Table 9; values from PT NIR 2018 section 6.1.3.1.

### methods

COS2025v1 because it's the closest year and its Series 2 classification matches the Natinal Forest Inventory (IFN)

forest = COS2025 classes 4 + 5