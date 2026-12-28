# CrystalMOF

predicting absorption energies of different molecular organic frameworks for direct air capture
### Notes
- MOFs are a crystalline structure of metal nodes and varying organic links used to capture CO2 and not water from the air
- we analyze which structure performs best by analyzing adsorption energies of mof capturing co2 vs h2o to find structure that attracts co2 more than h2o
- absorption energies = energy released from being held within the MOF, aka energy in MOF state minus energy in their respective separate states
- Mg-MOF-74: commonly researched mof structure made of magnesium, carboxylated and oxidized benzene ring. studies report -0.4 eV absorption energy [CSD Cambridge Structural Database code OPAGIX]
- standard quantum prediction technique, density functional theory (DFT), inspired the machine learned interatomic potential (MLIP) neural networks trained on the datapoints of dft. meta's UMA model is one trained on the open DAC datasets
- ASE: atomic simulation environment for Atoms objects, containing numpy array positions, elements, and repeating crystalline structure
UMA neural network predicts its energy. when creating a calculator, use fairchem's FAIRChemCalculator with a task_name setting that covers options like MOFs, inorganic, catalyst, molecular crystals, isolated molecules.
- relaxing a MOF: finding the shape with lowest energy. uses the bfgs library to arrive at the optimal position, descending using the gradient and the curvature (quasi-Newton's method) inferred from the two gradients (synonymous to first and second derivative)

### 12/27/2026
results of trial run and comparing test run of relaxation with bfgs on Mg-MOF-74 to fairchem tutorial:

E_ads    = -0.533 eV   (tutorial: -0.542)
E_int    = -0.853 eV   (tutorial: -0.830)
E_deform = 0.320 eV   (tutorial: +0.287)
E_int + E_deform = -0.533 eV  (should equal E_ads)
framework returned to original shape: True


	
inspired by FAIR Chemistry lab's research, reproducing and experimenting on top of their documentation https://facebookresearch.github.io/fairchem/adsorption-energy/
