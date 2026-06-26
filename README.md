# Green Sky — Methane Emissions Accelerator

A modular, Azure-native accelerator for detecting and quantifying methane point-source emissions from satellite observations. Built by **iLink Digital**, Green Sky ingests Sentinel-5P methane data, applies a plume-detection and emission-rate estimation pipeline, and surfaces results through Microsoft Fabric and Power BI for near-real-time monitoring.

This repository contains the **Planetary Computer / Varon et al. approach** implementation, exported as a Microsoft Fabric workspace.

---

## What it does

Green Sky estimates methane emissions by:

1. Ingesting CDSE Sentinel-5P Level-2 methane data (NRTI + OFFL) via STAC APIs through the Microsoft Planetary Computer.
2. Ingesting weather data from the Open-Meteo historical archive API.
3. Joining methane and weather observations on latitude/longitude and overlapping timestamps.
4. Detecting methane plumes and estimating per-plume emission rates.
5. Publishing results to a Fabric Lakehouse / Eventhouse and Power BI dashboards, coupled with enterprise and SCADA data for an asset-portfolio-wide view.

The methodology follows Varon et al. (2018), *Quantifying methane point sources from fine-scale satellite observations of atmospheric methane plumes* — https://doi.org/10.5194/amt-11-5673-2018

> The current base deployment targets the **Permian Basin** (bounding box set accordingly).

---

## Methodology overview

### Data sources

| Source | Data | Access |
|---|---|---|
| Planetary Computer | Sentinel-5P L2 CH₄ (NRTI + OFFL) | STAC API |
| Open-Meteo | Historical weather (daily observations) | REST API |

Key methane parameters extracted include latitude, longitude, CH₄, QA value, datetime, gas, and STAC ID. Weather variables include latitude, longitude, temperature, relative humidity, pressure, wind speed, and wind direction. Only high-confidence pixels are retained (**QA ≥ 0.5**). Wind speed/direction is decomposed into u/v vector components for downstream modeling.

### Detection pipeline

| Step | Logic |
|---|---|
| Scene separation | Observations more than 10 minutes apart are treated as separate scenes |
| Background estimation | For each pixel, the 15th percentile of CH₄ across 30 nearby pixels is taken as the local background |
| Candidate enhancement | ΔCH₄ = Observed CH₄ − Background CH₄ |
| Noise filter (MAD) | A pixel is a candidate when ΔCH₄ > max(3 × MAD, 6 ppb) |
| Plume grouping | Pixels within a 12 km (~7.5 mi) radius are connected; clusters with < 3 or > 15 pixels are discarded |
| Shape filter | Threshold of 20 rejects implausibly long, thin detections |
| Wind alignment | Plumes aligned within 75° of observed wind direction receive a higher confidence score (validation only — not used in the rate calculation) |

### Emission-rate estimation

For each detected plume, Green Sky computes the **Integrated Methane Enhancement (IME)** — the total excess methane mass within the plume — by converting enhancement from ppb to kg using atmospheric column density, methane molecular weight, and TROPOMI pixel area.

```
Emission Rate = Methane Mass (kg) / Mixing Time (s)
```

Mixing time is set to **48 hours**, calibrated against ground knowledge (Factor-2 agreement: 63.4%, Factor-5 agreement: 97.6%).

### Output

Each detected plume produces: Scene ID, source latitude/longitude (estimated leak location), plume area (km²), peak and mean CH₄ enhancement (ppb), IME (kg), emission rate (kg/s), and a wind-alignment confidence indicator. These feed Power BI, the Fabric Lakehouse, and downstream RTI alerting boards.

---

## Repository structure

```
.
├── lakehouses/
│   ├── Operations_EH.Eventhouse/          # KQL database + real-time querysets
│   ├── Operations_LH.Lakehouse/
│   └── Planetary_computer_LH.Lakehouse/
├── notebooks/
│   ├── methane/                           # ingestion + plume detection/validation
│   ├── scada/                             # synthetic + real SCADA data generation
│   └── Ch4 Plume Analysis.KQLQueryset/
├── pipelines/                             # Fabric data pipelines (daily / 6-hourly / backfill)
├── planetary_computer.Environment/        # Spark environment + library definitions
└── Methane Intelligence - PC v1.KQLDashboard/   # real-time dashboard
```

Notable notebooks include the Planetary Computer ingestion, weather ingestion, the CH₄ plume detection pipeline, and plume validation against Carbon Mapper.

---

## Deployment

This is a Microsoft Fabric workspace export and is intended to be deployed into a Fabric workspace (the artifacts include `.platform` metadata, lakehouse/eventhouse definitions, pipelines, and a Spark environment).

High-level prerequisites:

- A Microsoft Fabric capacity and workspace
- Access to the Microsoft Planetary Computer (STAC)
- Outbound access to the Open-Meteo API
- Appropriate workspace permissions to create lakehouses, eventhouses, pipelines, and environments

---

## References

- Varon et al. (2018), *Atmospheric Measurement Techniques* — https://doi.org/10.5194/amt-11-5673-2018
- Sentinel-5P CH₄ NRTI — https://browser.stac.dataspace.copernicus.eu/collections/sentinel-5p-l2-ch4-nrti
- Sentinel-5P CH₄ OFFL — https://browser.stac.dataspace.copernicus.eu/collections/sentinel-5p-l2-ch4-offl
- Open-Meteo API — https://open-meteo.com/en/docs
