# UCT-CPCM

## About

`UCT-CPCM` is an actively maintained database of sigma-profiles for the [COSMO-SAC framework](https://github.com/usnistgov/COSMOSAC), based on molecular geometries optimized using [the conductor-like polarizable continuum model (CPCM)]( https://doi.org/10.1002/jcc.10189), and developed at the [University of Chemistry and Technology, Prague (UCT)](https://www.vscht.cz/?jazyk=en).

The database is rather small and serves as a unified and consistent source of the sigma-profiles used in our various studies. Some of the included sigma-profiles have already been used in: [Antolović *et al.* (2024)](https://doi.org/10.1021/acs.molpharmaceut.4c00342); [Schweiger *et al.* (2025)](https://doi.org/10.1039/d5su00600g); [Klajmon *et al.* (2025)](https://doi.org/10.6084/m9.figshare.30081298.v2); [Jeřábek *et al.* (2026)](https://doi.org/10.1021/acs.jced.6c00173); and [Bouz *et al.* (2026)](https://doi.org/10.1039/d6ra05129d).

Larger sigma-profile databases are available elsewhere, for example:

- [UD database](https://github.com/usnistgov/COSMOSAC/tree/master/profiles/UD) in the COSMO-SAC package;
- [PySCF-Sigmaprofile-COSMO-SAC](https://github.com/Danny-Taehyun-Kim/PySCF-Sigmaprofile-COSMO-SAC);
- [CHAOS database](https://github.com/GondLTD/CHAOS_database).


## Description

A list of all included compounds, their identifiers, and additional notes is available in  [`complist.csv`](./complist.csv).

Each row in `complist.csv` describes one sigma-profile. The columns are:

- `id`: Unique identifier used as the base name of the corresponding
  `.sigma` and `.xyz` files in `/sigma` and `/xyz` folders, respectively.
  The `.xyz` file contains the molecular geometry used to calculate the corresponding sigma-profile.
- `name`: Compound name as commonly used in the literature.
- `alias`: Alternative name or abbreviation commonly used for the compound.
- `cas`: CAS Registry Number, where available.
- `smiles`: SMILES representation of the molecular structure.
- `notes`: Additional information, including deviations from the standard
  preparation or optimization procedure.


## Calculation Procedure

The sigma-profiles were obtained using the following procedure:

1. Generation of an initial 3D structure from a SMILES string using [RDKit](http://www.rdkit.org) with the ETKDGv3 method ([Riniker and Landrum, 2015](https://doi.org/10.1021/acs.jcim.5b00654); [Wang *et al.*, 2020](https://doi.org/10.1021/acs.jcim.0c00025)), followed by pre-optimization using molecular mechanics ([MMFF94](https://doi.org/10.1002/(SICI)1096-987X(199604)17:5/6<490::AID-JCC1>3.0.CO;2-P)).

2. A further optimization at a quantum-mechanical level (DFT/BP86/TZVP/CPCM) in [Gaussian 16](https://gaussian.com/gaussian16/) (revision C.01). Solvation was modeled using [CPCM]( https://doi.org/10.1002/jcc.10189) with water as the solvent (*ε* = 78.3553). See the example input file [`acetonitrile_opt.gjf`](./acetonitrile_opt.gjf). 

<!-- Gaussian specification line:
```
#p BVP86/TZVP opt=tight scf=tight density=current scrf=cpcm 
``` -->

3. Single-point QM calculation at the optimized geometry using the [`scrf=cosmors`](https://www.chem.kuleuven.be/peeters/manuals/g98/00000010.htm) option to generate the segment screening charge densities (SCDs) under the COSMO conductor limit (*ε* → ∞). See the example input file [`acetonitrile_spe.gjf`](./acetonitrile_spe.gjf).

<!-- ```
#p BVP86/TZVP scf=tight density=current scrf=cosmors
``` -->

4. Sigma-profile generation from the resulting COSMO SCDs using the [`to_sigma.py` tool](https://github.com/usnistgov/COSMOSAC/blob/master/profiles/to_sigma.py) of the [COSMO-SAC package](https://github.com/usnistgov/COSMOSAC). Details: `--averaging Hsieh` (f_decay = 3.57); `--n 3` (3 sub-profiles: NHB, OH, OT); `σ_hb = 0.0084 e/Å²`; 51 σ-bins from −0.025 to +0.025 e/Å² in steps of 0.001 e/Å².

For some compounds, steps 1 and 2 followed a different protocol, as noted in [`complist.csv`](./complist.csv). Steps 3 and 4 (the steps most important for internal consistency) were applied to all species. 


## Usage

To use these profiles with the [COSMO-SAC package](https://github.com/usnistgov/COSMOSAC), follow the instructions for its [`DirectImport` feature](https://github.com/usnistgov/COSMOSAC/tree/master/tests/direct_import).


## Contributing / Getting Help

Contributions to `UCT-CPCM` are welcome and can be submitted *via* pull requests. 

For bugs, requests to add compounds, or other queries, please [open an issue](https://github.com/klajmonm/UCT-CPCM/issues) on GitHub.


## Citation

When using `UCT-CPCM`, please cite this repository:

```bibtex
@misc{KlajmonUCTCPCM,
  author    = {Klajmon, Martin},
  title     = {UCT-CPCM Database of Sigma-Profiles},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.XXXXXXX},
  url       = {https://github.com/klajmonm/UCT-CPCM}
}
```

<!-- the following:

```bibtex
@article{Antolovic2024COSMOPharm,
  title={COSMOPharm: Drug--Polymer Compatibility of Pharmaceutical Amorphous Solid Dispersions from COSMO-SAC},
  author={Antolovic, Ivan and Vrabec, Jadran and Klajmon, Martin},
  journal={Molecular Pharmaceutics},
  year={2024},
  volume={1}, # Will be adjusted accordingly
  issue={1}, # Will be adjusted accordingly
  month={3}, # Will be adjusted accordingly
  pages={1--10},  # Will be adjusted accordingly
  doi={10.1021/acs.molpharmaceut.3c12345} # Will be adjusted accordingly
}
```
-->

Please also cite Gaussian 16 as follows:

```bibtex
@misc{g16,
author={M. J. Frisch and G. W. Trucks and H. B. Schlegel and G. E. Scuseria and M. A. Robb and J. R. Cheeseman and G. Scalmani and V. Barone and G. A. Petersson and H. Nakatsuji and X. Li and M. Caricato and A. V. Marenich and J. Bloino and B. G. Janesko and R. Gomperts and B. Mennucci and H. P. Hratchian and J. V. Ortiz and A. F. Izmaylov and J. L. Sonnenberg and D. Williams-Young and F. Ding and F. Lipparini and F. Egidi and J. Goings and B. Peng and A. Petrone and T. Henderson and D. Ranasinghe and V. G. Zakrzewski and J. Gao and N. Rega and G. Zheng and W. Liang and M. Hada and M. Ehara and K. Toyota and R. Fukuda and J. Hasegawa and M. Ishida and T. Nakajima and Y. Honda and O. Kitao and H. Nakai and T. Vreven and K. Throssell and Montgomery, {Jr.}, J. A. and J. E. Peralta and F. Ogliaro and M. J. Bearpark and J. J. Heyd and E. N. Brothers and K. N. Kudin and V. N. Staroverov and T. A. Keith and R. Kobayashi and J. Normand and K. Raghavachari and A. P. Rendell and J. C. Burant and S. S. Iyengar and J. Tomasi and M. Cossi and J. M. Millam and M. Klene and C. Adamo and R. Cammi and J. W. Ochterski and R. L. Martin and K. Morokuma and O. Farkas and J. B. Foresman and D. J. Fox},
title={Gaussian˜16 {R}evision {C}.01},
year={2016},
note={Gaussian Inc. Wallingford CT}
} 
```

## License

The `UCT-CPCM` database is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See the [LICENSE](./LICENSE) file for the full text.


