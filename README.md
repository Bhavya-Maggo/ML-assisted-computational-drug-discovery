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
├── ache_chembl.csv
├── ache_druglike.csv
├── results
│   ├── potency_distribution.png                     
│   ├── pass_vs_fail_lipinski.png
│   ├── nearest_neighbors.png
│   ├── similarity_serach_with_another.png
│   ├── predicted_vs_measured_pic50.png 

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


