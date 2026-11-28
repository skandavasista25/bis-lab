# Genetic Algorithm (GA)

## About the Algorithm
A Genetic Algorithm (GA) is an adaptive heuristic search and optimization technique inspired by Darwin's theory of natural selection and genetics. A population of candidate solutions (chromosomes) evolves over successive generations toward better regions of the search space.

### Core Mechanism
1. **Initialization**: A random population of candidate solutions is generated within the search bounds.
2. **Selection**: Fitter individuals are preferentially selected (e.g., tournament or roulette wheel selection) to act as parents.
3. **Crossover & Mutation**: Offspring are produced by combining parent genes (crossover) and introducing small random perturbations (mutation) to maintain diversity and avoid local optima.
4. **Elitism**: The best solution(s) are carried forward directly to ensure monotonic progress.

## Reference Research Paper
- **Title**: *Genetic Algorithm – an Approach to Solve Global Optimization Problems*
- **Authors**: Pratibha Bajpai and Dr. Manoj Kumar
- **Publication**: *Indian Journal of Computer Science and Engineering*, Vol. 1, No. 3, pp. 199–206 (`Genetic_Algorithm.pdf`)

## What Was Done for This Paper
Directly matching the global optimization benchmark highlighted in the paper (**Rastrigin's function**), we implemented a real-coded Genetic Algorithm in Python (`Untitled.ipynb`) to minimize the 2D Rastrigin function:
$$f(x, y) = 20 + x^2 + y^2 - 10\cos(2\pi x) - 10\cos(2\pi y)$$
- **Parameters**: `population_size = 100`, `generations = 300`, search bounds $[-5.12, 5.12]^2$, tournament selection (size 3), `crossover_rate = 0.9`, `mutation_rate = 0.15`, elitism enabled, `np.random.seed(42)`.
- **Observed Output** (`1WN24CS264_Genetic_Algorithm_output.png`):
  - **Best X**: `7.041174590198888e-08`
  - **Best Y**: `9.580248436025254e-11`
  - **Minimum Function Value**: `9.823253321883385e-13` (converging to the global minimum `0` at `(0, 0)`), accompanied by a fitness convergence plot across 300 generations.
