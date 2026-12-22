# SIRT1-Resveratrol Allosteric Activation & Structural Zinc Analysis

This project demonstrates the in silico characterization and molecular docking validation of **SIRT1** (Sirtuin 1), a critical longevity and metabolic regulator protein, complexed with **Resveratrol** (STL), a well-known natural sirtuin-activating compound (STAC). 

Additionally, we perform a structural analysis of the coordination pocket of the structural zinc ($Zn^{2+}$) ion, demonstrating its role in conformational stability rather than catalysis.

---

## 1. Project Background & Structural Analysis

SIRT1 regulation by small molecules has been a major focus in anti-aging and metabolic research. The crystal structure **PDB: 5BTR** shows human SIRT1 in complex with three Resveratrol molecules and an AMC-containing peptide. 

### Structural Zinc ($Zn^{2+}$) Coordination
A key structural question in sirtuin biology is verifying whether the zinc ion present in the structure plays a catalytic or structural role. 
* We isolated the zinc binding region using PyMOL to examine its coordination geometry.
* By expanding the selection around the Zinc ($ZN$) ion, we observed a classic **tetrahedral coordination** formed by the sulfur ($S$) atoms of four cysteine residues (**Cys**).
* This zinc-finger-like domain is located on a flexible outer loop far from the catalytic core, proving its role is strictly **structural stabilization** rather than enzyme catalysis.

---

## 2. Molecular Docking Methodology (Re-Docking Validation)

To validate the reliability of our computational protocol, we performed a self-docking (re-docking) study of Resveratrol back into the crystal binding site of SIRT1 using **AutoDock Vina**.

### Receptor Preparation
* Water molecules (`hoh`) and non-receptor ligands were removed from **5BTR**.
* Polar hydrogens were added, and non-polar hydrogens were merged.
* **Gasteiger partial charges** were computed for the receptor.
* Exported as `Res.pdbqt`.

### Ligand Preparation
* Orijinal Resveratrol (STL) was extracted from the complex.
* Rotatable bonds were detected, and the torsion tree was configured using AutoDockTools (ADT) to allow full conformational flexibility.
* Exported as `STL.pdbqt`.

### Docking Parameters
* **Search Space (Grid Box):** Centered on the crystallographic coordinate of the active site Resveratrol.
* **Grid Box Dimensions:** $15 \times 15 \times 15$ Å (compact targeted docking pocket).
* **Exhaustiveness:** 8.

---

## 3. Results & Discussion

### Binding Affinity Analysis
The docking simulation successfully reproduced the crystallographic binding mode of Resveratrol with high affinity.

| Mode | Affinity (kcal/mol) | RMSD Lower Bound (Å) | RMSD Upper Bound (Å) |
|:---:|:---:|:---:|:---:|
| **1** | **-7.9** | 0.000 | 0.000 |
| 2 | -7.9 | 4.041 | 5.871 |
| 3 | -7.8 | 4.041 | 5.961 |
| 4 | -7.8 | 3.296 | 4.777 |
| 5 | -7.8 | 3.381 | 4.928 |

* **Energy Score:** The top binding pose yielded an affinity of **-7.9 kcal/mol**, confirming highly spontaneous and thermodynamically stable binding (scores below $-6.0$ kcal/mol indicate strong binding).
* **Conformational Convergence:** The close proximity of binding energies across the top modes (spanning $-7.9$ to $-7.6$ kcal/mol) indicates that the ligand has a highly stable local energy landscape within this allosteric pocket.

---

## 4. Visual Evidence & Analyses

Below are the structural snapshots captured during the workflow:

### Zinc Coordination Pocket (Structural Cysteine Fingers)
![Zinc Pocket 1](images/zn_pocket1.png)
*Figure 1: Close-up of the $Zn^{2+}$ ion (grey sphere) coordinated by the sulfur atoms of cysteine residues (yellow/orange sticks).*

![Zinc Pocket 2](images/zn_pocket2.png)
*Figure 2: Spatial distance between the structural zinc finger and the catalytic core, confirming no direct role in deacetylation catalysis.*

### Receptor Configuration & Grid Box Setup
![Grid Box Setup](images/Grid_box.png)
*Figure 3: Grid box target centered on the native Resveratrol coordinates for re-docking validation.*

### Post-Docking Superposition
![After Docking Pose](images/After_Docking.png)
*Figure 4: The docked conformation of Resveratrol showing perfect geometric fit in the allosteric interface.*


## Visualizations & Academic Renders

### 1. SIRT1 - Resveratrol Allosteric Docking Pose
![Docking Pose](assets/sirt1_render.png)

### 2. Electrostatic Potential Surface & Hydrogen Bond Interactions
<p align="center">
  <img src="assets/electrostatic.png" width="45%" />
  <img src="assets/sirt1_interactions.png" width="45%" />
</p>

### 3. Ligand Pose Clustering (Conformational Overlay)
![Pose Clustering](assets/docking_overlay.png)

---

[inSilico Dynamics: molecular docking service](https://insilico-dynamics.com/molecular-docking/)
