# Climate Aridity Index Mapping in Northern and North-Central Sri Lanka (2005–2025) using GEE & Python
## Overview

This repository presents an analysis of the Climate Aridity Index (AI) for the Northern and North Central regions of Sri Lanka using Google Earth Engine (via the Python API and xee).

The Aridity Index is a widely used climatic indicator that measures the balance between precipitation (P) and potential evapotranspiration (PET):
<img width="177" height="87" alt="image" src="https://github.com/user-attachments/assets/a0832df3-fb2e-400a-8ce3-02e16064082d" />

- Low AI values indicate dry/arid conditions.
- High AI values indicate wetter/humid conditions.

This analysis provides insights into long-term climatic dryness/wetness patterns (2005–2025) which are crucial for agriculture, water resources management, and drought monitoring.

### Aridity Index Classifications
- The classification scheme (UNEP, 1992) used in this study:

| AI Range    | Class         |
| ----------- | ------------- |
| < 0.05      | Hyper-arid    |
| 0.05 – 0.20 | Arid          |
| 0.20 – 0.50 | Semi-arid     |
| 0.50 – 0.65 | Dry sub-humid |
| > 0.65      | Humid         |

Additionally:
Water areas (AI = 0 or undefined) are masked as NaN for clarity.

### Annual Aridity Index Maps (2005–2025): Contour-filled visualization showing spatiotemporal variation of the Climate Aridity Index across Northern and North Central Sri Lanka.
<img width="1459" height="1190" alt="image" src="https://github.com/user-attachments/assets/6793a215-d0a1-420c-aaa3-058be4b1f234" />

### Aridity Classification Maps (2005–2025): Categorized maps displaying different climatic zones (Hyper-arid, Arid, Semi-arid, Dry sub-humid, Humid), highlighting long-term dryness and wetness patterns.
<img width="1437" height="1190" alt="image" src="https://github.com/user-attachments/assets/20c9c283-e6a0-41cc-85c4-b5434f6ffb11" />

## Data Sources
1. Precipitation: NASA/GPM IMERG Monthly V07
- Monthly rainfall data, aggregated annually.
2. Potential Evapotranspiration (PET): MODIS MOD16A2GF V061
- Global PET product, rescaled to mm/year.
3. Time Period: 2005 – 2025.

## Tools & Libraries

1. Google Earth Engine (GEE)
 – Data access & processing
2. xee
 – Earth Engine → Xarray bridge
3. geemap
 – Interactive mapping & ROI selection
4. xarray
 – Multidimensional climate data handling
5. matplotlib
 – Visualization

## Notes & Considerations
1. Water bodies often appear as AI = 0, and are masked as NaN to avoid misclassification.
2. AI values in Sri Lanka mostly range 0 – 1.1, so classification thresholds fit well.
3. Cloud masking was unnecessary here since precipitation and PET products are already processed.
4. The study demonstrates the integration of precipitation and evapotranspiration datasets to highlight climate-driven dryness patterns.

## References
1. UNEP (1992). World Atlas of Desertification. Edward Arnold, London.
2. Allen et al. (1998). FAO Irrigation and Drainage Paper 56: Crop Evapotranspiration (guidelines for computing crop water requirements).

