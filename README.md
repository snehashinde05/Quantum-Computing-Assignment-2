# Assignment 2 — Simon's Algorithm (Qiskit)

**Student:** Sneha Shinde
**Course:** Quantum Computing
**Total Marks:** 20

---

## Overview

This repository contains the full implementation of **Simon's Algorithm** using Qiskit, split across three parts as required by the assignment.

Simon's algorithm solves the following problem:

> Given a function f: {0,1}ⁿ → {0,1}ⁿ satisfying f(x) = f(x ⊕ s) for some hidden string s ≠ 0,
> determine s using O(n) quantum queries — exponentially faster than any classical approach.

Each run of the quantum circuit produces a bitstring u satisfying:

```
u · s = 0  (mod 2)
```

These outcomes form a system of linear equations whose solution reveals s.

---

## Repository Structure

```
├── Sneha_Shinde_Assignment_2_Part_A.ipynb        # Part A — Reference implementation (s = 011)
├── Sneha_Shinde_Assignment_2_Part_B_C.ipynb      # Part B & C — 5-bit implementation (s = 10110)
├── README.md
└── .gitignore
```

---

## Part A — Reference Implementation

**Notebook:** `Sneha_Shinde_Assignment_2_Part_A.ipynb`

**Secret string:** `s = 011` (3-bit, from the reference materials)

This notebook:
- Implements Simon's algorithm following the IBM Quantum Learning and Qiskit Textbook reference
- Explains the role of each circuit component:
  - **First Hadamard layer** — creates uniform superposition over all 2ⁿ input states
  - **Oracle** — encodes f(x) = f(x ⊕ s) using CNOT gates; implements a 2-to-1 mapping based on s
  - **Second Hadamard layer** — induces interference so only u with u·s = 0 (mod 2) survive measurement
  - **Measurement** — collapses the query register to a bitstring u satisfying the Simon condition
- Runs 2000 shots on AerSimulator
- Verifies that all measured outputs satisfy u · s = 0 (mod 2)

**Sample output (s = 011):**
```
{'111': 478, '011': 480, '000': 513, '100': 529}
```
All four outcomes satisfy u · 011 = 0 (mod 2). ✓

---

## Part B — 5-bit Implementation 

**Notebook:** `Sneha_Shinde_Assignment_2_Part_B_C.ipynb` (cells 1–11)

**Chosen secret string:** `s = 10110`

This notebook:
- Constructs a 10-qubit circuit (5 query + 5 ancilla) with 5 classical bits
- Implements the Simon oracle for s = 10110:
  - Step 1: Copy query register to ancilla via CNOT gates
  - Step 2: Apply XOR logic using the first '1' in s (little-endian ordering) as control
- Applies Hadamard layers before and after the oracle
- Executes on `AerSimulator` with **2000 shots** using `transpile()`
- Records all measurement outcomes from the query register

**Sample measured bitstrings (non-trivial, 00000 excluded):**
```
00001, 00110, 00111, 01000, 01001, 01110, 01111,
10010, 10011, 10100, 10101, 11010, 11011, 11100, 11101
```
*(15 non-trivial bitstrings obtained)*

---

## Part C — Classical Post-Processing

**Notebook:** `Sneha_Shinde_Assignment_2_Part_B_C.ipynb` (cells 12–23)

Each measured bitstring u satisfies u · s = 0 (mod 2). For example:

```
u1  = 00001  →  s4 = 0 (mod 2)
u2  = 00110  →  s2 + s3 = 0 (mod 2)
u4  = 01000  →  s1 = 0 (mod 2)
u8  = 10010  →  s0 + s3 = 0 (mod 2)
...  (15 equations total)
```

The system is written as the matrix equation **Us = 0 (mod 2)**, where U is a 15×5 binary matrix.

Two independent solvers are implemented:

| Method | Approach | Result |
|--------|----------|--------|
| Method A — Brute-Force | Tests all 2⁵ − 1 = 31 non-zero candidates | `s = 10110` ✓ |
| Method B — GF(2) Gaussian Elimination | Computes null space of U over GF(2) in O(n³) | `s = 10110` ✓ |

Both methods are cross-verified with an `assert` and a row-by-row dot-product check confirming all 15 equations return 0 (mod 2).

**Recovered secret string: `s = 10110`** — matches the original string encoded in the oracle. ✓

---

## How to Run

### Prerequisites

Install the required Python packages:

```bash
pip install qiskit qiskit-aer matplotlib numpy
```

### Running the Notebooks

1. Clone or download this repository
2. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
3. Open and run the notebooks in order:
   - `Sneha_Shinde_Assignment_2_Part_A.ipynb` — run all cells
   - `Sneha_Shinde_Assignment_2_Part_B_C.ipynb` — run all cells

> **Note:** Part C reads `counts` and `U` directly from Part B's output. Run all Part B cells before Part C cells.

### Dependencies

| Package | Purpose |
|---------|---------|
| `qiskit` | Quantum circuit construction and transpilation |
| `qiskit-aer` | Local AerSimulator backend |
| `matplotlib` | Circuit diagrams and histograms |
| `numpy` | Matrix construction and GF(2) solver |

---

## Results Summary

| Part | Secret String | Shots | Outcome |
|------|--------------|-------|---------|
| A — Reference | `s = 011` (3-bit) | 2000 | All u satisfy u·s = 0 ✓ |
| B — Custom | `s = 10110` (5-bit) | 2000 | 15 non-trivial bitstrings obtained ✓ |
| C — Classical | `s = 10110` (5-bit) | — | Recovered by both solvers ✓ |

---

## References

1. IBM Quantum Learning — Fundamentals of Quantum Algorithms: Simon's Algorithm
   https://quantum.cloud.ibm.com/learning/en/courses/fundamentals-of-quantum-algorithms/quantum-query-algorithms/simon-algorithm
2. Qiskit Textbook — Simon's Algorithm Implementation
   https://github.com/qiskit-community/qiskit-textbook/blob/main/content/ch-algorithms/simon.ipynb
