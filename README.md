# **AChE Inhibitor Discovery: ChEMBL Data Mining, QSAR, Similarity Search and Molecular Docking**

This project builds a computational workflow to prioritize potential inhibitors of human acetylcholinesterase (AChE) using ChEMBL bioactivity data, molecular fingerprints, machine-learning regression, molecular docking, and molecular-property filters.

The target was identified in ChEMBL as:

- **Target:** Acetylcholinesterase
- **Organism:** Homo sapiens
- **ChEMBL target ID:** CHEMBL220

The AChE crystal structure used for docking was PDB 4EY7, a structure associated with the AChE inhibitor donepezil.


## Workflow
1. Retrieve AChE bioactivity records from ChEMBL.
2. Keep records with an available standard activity value and canonical SMILES.
3. Calculate pIC50 values and molecular descriptors.
4. Apply Lipinski Rule of Five and PAINS filtering.
5. Generate 2048-bit Morgan fingerprints.
6. Split compounds by Bemis--Murcko scaffold into training and held-out test sets.
7. Train and evaluate a Random Forest regression model.
8. Dock donepezil into the AChE structure as an initial docking exercise.
9. Rank held-out compounds by predicted pIC50 and select six candidates.
10. Calculate drug-likeness and synthetic-accessibility properties for the six candidates.


## Project Structure

```bash
ML-assisted-computational-drug-discovery/
│
├── README.md
├── analysis.ipynb    
├── results
│   ├── potency_distribution.png                     
│   ├── pass_vs_fail_lipinski.png
│   ├── nearest_neighbors.png
│   ├── similarity_serach_with_another.png
│   ├── predicted_vs_measured_pic50.png
│   ├── ache_druglike.csv
│   ├── ache_chembl.csv
│   ├── 4EY7.pdb
│   ├── CHEMBL*.pdbqt
│   ├── donepezil.pdbqt
│   ├── donepezil_docked.pdbqt
│   ├── receptor.pdb
│   ├── receptor.pdbqt
│   ├── refligand.pdb
│   ├── refligand.pdbqt

```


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


## Dataset and filtering 
The notebook retrieved 7,826 ChEMBL records containing compound identifiers, canonical SMILES, and standard activity values. At the reported Rule-of-Five filtering stage, 6,287 records were present. Of these, 5,181 passed the criterion of no more than one Lipinski violation. Removing compounds with PAINS alerts produced a clean set of 4,700 compounds, saved as ache_druglike.csv.

The reported counts are:

- Retrieved records: 7,826
- Records entering the reported Rule-of-Five calculation: 6,287
- Rule-of-Five pass: 5,181
- Final clean dataset after Rule-of-Five and PAINS filtering: 4,700
- 


## Model development and evaluation
Each molecule was represented by a 2048-bit Morgan fingerprint, and experimental pIC50 was used as the regression target. The resulting feature matrix contained 4,700 compounds and 2,048 features per compound.
  A Bemis--Murcko scaffold split was used to separate structurally distinct groups between training and test sets. The split contained 3,905 training compounds across 1,504 scaffolds and 795 held-out test compounds across 377 scaffolds.

A Random Forest regressor with 300 trees achieved the following held-out test performance:
- R²: 0.500
- RMSE: 0.969 pIC50 units
- MAE: 0.719 pIC50 units

Five-fold scaffold-group cross-validation was also carried out on the training set. The mean results were R² = 0.463, RMSE = 1.038, and MAE = 0.747.

Together, these results indicate moderate predictive performance under scaffold-based evaluation. The model captures some relationship between molecular fingerprints and AChE activity, but prediction errors remain
substantial.


## Donepezil docking
Donepezil was prepared as a 3D ligand and docked into the AChE receptor using Smina. The docking search box was defined from the reference ligand coordinates and expanded by 4 Å. The best reported score was −11.3 kcal/mol.


## QSAR-based prioritization
The trained Random Forest model was applied to the held-out scaffold test set. The six compounds with the highest predicted pIC50 values were:

- **CHEMBL4556734** --- predicted pIC50 14.20
- **CHEMBL199670** --- predicted pIC50 14.20
- **CHEMBL382260** --- predicted pIC50 13.94
- **CHEMBL4579667** --- predicted pIC50 11.39
- **CHEMBL5440753** --- predicted pIC50 9.50
- **CHEMBL5426103** --- predicted pIC50 9.33


## Drug-likeness and synthetic-accessibility assessment
The six QSAR-prioritized compounds were profiled using molecular weight, QED, RDKit synthetic-accessibility (SA) score, and Brenk structural alerts.

Four compounds (CHEMBL4556734, CHEMBL199670, CHEMBL382260, and CHEMBL4579667) had molecular weights between 468.6 and 498.7 g/mol. Their QED values ranged from 0.17 to 0.23, while their SA scores ranged from 2.45 to 2.61. Each had an Aliphatic_long_chain Brenk alert.

The remaining two compounds were larger: CHEMBL5440753 had a molecular weight of 692.7 g/mol and CHEMBL5426103 had a molecular weight of 714.7 g/mol. Their QED values were 0.09 and 0.17, respectively, and their SA scores were 3.34 and 3.40. Their reported Brenk alerts included nitro-related and quaternary-nitrogen features, in addition to aliphatic-chain alerts.


## Figures generated in the notebook
- pIC50 distribution: shows the distribution of activity values in the dataset, with a reference line at pIC50 = 6.
- Lipinski pass/fail plot: shows molecular weight against LogP and illustrates the Rule-of-Five thresholds.
- Similarity-search structures: displays six nearest neighbors to a reference molecule, with Tanimoto similarities from 0.83 to 0.98.
- Similarity distribution: shows the distribution of Tanimoto similarities and the 0.70 reference threshold.
- Predicted-versus-measured plot: compares Random Forest predictions with measured pIC50 values for the held-out scaffold test set.


## Refrences:
https://github.com/peterlyeung/drug-discovery-in-code/tree/main

