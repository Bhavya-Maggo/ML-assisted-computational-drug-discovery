# **EGFR Inhibitor Discovery: ChEMBL Data Mining, QSAR, Similarity Search and Molecular Docking**

A computational workflow for exploring reported EGFR inhibitor activity, calculating molecular properties, identifying gefitinib-like compounds, building a Random Forest QSAR model, and evaluating selected compounds by molecular docking.

The pipeline includes:

- Retrieval and curation of EGFR IC50 data from ChEMBL
- Conversion of IC50 values into pIC50
- Molecular descriptor calculation and Lipinski Rule of Five filtering
- PAINS structural-alert screening
- Gefitinib-based molecular similarity analysis
- Random Forest QSAR model development and evaluation
- Molecular docking using Smina
- Molecular profiling using QED, SA score, and Brenk filters
  

## Project Structure

```bash
ML-assisted-computational-drug-discovery/
│
├── README.md
├── analysis.ipynb    
├── egfr_chembl.csv
├── egfr_druglike.csv
├── results
│   ├── pca.png                     
│   ├── centered_heatmap.png
│   ├── contrast_heatmap.png
│   ├── correlation.png
│   ├── overlap.png
│   ├── volcano_*.pdf  

```


## Dataset
**Source:** ChEMBL database
**Target:** Epidermal Growth Factor Receptor (EGFR)
**Target ChEMBL ID:** CHEMBL203
**Activity type:** IC50
**Activity relation:** =
**Activity units:** nM
**Reference compound:** Gefitinib
**Protein structure:** PDB ID 1M17

Bioactivity records were retrieved using chembl_webresource_client. Records containing molecule ChEMBL IDs, canonical SMILES, and standard IC50 values were retained.

IC50 values were converted into pIC50 using:
\[
pIC_{50}=9-\log_{10}(IC_{50}\text{ in nM})
\]
Higher pIC50 values indicate greater measured potency.
