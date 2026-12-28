### 12/27/2026
results of control run and comparing test run of relaxation with bfgs and UMA (uma-s-1p2p1, odac) on WOBHEB with H2O. reference uses fairchem's results and follows their tutorial page.

**WOBHEB (defective) + H2O, flexible, BFGS**

| | Observed (eV) | Reference (eV) |
| :--- | ---: | ---: |
| E_ads | -0.533 | -0.542 |
| E_int | -0.853 | -0.830 |
| E_deform | 0.320 | 0.287 |
Framework returned to original shape: True

**OPAGIX (Mg-MOF-74) + CO2, rigid, single point**

| | Observed (eV) | Reference (eV) |
| :--- | ---: | ---: |
| E_ads | -0.482 | -0.473 |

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
