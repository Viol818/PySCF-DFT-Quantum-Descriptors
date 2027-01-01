# PySCF-DFT Quantum Descriptors

A Python workflow for automated 3D conformer generation from SMILES strings, Density Functional Theory (DFT) single-point calculations using `PySCF`, Conceptual DFT reactivity descriptor computation, and Frontier Molecular Orbital (FMO) visualization.

## Overview
This pipeline converts SMILES notations into MMFF94-optimized 3D geometries via `RDKit`, executes RKS-DFT calculations (`B3LYP/3-21G`) in `PySCF`, derives global chemical reactivity parameters (HOMO, LUMO, Energy Gap \(\Delta E\), Ionization Potential \(I\), Electron Affinity \(A\), Electronegativity \(\chi\), Chemical Hardness \(\eta\), Softness \(\sigma\), Electrophilicity \(\omega\), Chemical Potential \(\mu\), and Maximum Charge Transfer \(\Delta N_{\max}\)), and generates a 300 DPI FMO energy level diagram.

## Usage
1. Open `PySCF_DFT_Quantum_Descriptors.py` in Google Colab or run it in a local Python environment.
2. Edit the `smiles_data` dictionary in **Section 1** with your target compounds and SMILES strings:
   ```python
   smiles_data = {
       "Compound_A": "CC1CCC2(C)C(=CCC3C4(C)CCC(O)C(C)(C)C4CCC2(C)C3C)C1C",
       "Compound_B": "CCCCCCCCCCCCCCCCCCCCCCCCO",
   }
   ```
3. Run **Section 1** to compute quantum descriptors and export the summary tables.
4. Run **Section 2** to generate the 300 DPI Frontier Molecular Orbital (FMO) energy level diagram.

## Outputs
- `Table5_DFT_From_SMILES_Complete.xlsx` & `.csv`: Full summary table of orbital energies and Conceptual DFT reactivity indices.
- `FMO_Energy_Levels_Diagram.png`: High-resolution (300 DPI) HOMO–LUMO energy gap diagram across the screened compounds.

## Dependencies
- Python (`rdkit`, `pyscf`, `numpy`, `pandas`, `matplotlib`, `openpyxl`)

## License
MIT License.
