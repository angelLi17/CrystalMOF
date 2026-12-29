### 12/27/2026
results of control run and comparing test run of relaxation with bfgs and UMA (uma-s-1p2p1, odac) on WOBHEB with H2O. reference uses fairchem's results and follows their tutorial page.

**WOBHEB (defective) + H2O, flexible, BFGS**

| | Observed (eV) | Tutorial, UMA (eV) |
| :--- | ---: | ---: |
| E_ads | -0.533 | -0.541 |
| E_int | -0.853 | -0.855 |
| E_deform | 0.320 | 0.314 |

DFT reference for E_ads: -0.699 eV

Framework returned to original shape: True

**OPAGIX (Mg-MOF-74) + CO2, rigid, single point**

| | Observed (eV) | Tutorial, UMA (eV) |
| :--- | ---: | ---: |
| E_ads | -0.482 | -0.482 |

Earlier studies: about -0.40 eV

### 12/28/2026
**Quick test: CALF-20-Cl with UMA**

First run of the full screening workflow on a validation MOF. This was a check to validate the code so it was run on one of the 8 mof files we are testing on, and CALF-20-Cl was chosen for being the lightest structure.

- **Model:** UMA (`uma-s-1p2p1`, `odac` task)
- **Structure:** 44 atoms, relaxed with UMA, then held rigid
- **Placements:** 2 per gas (the full run uses 20)

| Gas | This work (eV) | Measured heat (eV) | Difference (eV) | Converged | Closest contact | Minutes |
| :--- | ---: | ---: | ---: | :---: | :--- | ---: |
| CO2 | -0.463 | -0.497 | +0.034 | 2/2 | O-H, 2.35 Å | 0.2 |
| H2O | -0.519 | -0.601 | +0.082 | 2/2 | H-O, 2.01 Å | 0.3 |

**Observations**
- Both gases bind (negative energies), and all relaxations converged.
- UMA binds both gases slightly more weakly than measured, but both differences are under 0.1 eV.
- Water binds more strongly than CO2, which matches the measured order.
- Measured heats include temperature effects, so an exact match is not expected.

**Next step:** run all 8 MOFs with 20 placements per gas.

### 12/28 Validation (3 mofs)
| MOF | Reference type | Reference CO2 (eV) | Reference H2O (eV) | Observed CO2 (eV) | Observed H2O (eV) |
| :--- | :--- | ---: | ---: | ---: | ---: |
| Al-TCPB(OH) | DFT | -0.494 | -0.589 | -0.287 | -0.380 |
| Al-TCPB(NH2) | DFT | -0.434 | -0.416 | -0.351 | -0.270 |
| CALF-20-Cl | Experimental heat | -0.497 | -0.601 | -0.464 | -0.528 |

### 12/28 Results (5 mofs + variations)
| MOF | CO2 (eV) | H2O (eV) | Preference, CO2 - H2O (eV) |
| :--- | ---: | ---: | ---: |
| Co-Hbic (baseline) | -0.372 | -0.235 | -0.137 |
| Co-Hbic-F | -0.427 | -0.291 | -0.135 |
| Co-Hbic-NH2 | -0.378 | -0.270 | -0.108 |
| Co-Hbic-CH3 | -0.369 | -0.313 | -0.056 |
| Zn-Hbic | -0.302 | -0.295 | -0.008 |

More negative preference = favors CO2 over water.

- No variant improved on Co-Hbic's preference for CO2 over water.
- Co-Hbic-F bound CO2 most strongly and matched the baseline's preference.
- Replacing Co with Zn removed almost all of the preference.
- UMA underestimated binding in all 3 validation MOFs (average error 0.125 eV), but its error in preference was smaller (0.035 eV).
- Apart from Zn-Hbic, differences in preference from the baseline are under 0.1 eV, so that ranking is uncertain.
