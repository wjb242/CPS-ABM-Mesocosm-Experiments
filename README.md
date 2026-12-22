# CPS-ABM-Mesocosm-Experiments

## Abstract

Field flooding and the subsequent dispersion of foodborne pathogens through soil is a major concern for preharvest produce safety. This study used mesocosms to evaluate the dispersal of produce-relevant pathogens (*E. coli* O157:H7, *S.* Javiana, and *L. monocytogenes*) and two attenuated surrogate strains (*S.* Typhimurium and *E. coli* O88:H25) across three produce-growing-relevant soil types (silt loam, clay loam, and sandy loam). Floodwater was inoculated at ~10⁶ CFU/mL and bacterial concentrations were measured at five distances (up to 44.5 cm) and two depths (surface 0–5 cm; subsurface 5–15 cm) post-flooding.

Through this mesocosm flooding study, we found that:

1. Pathogen concentrations decreased dramatically over the length of the mesocosm.
2. *L. monocytogenes* dispersed less than *E. coli* O157:H7 and *S.* Javiana.
3. Surrogate strains dispersed similarly to their pathogenic counterparts.
4. Soil type was not a major predictor of pathogen dispersal.

## Files

| File | What it is |
|---|---|
| [meso_final.csv](#meso_finalcsv) | Bacterial concentration data |
| [gwc_vwc_08112026.xlsx](#gwc_vwc_08112026xlsx) | Soil moisture data |
| [meso_model_analysis_09082026.Rmd](#meso_model_analysis_09082026rmd) | Data cleaning, statistical analysis, and figures |

---

### **meso_final.csv**

The primary cleaned dataset used for all bacterial concentration analyses. Contains 330 rows and 10 columns.

| Variable | Description | Units / values |
|---|---|---|
| `date` | Date of mesocosm trial | M/D/YY |
| `soil_type` | Soil type used in trial | `Ark`, `Eel`, `Hud` |
| `trial_number` | Trial replicate number within a given soil type | `1`, `2` |
| `sample_type` | Sample layer | `surf`, `sub`, `flood` |
| `sample_position` | Numeric position identifier corresponding to distance from reservoir | `1`–`5`; `0` for floodwater |
| `distance_cm` | Distance from floodwater reservoir divider | cm |
| `organism` | Bacterial strain identifier | `H7`, `SJ`, `LM`, `H25`, `ST` |
| `conc` | Bacterial concentration; `25` marks samples below the limit of detection (100 CFU/g) | CFU/g soil (CFU/mL for floodwater samples) |
| `GWC` | Gravimetric water content of the soil sample | g water / g dry soil; blank for floodwater |
| `VWC` | Volumetric water content of the soil sample | cm³ water / cm³ soil; blank for floodwater |

---

### **gwc_vwc_08112026.xlsx**

Soil moisture dataset used for the water content analysis. Contains one sheet (`gwc_vwc`) with 60 rows spanning all soil type and trial combinations.

| Variable | Description | Units / values |
|---|---|---|
| `soil_type` | Soil type abbreviation | `Ark`, `Eel`, `Hud` |
| `trial_number` | Trial replicate number within a given soil type | `1`, `2` |
| `sample_type` | Sample layer | `surf`, `sub` |
| `sample_position` | Numeric position identifier corresponding to distance from reservoir | `1`–`5` |
| `gwc` | Gravimetric water content | g water / g dry soil |
| `vwc` | Volumetric water content | cm³ water / cm³ soil |

---

### **meso_model_analysis_09082026.Rmd**

R Markdown file containing all data cleaning, statistical analysis, and figure generation for the manuscript.

> **To run:** `meso_final.csv` and `gwc_vwc_08112026.xlsx` must be in the working directory.

| Section | What it does |
|---|---|
| **Data preparation** | Constructs grouping variables (`meso`, `meso_organism`, `sample`), joins floodwater baseline concentrations, and calculates the log₁₀ fold-change response variable (Y = log₁₀(conc / conc_flood)) and mean-centered distance |
| **Descriptive statistics** | Summary stats by organism, soil type, and position; counts of values below the lower limit of detection (LOD = 100 CFU/g) |
| **Linear mixed-effects model (LME)** | Fits the primary model predicting Y from fixed effects of mean-centered distance, soil type, sample layer, and organism (plus two-way interactions), with random effects for mesocosm, bacterial strain within mesocosm, and sampling position |
| **Surrogate vs. pathogen model** | A separate LME comparing dispersal between surrogate and pathogenic strain pairs |
| **GWC/VWC model** | LME examining gravimetric and volumetric water content as a function of distance, sample layer, and soil type using `gwc_vwc_08112026.xlsx` |
| **Post-hoc comparisons** | Estimated marginal means and pairwise contrasts via the `emmeans` package |

---

## Codes used in the data

**Soil type** (`soil_type`)

| Code | Soil |
|---|---|
| `Ark` | Arkport sandy loam |
| `Eel` | Eel silt loam |
| `Hud` | Hudson clay loam |

**Organism** (`organism`)

| Code | Strain | Role |
|---|---|---|
| `H7` | *E. coli* O157:H7 | Pathogen |
| `SJ` | *S.* Javiana | Pathogen |
| `LM` | *L. monocytogenes* | Pathogen |
| `H25` | *E. coli* O88:H25 | Surrogate for `H7` |
| `ST` | *S.* Typhimurium (attenuated) | Surrogate for `SJ` |

**Sample layer** (`sample_type`)

| Code | Layer |
|---|---|
| `surf` | Surface soil, 0–5 cm depth |
| `sub` | Subsurface soil, 5–15 cm depth |
| `flood` | Floodwater baseline (`meso_final.csv` only) |

**Sample position** (`sample_position`)

| Position | Distance from reservoir divider (cm) |
|---|---|
| `0` | 0 (floodwater; `meso_final.csv` only) |
| `1` | 3.81 |
| `2` | 13.97 |
| `3` | 24.13 |
| `4` | 34.29 |
| `5` | 44.45 |
