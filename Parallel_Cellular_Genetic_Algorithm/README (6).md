# Parallel Asynchronous Cellular Genetic Algorithm

## About the Algorithm
A Cellular Genetic Algorithm (CGA) is a decentralized variant of the Genetic Algorithm in which individuals are arranged on a 2D toroidal grid and can only mate with neighbors in their local neighborhood (e.g., von Neumann or Moore neighborhoods). This spatial structure slows the spread of dominant solutions, preserves population diversity longer, and naturally supports parallel execution across multiple worker threads/cores.

### Core Mechanism
1. **2D Grid Topology**: The population is structured as a $10 \times 10$ grid of cells.
2. **Local Neighborhood Selection**: Each cell interacts only with adjacent neighbors, allowing different niches to evolve concurrently.
3. **Parallel Asynchronous Updates**: Multiple workers evaluate and update grid cells concurrently without strict global synchronization barriers, improving scalability on multi-core processors.

## Reference Research Paper
- **Title**: *A New Parallel Asynchronous Cellular Genetic Algorithm for Scheduling in Grids*
- **Authors**: Frédéric Pinel, Bernabé Dorronsoro, and Pascal Bouvry (`a-new-parallel-asynchronous-cellular-genetic-algorithm-for-2t4jwxsq22.pdf`)

## What Was Done for This Paper
Drawing on the parallel cellular genetic algorithm architecture from the paper, we implemented a multi-worker **Parallel Cellular Genetic Algorithm** in Python with a 2D grid population:
- **Parameters**: `Population Size: 100`, `Grid Size: 10 x 10`, `Number of Workers: 4`, `Generations: 100`.
- **Observed Output** (`1WN24CS264_Parallel_Cellular_Genetic_Algorithm_output_1..2.png`):
  - **Initial Best Solution**: `[0.45465659, -1.44917963]` with Initial Best Fitness `2.3068342208907597`.
  - **Final Best X**: `-2.6746358190569794e-17`
  - **Final Best Y**: `-2.5926788947584554e-17`
  - **Minimum Fitness**: `1.3875660615908526e-33`, with a Best Fitness vs. Generation convergence plot.
