# AIRWISE: Environmental Sensor and LLM Query Dataset for Edge AI-Based Air-Quality and Thermal-Comfort Analytics

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20783874.svg)](https://doi.org/10.5281/zenodo.20783874)

> **DOI:** `10.5281/zenodo.20783874` · **Version:** 1.0.0 · **Release date:** 2026-07-08  
> **License:** CC BY 4.0 for the authors' original contributions; provider terms continue to apply to third-party observations (see `THIRD_PARTY_NOTICES.md`).

---

## 1. Summary

**AIRWISE** is an open dataset supporting the study
**"Enabling Cloud-Level Accuracy in Edge AI through IoT Data Preprocessing."**

It brings together three complementary resources for research on edge AI, environmental
monitoring, and language-model reasoning over IoT sensor data:

1. **Indoor environmental measurements** collected with Raspberry Pi nodes and **BME680**
   sensors across three indoor **micro-environments** (office, kitchen, hallway) in
   Tampere, Finland (November–December 2025).
2. **Outdoor air-quality and meteorological datasets** for **Helsinki, Katowice, and
   Warsaw** (full-year 2023, hourly), assembled from national open-data providers and
   deposited together with the raw institutional source files and the complete
   dataset-generation scripts.
3. A **binary LLM query dataset** — natural-language yes/no questions with ground-truth
   answers — for evaluating **air-quality (Type 0)**, **thermal-comfort (Type 1)**, and
   **joint environmental-condition (Type 2)** classification with local and cloud large
   language models.

The processed readings are annotated against the reference limits used in the study and
carry anomaly flags, making the data directly usable for threshold-aware reasoning,
anomaly detection, and prompt-construction research.

---

## 2. Dataset at a glance

| Component | Sites | Period | Resolution | Rows | Format |
|---|---|---|---|---|---|
| Indoor sensor (1-min averages) | office, kitchen, hallway | 2025-11-14 to 2025-12-18 | 1 minute | 48,826-48,860/site | wide CSV |
| Indoor processed (long) | office, kitchen, hallway | 2025-11-14 to 2025-12-18 | one row per timestamp-factor | 292,848-293,118/site | long CSV |
| Indoor processed (evaluation subset) | office, kitchen, hallway | 2025-11 to 2025-12 | 20 timestamps x 6 factors | 120/site | long CSV |
| Indoor LLM query | office, kitchen, hallway | matches subset | 12 questions/timestamp | 240/site | CSV |
| Outdoor cleaned hourly (`_init`) | Helsinki, Katowice, Warsaw | 2023, with boundary timestamps noted below | 1 hour | 8,759-8,761/site | wide CSV |
| Outdoor raw source files | Helsinki, Katowice, Warsaw | 2023 | source-native | n/a | CSV/XLSX/TXT as retrieved |
| Outdoor processed (long) | Helsinki, Katowice, Warsaw | 2023, with boundary timestamps noted below | one row per timestamp-factor | 52,554-52,566/site | long CSV |
| Outdoor processed (evaluation subset) | Helsinki, Katowice, Warsaw | 2023 | 20 timestamps x 6 factors | 120/site | long CSV |
| Outdoor LLM query | Helsinki, Katowice, Warsaw | 2023 | 12 questions/timestamp | 240/site | CSV |
| Reference standards / limits | Finland, Poland | n/a | n/a | 19-21/file | CSV |

**LLM query totals:** 6 sites x 240 questions = **1,440 labeled yes/no queries**. Every
site is balanced by task type (80 air-quality + 80 thermal-comfort + 80 joint questions).
The indoor sets are also balanced by expected answer (120 yes / 120 no); the outdoor sets
retain their observed yes/no distributions.

---

## 3. Directory structure

```
AIRWISE/
├── README.md                     ← this file (dataset guide + data dictionary)
├── LICENSE.txt                   ← CC BY 4.0 license notice
├── THIRD_PARTY_NOTICES.md        ← source-provider terms and required attribution
├── CITATION.cff                  ← machine-readable citation metadata
├── CHANGELOG.md                  ← version history
├── MANIFEST.md                   ← per-file inventory (rows, size, coverage)
├── checksums.sha256              ← SHA-256 integrity hashes for every data file
├── Airwise.json                  ← metadata used for the Zenodo deposition form
├── validate_package.py           ← dependency-free package integrity/schema validator
├── requirements.txt              ← minimal environment for the dataset-generation scripts
├── scripts/                      ← complete dataset-generation pipeline (see scripts/README.md)
│   ├── README.md                   (pipeline guide + environment setup + determinism notes)
│   ├── prepare_dataset_Finland.py  ← raw FMI files → dataset_helsinki_init.csv
│   ├── prepare_dataset_Poland.py   ← raw GIOŚ/IMGW files → dataset_{katowice,warsaw}_init.csv
│   ├── 1_scan_dataset_real_indoor.py       ← 1-min sensor data → indoor processed + _cut
│   ├── 1_scan_dataset_real_outdoor.py      ← _init tables → outdoor processed + _cut
│   ├── 2_LLM_dataset_generator_real_indoor.py   ← indoor _cut → LLM_dataset_<room>.csv
│   └── 2_LLM_dataset_generator_real_outdoor.py  ← outdoor _cut → LLM_dataset_<city>.csv
└── data/
    ├── indoor/
    │   ├── sensor_1min/          ← BME680 readings averaged to 1-minute intervals
    │   │   ├── office_minute_averages.csv
    │   │   ├── kitchen_minute_averages.csv
    │   │   └── hallway_minute_averages.csv
    │   ├── processed/            ← long-format, limit-annotated readings + z-score detectors
    │   │   ├── dataset_office_processed.csv        (full)
    │   │   ├── dataset_office_processed_cut.csv    (evaluation subset)
    │   │   ├── dataset_kitchen_processed.csv
    │   │   ├── dataset_kitchen_processed_cut.csv
    │   │   ├── dataset_hallway_processed.csv
    │   │   └── dataset_hallway_processed_cut.csv
    │   ├── llm_query/            ← binary Q&A evaluation sets
    │   │   ├── LLM_dataset_office.csv
    │   │   ├── LLM_dataset_kitchen.csv
    │   │   └── LLM_dataset_hallway.csv
    │   └── standards/
    │       └── air_quality_standards_Finland.csv  (incl. indoor IAQ + z-score limits)
    └── outdoor/
        ├── raw/                 ← unmodified institutional source files (see raw/README.md)
        │   ├── README.md                   (file-level provenance, citations, reprocessing guide)
        │   ├── Finland_2023/hourly/        (FMI exports: Kaisaniemi meteo, Kallio 2 pollutants)
        │   └── Poland_2023/                (GIOŚ 2023_*_1g.xlsx, IMGW s_t_*_2023.csv + format note,
        │                                    GIOŚ station-metadata workbook)
        ├── merged/              ← cleaned hourly time series (wide), one series per factor
        │   ├── dataset_helsinki_init.csv
        │   ├── dataset_katowice_init.csv
        │   └── dataset_warsaw_init.csv
        ├── processed/           ← long-format, limit-annotated readings
        │   ├── dataset_helsinki_processed.csv      (full)
        │   ├── dataset_helsinki_processed_cut.csv  (evaluation subset)
        │   ├── dataset_katowice_processed.csv
        │   ├── dataset_katowice_processed_cut.csv
        │   ├── dataset_warsaw_processed.csv
        │   └── dataset_warsaw_processed_cut.csv
        ├── llm_query/           ← binary Q&A evaluation sets
        │   ├── LLM_dataset_helsinki.csv
        │   ├── LLM_dataset_katowice.csv
        │   └── LLM_dataset_warsaw.csv
        ├── standards/
        │   ├── air_quality_standards_Finland.csv
        │   └── air_quality_standards_Poland.csv
        └── datasets_statistics.txt   ← quarterly temp/humidity summaries per city
```

---

## 4. Data dictionary

### 4.1 Indoor 1-minute sensor files (`data/indoor/sensor_1min/*.csv`)

Wide format; one row per minute per micro-environment. 16 columns.

| Column | Type | Unit | Description |
|---|---|---|---|
| `Date` | datetime | — | Timestamp of the 1-minute interval (`YYYY-MM-DD HH:MM:SS`) |
| `location` | string | — | Micro-environment: `office`, `kitchen`, or `hallway` |
| `temperature_c` | float | °C | Air temperature |
| `temperature_c_zscore` | float | — | Standardized temperature (z-score) for anomaly detection |
| `pressure_hpa` | float | hPa | Barometric pressure |
| `pressure_hpa_zscore` | float | — | Standardized pressure (z-score) |
| `humidity_rh` | float | % | Relative humidity |
| `humidity_rh_zscore` | float | — | Standardized humidity (z-score) |
| `gas_resistance_ohms` | float | Ω | BME680 gas-sensor resistance (higher = cleaner air) |
| `gas_resistance_ohms_zscore` | float | — | Standardized gas resistance (z-score) |
| `heat_stable` | float | bool | BME680 gas heater stability flag (1.0 = stable / valid reading) |
| `IAQ_proxy` | float | index | Indoor air-quality proxy derived from gas resistance and humidity |
| `IAQ_proxy_zscore` | float | — | Standardized IAQ proxy (z-score) |
| `IAQ_class` | string | — | Categorical IAQ label (e.g., *Good*, *Polluted*, *Extremely polluted*) |
| `samples_per_hour` | float | count/hour | Raw sample rate projected to one hour from the count observed in the aggregation window |
| `Z-score` | float | — | Signed z-score with the largest absolute magnitude among the monitored metrics for that row |

### 4.2 Processed (long) files — indoor and outdoor (`*/processed/*.csv`)

Long "tidy" format: **one row per (timestamp, factor)**. Each row pairs a measured value
with the reference limit that applies to it and the resulting anomaly flags. This is the
representation consumed directly by the prompt-construction pipeline.

**Indoor schema (12 columns):**

| Column | Type | Description |
|---|---|---|
| `Date` | datetime | Timestamp of the reading |
| `Factor` | string | Measured/derived quantity (e.g., `Humidity`, `Temp`, `IAQ_proxy`; `*_zscore` rows are statistical detectors) |
| `value` | float | Measured or computed value |
| `min` | float | Lower bound of the acceptable range for this factor |
| `max` | float | Upper bound of the acceptable range for this factor |
| `unit` | string | Unit of `value`/`min`/`max` (`%`, `°C`, `µg/m³`, `mg/m³`, `-`, …) |
| `averaging` | string | Averaging basis of the limit (`day`, `hour`, `year`, `other`, `detector`) |
| `location` | string | Applicability of the limit: `indoor`, `outdoor`, or `both` |
| `pollutant` | int | `1` = air-quality pollutant, `0` = thermal-comfort factor |
| `anomaly_limit` | bool | Whether limit-based detection applies to this row |
| `anomaly_detector` | bool | Whether this row is a statistical (z-score) detector |
| `anomalous` | bool | **Ground truth**: reading is outside its acceptable range / flagged by the detector |

**Outdoor schema (10 columns):** same meaning, without `anomaly_limit` / `anomaly_detector`,
and with `anomalous` placed directly after `value`:
`Date, Factor, value, anomalous, min, max, unit, averaging, location, pollutant`.

> **`_cut` files** are the evaluation subsets used in the paper: 20 timestamps per site x
> six factors = 120 sensor rows. Each timestamp supports 12 questions, producing the 240-row
> LLM query file for that site. The full `*_processed.csv` files contain the complete time
> series.

### 4.3 LLM query files (`*/llm_query/*.csv`)

Binary question-answering evaluation sets. **One row per question.** 7 columns, 240 rows per site.

| Column | Type | Description |
|---|---|---|
| `Date` | datetime | Timestamp the question refers to (joins to the processed data) |
| `Question` | string | Natural-language yes/no question about the environment at `Date` |
| `Expected answer` | string | Question-specific ground-truth answer: `yes` or `no`; this accounts for whether the question is positively or negatively phrased |
| `Label` | bool | Environmental condition flag: `True` = a relevant limit violation/anomaly is present; `False` = relevant values are within limits. Do not substitute this field directly for `Expected answer`. |
| `Factors` | string | Offending factor(s) when `Label=True` (e.g., `IAQ_proxy`, `NO2`, `Humidity`); empty otherwise |
| `Comment` | string | Human-readable rationale, e.g. `IAQ_proxy(250.37)>200.0` or `Humidity(14.37)<40.0`; empty when `Label=False` |
| `Type` | int | Question category: `0` = air quality, `1` = thermal comfort, `2` = joint/overall |

**Question types (`Type`)** — 80 questions each, per site:

- **`0` Air quality** — pollutant-focused (indoor: IAQ proxy; outdoor: CO, NO₂, O₃, PM₂.₅).
- **`1` Thermal comfort** — comfort-focused (temperature, humidity).
- **`2` Joint / overall** — combined air-quality *and* comfort assessment.

`Expected answer` is balanced (yes/no) for the indoor sets. For the outdoor sets, task-type
balance is exact (80/80/80), while the yes/no ratio reflects the sampled 2023 conditions
(see `MANIFEST.md` for exact counts).

### 4.4 Reference standards (`*/standards/*.csv`)

| Column | Type | Description |
|---|---|---|
| `Factor` | string | Pollutant or comfort factor (e.g., `PM25`, `NO2`, `Temp`, `Humidity`, `IAQ_proxy`, `Z-score`) |
| `min` | float | Lower acceptable bound |
| `max` | float | Upper acceptable bound |
| `unit` | string | Unit of the bounds |
| `averaging` | string | Averaging period the limit applies to |
| `location` | string | `indoor`, `outdoor`, or `both` |
| `pollutant` | int | `1` = pollutant, `0` = comfort factor |
| `comment` | string | Source/justification of the limit (e.g., *EU air quality standards*, *FiSIAQ (S2)*, *IMGW*) |

The **Finland** file used for indoor data additionally defines `IAQ_proxy` (0–200) and the
`Z-score` detector band (−3 to 3). Poland and Finland differ mainly in national
indoor-temperature comfort ranges.

### 4.5 Outdoor cleaned hourly files (`data/outdoor/merged/*.csv`)

Cleaned hourly air-quality and meteorological time series with one column per factor. The
`_init` suffix marks these as the initial cleaned tables that the processed/query files
are derived from:

- **`dataset_katowice_init.csv`**, **`dataset_warsaw_init.csv`** — `Date, Temp, Humidity, NO2, CO, PM25, O3`.
- **`dataset_helsinki_init.csv`** — `Date, CO, NO2, O3, PM25, Temp, Humidity`.

Each table holds a single series per factor, selected from the raw multi-station provider
files by `scripts/prepare_dataset_*.py` (see §6 and `data/outdoor/raw/README.md` for the
selected stations and the selection criterion).

**Outdoor units:** CO in mg/m³; NO₂, O₃, PM₂.₅ in µg/m³; Temp in °C; Humidity in %.

### 4.6 Outdoor raw source files (`data/outdoor/raw/`)

Byte-for-byte copies of the institutional source files (FMI CSV exports, GIOŚ archive
workbooks, IMGW synoptic CSVs, and the GIOŚ station-metadata workbook with station codes,
addresses, and coordinates). Formats, encodings (the IMGW files are cp1250), and per-file
descriptions are documented in `data/outdoor/raw/README.md`.

---

## 5. How to use

### 5.1 Load indoor sensor data

```python
import pandas as pd

office = pd.read_csv("data/indoor/sensor_1min/office_minute_averages.csv",
                     parse_dates=["Date"])
print(office[["Date", "temperature_c", "humidity_rh",
              "gas_resistance_ohms", "IAQ_proxy", "IAQ_class"]].head())
```

### 5.2 Inspect limit-annotated readings and anomalies

```python
proc = pd.read_csv("data/indoor/processed/dataset_office_processed.csv",
                   parse_dates=["Date"])

# All readings flagged as out-of-limits
anomalies = proc[proc["anomalous"] == True]

# Pollutant vs. comfort factors
pollutants = proc[proc["pollutant"] == 1]
comfort    = proc[proc["pollutant"] == 0]
```

### 5.3 Build an LLM evaluation example (pair a question with its sensor context)

Each LLM row joins to the processed data by timestamp. The paper pairs each question with
the sensor rows at the **exact** timestamp, falling back to the **closest timestamp on the
same day** when no exact match exists.

```python
llm  = pd.read_csv("data/indoor/llm_query/LLM_dataset_office.csv", parse_dates=["Date"])
proc = pd.read_csv("data/indoor/processed/dataset_office_processed_cut.csv",
                   parse_dates=["Date"])

row = llm.iloc[0]
context = proc[proc["Date"] == row["Date"]]        # factors + limits at that moment

print("Q:", row["Question"])
print("Expected:", row["Expected answer"], "| Label:", row["Label"],
      "| Factors:", row["Factors"])
```

The paper's current prompt pipeline supplies all six factor rows for the matched timestamp
and tells the model to apply the question's scope. For a separate scope-specific analysis,
you may optionally filter `pollutant == 1` for Type 0 or `pollutant == 0` for Type 1.

### 5.4 Score a model

```python
def normalize(ans: str) -> str:
    ans = str(ans).strip().lower()
    return "yes" if ans.startswith("y") else "no" if ans.startswith("n") else "?"

# predictions: list of raw model outputs aligned with llm rows
acc = (llm["Expected answer"].map(normalize)
       == pd.Series(predictions).map(normalize)).mean()
```

### 5.5 Verify integrity

```bash
sha256sum -c checksums.sha256
```

Or run the cross-platform validator (Python 3.10+; no third-party packages required):

```bash
python validate_package.py
```

### 5.6 Regenerate the datasets from source (full pipeline)

The package contains the complete dataset-generation pipeline in `scripts/`. Install the
minimal environment and run from the package root:

```bash
python -m venv .venv && .venv/bin/pip install -r requirements.txt

# [0] raw institutional files -> cleaned hourly tables (outdoor only)
python scripts/prepare_dataset_Finland.py   # -> data/outdoor/merged/dataset_helsinki_init.csv
python scripts/prepare_dataset_Poland.py    # -> data/outdoor/merged/dataset_{warsaw,katowice}_init.csv

# [1] cleaned tables -> limit-annotated processed + evaluation subsets
python scripts/1_scan_dataset_real_outdoor.py   # edit DATSET_NAME: helsinki/katowice/warsaw
python scripts/1_scan_dataset_real_indoor.py    # edit DATSET_NAME: office/kitchen/hallway

# [2] evaluation subsets -> LLM query files
python scripts/2_LLM_dataset_generator_real_outdoor.py
python scripts/2_LLM_dataset_generator_real_indoor.py
```

The deposited files are canonical (see `checksums.sha256`). Step [0] and the full
`*_processed.csv` outputs of step [1] are deterministic (floating-point text formatting may
differ across pandas versions); the `*_processed_cut.csv` subset selection is randomized
unless `cut_dataset` is given a `random_state`; step [2] exactly reproduces the deposited
`LLM_dataset_*.csv` files from the deposited `_cut` files. See `scripts/README.md` for the
full pipeline guide.

---

## 6. Provenance and sources

**Indoor data** was collected by the authors in **Tampere, Finland**, using Raspberry Pi nodes
equipped with Bosch **BME680** environmental sensors, sampled continuously and averaged to
1-minute intervals over 2025-11-14 to 2025-12-18. The IAQ proxy is derived on-device from
gas resistance and humidity; z-score detectors and limit annotations were computed by the
authors' preprocessing pipeline.

**Outdoor data** — hourly air-quality *and* meteorological observations — was assembled
from national open-data providers for the year 2023. The unmodified source files are
deposited in `data/outdoor/raw/`:

- **Helsinki** — Finnish Meteorological Institute (FMI): air pollutants from the *Kallio 2*
  station and meteorology from the *Kaisaniemi* station.
  <https://en.ilmatieteenlaitos.fi/download-observations>
- **Katowice & Warsaw** — meteorology from the **Institute of Meteorology and Water
  Management (IMGW)** <https://danepubliczne.imgw.pl> (synoptic stations *350190560
  KATOWICE-MUCHOWIEC* and *352200375 WARSZAWA-OKĘCIE*) and air pollutants from the **Chief
  Inspectorate of Environmental Protection (GIOŚ)**
  <https://powietrze.gios.gov.pl/pjp/archives>. Station codes, addresses, and coordinates
  are listed in the deposited GIOŚ metadata workbook
  `data/outdoor/raw/Poland_2023/Metadane oraz kody stacji i stanowisk pomiarowych.xlsx`.

