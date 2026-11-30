# Joint modeling of eight surgery, chemotherapy and radiotherapy combinations in esophageal cancer

**▶ Open the decision-support tool: [https://shamsdscience-collab.github.io/esophageal-dss/](https://shamsdscience-collab.github.io/esophageal-dss/)**

Analysis code for the article *"Joint Modeling of Eight Surgery, Chemotherapy and Radiotherapy Combinations in Esophageal Cancer: An Interpretable, Race-Blind Decision-Support Tool"* (submitted to *Medical & Biological Engineering & Computing*).

Muhammad Nomani Kabir (corresponding author, kabir@cse.uiu.ac.bd) and Md. Shamshuzzoha, Department of Computer Science and Engineering, United International University, Dhaka, Bangladesh.

| Path | Contents |
|---|---|
| `index.html` | The race-blind decision-support tool. Runs entirely in the browser; no patient data leave the device |
| `notebook/Esophageal_treatment_selection_DSS.ipynb` | Google Colab / Jupyter notebook that reproduces every number, table and figure |
| `notebook/..._with_outputs.ipynb` | The same notebook with outputs |

## Data
The study used the SEER Research Data, November 2025 submission (1975–2023), accessed through SEER*Stat. Record-level SEER data cannot be redistributed under the SEER Research Data Use Agreement and are not included. To reproduce the analysis, request access at https://seer.cancer.gov/data/, export a case listing of esophageal cancer cases diagnosed 2000–2023 with the variables below, and set `CSV_PATH` in the notebook.

Age recode with <1 year olds and 90+ · Sex · Race recode (W, B, AI, API) · Year of diagnosis · Primary Site · Histologic Type ICD-O-3 · Grade Recode (thru 2017) · Combined Summary Stage with Expanded Regional Codes (2004+) · RX Summ--Surg Prim Site (1998-2022) · Chemotherapy recode (yes, no/unk) · Radiation recode

## Intended use
The tool describes how comparable patients were treated in historical registry data. It does not estimate treatment benefit and must not be used for autonomous treatment decisions. Code: MIT License.
