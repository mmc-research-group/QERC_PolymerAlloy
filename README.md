# QERC_PolymerAlloy
This is the repository for the phase classification of polymer alloy microstructure using Quantum Extreme Reservoir Computing (QERC).

## File description
```qerc.ipynb``` : This program performs phase classification of a sample dataset (microstructure of polymer alloys) using QERC.

## Datasets description
This program uses a dataset located in the ```numpy_data``` directory.
The dataset consists of microstructure images (.npy) and their corresponding label (.npy).
- The microstructure images were generated using the self-consistent field theory (SCFT) simulation.
- The labels of the microstructures are determined by the parameters *f* and *χ*, as specified in the SCFT simulation.
- The parameters *f* and *χ* which are used to visualize the results as phase diagrams, are also included in the ```numpy_data``` directory as NumPy files.

## Versoins (tested)
- Python 3.12.12
- NumPy 2.4.2
- Matplotlib 3.10.8
- Scikit-learn 1.8.0 
- Tensorflow 2.20.0
- Qiskit 2.3.0
- Qiskit_aer 0.17.2

## Usage
First, clone this repository to your local machine.
```sh
git clone https://github.com/mmc-research-group/QERC_PolymerAlloy.git
```

## Citation
If you use this repository, please cite:
```
Ikeda, A., Sakurai, A., Nemoto, K., & Muramatsu, M. (2026). Quantum Extreme Reservoir Computing for Phase Classification of Polymer Alloy Microstructures. arXiv preprint arXiv:2601.02150.
https://doi.org/10.48550/arXiv.2601.02150
```

In Bibtex format
```
@article{ikeda2026quantum,
  title={Quantum Extreme Reservoir Computing for Phase Classification of Polymer Alloy Microstructures},
  author={Ikeda, Arisa and Sakurai, Akitada and Nemoto, Kae and Muramatsu, Mayu},
  journal={arXiv preprint arXiv:2601.02150},
  year={2026}
}
```

## References 
Our implementation builds upon and acknowledges the following research:
```
Sakurai, A., Estarellas, M. P., Munro, W. J., & Nemoto, K. (2022). Quantum extreme reservoir computation utilizing scale-free networks. Physical Review Applied, 17(6), 064044.
```
```
Sakurai, A., Hayashi, A., Munro, W. J., & Nemoto, K. (2025). Quantum optical reservoir computing powered by boson sampling. Optica Quantum, 3(3), 238-245.
```
```
Sakurai, A., Hayashi, A., Munro, W. J., & Nemoto, K. (2025). Simple Hamiltonian dynamics as a powerful resource for image classification. Physical Review A, 111(5), 052432.
```

## License
Copyright © 2026 MMC Research Group

Licensed under the Apache License, Version 2.0.
See the [LICENSE](LICENSE) file for details.