The cleaned `_init` tables are produced from the raw files by
`scripts/prepare_dataset_Finland.py` and `scripts/prepare_dataset_Poland.py`; the
downstream processed and LLM query files are produced by the scan and generator scripts in
`scripts/` (full pipeline in `scripts/README.md`). For the
Polish cities the scripts keep one series per pollutant, chosen from the best-equipped
station — the station measuring the largest number of the target pollutants. The selected
series are:

- **Katowice:** `SlKatoKossut_NO2`, `SlKatoPlebA4_CO`, `SlKatoKossut_PM2.5`, `SlKatoKossut_O3`
- **Warsaw:** `MzWarAlNiepo_NO2`, `MzWarAlNiepo_CO`, `MzWarAlNiepo_PM2.5`, `MzWarChrosci_O3`

**Reference limits** derive from EU air-quality standards (European Commission), the FiSIAQ
Classification of Indoor Climate (Finland), Polish occupational (BHP) guidance, and FMI /
IMGW temperature references, as recorded in the `comment` column of each standards file.

> **Attribution note.** The outdoor measurements originate from FMI, IMGW, and GIOŚ data
> and were cleaned, merged, and annotated by the authors. Reusers must preserve the source
> attributions and provider-specific terms in `THIRD_PARTY_NOTICES.md` in addition to citing
> AIRWISE.

