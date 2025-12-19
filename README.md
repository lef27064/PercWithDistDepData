# Percolation with distance-dependent site occupational probabilities

This repository contains the simulation data and visualization projects for the research paper:
**"Percolation with distance-dependent site occupational probabilities"** (submitted to *Entropy*, MDPI).

## Authors
* **Eleftherios Lambrou**
* **Panos Argyrakis**

## Overview
We introduce a new method for preparing the percolation system, by use of the inverse percolation model. Instead of all sites having the same probability of being occupied or empty, we define a central point in the lattice. The sites that are close to the center of the lattice have higher probability to be empty as opposed to the sites in the perimeter of the lattice. The variation of this probability is a function of the distance to the central point.

## Data & Figures Description 

### Figure 4
* **Data File:** `fig04.csv`
* **Veusz Project:** `fig04.vsz`
* **Caption:** $p_c$ for various values of $1-q_p$ for the case $L_\infty$ metric. Simulations were for lattice sizes $L=1001$ and 1000 iterations.

### Figure 5
* **Data File:** `fig05-0b.csv`
* **Veusz Project:** `fig05.vsz`
* **Caption:** The variation of the maximum cluster size ($S_{\max}$) as a function of the non-removal probability at perimeter ($1-q_p$) for a lattice of size $L=1001$. The relationship is linear $R^{2}=0.9909$, exhibiting a slope of approximately $-0.2$.

### Figure 6
* **Data File:** `fig05-06.csv`
* **Caption:** The behavior of the normalized mean number of total clusters, $n(p_c)$, at the critical point, for various values of the perimeter non-removal probability ($1-q_p$), for a lattice size of $L=1001$.

### Figure 7
* **Data File:** `fig07.txt`
* **Veusz Project:** `fig07.vsz`
* **Caption:** Normalized cluster size frequency distribution ($N(s)/L^2$) versus the cluster size ($s$) on a log-log scale. The inset shows the change in the slope $\tau_{\text{calc}}$ with respect to $1-q_p$.



## Software Requirements
The plotting and visualization were performed using **Veusz**. To ensure that the `.vsz` files correctly load the data, please keep the data files (`.csv`, `.txt`) in the same directory as the project files.

## License
This project is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.