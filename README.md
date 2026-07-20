# Hub Location Network Optimization

## 📌 Introduction
This project addresses the **Hub Location Problem (HLP)** to optimize hub node selection and spoke allocations. The primary objective is to minimize total network costs, which comprise:
*   Fixed setup costs for opening hubs.
*   Transportation costs between spokes and assigned hubs.
*   Inter-hub transfer costs (benefiting from a volume discount factor $\alpha$).

The model ensures that all origin-destination (O-D) pairs are connected through a tree-shaped hub network while respecting transit flow, flow conservation, and hub capacity constraints.

---

## 🚀 Methodologies
This repository implements and compares two main optimization approaches:

### 1. Mixed Integer Linear Programming (MILP)
*   Formulates the exact mathematical model with an objective function and 7 operational constraints (single allocation, logical hub structure, flow conservation, hub capacity, tree structure, etc.).
*   Guarantees finding the global optimal solution.
*   Implemented in Python via Google Colab for small-scale dataset instances.

### 2. Metaheuristics (Iterated Local Search - ILS)
*   Employs an Iterated Local Search (ILS) algorithm integrated with **Prüfer sequence** tree encoding to efficiently represent valid cycle-free network structures.
*   Core mechanisms: Random solution generation, Local Search (segment reversals), and Diversification/Perturbation (random swaps).
*   Highly scalable and suited for large-scale instances where exact methods face computational limitations.

---

## 🛠️ Tech Stack
*   **Language:** Python
*   **Environment:** Google Colab=
*   **Libraries:** `pandas`, `numpy`, `networkx` (for Prüfer sequence conversions and graph drawing)

---

## 📊 Performance & Results

| Instance Size | Methodology | Computational Time | Total Cost | Scalability |
| :--- | :--- | :--- | :--- | :--- |
| **Small Instances** (8 nodes) | **MILP** | 13 seconds | 6,794,788.65 (Optimal) | Difficult |
| | **ILS** | 2 minutes | 7,747,382.55 | Easy |
| **Large Instances** (30 nodes) | **MILP** | N/A (Memory Crash) | N/A | Not Successful |
| | **ILS** | ~1 hour 30 minutes | $2.3679916 \times 10^8$ | Successful |

### Key Recommendations
*   **MILP** is ideal for small-scale problems where exact optimal decisions are required.
*   **ILS** is well-suited for large-scale networks when computational speed and scalability are prioritized.
*   **Hybrid Approach:** Use ILS initially to obtain a fast feasible baseline solution, followed by MILP for local optimization/refinement where computationally feasible.

---

## 👥 Authors
*   **Group C — Batch 2025-2027 — MSc. IT — IMT Atlantique**
*   CHIANG Hsiang-Ling
*   PHAM Ngoc Thu Uyen
*   SIVAPRASAD Agalya
