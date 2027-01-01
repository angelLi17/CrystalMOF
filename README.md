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
- **CO2 preference** is the difference between the two adsorption energies:

  CO2 preference = E_CO2 − E_H2O (eV)

  Negative means the MOF binds CO2 more strongly than water (favors CO2), positive means it favors water. This is the main measure, because it is what was calculated and the uncertainties (about 0.1 eV) are in the same units.
- **Preference ratio** restates the same number as how many times more the MOF favors CO2 than water at very low pressure, at 298 K:

  Preference ratio = exp(−(E_CO2 − E_H2O) / kT), with kT = 0.0257 eV

  Above 1 favors CO2, below 1 favors water. It is easier to read but less reliable: because it grows exponentially, every 0.1 eV in the CO2 preference changes it by a factor of about 50, and it leaves out temperature effects such as entropy. It ranks MOFs the same way as the CO2 preference.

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

**Reference sources**
- **Al-TCPB(OH) and Al-TCPB(NH2):** Gładysiak et al., *JACS Au* 2024, 4, 4527, DOI [10.1021/jacsau.4c00923](https://doi.org/10.1021/jacsau.4c00923). Table 4 of the paper gives DFT binding energies in kJ/mol at three sites (pores I–III) in each MOF. The reference used here is the strongest site for each gas, converted to eV:

  | MOF | CO2 (kJ/mol) | CO2 site | H2O (kJ/mol) | H2O site |
  | :--- | ---: | :---: | ---: | :---: |
  | Al-TCPB(OH) | −47.66 | pore I | −56.82 | pore III |
  | Al-TCPB(NH2) | −41.85 | pore I | −40.18 | pore I |

  **DFT method** (from the paper's Supporting Information): CP2K, PBE functional with Grimme's DFT-D3 dispersion correction, Goedecker-Teter-Hutter pseudopotentials, double-zeta basis sets with polarization functions and a 400 eV plane-wave cutoff. The full periodic MOF was relaxed with BFGS, and the gas sites were then found in the relaxed framework.
- **CALF-20-Cl:** measured heat of adsorption, not DFT.

**Validation analysis**

| MOF | CO2 error (eV) | H2O error (eV) | Reference CO2 preference (eV) | This work CO2 preference (eV) | Reference ratio | This work ratio |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Al-TCPB(OH) | 0.207 | 0.209 | 0.095 | 0.093 | 0.025 | 0.027 |
| Al-TCPB(NH2) | 0.083 | 0.146 | -0.018 | -0.081 | 2.0 | 24 |
| CALF-20-Cl | 0.033 | 0.073 | 0.104 | 0.065 | 0.017 | 0.081 |

Error = this work minus reference.

- UMA binds both gases more weakly than the reference in all 3 MOFs. The average error is 0.125 eV.
- Within each MOF the CO2 and H2O errors point the same way, so they mostly cancel in the preference. The average error in the CO2 preference is 0.035 eV (a factor of about 4 in the preference ratio).
- UMA picks the right favored gas in all 3 MOFs: water for Al-TCPB(OH) and CALF-20-Cl, CO2 for Al-TCPB(NH2).
- Al-TCPB(OH) has the largest energy errors (about 0.21 eV) but an almost exact CO2 preference (0.093 vs 0.095 eV).
- Al-TCPB(NH2) has the largest CO2 preference error, 0.063 eV toward CO2. In the ratio, UMA overstates its preference for CO2 about 12 times.
- So UMA is more reliable for comparing CO2 preference between MOFs than for absolute adsorption energies. That is the comparison the candidate screen depends on.

##### Candidates (5 MOFs)
Co-Hbic-dia is a real MOF published in 2020 (DOI 10.1039/D0CE00979B). The other four are computer-made variants with one change each. All were relaxed with MACE, then again with UMA before screening. No published CO2 or H2O adsorption energies were found for Co-Hbic-dia. These novel MOF structures are variants and experimented upon with the hopes of improving MOFs for DAC.

| MOF | Change | Atoms | Volume vs X-ray | Pore opening (Å) | Estimated CO2 (eV) | Estimated H2O (eV) | Estimated preference ratio* | This work CO2 (eV) | This work H2O (eV) | This work CO2 preference (eV) | This work preference ratio |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Co-Hbic | None (baseline) | 140 | -7% | 3.0 | -0.44 | -0.30 | 120 | -0.372 | -0.235 | -0.137 | 210 |
| Co-Hbic-NH2 | H → NH2 | 156 | -3% | 2.9 | -0.44 | -0.24 | 379 | -0.378 | -0.270 | -0.108 | 67 |
| Co-Hbic-F | H → F | 140 | -10% | 2.3 | -0.44 | -0.33 | 43 | -0.427 | -0.291 | -0.135 | 194 |
| Co-Hbic-CH3 | H → CH3 | 164 | -5% | 1.7 | -0.45 | -0.35 | 19 | -0.369 | -0.313 | -0.056 | 9.0 |
| Zn-Hbic | Co → Zn | 140 | -10% | 2.4 | -0.40 | -0.41 | 1 | -0.302 | -0.295 | -0.008 | 1.4 |

*How many times more the MOF favors CO2 over water at very low pressure. The estimated energies and ratios are from a simpler force-field simulation at 298 K, not UMA. The estimated ratio was not computed with the formula in Conventions, so compare its ranking, not its exact values, with this work's.

**Note on Co-Hbic-F:** in every candidate, each metal is bonded to 2 N and 2 O at about 2.0 Å, with a fifth O farther away (2.24 Å in the baseline, 2.27–2.29 Å in the NH2 and CH3 variants). In Co-Hbic-F the relaxation pulled that O in to 2.16 Å, close enough to count as a fifth bond. Its metal site therefore differs from the baseline in shape as well as in the fluorine, and either could cause its stronger CO2 binding.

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

### Running it
All results were produced in Google Colab on a **T4 GPU**. The notebook has an "Open in Colab" badge at the top.

**Environment used**
- Python 3.13, `fairchem-core` 2.27.0, `ase` 3.30.0, `torch` 2.13.0 (installed by `fairchem-core`)
- UMA model `uma-s-1p2p1` with the `odac` task, loaded with `inference_settings="single_point"` on `cuda`

**Steps**
1. **GPU:** Runtime → Change runtime type → T4 GPU. The quick-test cell stops with an error if no GPU is found.
2. **Install:** run the `pip install fairchem-core matplotlib pandas ase` cell.
3. **Hugging Face login:** UMA is a gated model. Request access to it on Hugging Face, make an access token, then run the login cell (`hf auth login`) and paste the token.
4. **Load the model:** run the cell that creates `FAIRChemCalculator(predictor, task_name="odac")`.
5. **Upload the MOFs:** put the `.cif` files from this repo's `mofs/` folder in `/content/mofs` (the `MOF_FOLDER` setting).
6. **Run the experiment cells** under "Core Experiment Setup and Run", in order:
   - shared tools and settings (`N_TRIALS = 20`, `MIN_DIST = 2.0`, `FMAX = 0.05`);
   - the file check, which flags files with several structures, half-present atoms or overlapping atoms;
   - the quick test on CALF-20-Cl (2 placements per gas, about 1 minute);
   - the Google Drive cell, which saves everything to `MyDrive/CrystalMOF_results` so a Colab disconnect doesn't lose work;
   - `main()`, then `analyze()` for the summary table and the CO2-vs-H2O plot.

The cells above "Core Experiment Setup and Run" are practice exercises from the fairchem tutorial. They are not needed for the screen, apart from installing, logging in and loading the model.

**Run time:** the full screen (8 MOFs × 2 gases × 20 placements) took about 110 minutes on the T4. Each MOF and gas took 2–12 minutes, with the 280–296-atom Al-TCPB MOFs the slowest.

**Resuming:** `main()` saves each row to `screen_results.csv` as soon as it finishes and skips rows already there. After a disconnect, rerun the setup cells and `main()`, and it continues where it stopped. Relaxed empty MOFs in `relaxed_mofs/` are also reused.

**Outputs** (copied into `results/` in this repo; the full run folder is on [Google Drive](https://drive.google.com/drive/u/0/folders/1Dq505NH1hnwwoRxdflVHhwIAJh5-BM9c))
- `screen_results.csv`: one row per MOF and gas
- `relaxed_mofs/`: empty MOFs after the UMA relaxation
- `best_structures/`: the lowest-energy placement for each MOF and gas
- the CO2-vs-H2O scatter plot (`results/download.png`)

### Limits
- The MOF is held rigid during screening.
- Differences under about 0.1 eV, including in the CO2 preference, are too small to be sure of. In the preference ratio, that is a factor of about 50.
- The four variants have not been shown to be possible to make.
- UMA underestimated binding in all 3 validation MOFs. MACE shrank the cells by 3 to 10%, which may affect the energies.
- Only one gas molecule is placed per cell, so the results describe very low loading, not a MOF filling up with gas.
- CO2 and water are never placed together, so the screen does not show them competing for the same site. In humid air, water could block sites that CO2 would use.
- Adsorption energies are at 0 K with no temperature effects. The preference ratio leaves out entropy, so it is a rough estimate of how the MOF behaves at room temperature.
- In Co-Hbic-F each Co gained a fifth bond (an O at 2.16 Å) during relaxation, so its results cannot be credited to the fluorine alone.
- The candidate structures were relaxed with MACE but screened with UMA, two different models. UMA relaxes the atoms again, but the cell size still comes from MACE.
