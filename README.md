# **EGFR Inhibitor Discovery: ChEMBL Data Mining, QSAR, Similarity Search and Molecular Docking**

This project implements an in-silico workflow to prioritize potential EGFR inhibitors for further investigation.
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
Source: ChEMBL database  
Target: Epidermal Growth Factor Receptor (EGFR)   
Target ChEMBL ID: CHEMBL203       
Activity type: IC50        
Activity relation: =        
Activity units: nM       
Reference compound: Gefitinib       
Protein structure: PDB ID 1M17

Bioactivity records were retrieved using chembl_webresource_client. Records containing molecule ChEMBL IDs, canonical SMILES, and standard IC50 values were retained.

IC50 values were converted into pIC50 using:   
pIC<sub>50</sub> = 9 - log<sub>10</sub> (IC<sub>50</sub> in nM)     
Higher pIC50 values indicate greater measured potency.


## Requirements

**Software**
- Python 3.x
- Jupyter Notebook or Google Colab

**Python packages**
```
!pip install chembl_webresource_client rdkit pandas numpy matplotlib scikit-learn
```

**Molecular docking tools**
- Smina
- Open Babel


## Analysis Workflow

**1. ChEMBL Data Retrieval and Preprocessing**
EGFR bioactivity records were retrieved from ChEMBL using target ID CHEMBL203. The workflow retained records with IC50 values reported in nM, an exact standard relation (=), and an available canonical SMILES.
Repeated records for the same molecule ID and SMILES were summarized using the median IC50 value.

**2. Molecular Properties and Drug-Likeness Filtering**
RDKit was used to calculate:
- Molecular weight (MolWt)
- Calculated LogP
- Hydrogen-bond donors (HBD)
- Hydrogen-bond acceptors (HBA)
Compounds were classified as passing the implemented Rule of Five filter when they had no more than one violation. PAINS alerts were also evaluated. The filtered dataset was saved as *egfr_druglike.csv.*

![egfr_druglike.csv](results/egfr_druglike.csv)
![physiochemical_property.png](results/physiochemical_property.png)

The dashed lines indicate the molecular-weight and LogP thresholds used in the workflow. Blue and red points represent compounds classified as passing and failing the implemented Rule of Five filter, respectively.

**3. Gefitinib-Based Similarity Search**
Gefitinib was used as the reference molecule. Morgan fingerprints were generated using radius 2 and a fingerprint size of 2048 bits. Tanimoto similarity was calculated between gefitinib and the filtered EGFR compound set.
The six highest-similarity non-identical compounds were:

|  ChEMBL ID       |     Tanimoto similarity     |
|------------------|-----------------------------|
|CHEMBL14699	     |       0.92                  |
|CHEMBL299672	     |       0.86                  |
|CHEMBL4448162     |       0.86                  |
|CHEMBL291514	     |       0.84                  |
|CHEMBL4858176     |       0.82                  |
|CHEMBL4586581     |       0.81                  |



Similarity distribution

The dashed line represents the selected similarity threshold of 0.70. This is the threshold used in this analysis, not a universal definition of chemical similarity.

**4. Random Forest QSAR Modelling**
Morgan fingerprints were used as molecular input features, and pIC50 values were used as the regression target.
- Algorithm: Random Forest Regressor
- Number of trees: 300
- Training/testing split: 80:20
- Random state: 42
The reported test-set performance was:
- R²: 0.68
- RMSE: 0.77 pIC50 units

The dashed diagonal represents perfect agreement between measured and predicted pIC50 values. Five-fold cross-validation was also performed on the training data. A separate model configuration with 400 trees and random state 7 was used in the subsequent shortlist-ranking stage.

**5. EGFR Molecular Docking**
The EGFR structure was obtained from the RCSB Protein Data Bank:
- PDB ID: 1M17
- Protein chain: A
- Reference ligand residue: AQ4
Open Babel was used for receptor and ligand preparation. Gefitinib and shortlisted compounds were generated from SMILES and prepared for docking using Smina. The crystallographic reference ligand was used to define the docking search box, with an additional box margin of 4 Å.

The example gefitinib docking run produced a best docking score of −8.7 kcal/mol.

6. QSAR-Based Compound Ranking and Docking
The Random Forest model was used to predict pIC50 values for compounds in the held-out subset. The six highest-ranked compounds were selected for subsequent docking.

The plot compares QSAR-predicted pIC50 values with Smina docking scores. Both are computational estimates and should be interpreted with chemical similarity, model applicability domain, and experimental evidence.
7. Molecular Profiling and Structural Alerts
Selected structures were evaluated using:
- QED: Quantitative Estimate of Drug-likeness
- SA score: Estimated synthetic accessibility
- Brenk filter: Structural alerts for potentially problematic chemical features
An example nitro-containing hit and a computationally modified structure were compared. The displayed QED values were 0.57 for the original hit and 0.79 for the modified structure.

The structural modification is illustrative. Its EGFR activity, selectivity, physicochemical properties, and safety have not been experimentally established.
