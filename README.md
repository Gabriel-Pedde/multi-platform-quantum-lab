# Multi-Platform Quantum Lab

Hands-on quantum computing across **three hardware paradigms**, built while working
through the CINECA **QC-Lab** course on the **Leonardo Quantum Suite**
(P2.5 — *Quantum Computing*, 2026).

Each paradigm is explored end-to-end in runnable Jupyter notebooks: from building
circuits and encoding problems, to running them on simulators and real quantum
back-ends (IBM gate-model, D-Wave annealers, Pasqal neutral-atom devices).

| Paradigm | Platform / SDK | What's demonstrated |
|---|---|---|
| **Gate-based** | Qiskit, Cirq | Entanglement, quantum algorithms, Grover search |
| **Quantum annealing** | D-Wave, PyQUBO | Combinatorial optimisation as QUBO with constraint encoding |
| **Neutral atoms (analog)** | Pasqal, Pulser | Maximum Independent Set via QAA & QAOA pulse sequences |

---

## Repository structure

### `gate-based-qiskit-cirq/`
Digital, gate-model quantum computing.

- **`1-entanglement-qiskit.ipynb`** — Bell and GHZ state preparation, statevectors,
  and measuring correlations with the Qiskit `Estimator`/`Sampler` primitives.
- **`2-quantum-algorithms-qiskit.ipynb`** — canonical algorithms: oracle construction,
  Deutsch–Jozsa-style circuits, and a variational (VQE) energy-minimisation loop over a
  parameterised circuit.
- **`3-getting-started-cirq.ipynb`** — circuits, qubits and simulation in Google Cirq.
- **`4-grover-search-cirq.ipynb`** — Grover's amplitude-amplification search: oracle +
  diffusion operator, implemented and simulated in Cirq.

### `quantum-annealing-dwave/`
Combinatorial optimisation encoded as **QUBO** and solved on D-Wave annealers
(simulated annealing locally; `DWaveSampler` on real QPUs).

- **`0-getting-started-pyqubo.ipynb`** — building QUBOs with PyQUBO, sampling with D-Wave.
- **`1-game-of-switches.ipynb`** — a first Ising/QUBO toy problem.
- **`2-antenna-placement.ipynb`** — antenna coverage vs. interference as a QUBO.
- **`2a / 2b / 2c` — constraint encoding** on the antenna problem, one notebook per
  constraint type: **exactly `F`** antennas, **forced-on** antennas, and **at most `F`**
  antennas (penalty-term formulations).
- **`2d-antenna-higher-order.ipynb`** — higher-order interactions reduced to QUBO.
- **`3-budget-optimisation.ipynb`** — a budget/knapsack-style optimisation as QUBO.

### `neutral-atoms-pasqal/`
Analog quantum computing on **neutral-atom** hardware with Pasqal's **Pulser**.

- **`1-atom-in-rydberg-state.ipynb`** — driving a single atom into a Rydberg state.
- **`2-antiferromagnetic-chain.ipynb`** — adiabatic preparation of an anti-ferromagnetic
  state on an atom chain.
- **`3-mis-qaa-qaoa/`** — **Maximum Independent Set** on a unit-disk graph: register
  layout, the Rydberg blockade encoding, and solving it with both **Quantum Adiabatic
  Algorithm (QAA)** and **QAOA** pulse sequences.

---

## Running the notebooks

```bash
python -m venv .venv && source .venv/bin/activate

# gate-based
pip install qiskit qiskit-aer cirq matplotlib

# quantum annealing
pip install pyqubo dwave-ocean-sdk

# neutral atoms
pip install pulser

jupyter lab
```

**Credentials.** Everything runs on **simulators** out of the box. Running on real
hardware requires your own provider accounts:

- **D-Wave** — configure a Leap token locally (`dwave config create`); cells use
  `DWaveSampler()`, which reads it from your environment. No token is stored in this repo.
- **Pasqal / IBM** — supply your own API credentials via the respective SDKs.

---

## Attribution

The exercises and problem setups come from the **CINECA QC-Lab** course
(*P2.5 Quantum Computing*). The
implementations in the hands-on notebooks — completing the exercise cells — are my own
work from the course. 

Licensed under the [MIT License](LICENSE).
