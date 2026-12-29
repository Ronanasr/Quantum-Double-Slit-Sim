# Quantum-Double-Slit-Sim

A qubit model of the double-slit experiment in Qiskit. It shows interference fringes and how they disappear when the path is recorded.

![Interference fringes](interference.png)

## How it works

The states |0⟩ and |1⟩ represent the two slits.

1. A Hadamard gate puts the particle in both paths.
2. A phase gate P(φ) adds the path difference.
3. A second Hadamard gate recombines the paths, which gives P(0) = cos²(φ/2).

![Circuit](circuit.png)

In the second experiment, a CNOT gate entangles the path with a detector qubit before the paths recombine. The fringes vanish and P(0) = 1/2 for every phase.

## Results

With 4000 shots per phase on the Aer simulator, the fringe visibility is 1.00 when the path is unknown and close to 0 (0.03, from shot noise) when it is recorded.

## Limitation

This is a two-path interference model (equivalent to a Mach–Zehnder interferometer). It does not simulate the spatial wave function on a screen.

## How to run

```bash
git clone https://github.com/Ronanasr/Quantum-Double-Slit-Sim.git
cd Quantum-Double-Slit-Sim
pip install numpy matplotlib qiskit qiskit-aer pylatexenc jupyterlab
jupyter lab Quantum-Double-Slit-Sim.ipynb
```

## License

MIT License, see [LICENSE](LICENSE).
