# Ragil Faiz Kurniawan

BSc in Environmental Sciences at Wageningen University & Research (WUR).  
I look at Climate, Earth, and Environmental systems through a physical lens—focusing on mass and energy balances, process-based modeling, and land–water–atmosphere dynamics.

---

## Featured Project: Wet or White Winter in the Netherlands? (DJF 2026–2027)

Every Dutch winter balances between mild, rainy Atlantic westerlies (**Wet**) and freezing, dry continental easterlies (**White**).

This pipeline processes 51 ensemble members from the **ECMWF SEAS5** seasonal forecast model via Copernicus CDS, area-weights the signal over the Netherlands, and calibrates the distribution against **30 years of KNMI ground data from De Bilt (1991–2020)**.

* **Wet Threshold:** DJF precipitation > 215 mm (historical median rainfall).
* **White Threshold:** DJF snowfall liquid equivalent > 18 mm (~15–20 cm uncompacted snow).

```text
[ECMWF SEAS5 (51 Members)] ──> [NL Cosine Area-Weighting] ──> [KNMI 1991–2020 Calibration] ──> [P(Wet) vs P(White)]
```

### Outputs

<details>
  <summary><strong>Click to view generated assessment figures</strong></summary>

  <br>

  **1. Synoptic Atlantic Storm Tracks & Raw Ensemble Scatter** (`0°C` isotherms)  
  ![Netherlands Winter 2026-2027 Assessment](netherlands_winter_2026_2027_assessment.png)

  **2. Mean-and-Variance Calibrated Probabilities vs. 33.3% Baseline**  
  ![SEAS5 Calibrated Validation Assessment](seas5_calibrated_validation_assessment.png)

</details>

### How to Run

<details>
  <summary><strong>Click to expand setup & execution commands</strong></summary>

  ```bash
  pip install cdsapi xarray netcdf4 numpy scipy matplotlib cartopy shapely
  python run_seas5_winter_pipeline.py
  ```

</details>
