# ⚛️ Quantum Hopping Particle: Tunnelling, Spin & Entanglement

<p align="center">
  <img src="https://img.shields.io/badge/Qiskit-6929C4?style=for-the-badge&logo=qiskit&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

<p align="center">
  <b>A two-qubit Qiskit simulation of a spin-coupled tunnelling particle</b><br/>
  Trotterized time evolution · entanglement entropy · numerical convergence
</p>

---

## 📖 Overview

This project simulates a quantum particle that can occupy a **left** or **right** potential well while
carrying a two-state **spin**. The goal is to study how coupling the particle's position to its spin
changes its tunnelling dynamics, and to verify that the two qubits become **entangled** during the
evolution.

| | |
|---|---|
| 🧮 **Qubits** | `q0` → position (`\|0⟩` = left, `\|1⟩` = right), `q1` → spin (`\|0⟩` = up, `\|1⟩` = down) |
| ⚙️ **Method** | First-order Trotter decomposition of the time-evolution operator |
| 📊 **Observables** | Right-well probability, `⟨Z₀Z₁⟩` correlation, position–spin entanglement entropy |
| ✅ **Validation** | Exact unitary evolution (matrix exponential) + closed-form theoretical maxima |

---

## 🧪 The Physics

The system starts in the state

```
|ψ(0)⟩ = |0⟩_q0 ⊗ (|0⟩_q1 + |1⟩_q1) / √2
```

and evolves under the Hamiltonian

```
H = Δ·X₀ + (g/2)·Z₀Z₁
```

- **Δ** — tunnelling strength between the wells
- **g** — strength of the position–spin coupling

Each Trotter step applies two gates:

1. `RX(2Δ·dt)` on `q0` — the tunnelling term
2. `RZZ(g·dt)` on `q0, q1` — the coupling term

For `Δ = 1`, the theoretical maximum right-well probability is:

```
P_max(R) = Δ² / (Δ² + (g/2)²)
```

---

## 📈 Results

| g | Simulated P(right) max | Theoretical max |
|---|---|---|
| 0.0 | ≈ 1.00 | 1.000 |
| 0.5 | ≈ 0.94 | 0.941 |
| 1.5 | ≈ 0.64 | 0.640 |

<p align="center">
  <img src="figures/probability_vs_time.png" width="48%" />
  <img src="figures/entanglement_vs_time.png" width="48%" />
</p>

**Key findings:**

- 🔄 Increasing the spin coupling `g` lowers the peak tunnelling probability, exactly matching the
  closed-form prediction.
- 🔗 The `⟨Z₀Z₁⟩` correlation stays at **zero** throughout — on its own, it is *not* a reliable
  entanglement witness here.
- 🌀 The **entanglement entropy** tells the real story: it rises to **≈ 0.94 bits** and falls back
  toward zero, showing position and spin become strongly entangled during parts of the evolution,
  then disentangle.
- 📉 Reducing the Trotter step `dt` shrinks the simulation error, confirming first-order convergence.

---

## 🚀 Getting Started

### Requirements

```bash
pip install "qiskit[visualization]" scipy pandas matplotlib
```

### Run

Open `quantum_hopping.ipynb` in Jupyter or Google Colab and run all cells. Figures are saved
automatically to the `figures/` directory.

```python
from qiskit import QuantumCircuit

def build_trotter_circuit(g, dt, steps):
    qc = QuantumCircuit(2)
    qc.h(1)  # prepare spin superposition
    for _ in range(steps):
        qc.rx(2 * DELTA * dt, 0)   # tunnelling
        qc.rzz(g * dt, 0, 1)       # position-spin coupling
    return qc
```

---

## 📂 Repository Structure

```
.
├── quantum_hopping.ipynb       # Main simulation notebook
├── quantum_hopping_report.pdf  # Written project report
├── figures/                    # Generated plots
└── README.md
```

---

## 🧰 Built With

- [Qiskit](https://www.ibm.com/quantum/qiskit) — quantum circuit simulation
- [NumPy](https://numpy.org/) / [SciPy](https://scipy.org/) — numerics & exact diagonalization
- [Pandas](https://pandas.pydata.org/) — results handling
- [Matplotlib](https://matplotlib.org/) — visualization

---

## 📜 License

This project is licensed under the MIT License — feel free to use and adapt it.

---

<p align="center"><i>Made with ⚛️ and a lot of Trotter steps.</i></p>
