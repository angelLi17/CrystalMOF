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
Co-Hbic-dia is a real MOF published in 2020 (DOI 10.1039/D0CE00979B). The other four are computer-made variants with one change each. All were relaxed with MACE, then again with UMA before screening. No published CO2 or H2O adsorption energies were found for Co-Hbic-dia, so we run UMA on all 5 including Co-Hbic-dia so we have a baseline to compare the variations to.

| MOF | Change | Atoms | Volume vs X-ray | Pore opening (Å) | Estimated CO2 (eV) | Estimated H2O (eV) | Estimated CO2 preference* | This work CO2 (eV) | This work H2O (eV) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Co-Hbic | None (baseline) | 140 | -7% | 3.0 | -0.44 | -0.30 | 120 | -0.387 | -0.278 |
| Co-Hbic-NH2 | H → NH2 | 156 | -3% | 2.9 | -0.44 | -0.24 | 379 | -0.378 | -0.286 |
| Co-Hbic-F | H → F | 140 | -10% | 2.3 | -0.44 | -0.33 | 43 | -0.428 | -0.322 |
| Co-Hbic-CH3 | H → CH3 | 164 | -5% | 1.7 | -0.45 | -0.35 | 19 | -0.369 | -0.313 |
| Zn-Hbic | Co → Zn | 140 | -10% | 2.4 | -0.40 | -0.41 | 1 | -0.302 | -0.295 |

*How strongly the MOF favors CO2 over water at very low pressure. The estimates are heats of adsorption at 298 K from a simpler force-field simulation, not UMA.

### Results

![Graph of h2o and co2 absorption energies for the 8 mofs](results/mofs_graph_rerun.png)

##### UMA Validation: Accuracy of UMA

| MOF | CO2 error (eV) | H2O error (eV) | Preference, UMA (eV) | Preference, reference (eV) |
| :--- | ---: | ---: | ---: | ---: |
| Al-TCPB(OH) | +0.207 | +0.209 | +0.093 | +0.095 |
| Al-TCPB(NH2) | +0.083 | +0.146 | -0.081 | -0.018 |
| CALF-20-Cl | +0.033 | +0.073 | +0.065 | +0.104 |

Error = UMA minus reference. Positive means UMA bound the gas too weakly. Preference = CO2 minus H2O. Negative means the MOF favors CO2.

- UMA identified the preferred gas correctly in all 3 MOFs.
- It underestimated binding every time, by 0.125 eV on average (0.108 for CO2 and 0.143 for H2O).
- Its error in preference was smaller, 0.035 eV on average, because the CO2 and H2O errors partly cancel.
- Water was underestimated more than CO2, so UMA makes MOFs look slightly better at choosing CO2 than they are.

UMA is therefore more useful here for comparing similar MOFs than for predicting exact energies.

##### MOF Improvement for DAC: Co-Hbic Variants Performance

| MOF | Preference (eV) | CO2 binding vs baseline | H2O binding vs baseline |
| :--- | ---: | :--- | :--- |
| Co-Hbic (baseline) | -0.109 | - | - |
| Co-Hbic-F | -0.106 | 0.041 eV stronger | 0.044 eV stronger |
| Co-Hbic-NH2 | -0.092 | 0.009 eV weaker | 0.008 eV stronger |
| Co-Hbic-CH3 | -0.056 | 0.018 eV weaker | 0.035 eV stronger |
| Zn-Hbic | -0.008 | 0.085 eV weaker | 0.017 eV stronger |

- **F:** strengthened both gases about equally, so the preference did not change. In the first-run structure, CO2 was not especially close to F (3.14 Å), but the framework fit more tightly around it. The narrower pore may matter more than the fluorine itself.
- **NH2:** had almost no effect. In the first-run structure, water formed a hydrogen bond with the added NH2 group (2.04 Å).
- **CH3:** strengthened water and slightly weakened CO2, which lowered the preference.
- **Zn:** weakened CO2 the most and removed nearly all of the preference.

### Conclusion
None of the four changes made Co-Hbic better at choosing CO2 over water. Co-Hbic (-0.109 eV) and Co-Hbic-F (-0.106 eV) were effectively tied for the strongest preference. Co-Hbic-F also bound CO2 the most strongly of the five candidates (-0.428 eV), so fluorine is the most promising change to study further, although it strengthened water binding by the same amount.

The results suggest that strengthening CO2 binding is not enough on its own, because the same change can strengthen water binding too. The metal also matters: replacing Co with Zn removed nearly all of the preference for CO2.

UMA predicted the preferred gas correctly in all three validation MOFs, but it underestimated binding. The differences between Co-Hbic, Co-Hbic-F, Co-Hbic-NH2 and Co-Hbic-CH3 are smaller than UMA's typical error in a single energy, so their order is a prediction to test, not a proven ranking. The next step would be to check Co-Hbic and Co-Hbic-F with DFT.

### Limits
- UMA was validated on only 3 MOFs, and it underestimated binding in all of them.
- Differences under about 0.1 eV are too small to be sure of.
- Co-Hbic, Co-Hbic-F and Co-Hbic-NH2 were tested with 60 placements per gas, and the other MOFs with 20. The lowest energy found is reported, so binding in the others may be slightly underestimated.
- Water energies varied by up to 0.043 eV between runs, so stronger water spots may still exist.
- The MOF is held rigid during screening.
- MACE shrank the cells by 3 to 10%, which may affect the energies.
- Each calculation has one gas molecule at a time. It does not include humidity, or CO2 and water competing for the same spot.
- The four variants are computer models and have not been shown to be possible to make.
- The MOF is held rigid during screening.
- Differences under about 0.1 eV are too small to be sure of.
- The four variants have not been shown to be possible to make.
- UMA underestimated binding in all 3 validation MOFs. MACE shrank the cells by 3 to 10%, which may affect the energies.

### Future Changes
- Test purposeful variations of MOFs that are likely to improve DAC instead of trying isolated changes.
