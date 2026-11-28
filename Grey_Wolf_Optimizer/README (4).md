# Grey Wolf Optimizer (GWO)

## About the Algorithm
Grey Wolf Optimizer (GWO) is a swarm-intelligence metaheuristic inspired by the strict social leadership hierarchy and cooperative hunting behavior of grey wolves (*Canis lupus*) in nature.

### Core Mechanism
1. **Leadership Hierarchy**: Solutions are ranked into four levels: **Alpha ($\alpha$)** (best solution), **Beta ($\beta$)** (second best), **Delta ($\delta$)** (third best), and **Omega ($\omega$)** (remaining candidates).
2. **Hunting Phases**:
   - *Searching for prey (Exploration)*: Wolves diverge when $|A| > 1$ to explore the search space.
   - *Encircling prey*: Positions are updated relative to $\alpha$, $\beta$, and $\delta$ using coefficient vectors $\vec{A}$ and $\vec{C}$, while parameter $a$ decreases linearly from `2` to `0`.
   - *Attacking prey (Exploitation)*: Wolves converge toward the prey when $|A| < 1$.

## Reference Research Paper
- **Title**: *Grey Wolf Optimizer*
- **Authors**: Seyedali Mirjalili, Seyed Mohammad Mirjalili, and Andrew Lewis
- **Publication**: *Advances in Engineering Software* (Elsevier), Vol. 69, pp. 46–61, 2014 (`Grey-wolf-optimizer.pdf`)

## What Was Done for This Paper
Based on the paper's unimodal benchmark function optimization, we implemented GWO in Python (`GWO()`) for 100 iterations to minimize a 2D continuous benchmark function:
- **Observed Output** (`1WN24CS264_Grey_Wolf_Optimizer_output_1..4.png`):
  - Fitness drops rapidly from `6.15447` at Iteration 1 to `1.5098e-13` by Iteration 25, and reaches `9.559421611699259e-30` at Iteration 100.
  - **Best Position**: `[-2.30573294e-15, -2.05985855e-15]`
  - **Minimum Fitness**: `9.559421611699259e-30`, plotted as a convergence curve over 100 iterations.