---

## 7. Notes and limitations

- Indoor and outdoor components cover **different periods** (indoor: winter 2025; outdoor:
  full-year 2023) and **different resolutions** (1-minute vs. hourly). They are designed to
  be analysed per component, not concatenated.
- Timestamps are stored as timezone-naive local timestamps. No UTC offset is encoded; add
  timezone information from the source context before cross-city temporal alignment.
- The outdoor hourly tables include endpoint conventions inherited from source processing:
  Helsinki spans `2023-01-01 01:00:00` through `2024-01-01 00:00:00` (8,759 rows), while
  Katowice and Warsaw span `2023-01-01 00:00:00` through `2024-01-01 00:00:00` (8,761 rows).
- Some outdoor cells are empty where a pollutant was not reported for a given hour;
  handle missing values (`NaN`) explicitly when modelling.
- The raw institutional files in `data/outdoor/raw/` keep their source-native formats and
  encodings (the IMGW `s_t_*.csv` files are cp1250 and header-less); read
  `data/outdoor/raw/README.md` before parsing them.
- The Helsinki `CO` column is entirely empty in the deposited merged table (8,759 missing
  values); corresponding long-format `CO` rows therefore also have missing `value` fields.
- `IAQ_proxy` is a **relative** on-device proxy for indoor air quality, not a regulated AQI.
- The `_cut` subsets contain the exact 20 timestamp / 120 sensor-row evaluation slices used
  to build each site's 240 questions; use full `*_processed.csv` files for broader analysis.
