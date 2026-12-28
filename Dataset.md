# Dataset Creation

These notes cover the files in `mofs/`. The two control MOFs (OPAGIX and WOBHEB) come straight from the fairchem tutorial and are not covered.

## Summary

| File | Atoms | Where it came from | What was changed | Why |
| :--- | ---: | :--- | :--- | :--- |
| `Al-TCPB-OH.cif` | 280 | Computer model from the paper | Removed 1 CO2 molecule | The file needed to hold one empty MOF |
| `Al-TCPB-NH2.cif` | 296 | Computer model from the paper | Removed 1 CO2 molecule | Same |
| `CALF-20-Cl.cif` | 44 | X-ray measurement | Kept 1 of 2 overlapping linker positions | The file listed both, so atoms overlapped |
| `Co-Hbic_relaxed.cif` | 140 | X-ray measurement | Relaxed atoms and cell | To be a fair baseline for the variants |
| `Co-Hbic-NH2_relaxed.cif` | 156 | Built from Co-Hbic | 8 H replaced by NH2, then relaxed | New candidate |
| `Co-Hbic-F_relaxed.cif` | 140 | Built from Co-Hbic | 8 H replaced by F, then relaxed | New candidate |
| `Co-Hbic-CH3_relaxed.cif` | 164 | Built from Co-Hbic | 8 H replaced by CH3, then relaxed | New candidate |
| `Zn-Hbic_relaxed.cif` | 140 | Built from Co-Hbic | 4 Co replaced by Zn, then relaxed | New candidate |

- **Validation files (first 3):** cleaned only. The atoms that remain were not moved relative to each other.
- **Candidate files (last 5):** atoms and cell were both relaxed, so they differ from the X-ray structure.
- **Tool used:** MACE-MP-0b3 (medium) with D3 dispersion, a different machine-learned model from UMA. It compared energies for the validation files and did the relaxing for the candidates.

## Validation MOFs

### Al-TCPB-OH and Al-TCPB-NH2

**Source:** supporting files `au4c00923_si_003.cif` (OH) and `au4c00923_si_004.cif` (NH2), *JACS Au* 2024, 4, 4527, DOI [10.1021/jacsau.4c00923](https://doi.org/10.1021/jacsau.4c00923).

**Problem**
- Each file held 7 structures: 1 empty MOF, 3 with CO2 and 3 with water.
- ASE's `read()` loads only the last one, which contains water. The "empty MOF" energy would have been wrong.
- The empty structure was not usable as it was. Some atoms were only 0.86 Å apart, and the forces were very large (about 27 to 31 eV/Å).

**Change**
1. Removed the gas molecule from each of the 6 gas-loaded structures.
2. Compared the energies of the 6 empty frameworks with MACE.
3. Kept the lowest: the 3rd CO2 structure for OH and the 2nd CO2 structure for NH2.
4. Saved it as a single structure.

**Checks**
- Only the 3 CO2 atoms were removed. All other atoms match the source file.
- The formula is exactly twice the authors' empty MOF, as expected for a cell twice as long.
- Every Al has 6 neighbors, and the framework is one connected piece.

**Keep in mind:** the framework still has the shape it took around CO2. The UMA relaxation in the notebook lets it settle without the gas.

### CALF-20-Cl

**Source:** CCDC 2579531, the empty (activated) MOF measured by X-ray powder diffraction at 298 K.

**Problem**
- The oxalate linker sits in one of two positions, each present half the time.
- The file listed both, giving 56 atoms with some only 0.3 Å apart. No real unit cell contains both at once.

**Change**
- Kept position A (C3, O1, O2) and removed position B (C3B, O1B, O2B).
- Wrote out the full unit cell without symmetry shortcuts.

**Why position A:** I relaxed both with MACE and A was lower by 0.01 eV. That is nearly a tie, so B would also have been reasonable.

**Checks**
- The formula is correct: 4 × C3HClN3O2Zn = 44 atoms.
- Every Zn has 5 neighbors, and the shortest distance is a normal 1.08 Å.
- The saved file uses the X-ray positions, not the relaxed ones.

## Candidate MOFs

### Starting structure

All five come from **Co-Hbic-dia**, a real MOF published in 2020 (DOI [10.1039/D0CE00979B](https://doi.org/10.1039/D0CE00979B), CCDC 2014293). The copy used came from the CoRE MOF database, which had already removed the solvent.

### What was swapped

Each variant has one type of change, so a difference in adsorption energy can be linked to that change.

| Variant | Swap | Number per cell | Formula per cell |
| :--- | :--- | ---: | :--- |
| Co-Hbic | None (baseline) | 0 | C64H40Co4N16O16 |
| Co-Hbic-NH2 | H → NH2 | 8 | C64H48Co4N24O16 |
| Co-Hbic-F | H → F | 8 | C64H32Co4F8N16O16 |
| Co-Hbic-CH3 | H → CH3 | 8 | C72H56Co4N16O16 |
| Zn-Hbic | Co → Zn | 4 | C64H40N16O16Zn4 |

The H that was replaced is on the ring carbon between the two nitrogens, once on each of the 8 linkers.

### Why they were relaxed

- New atoms were placed at typical bond lengths, which is only a guess. Relaxing moves them to realistic positions.
- Without it, leftover strain could be mistaken for a change in adsorption energy.
- A new group can also change the size of the cell. UMA's `odac` task does not provide stress by default, so the notebook relaxes atoms only. MACE was used to relax the cell too.
- Co-Hbic had no swap but was relaxed the same way, so the comparison is fair.

### Effect of relaxing

| MOF | Cell before (Å) | Cell after (Å) | Volume change |
| :--- | :--- | :--- | ---: |
| Co-Hbic | 8.77 × 14.81 × 14.82 | 8.75 × 14.30 × 14.30 | -7.0% |
| Co-Hbic-NH2 | same | 9.08 × 14.36 × 14.26 | -3.4% |
| Co-Hbic-F | same | 8.55 × 14.33 × 14.14 | -10.0% |
| Co-Hbic-CH3 | same | 8.99 × 14.21 × 14.28 | -5.2% |
| Zn-Hbic | same | 9.55 × 13.43 × 13.52 | -9.9% |

In Co-Hbic-F, each Co also gained a fifth neighbor, an O at 2.16 Å. Its results may reflect that as well as the fluorine.

## What still happens in the notebook

`relaxed_mof` relaxes all 8 again with UMA before any gas is added. It moves atoms only and keeps the cell fixed. UMA energies should be compared with structures that UMA itself has settled.

## Limits

- The four variants are computer models. They have not been shown to be possible to make, and I did not search the literature for whether someone already has.
- MACE may shrink the cells too much. The baseline shrank 7% from its X-ray size, and smaller pores can change adsorption energies.
- CALF-20-Cl uses one of two nearly equal linker positions.
- The Al-TCPB files are the authors' computer models, not measured crystals.
