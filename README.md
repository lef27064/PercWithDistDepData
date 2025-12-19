# Percolation with distance-dependent site occupational probabilities

This repository contains the simulation data and visualization projects for the research paper:
[cite_start]**"Percolation with distance-dependent site occupational probabilities"** (submitted to *Entropy*, MDPI)[cite: 5].

## Authors
* [cite_start]**Eleftherios Lambrou** [cite: 5]
* [cite_start]**Panos Argyrakis** [cite: 5]

## Overview
[cite_start]We introduce a new method for preparing the percolation system, by use of the inverse percolation model[cite: 5]. [cite_start]Instead of all sites having the same probability of being occupied or empty, we define a central point in the lattice[cite: 5]. [cite_start]The sites that are close to the center of the lattice have higher probability to be empty as opposed to the sites in the perimeter of the lattice[cite: 5]. [cite_start]The variation of this probability is a function of the distance to the central point[cite: 5].

## Data & Figures Description (Captions from `main.tex`)

### Figure 4
* [cite_start]**Data File:** `fig04.csv` [cite: 1]
* [cite_start]**Veusz Project:** `fig04.vsz` [cite: 1]
* [cite_start]**Caption:** $p_c$ for various values of $1-q_p$ for the case $L_\infty$ metric[cite: 5]. [cite_start]Simulations were for lattice sizes $L=1001$ and 1000 iterations[cite: 5].

### Figure 5
* [cite_start]**Data File:** `fig05-0b.csv` [cite: 1]
* [cite_start]**Veusz Project:** `fig05.vsz` [cite: 1]
* [cite_start]**Caption:** The variation of the maximum cluster size ($S_{\max}$) as a function of the non-removal probability at perimeter ($1-q_p$) for a lattice of size $L=1001$[cite: 5]. [cite_start]The relationship is linear $R^{2}=0.9909$, exhibiting a slope of approximately $-0.2$[cite: 5].

### Figure 6
* [cite_start]**Data File:** `fig05-06.csv` [cite: 1]
* [cite_start]**Caption:** The behavior of the normalized mean number of total clusters, $n(p_c)$, at the critical point, for various values of the perimeter non-removal probability ($1-q_p$), for a lattice size of $L=1001$[cite: 5].

### Figure 7
* [cite_start]**Data File:** `fig07.txt` [cite: 1]
* [cite_start]**Veusz Project:** `fig07.vsz` [cite: 1]
* [cite_start]**Caption:** Normalized cluster size frequency distribution ($N(s)/L^2$) versus the cluster size ($s$) on a log-log scale[cite: 5]. [cite_start]The inset shows the change in the slope $\tau_{\text{calc}}$ with respect to $1-q_p$[cite: 5].



## Software Requirements
[cite_start]The plotting and visualization were performed using **Veusz**[cite: 1]. [cite_start]To ensure that the `.vsz` files correctly load the data, please keep the data files (`.csv`, `.txt`) in the same directory as the project files[cite: 1].

## License
This project is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.