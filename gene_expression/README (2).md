# Gene Expression Programming (GEP)

## About the Algorithm
Gene Expression Programming (GEP) is an evolutionary algorithm that evolves computer programs and mathematical expressions. Unlike standard Genetic Algorithms (fixed-length linear chromosomes) or Genetic Programming (parse trees directly), GEP separates genotype and phenotype:
1. **Genotype**: Fixed-length linear symbolic strings (chromosomes) composed of a *head* (functions and terminals) and a *tail* (terminals only), guaranteeing syntactically valid structures.
2. **Phenotype**: Expression Trees (ETs) decoded via breadth-first Karva notation, which are evaluated against a fitness function.
3. **Evolution**: Standard genetic operators (selection, mutation, transposition, and recombination) operate on the linear chromosomes while fitness is measured on the decoded expressions.

## Research Paper
*No research paper PDF is included in this folder.*

## What Was Done
We implemented **Gene Expression Programming for Symbolic Regression** to discover the underlying polynomial equation from sample input-output data points:
- **Chromosome**: `*++/**aaaaaa`
- **Decoded Expression**: `(((a/a)+(a*a))*((a*a)+a))`
- **Simplified Final Equation**: $y = a^4 + a^3 + a^2 + a$
- **Observed Output** (`1WN24CS264_Gene_Expression_Programming_output.png`):
  - Evaluated across 10 test inputs (`2.81, 6, 7.043, 8, 10, 11.38, 12, 14, 15, 20`), achieving `Fitness: 100` on every input and **Total Fitness: `1000`**.