- LLM query labels are derived from limit comparisons at each timestamp; they encode
  threshold violations, not subjective human comfort judgments.
- The package contains environmental measurements and generic room labels only; it contains
  no participant records, occupant identifiers, precise indoor coordinates, or direct
  personal data.

---

## 8. License

The authors' original measurements, annotations, query data, documentation, and compilation
are released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)**
license. The package also contains observations derived from third-party public providers;
their rights and attribution conditions are not replaced by this license. In particular,
IMGW-PIB source observations (Katowice/Warsaw temperature and humidity, including the raw
`s_t_*.csv` files) are **not** licensed for downstream commercial reuse through AIRWISE —
see the IMGW-PIB caveat in `THIRD_PARTY_NOTICES.md`. Read `LICENSE.txt` and
`THIRD_PARTY_NOTICES.md` before reuse.

---

## 9. Citation

If you use AIRWISE, please cite **both** the dataset and the associated article.

**Dataset**

```bibtex
@dataset{varol_airwise_2026,
  author    = {Varol, Ayg{\"u}n and Ko{\l}odziej, Katarzyna and Sobczak, {\L}ukasz and
               Romaszewski, Micha{\l} and G{\l}omb, Przemys{\l}aw and
               Hossein Motlagh, Naser and Leino, Mirka and Virkki, Johanna},
  title     = {{AIRWISE}: Environmental Sensor and {LLM} Query Dataset for
               Edge {AI}-Based Air-Quality and Thermal-Comfort Analytics},
  year      = {2026},
  publisher = {Zenodo},
  version   = {1.0.0},
  doi       = {10.5281/zenodo.20783874},
  url       = {https://doi.org/10.5281/zenodo.20783874}
}
```

