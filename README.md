# Genetic Algorithm for Job Scheduling Problem

A comprehensive implementation and analysis of Genetic Algorithms (GA) applied to the Job Scheduling Problem (JSP), comparing different chromosome representations and optimization strategies.

##  Overview

The **Job Scheduling Problem (JSP)** is a classic NP-hard optimization problem where the objective is to allocate N jobs to M machines while minimizing the **makespan** (total completion time). This project implements and compares two different genetic algorithm approaches:

- **Binary Representation**: Priority-based encoding where jobs are assigned binary priorities
- **Permutation Representation**: Direct job sequence encoding

##  Problem Description

### Key Components

- **Jobs and Operations**: Each job consists of operations that must be performed in a specific order
- **Machines**: M machines available for processing, each handling one operation at a time
- **Processing Times**: Fixed processing time for each job-operation-machine combination
- **Constraints**:
  - Sequence dependency (operations must follow a specific order)
  - Machine availability (no parallel processing on same machine)
  - No preemption (operations cannot be interrupted)

### Objective

Minimize the **makespan**: the total time required to complete all jobs across all machines.

##  Genetic Algorithm Implementation

### Representations

#### 1. Binary Representation
- Encodes job priorities as binary values (0 = high priority, 1 = low priority)
- Requires genotype-to-phenotype mapping
- **Example**: `[0, 1, 0, 1]` → Jobs [0, 2] scheduled first, then [1, 3]

#### 2. Permutation Representation
- Direct encoding of job sequence
- No decoding required
- **Example**: `[2, 0, 3, 1]` → Process jobs in order: Job 2 → Job 0 → Job 3 → Job 1

### Genetic Operators

#### Parent Selection
- **Tournament Selection**: Selects best individual from random pool
- **Roulette Wheel Selection**: Probability-based selection proportional to fitness

#### Crossover Operators
- **Binary**:
  - One-Point Crossover
  - Uniform Crossover
- **Permutation**:
  - Order Crossover (OX)

#### Mutation Operators
- **Binary**:
  - Bit Flip Mutation
- **Permutation**:
  - Swap Mutation
  - Scramble Mutation

#### Survivor Selection
- **Elitist Selection**: Preserves best individuals across generations

##  Experimental Setup

### Default Configuration
- **Jobs (N)**: 300
- **Machines (M)**: 10
- **Population Size**: 200
- **Generations**: 50
- **Crossover Rate**: 0.9
- **Mutation Rate**: 0.01

### Experiments Conducted

1. **Configuration Comparison**: Testing various combinations of selection mechanisms, crossover operators, and mutation strategies
2. **Parameter Tuning**: Analyzing impact of population size, crossover rate, and mutation rate
3. **Scalability Analysis**: Evaluating performance with varying numbers of jobs and machines
4. **Representation Comparison**: Head-to-head comparison of binary vs permutation encoding

##  Usage

### Requirements

```bash
pip install numpy matplotlib pandas
```

### Running the Experiments

```python
# Binary GA Configuration
parent_selection = tournament_selection(3)
crossover = one_point_crossover
mutation = bit_flip_mutation
survivor_selection = elitist_selection(2)

# Run Binary GA
best_schedule, best_makespan, fitness_progress = binary_ga(
    parent_selection, crossover, mutation, survivor_selection
)

# Permutation GA Configuration
parent_selection = tournament_selection(3)
crossover = order_crossover
mutation = swap_mutation
survivor_selection = elitist_selection(2)

# Run Permutation GA
best_schedule, best_makespan, fitness_progress = permutation_ga(
    parent_selection, crossover, mutation, survivor_selection
)
```

##  Results

### Performance Metrics

The algorithms are evaluated based on:
- **Solution Quality**: Final makespan achieved
- **Convergence Rate**: Speed of reaching near-optimal solutions
- **Consistency**: Performance stability across multiple runs (5+ executions per configuration)
- **Scalability**: Performance with increasing problem size

### Sample Results (300 jobs, 10 machines, 50 generations)

| Representation | Best Makespan | Configuration |
|----------------|---------------|---------------|
| Binary | 3199.0 | Tournament(3), One-Point Crossover, Bit Flip |
| Permutation | 3266.0 | Tournament(3), Order Crossover, Swap Mutation |

*Note: Results may vary based on random initialization*

##  Project Structure

```
.
├── P1_GA_Job_Scheduling_students_Luis_Miguel.ipynb  # Main implementation
├── Report.pdf                                        # Detailed analysis and results
└── README.md                                         # This file
```

##  Key Findings

- **Binary representation** generally achieves better makespan values due to more flexible search space
- **Tournament selection** provides good balance between exploration and exploitation
- **Elitist selection** crucial for maintaining solution quality across generations
- **Mutation rate** of 0.01 provides optimal balance between exploration and convergence
- Performance degrades gracefully with increasing problem complexity

##  Applications

The Job Scheduling Problem and these GA implementations have real-world applications in:

- **Manufacturing Systems**: Task scheduling in factories with multiple workstations
- **Cloud Computing**: Virtual machine allocation in data centers
- **Healthcare**: Surgery and diagnostic procedure scheduling
- **Logistics**: Vehicle and delivery route allocation

##  Authors

- Luís
- Miguel

##  License

This project was developed as part of an academic assignment for IAIN (Inteligência Artificial e Inovação).

##  Acknowledgments

This implementation is based on classical genetic algorithm theory and job scheduling optimization techniques, developed as part of coursework in Artificial Intelligence and Innovation.

---

**Note**: For detailed experimental results, analysis, and conclusions, please refer to `Report.pdf`.
