# Cuckoo Search (CS) via Lévy Flights

## About the Algorithm
Cuckoo Search (CS) is a nature-inspired metaheuristic optimization algorithm based on the obligate brood parasitism of certain cuckoo species—which lay their eggs in the nests of host birds—combined with **Lévy flight** foraging behavior observed in birds and fruit flies.

### Core Mechanism
1. **Lévy Flights**: New candidate solutions (cuckoo eggs) are generated using heavy-tailed Lévy flight step sizes, enabling efficient global exploration alongside local exploitation.
2. **Greedy Nest Replacement**: A new solution replaces a randomly chosen host nest if it achieves better fitness.
3. **Host Discovery & Abandonment**: A fraction $p_a \in [0, 1]$ of the worst nests are discovered and replaced with new random solutions each generation, preserving diversity.

## Reference Research Paper
- **Title**: *Cuckoo Search via Lévy Flights*
- **Authors**: Xin-She Yang and Suash Deb (`cuckoo.pdf`)

## What Was Done for This Paper
Inspired by the paper's continuous benchmark function optimization experiments, we implemented Cuckoo Search with Lévy flights in Python (`Untitled.ipynb`) to minimize the 2D Sphere objective function $f(x, y) = x^2 + y^2$ over $[-5.12, 5.12]^2$:
- **Parameters**: `n = 25` nests, `dimensions = 2`, `iterations = 500`, discovery probability $p_a = 0.25$, step size $\alpha = 0.05$, Lévy exponent $\beta = 1.5$, `np.random.seed(42)`.
- **Observed Output** (`1WN24CS264_Cuckoo_Search_output.png`):
  - **Best Position `(x, y)`**: `[0.00446169, -0.00589983]`
  - **Minimum Function Value**: `5.4714582779885946e-05`
