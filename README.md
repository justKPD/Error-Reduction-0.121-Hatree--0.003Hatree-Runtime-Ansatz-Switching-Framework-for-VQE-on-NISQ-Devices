# Runtime Ansatz Switching Framework for VQE on NISQ Devices

A noise-aware adaptive Variational Quantum Eigensolver (VQE) framework that dynamically switches quantum ansatz circuits during runtime to improve convergence stability, escape optimization plateaus, and increase robustness on noisy intermediate-scale quantum (NISQ) hardware.

---

## Overview

This project introduces a **Runtime Adaptive Ansatz Switching Framework** for VQE using Qiskit and noisy quantum simulations.

Traditional VQE workflows use a **fixed ansatz** throughout optimization. This often causes:

- Early convergence plateaus
- Noise sensitivity
- Poor optimizer stability
- Local minima trapping
- Reduced reliability on real quantum hardware

This framework solves the issue by **monitoring convergence behavior during execution** and dynamically switching to a more expressive ansatz whenever stagnation is detected.

The system progressively upgrades circuit expressibility while minimizing unnecessary circuit depth during early optimization.

---

## Key Features

- Runtime adaptive ansatz switching
- Noise-aware VQE optimization
- Plateau detection logic
- Automatic convergence monitoring
- Multi-ansatz hierarchical execution
- Qiskit Aer noisy simulation support
- IBM FakeVigo backend integration
- Energy convergence visualization
- Hybrid quantum-classical optimization workflow

---

## Implemented Ansatz Hierarchy

The framework dynamically switches through the following ansatz sequence:

1. WeakAnsatz
2. EfficientSU2
3. RealAmplitudes
4. HardwareEfficient Ansatz

Each ansatz increases in:
- Circuit depth
- Expressibility
- Parameter richness

---

## Runtime Switching Logic

Ansatz switching occurs automatically when:

### 1. Energy Stagnation

```python
tolerance = 1e-4
```

for consecutive iterations:

```python
stall_threshold = 2
```

### 2. Iteration Timeout

If optimization exceeds:

```python
max_ansatz_iters = 30
```

the framework transitions to the next ansatz.

---

## Technologies Used

- Python 3.11
- Qiskit
- Qiskit Aer
- Qiskit Nature
- PySCFDriver
- NumPy
- Matplotlib
- Google Colab

---

## Quantum Environment

### Molecular System
- Hydrogen molecule (H₂)

### Basis Set
- STO-3G

### Hamiltonian Mapping
- Jordan-Wigner Transformation

### Quantum Backend
- Qiskit AerEstimator

### Noise Model
- IBM FakeVigo

### Shots

```python
1024
```

---

## Project Structure

```bash
├── Ansatzpart1.ipynb
├── Ansatzpart2.ipynb
├── paper.pdf
├── images/
├── plots/
└── README.md
```

---

## Experimental Results

### Static VQE (No Switching)

| Ansatz | Final Energy |
|---|---|
| WeakAnsatz | ~ -0.28 Hartree |
| HEA (TwoLocal) | ~ -1.736 Hartree |

Static ansatz runs frequently:
- Plateau early
- Become noise-sensitive
- Fail to reach accurate ground-state energies

---

### Dynamic Adaptive Switching Results

The runtime framework successfully performed:

- WeakAnsatz → EfficientSU2
- EfficientSU2 → RealAmplitudes
- RealAmplitudes → HardwareEfficient

### Final Result

| Metric | Value |
|---|---|
| Final Energy | -1.854 Hartree |
| Reference Energy | -1.857 Hartree |
| Total Runtime Switches | 3 |

The adaptive method significantly improved convergence accuracy under realistic noisy simulation conditions.

---

## Why This Matters

This work demonstrates that:

- Adaptive VQE is more robust than fixed VQE
- Runtime switching improves convergence reliability
- Dynamic ansatz management helps escape local minima
- NISQ-era hardware benefits from adaptive expressibility

Instead of committing to a deep noisy circuit from the beginning, the framework intelligently scales circuit complexity only when necessary.

---

## Visual Runtime Behavior

The framework tracks:
- Energy convergence
- Plateau detection
- Runtime ansatz transitions

Switch points are visualized using:
- Red vertical markers
- Energy trajectory graphs
- Convergence comparison plots

---

## Research Contribution

This project contributes:

- Runtime adaptive ansatz control
- Noise-aware switching framework
- Realistic hardware simulation integration
- Empirical stagnation-based switching logic
- Visual convergence diagnostics

Unlike prior work, this framework performs:
- Live runtime switching
- Real-time convergence monitoring
- Dynamic optimization rerouting

---

## References

1. Variational Quantum Linear Solver with Dynamic Ansatz Switching (2021)
2. QuantumNAS: Noise-Adaptive Search for Robust Quantum Circuits
3. Fast ML-VQE Optimizer
4. Variational Quantum Eigensolver (Peruzzo et al.)
5. Scaling the Variational Quantum Eigensolver for Dynamic Portfolio Optimization

---

## Author

**Drona Koppula Putta**  
Master of High Performance Computing and Quantum Computing  
Technische Hochschule Deggendorf

---

## License

This project is intended for academic and research purposes.