**Associated article**

```bibtex
@article{varol_edge_llm_2026,
  author  = {Varol, Ayg{\"u}n and Ko{\l}odziej, Katarzyna and Sobczak, {\L}ukasz and
             Romaszewski, Micha{\l} and G{\l}omb, Przemys{\l}aw and
             Hossein Motlagh, Naser and Leino, Mirka and Virkki, Johanna},
  title   = {Enabling Cloud-Level Accuracy in Edge {AI} through {IoT} Data Preprocessing},
  year    = {2026},
  eprint  = {2606.22496},
  archivePrefix = {arXiv},
  doi     = {10.48550/arXiv.2606.22496},
  note    = {Submitted to IEEE Internet of Things Journal}
}
```

---

## 10. Authors

| Author | Affiliation |
|---|---|
| Aygün Varol (corresponding) | Faculty of Information Technology and Communication Sciences, Tampere University, Finland |
| Katarzyna Kołodziej | Institute of Theoretical and Applied Informatics, Polish Academy of Sciences, Gliwice, Poland |
| Łukasz Sobczak | Institute of Theoretical and Applied Informatics, Polish Academy of Sciences, Gliwice, Poland |
| Michał Romaszewski | Institute of Theoretical and Applied Informatics, Polish Academy of Sciences, Gliwice, Poland |
| Przemysław Głomb | Institute of Theoretical and Applied Informatics, Polish Academy of Sciences, Gliwice, Poland |
| Naser Hossein Motlagh | Department of Computer Science, University of Helsinki, Finland |
| Mirka Leino | Satakunta University of Applied Sciences, Pori, Finland |
| Johanna Virkki | Faculty of Information Technology and Communication Sciences, Tampere University, Finland |

**Contact:** Aygün Varol — aygun.varol@tuni.fi

---

## 11. Acknowledgements

Outdoor measurements are derived from open data published by the Finnish Meteorological
Institute (FMI), the Institute of Meteorology and Water Management (IMGW, Poland), and the
Chief Inspectorate of Environmental Protection (GIOŚ, Poland). We thank these institutions
for making their observations publicly available.

The associated research was partially supported by the Jane and Aatos Erkko Foundation
EVIL-AI project, the Ministry of National Education of the Republic of Türkiye, Research
Council of Finland grant 362594, the European Union Horizon 2020 ReACTIVE Too project under
Marie Skłodowska-Curie grant 871163, and Polish programme contract
5872/H2020/2024/2, as reported in the associated article.
#   h e l s i n k i - a i r - q u a l i t y - e d a  
 