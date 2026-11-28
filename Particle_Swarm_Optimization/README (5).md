# Particle Swarm Optimization (PSO)

## About the Algorithm
Particle Swarm Optimization (PSO) is a swarm-intelligence metaheuristic inspired by the social flocking behavior of birds and schooling of fish. Each candidate solution is modeled as a **particle** moving through the search space with a position and velocity updated using both its own best-known position (**cognitive** component, $p_{\text{best}}$) and the swarm's overall best-known position (**social** component, $g_{\text{best}}$).

### Core Mechanism
1. **Velocity Update**:
   $$v_i(t+1) = w \cdot v_i(t) + c_1 r_1 (p_{\text{best}, i} - x_i(t)) + c_2 r_2 (g_{\text{best}} - x_i(t))$$
2. **Position Update**: $x_i(t+1) = x_i(t) + v_i(t+1)$, clamped to search bounds.
3. **Best Tracking**: Each particle updates $p_{\text{best}, i}$ and the swarm updates $g_{\text{best}}$ whenever a better fitness value is found.

## Reference Research Paper
- **Title**: *Particle Swarm Optimization for Continuous Function Optimization Problems*
- **Author**: Muhlis Özdemir
- **Publication**: *International Journal of Applied Mathematics, Electronics and Computers (IJAMEC)*, Vol. 5, No. 3, pp. 47–52, 2017 (`particle swarm.pdf`)

## What Was Done for This Paper
In line with the paper's continuous function optimization formulation, we implemented PSO in Python (and also explored PSO-based feature selection in `Untitled.ipynb`):
- **Observed Output** (`1WN24CS264_Particle_Swarm_Optimization_output.png`):
  - **Best Position `(x)`**: `2.999831`
  - **Minimum Function Value**: `-3.0` (converging to the global minimum of the piecewise objective at $x = 3$).
