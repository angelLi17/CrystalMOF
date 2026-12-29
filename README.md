# CrystalMOF


predicting adsorption energies of different molecular organic frameworks for direct air capture (DAC) of carbon


[<img alt="Rotating 3D model of Co-Hbic-NH2" src="assets/Co-Hbic-NH2.gif" width=350px>](https://3Dmol.org/viewer.html?url=https://raw.githubusercontent.com/angelLi17/CrystalMOF/main/mofs/Co-Hbic-NH2_relaxed.cif&type=cif&style=stick;sphere:scale~0.25)
<br>*Rotating 3D model of Co-Hbic-NH2. Click the image to open an interactive 3D model.*

inspired by FAIR Chemistry lab's research, reproducing and experimenting on top of their documentation https://facebookresearch.github.io/fairchem/adsorption-energy/

---

## Documentation

### Research Question
Which small change to a real MOF makes it better at choosing CO2 over water for direct air capture (DAC)? 
--> We calculate 10 MOF structures' CO2 and H2O adsorption energy to analyze the structures' efficacy for direct air capture (DAC) of carbon. As a prior step, we evaluate the accuracy of Meta FairChem's UMA mlip on the results obtained by DFT.

### Conventions
- Energies are in eV. More negative means stronger binding. 1 eV = 96.485 kJ/mol.
- calculated with UMA (`uma-s-1p2p1`, `odac` task).

### Dataset

##### Controls (2 MOFs)
2 well-known MOFs act as a control to validate that our h2o and co2 calculation works (followed parts of the fairchem tutorial) and used the flexible geometry relaxation algorithm with BFGS. Both are MOFs UMA was trained on, so they don't evaluate the model.

| MOF | Gas | Method | Observed (eV) | Tutorial, UMA (eV) | Independent reference (eV) |
| :--- | :---: | :---: | ---: | ---: | ---: |
| WOBHEB (defective) | H2O | Flexible, BFGS | -0.533 | -0.541 | -0.699 (DFT) |
| OPAGIX (Mg-MOF-74) | CO2 | Rigid, single point | -0.482 | -0.482 | about -0.40 (earlier studies) |

Matching the tutorial shows the code is set up correctly. It does not test UMA's accuracy.

##### Validation (3 MOFs)
Published in 2024 or later, so not in UMA's MOF training data, which was built from a 2019 database. These MOFs were chosen because there were studies that provided a reference H2O and CO2 adsorption energy, and so these MOFs are used to validate the UMA model.

| MOF | Reference type | Reference CO2 (eV) | Reference H2O (eV) | Observed CO2 (eV) | Observed H2O (eV) |
| :--- | :--- | ---: | ---: | ---: | ---: |
| Al-TCPB(OH) | DFT | -0.494 | -0.589 | -0.287 | -0.380 |
| Al-TCPB(NH2) | DFT | -0.434 | -0.416 | -0.351 | -0.270 |
| CALF-20-Cl | Experimental heat | -0.497 | -0.601 | -0.464 | -0.528 |

Experimental heats include temperature effects, so CALF-20-Cl should match less closely.

##### Candidates (5 MOFs)
Co-Hbic-dia is a real MOF published in 2020 (DOI 10.1039/D0CE00979B). The other four are computer-made variants with one change each. All were relaxed with MACE, then again with UMA before screening. No published CO2 or H2O adsorption energies were found for Co-Hbic-dia (question: what will it be compared to then the new mof results). These novel MOF structures are variants and experimented upon with the hopes of improving MOFs for DAC.

| MOF | Change | Atoms | Volume vs X-ray | Pore opening (Å) | Estimated CO2 (eV) | Estimated H2O (eV) | Estimated CO2 preference* | This work CO2 (eV) | This work H2O (eV) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Co-Hbic | None (baseline) | 140 | -7% | 3.0 | -0.44 | -0.30 | 120 | -0.372 | -0.235 |
| Co-Hbic-NH2 | H → NH2 | 156 | -3% | 2.9 | -0.44 | -0.24 | 379 | -0.378 | -0.270 |
| Co-Hbic-F | H → F | 140 | -10% | 2.3 | -0.44 | -0.33 | 43 | -0.427 | -0.291 |
| Co-Hbic-CH3 | H → CH3 | 164 | -5% | 1.7 | -0.45 | -0.35 | 19 | -0.369 | -0.313 |
| Zn-Hbic | Co → Zn | 140 | -10% | 2.4 | -0.40 | -0.41 | 1 | -0.302 | -0.295 |

*How strongly the MOF favors CO2 over water at very low pressure. The estimates are heats of adsorption at 298 K from a simpler force-field simulation, not UMA.

### Limits
- The MOF is held rigid during screening.
- Differences under about 0.1 eV are too small to be sure of.
- The four variants have not been shown to be possible to make.
- UMA underestimated binding in all 3 validation MOFs. MACE shrank the cells by 3 to 10%, which may affect the energies.
