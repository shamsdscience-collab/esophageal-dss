# Patterns and predictors of surgery, chemotherapy and radiotherapy combinations in esophageal cancer

**▶ Open the prediction tool: [https://shamsdscience-collab.github.io/esophageal-dss/](https://shamsdscience-collab.github.io/esophageal-dss/)**

Analysis code for the article *"Patterns and Predictors of Surgery, Chemotherapy and Radiotherapy Combinations in Esophageal Cancer: A Population-Based Study with an Interpretable Prediction Tool"*.

Muhammad Nomani Kabir and Md. Shamshuzzoha (corresponding author, mshamshuzzoha201066@mscse.uiu.ac.bd), Department of Computer Science and Engineering, United International University, Dhaka, Bangladesh.

| Path | Contents |
|---|---|
| `index.html` | The prediction tool (race is not an input). Runs entirely in the browser; no patient data leave the device |
| `notebook/Esophageal_treatment_selection_DSS.ipynb` | Google Colab / Jupyter notebook with the full analysis |
| `notebook/..._with_outputs.ipynb` | The same notebook with outputs |

## Notes on the notebook
- Figure and table numbers in the notebook follow an earlier draft and differ from those in the article.
- The report figures labelled "3 binary models" describe the tool incorrectly and are not used in the article. The tool computes the probability of each modality by summing the pattern probabilities of the joint model.

## Data
The study used the SEER Research Data, November 2025 submission (1975–2023), accessed through SEER*Stat. Record-level SEER data cannot be redistributed under the SEER Research Data Use Agreement and are not included. To reproduce the analysis, request access at https://seer.cancer.gov/data/, export a case listing of esophageal cancer cases diagnosed 2000–2023 with the variables below, and set `CSV_PATH` in the notebook.

Age recode with <1 year olds and 90+ · Sex · Race recode (W, B, AI, API) · Year of diagnosis · Primary Site · Histologic Type ICD-O-3 · Grade Recode (thru 2017) · Combined Summary Stage with Expanded Regional Codes (2004+) · RX Summ--Surg Prim Site (1998-2022) · Chemotherapy recode (yes, no/unk) · Radiation recode

## Intended use
The tool describes how comparable patients were treated in historical registry data. It does not estimate treatment benefit and must not be used for autonomous treatment decisions. It has not been externally validated or evaluated by clinicians, and it does not detect under-treatment: the absence of a flag is not evidence that a plan is adequate. Code: MIT License.
