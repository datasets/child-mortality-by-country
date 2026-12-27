# Provenance

World Bank Indicators API v2, source 2 (World Development Indicators), retrieved 27 December 2026 with User-Agent `DataHub (+https://datahub.io)`. Responses are kept unchanged, gzipped:

- `SH.DYN.MORT.json.gz`: https://api.worldbank.org/v2/country/all/indicator/SH.DYN.MORT?format=json&per_page=30000&source=2
- `SH.DYN.MORT.metadata.json.gz`: https://api.worldbank.org/v2/sources/2/series/SH.DYN.MORT/metadata?format=json
- `SP.DYN.IMRT.IN.json.gz`: https://api.worldbank.org/v2/country/all/indicator/SP.DYN.IMRT.IN?format=json&per_page=30000&source=2
- `SP.DYN.IMRT.IN.metadata.json.gz`: https://api.worldbank.org/v2/sources/2/series/SP.DYN.IMRT.IN/metadata?format=json
- `countries.json.gz`: https://api.worldbank.org/v2/country/all?format=json&per_page=500 (tells countries from groups)

Licence: each series' own metadata says "License_Type: CC BY-4.0" and "License_URL: https://datacatalog.worldbank.org/public-licenses#cc-by". `scripts/build.py` stops if that changes.

Original producers, from the metadata: UN Inter-agency Group for Child Mortality Estimation (UNICEF, WHO, World Bank, UN Population Division).

Changes made: two series put side by side in one row per place and year; one decimal, as published; countries and groups in separate files; years with no figure left out. The monthly job replaces these files when the data changes.
