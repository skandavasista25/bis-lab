# Ant Colony Optimization (ACO)

## About the Algorithm
Ant Colony Optimization (ACO) is a population-based, nature-inspired metaheuristic modeled on the foraging behavior of real ant colonies. Ants deposit chemical **pheromone** trails along paths between their nest and food sources. Shorter paths accumulate pheromone faster because ants traverse them more quickly, creating positive feedback that guides subsequent ants toward optimal routes while pheromone evaporation prevents premature convergence to suboptimal paths.

### Core Mechanism
1. **Probabilistic Transition**: Each artificial ant constructs a solution step by step, choosing the next unvisited node based on pheromone intensity ($\tau_{ij}^\alpha$) and heuristic visibility ($\eta_{ij}^\beta = 1 / d_{ij}$).
2. **Pheromone Evaporation**: Existing pheromone trails decay by a factor $(1 - \rho)$ each iteration.
3. **Pheromone Deposition**: Ants deposit pheromone proportional to solution quality ($Q / L_k$), reinforcing shorter paths.

## Reference Research Paper
- **Title**: *Ant System: Optimization by a Colony of Cooperating Agents*
- **Authors**: Marco Dorigo, Vittorio Maniezzo, and Alberto Colorni
- **Publication**: *IEEE Transactions on Systems, Man, and Cybernetics—Part B: Cybernetics*, Vol. 26, No. 1, February 1996 (`ant colony.pdf`)

## What Was Done for This Paper
Following the Ant System formulation applied to the classical **Traveling Salesman Problem (TSP)** in the paper, we implemented ACO in Python (`Untitled.ipynb`) to find the shortest Hamiltonian tour across 5 cities (`A, B, C, D, E`) with a symmetric distance matrix:
- **Parameters**: `ants = 5`, `iterations = 100`, $\alpha = 1$, $\beta = 5$, evaporation rate $\rho = 0.5$, $Q = 100$, `random.seed(42)`.
- **Observed Output** (`1WN24CS264_Ant_Colony_Optimization_output.png`):
  - **Best Route**: `D -> B -> A -> E -> C -> D`
  - **Minimum Distance**: `26`
