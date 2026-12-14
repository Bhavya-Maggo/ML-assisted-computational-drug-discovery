# **EGFR Inhibitor Discovery: ChEMBL Data Mining, QSAR, Similarity Search and Molecular Docking**

This project demonstrates a computational drug discovery workflow for identifying and prioritizing potential inhibitors of EGFR (Epidermal Growth Factor Receptor) using Python and open-source cheminformatics tools.
  The workflow uses ChEMBL experimental activity data, RDKit molecular descriptors and fingerprints, a Random Forest QSAR model, and Smina molecular docking.
  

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


## Workflow

The project follows a step-by-step computational drug discovery pipeline.

**1. EGFR Activity Data Collection from ChEMBL**
The workflow begins by retrieving experimentally measured EGFR activity data from the ChEMBL database.
- Target: EGFR
- ChEMBL target ID: CHEMBL203
- Activity type: IC50
- Standard relation: =
- Standard units: nM

The collected data includes:
- ChEMBL compound ID
- Canonical SMILES
- IC50 values

The dataset is cleaned by removing missing or non-positive IC50 values. When multiple measurements are available for the same compound and SMILES, the median IC50 is calculated.

Potency is converted into pIC50:

pIC<sub >50</sub> = 9 – log<sub>10</sub>(IC<sub>50</sub> in nm)
A higher pIC50 value indicates greater potency.
The resulting dataset is saved as egfr_chembl.csv.

**2. Drug-Likeness Evaluation and Filtering**
RDKit is used to calculate physicochemical properties for each compound:

- Molecular weight (MolWt)
- Lipophilicity (LogP)
- Hydrogen bond donors (HBD)
- Hydrogen bond acceptors (HBA)
Compounds are evaluated using Lipinski's Rule of Five:

**Property**                                                      **Threshold**

Molecular weight                                                    ≤ 500
LogP                                                                ≤ 5
H-bond donors                                                       ≤ 5
H-bond acceptors                                                    ≤ 10

A compound is considered to pass the implemented filter if it has no more than one Rule of Five violation.
  The dataset is then screened using RDKit's PAINS (Pan-Assay INterference compoundS) filter to identify potentially problematic structural patterns.
  Compounds that pass the Rule of Five filter and have no PAINS alerts are retained as the drug-like dataset.

Output: egfr_druglike.csv

**3. Gefitinib-Based Molecular Similarity Search**
Gefitinib is selected as the reference EGFR inhibitor.
Molecular fingerprints are generated using RDKit's Morgan fingerprint generator:
- Radius: 2
- Fingerprint size: 2048 bits

Tanimoto similarity is calculated between gefitinib and the filtered EGFR compounds. The six most similar compounds are selected, excluding exact fingerprint-similarity matches to the query at 0.999 or above.

The workflow also:

Visualizes the selected molecular structures.

Plots the distribution of Tanimoto similarity values.

Counts compounds with similarity values of at least 0.70.

This step helps identify structural analogues of a known EGFR inhibitor.

4. QSAR Modelling Using Random Forest

A Quantitative Structure–Activity Relationship (QSAR) model is developed to predict EGFR inhibitory activity from molecular structure.

Morgan fingerprints are converted into numerical feature arrays and used as model inputs.

Input features: 2048-bit Morgan fingerprints

Target variable: pIC50

Algorithm: Random Forest Regressor

Number of estimators: 300

Training/test split: 80:20

Random state: 42

Model performance is evaluated using:

R² score

Root Mean Squared Error (RMSE)

A measured-versus-predicted pIC50 plot is generated to visualize model performance.

Five-fold cross-validation is also performed on the training data to assess model consistency.

5. EGFR Molecular Docking

Molecular docking is performed using the EGFR protein structure PDB ID: 1M17.

The protein structure is downloaded from the RCSB Protein Data Bank.

The workflow separates:

EGFR receptor atoms from chain A.

The reference ligand identified as AQ4 in the downloaded structure.

Open Babel is used to prepare the receptor and ligand structures in PDBQT format. Gefitinib is also converted from SMILES into a three-dimensional ligand structure.

Smina is used for molecular docking.

The docking setup includes:

Receptor: prepared EGFR structure

Ligand: gefitinib

Binding-site definition: reference ligand-based autobox

Autobox addition: 4 Å

Exhaustiveness: 8

Random seed: 42

Number of docking modes: 9

Docking scores are extracted from the Smina output. The best score is reported in kcal/mol.

6. QSAR-Based Virtual Screening and Docking

The virtual screening stage combines machine learning and molecular docking.

Stage 1: QSAR prediction

A Random Forest model is trained using Morgan fingerprints and pIC50 values. In this stage, the model uses:

400 estimators

Random state: 7

An 80:20 train/test split

The held-out portion of the dataset is used as the screening library. The compounds are ranked according to predicted pIC50.

The six highest-ranked compounds are selected for further evaluation.

Stage 2: Molecular docking

The selected compounds are converted into PDBQT ligand files using Open Babel and docked against the prepared EGFR receptor using Smina.

The docking function includes checks for ligand-preparation errors, docking failures, and missing docking scores.

The results are combined into a table containing:

ChEMBL compound ID

Predicted pIC50

Docking score (kcal/mol)

Experimental pIC50

A scatter plot compares predicted activity with docking scores.

This two-stage approach uses QSAR prediction to prioritize compounds before the more computationally demanding docking step.

7. Molecular Profiling and Hypothetical Optimization

The final stage evaluates molecular quality using several RDKit tools.

The profiling function calculates:

Molecular weight (MolWt)

Quantitative Estimate of Drug-likeness (QED)

Synthetic Accessibility (SA) score

Brenk structural alerts

The Brenk filter is used to identify potentially undesirable structural features.

A molecule containing a nitro-group alert is then compared with a hypothetical modified structure in which the nitro-containing substituent is replaced with chlorine.

The original and modified molecules are compared using:

QED

SA score

Molecular weight

Brenk alerts

RDKit is also used to visualize the two structures side by side.

This is a computational example of structural modification and molecular profiling. It does not demonstrate experimentally improved potency, safety, or drug-likeness.
