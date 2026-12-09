---
layout: default
title: Grading Typhoon-Flood Farmland Damage from SAR Amplitude Changes
---

# Grading Typhoon-Flood Farmland Damage from SAR Amplitude Changes

In August 2026, Typhoon Dolphin hit Wenzhou in Zhejiang Province, flooding farmland along the lower Nanxi River. **Traditional crop-damage assessment relies on manual field surveys, which are slow and limited in coverage. This case explores a fast, reproducible way to grade farmland damage from satellite data.** We used Sentinel-1 ascending VV time series (processed with the s1proc software and relatively normalized between dates against GRD data) and farmland parcels from fieldsofthe.world. Sentinel-2 MNDWI new-water-surface maps served as independent optical cross-checks.

The key question in this case is how to decide **which darkening actually counts as damage**. Radar amplitude changes contain many components unrelated to the disaster, including day-to-day satellite drift and the flooding and transplanting of paddy fields. We therefore first removed daily drift and each pixel's own historical level, then used a typhoon-free natural period as a placebo control, flagging as anomalous only the pixels beyond a given threshold. Grading looks at the fraction of anomalous pixels within each parcel rather than at single pixels or parcel medians, so partial flooding is not averaged away. Parcels with a strong flooding-and-transplanting signature are reported separately.

The figure below shows the fraction of anomalous pixels in parcels around Lipu Village and Shatou Town under different thresholds, alongside the natural-period control. In visual checks against Sentinel-2 imagery, the flagged parcels in the northwest corner of Lipu stay in the same place across the three thresholds while their intensity decreases step by step. The natural-period control shows no corresponding signal at that location.

![Parcel anomaly fraction across thresholds in Lipu Village](/assets/images/agri_flood/fig_site_lipu_frac_en.webp)
![Parcel anomaly fraction across thresholds in Shatou Town](/assets/images/agri_flood/fig_site_shatou_frac_en.webp)

Parcels are graded Light, Moderate, Heavy or Severe by their fraction of anomalous pixels. Across the valid Wenzhou study area, about 1.2% of parcels reach Heavy or above in the event period, roughly 0.8 percentage points higher than in the natural period. The signal is relatively weak, partly because of interference from paddy field operations and partly because of unfavorable image timing: the 9 August pass came before the flood peak, and the 15 August pass came after the water had receded. Even so, the workflow still detected more strongly affected parcels around Huanghua and Hongqiao Towns.

![Stacked composition of damage grades](/assets/images/agri_flood/fig_grade_stacked_en.webp)
![Affected parcels around Huanghua and Hongqiao Towns](/assets/images/agri_flood/result_en.webp)

Supported by ground-truth data and rainfall and water-level records, this workflow could be extended to rapid agricultural insurance claims and prioritizing post-disaster field surveys, as well as flood assessment in other farming regions.
