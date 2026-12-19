# CrystalMOF

predicting absorption energies of different molecular organic frameworks for direct air capture
MOFs are a crystalline structure of metal nodes and varying organic links used to capture CO2 and not water from the air

absorption energies = energy released from being held within the MOF, aka energy in MOF state minus energy in their respective separate states

Mg-MOF-74: commonly researched mof structure made of magnesium, carboxylated and oxidized benzene ring. studies report -0.4 eV absorption energy [CSD Cambridge Structural Database code OPAGIX]

standard quantum prediction technique, density functional theory, versus machine learning interatomic potential (MLIP) neural networks trained on the datapoints of dft. meta's UMA model is one trained on the open DAC datasets

	
inspired by FAIR Chemistry lab's research, reproducing and experimenting on top of their documentation https://facebookresearch.github.io/fairchem/adsorption-energy/
