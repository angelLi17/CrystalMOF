# CrystalMOF


predicting adsorption energies of different metal-organic frameworks (MOFs) for direct air capture (DAC) of carbon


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

| MOF | Gas | Method | Reference (eV) | Observed (eV) |
| :--- | :---: | :---: | ---: | ---: |
| WOBHEB (defective) | H2O | Flexible, BFGS | -0.542 | -0.533 |
| OPAGIX (Mg-MOF-74) | CO2 | Rigid, single point | -0.473 | -0.482 |

##### Validation (3 MOFs)
Published in 2024 or later, so not in UMA's MOF training data, which was built from a 2019 database. These MOFs were chosen because there were studies that provided a reference H2O and CO2 adsorption energy, and so these MOFs are used to validate the UMA model.

| MOF | Reference type | Reference CO2 (eV) | Reference H2O (eV) | Observed CO2 (eV) | Observed H2O (eV) |
| :--- | :--- | ---: | ---: | ---: | ---: |
| Al-TCPB(OH) | DFT | -0.494 | -0.589 | -0.287 | -0.380 |
| Al-TCPB(NH2) | DFT | -0.434 | -0.416 | -0.351 | -0.270 |
| CALF-20-Cl | Experimental heat | -0.497 | -0.601 | -0.464 | -0.528 |

Experimental heats include temperature effects, so CALF-20-Cl should match less closely.

##### Candidates (5 MOFs)
Co-Hbic-dia is a real MOF published in 2020 (DOI 10.1039/D0CE00979B). The other four are computer-made variants with one change each. All were relaxed with MACE, then again with UMA before screening. No published CO2 or H2O adsorption energies were found for Co-Hbic-dia. These novel MOF structures are variants and experimented upon with the hopes of improving MOFs for DAC.

| MOF | Change | Atoms | Volume vs X-ray | Pore opening (Å) | Estimated CO2 (eV) | Estimated H2O (eV) | Estimated CO2 preference* | This work CO2 (eV) | This work H2O (eV) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Co-Hbic | None (baseline) | 140 | -7% | 3.0 | -0.44 | -0.30 | 120 | -0.372 | -0.235 |
| Co-Hbic-NH2 | H → NH2 | 156 | -3% | 2.9 | -0.44 | -0.24 | 379 | -0.378 | -0.270 |
| Co-Hbic-F | H → F | 140 | -10% | 2.3 | -0.44 | -0.33 | 43 | -0.427 | -0.291 |
| Co-Hbic-CH3 | H → CH3 | 164 | -5% | 1.7 | -0.45 | -0.35 | 19 | -0.369 | -0.313 |
| Zn-Hbic | Co → Zn | 140 | -10% | 2.4 | -0.40 | -0.41 | 1 | -0.302 | -0.295 |

*How strongly the MOF favors CO2 over water at very low pressure. The estimates are heats of adsorption at 298 K from a simpler force-field simulation, not UMA.

### Methods
All calculations use UMA (`uma-s-1p2p1`, `odac` task) through fairchem's `FAIRChemCalculator`, with BFGS from ASE for every relaxation. The code is in `mof.ipynb`.

**Adsorption energy**

E_ads = E(MOF + gas) − E(MOF) − E(gas)

Each term is the energy of a relaxed structure. A negative E_ads means the gas is held by the MOF.

**Screening (validation and candidate MOFs)**
1. **Relax the empty MOF.** Atoms move, the cell stays fixed (fmax 0.05 eV/Å, up to 1000 steps). The relaxed copy is saved in `results/relaxed_mofs/` and reused. Its energy is E(MOF).
2. **Relax the gas alone.** One CO2 or H2O molecule is relaxed by itself (fmax 0.05 eV/Å, up to 300 steps). Its energy is E(gas).
3. **Place the gas at random, 20 times.** Each placement has a random orientation and a random spot in the cell, at least 2.0 Å from every MOF atom (2.0 Å because these pores are narrow). The random seed is 0, so the placements can be repeated.
4. **Relax each placement with the MOF frozen.** Only the gas atoms move (fmax 0.05 eV/Å, up to 300 steps).
5. **Keep the lowest.** E(MOF + gas) is the lowest energy of the 20 placements. That structure is saved in `results/best_structures/` so the binding site can be inspected.

Each row of `results/screen_results.csv` also records how many of the 20 relaxations converged, the gap between the best and worst placement (`trial_spread_eV`), and the closest gas–framework contact.

**Controls**
- **WOBHEB + H2O (flexible):** the MOF is allowed to move. E_ads is split into E_int (gas–framework interaction) and E_deform (energy to bend the framework), following the fairchem tutorial.
- **OPAGIX + CO2 (rigid):** single-point energies of the tutorial's structures, with no relaxation.

### Limits
- The MOF is held rigid during screening.
- Differences under about 0.1 eV are too small to be sure of.
- The four variants have not been shown to be possible to make.
- UMA underestimated binding in all 3 validation MOFs. MACE shrank the cells by 3 to 10%, which may affect the energies.
