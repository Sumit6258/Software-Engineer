---
title: "Mathematics for Computer Science"
type: "subject-index"
part: 1
subject: 2
---

# 2. Mathematics for Computer Science

> [Home](../../../README.md) › [Part I — Computer Science Foundations](../index.md) › Subject 2

- **Status:** In progress (62 of 101 syllabus topics have a drafted lesson)
- **Source tags:** Beginner → Research level
- **Syllabus size:** 10 chapters, 101 topics

## Introduction

The mathematical toolkit behind algorithms, graphics, cryptography, AI and quantum computing: discrete mathematics, logic, graph theory, linear algebra, probability, statistics, calculus and numerical methods.

> Mathematics is particularly important for algorithms, graphics, AI, cryptography, scientific computing and quantum computing.

## Learning outcomes

After working through this subject you should be able to:

- Write and critique proofs by induction, contradiction and contrapositive
- Count with permutations, combinations and recurrences
- Compute with vectors and matrices and interpret eigenvalues, probability distributions and gradients

## Prerequisites

None. This subject can be started without knowledge of another subject in this library.

## Beginner-to-advanced progression

The chapters below follow the order of the source syllabus, which moves from foundational to advanced material. Colour shows documentation status (grey = not started, amber = in progress, green = drafted or better).

```mermaid
flowchart TD
    C1["1. Basic mathematics (9)"] --> C2["2. Discrete mathematics (10)"] --> C3["3. Mathematical logic (10)"] --> C4["4. Graph theory (11)"] --> C5["5. Linear algebra (12)"] --> C6["6. Probability (10)"] --> C7["7. Statistics (11)"] --> C8["8. Calculus (9)"] --> C9["9. Numerical mathematics (7)"] --> C10["10. Advanced mathematics (12)"]
    classDef ns fill:#eceff1,stroke:#78909c,color:#263238;
    classDef ip fill:#fff8e1,stroke:#f9a825,color:#263238;
    classDef dr fill:#e8f5e9,stroke:#2e7d32,color:#1b2a1d;
    class C1 dr;
    class C2 dr;
    class C3 dr;
    class C4 dr;
    class C5 dr;
    class C6 dr;
    class C7 ns;
    class C8 ns;
    class C9 ns;
    class C10 ns;
```

## Chapters and topics

### Chapter 1: Basic mathematics

9 topics · status: **Drafted**

Chapter index: [Chapter 1](01-basic-mathematics/index.md)

- [Arithmetic, Fractions, Percentages and Ratios](01-basic-mathematics/01-arithmetic-fractions-percentages-and-ratios.md) — The everyday arithmetic of computing: integer division and remainders, rounding, exact fractions, percentages and ratios, and the places where a computer's arithmetic differs from the arithmetic taught at school. *(Drafted)*
- [Exponents and Logarithms](01-basic-mathematics/02-exponents-and-logarithms.md) — Powers and their inverse, logarithms: the laws of exponents, exponential growth, fast and modular exponentiation, and why logarithms count bits, digits and the halvings of a binary search. *(Drafted)*
- [Algebra, Equations and Functions](01-basic-mathematics/03-algebra-equations-and-functions.md) — Algebra as arithmetic with unknowns: solving linear and quadratic equations and pairs of equations, solving inequalities, and functions with their domain, range, composition and inverse, including the difference between a mathematical function and a function in code. *(Drafted)*

<details><summary>Syllabus topics in this chapter (9)</summary>

- `02.01.01` Arithmetic — [Arithmetic, Fractions, Percentages and Ratios](01-basic-mathematics/01-arithmetic-fractions-percentages-and-ratios.md)
- `02.01.02` Fractions — [Arithmetic, Fractions, Percentages and Ratios](01-basic-mathematics/01-arithmetic-fractions-percentages-and-ratios.md)
- `02.01.03` Percentages — [Arithmetic, Fractions, Percentages and Ratios](01-basic-mathematics/01-arithmetic-fractions-percentages-and-ratios.md)
- `02.01.04` Ratios — [Arithmetic, Fractions, Percentages and Ratios](01-basic-mathematics/01-arithmetic-fractions-percentages-and-ratios.md)
- `02.01.05` Exponents — [Exponents and Logarithms](01-basic-mathematics/02-exponents-and-logarithms.md)
- `02.01.06` Logarithms — [Exponents and Logarithms](01-basic-mathematics/02-exponents-and-logarithms.md)
- `02.01.07` Algebra — [Algebra, Equations and Functions](01-basic-mathematics/03-algebra-equations-and-functions.md)
- `02.01.08` Equations and inequalities — [Algebra, Equations and Functions](01-basic-mathematics/03-algebra-equations-and-functions.md)
- `02.01.09` Functions — [Algebra, Equations and Functions](01-basic-mathematics/03-algebra-equations-and-functions.md)

</details>

### Chapter 2: Discrete mathematics

10 topics · status: **Drafted**

Chapter index: [Chapter 2](02-discrete-mathematics/index.md)

- [Sets, Relations and Functions](02-discrete-mathematics/01-sets-relations-and-functions.md) — The basic structures of discrete mathematics: sets and their operations, relations and their properties including equivalence relations and partial orders, and functions with their one-to-one and onto properties, explored with short Python programs. *(Drafted)*
- [Sequences, Permutations and Combinations](02-discrete-mathematics/02-sequences-permutations-and-combinations.md) — Sequences and their sums, and the art of counting: the rules of sum and product, permutations and combinations with and without repetition, Pascal's triangle and the binomial theorem, and how quickly counts grow. *(Drafted)*
- [Mathematical Induction and Recurrence Relations](02-discrete-mathematics/03-induction-and-recurrence-relations.md) — How to prove a statement about every whole number by induction, and how to describe and solve recurrence relations, with the costs of Tower of Hanoi, naive Fibonacci, binary search and merge sort as worked examples. *(Drafted)*
- [The Pigeonhole Principle and Inclusion-Exclusion](02-discrete-mathematics/04-pigeonhole-and-inclusion-exclusion.md) — Two counting principles with far-reaching consequences: the pigeonhole principle, which forces repeats and collisions, and inclusion-exclusion, which counts a union correctly, with applications to hashing, compression, derangements and onto functions. *(Drafted)*

<details><summary>Syllabus topics in this chapter (10)</summary>

- `02.02.01` Sets — [Sets, Relations and Functions](02-discrete-mathematics/01-sets-relations-and-functions.md)
- `02.02.02` Relations — [Sets, Relations and Functions](02-discrete-mathematics/01-sets-relations-and-functions.md)
- `02.02.03` Functions — [Sets, Relations and Functions](02-discrete-mathematics/01-sets-relations-and-functions.md)
- `02.02.04` Sequences — [Sequences, Permutations and Combinations](02-discrete-mathematics/02-sequences-permutations-and-combinations.md)
- `02.02.05` Permutations — [Sequences, Permutations and Combinations](02-discrete-mathematics/02-sequences-permutations-and-combinations.md)
- `02.02.06` Combinations — [Sequences, Permutations and Combinations](02-discrete-mathematics/02-sequences-permutations-and-combinations.md)
- `02.02.07` Mathematical induction — [Mathematical Induction and Recurrence Relations](02-discrete-mathematics/03-induction-and-recurrence-relations.md)
- `02.02.08` Recurrence relations — [Mathematical Induction and Recurrence Relations](02-discrete-mathematics/03-induction-and-recurrence-relations.md)
- `02.02.09` Pigeonhole principle — [The Pigeonhole Principle and Inclusion-Exclusion](02-discrete-mathematics/04-pigeonhole-and-inclusion-exclusion.md)
- `02.02.10` Inclusion-exclusion principle — [The Pigeonhole Principle and Inclusion-Exclusion](02-discrete-mathematics/04-pigeonhole-and-inclusion-exclusion.md)

</details>

### Chapter 3: Mathematical logic

10 topics · status: **Drafted**

Chapter index: [Chapter 3](03-mathematical-logic/index.md)

- [Propositional Logic and Logical Equivalence](03-mathematical-logic/01-propositional-logic-and-logical-equivalence.md) — Propositions and the connectives not, and, or, exclusive or, implication and if and only if; truth tables, tautologies and logical equivalence; implication and its converse, inverse and contrapositive; valid and invalid arguments; and satisfiability. *(Drafted)*
- [Predicate Logic, Quantifiers and First-Order Logic](03-mathematical-logic/02-predicate-logic-quantifiers-and-first-order-logic.md) — Predicates and the quantifiers for all and there exists: evaluating them over finite domains, nesting and negating them, translating English into logic, writing relation properties as quantified sentences, and first-order logic as the language of specifications and database queries. *(Drafted)*
- [Proof Techniques and Formal Reasoning](03-mathematical-logic/03-proof-techniques-and-formal-reasoning.md) — What a proof is and how to write one: direct proof, proof by contrapositive, proof by contradiction, cases and counterexamples, followed by rules of inference, formal proofs that a program can check, and the difference between truth and derivability. *(Drafted)*

<details><summary>Syllabus topics in this chapter (10)</summary>

- `02.03.01` Propositional logic — [Propositional Logic and Logical Equivalence](03-mathematical-logic/01-propositional-logic-and-logical-equivalence.md)
- `02.03.02` Predicate logic — [Predicate Logic, Quantifiers and First-Order Logic](03-mathematical-logic/02-predicate-logic-quantifiers-and-first-order-logic.md)
- `02.03.03` First-order logic — [Predicate Logic, Quantifiers and First-Order Logic](03-mathematical-logic/02-predicate-logic-quantifiers-and-first-order-logic.md)
- `02.03.04` Quantifiers — [Predicate Logic, Quantifiers and First-Order Logic](03-mathematical-logic/02-predicate-logic-quantifiers-and-first-order-logic.md)
- `02.03.05` Logical equivalence — [Propositional Logic and Logical Equivalence](03-mathematical-logic/01-propositional-logic-and-logical-equivalence.md)
- `02.03.06` Proof techniques — [Proof Techniques and Formal Reasoning](03-mathematical-logic/03-proof-techniques-and-formal-reasoning.md)
- `02.03.07` Direct proof — [Proof Techniques and Formal Reasoning](03-mathematical-logic/03-proof-techniques-and-formal-reasoning.md)
- `02.03.08` Contradiction — [Proof Techniques and Formal Reasoning](03-mathematical-logic/03-proof-techniques-and-formal-reasoning.md)
- `02.03.09` Contrapositive — [Proof Techniques and Formal Reasoning](03-mathematical-logic/03-proof-techniques-and-formal-reasoning.md)
- `02.03.10` Formal reasoning — [Proof Techniques and Formal Reasoning](03-mathematical-logic/03-proof-techniques-and-formal-reasoning.md)

</details>

### Chapter 4: Graph theory

11 topics · status: **Drafted**

Chapter index: [Chapter 4](04-graph-theory/index.md)

- [Graphs: Vertices, Edges, Directions and Weights](04-graph-theory/01-graphs-directed-undirected-and-weighted.md) — Graphs as vertices joined by edges: undirected, directed and weighted graphs, degree and the handshake lemma, complete graphs, walks and reachability, and the edge list, adjacency list and adjacency matrix representations. *(Drafted)*
- [Trees, Cycles and Connected Components](04-graph-theory/02-trees-cycles-and-connected-components.md) — Connected components and how to find them, cycles and directed acyclic graphs with topological order, trees and their equivalent characterizations, Cayley's formula, rooted and binary trees, and spanning trees with Kruskal's algorithm. *(Drafted)*
- [Bipartite Graphs, Coloring and Planar Graphs](04-graph-theory/03-bipartite-graphs-coloring-and-planar-graphs.md) — Bipartite graphs and the odd-cycle test, matchings and Hall's condition, proper coloring and the chromatic number with greedy coloring, and planar graphs with Euler's formula, the bounds it implies, and the five regular polyhedra. *(Drafted)*
- [Eulerian and Hamiltonian Paths and Network Flow](04-graph-theory/04-eulerian-hamiltonian-paths-and-network-flow.md) — Euler trails that use every edge once and the degree criterion that decides them, Hamiltonian cycles that visit every vertex once and why they are hard, and network flow with the max-flow min-cut theorem, the Edmonds-Karp algorithm and bipartite matching. *(Drafted)*

<details><summary>Syllabus topics in this chapter (11)</summary>

- `02.04.01` Vertices and edges — [Graphs: Vertices, Edges, Directions and Weights](04-graph-theory/01-graphs-directed-undirected-and-weighted.md)
- `02.04.02` Directed and undirected graphs — [Graphs: Vertices, Edges, Directions and Weights](04-graph-theory/01-graphs-directed-undirected-and-weighted.md)
- `02.04.03` Weighted graphs — [Graphs: Vertices, Edges, Directions and Weights](04-graph-theory/01-graphs-directed-undirected-and-weighted.md)
- `02.04.04` Trees — [Trees, Cycles and Connected Components](04-graph-theory/02-trees-cycles-and-connected-components.md)
- `02.04.05` Cycles — [Trees, Cycles and Connected Components](04-graph-theory/02-trees-cycles-and-connected-components.md)
- `02.04.06` Connected components — [Trees, Cycles and Connected Components](04-graph-theory/02-trees-cycles-and-connected-components.md)
- `02.04.07` Bipartite graphs — [Bipartite Graphs, Coloring and Planar Graphs](04-graph-theory/03-bipartite-graphs-coloring-and-planar-graphs.md)
- `02.04.08` Graph coloring — [Bipartite Graphs, Coloring and Planar Graphs](04-graph-theory/03-bipartite-graphs-coloring-and-planar-graphs.md)
- `02.04.09` Planar graphs — [Bipartite Graphs, Coloring and Planar Graphs](04-graph-theory/03-bipartite-graphs-coloring-and-planar-graphs.md)
- `02.04.10` Eulerian and Hamiltonian paths — [Eulerian and Hamiltonian Paths and Network Flow](04-graph-theory/04-eulerian-hamiltonian-paths-and-network-flow.md)
- `02.04.11` Network flow — [Eulerian and Hamiltonian Paths and Network Flow](04-graph-theory/04-eulerian-hamiltonian-paths-and-network-flow.md)

</details>

### Chapter 5: Linear algebra

12 topics · status: **Drafted**

Chapter index: [Chapter 5](05-linear-algebra/index.md)

- [Scalars, Vectors and Matrices](05-linear-algebra/01-scalars-vectors-and-matrices.md) — Scalars, vectors and matrices; vector addition, scaling and the dot product with length, angle and projection; matrices, transposes and special matrices; and how to store them in code and check their rules exactly. *(Drafted)*
- [Matrix Multiplication and Transformations](05-linear-algebra/02-matrix-multiplication-and-transformations.md) — The matrix-vector and matrix-matrix products, their properties and cost, matrix powers and the Fibonacci numbers, and matrices as linear transformations: scaling, reflection, shear, rotation and translation by homogeneous coordinates. *(Drafted)*
- [Determinants, Eigenvalues and Eigenvectors](05-linear-algebra/03-determinants-eigenvalues-and-eigenvectors.md) — Determinants as signed scale factors and the test for invertibility, computed by cofactors and by elimination; eigenvalues and eigenvectors from the characteristic polynomial; diagonalization and matrix powers; and PageRank as an eigenvector problem. *(Drafted)*
- [Vector Spaces and Linear Independence](05-linear-algebra/04-vector-spaces-and-linear-independence.md) — Vector spaces and subspaces, span, linear independence, basis and dimension; Gaussian elimination, rank, nullspace and the rank-nullity theorem; solving linear systems; and vector spaces over GF(2), with the Hamming code and XOR parity. *(Drafted)*
- [Singular Value Decomposition and Tensors](05-linear-algebra/05-singular-value-decomposition-and-tensors.md) — The singular value decomposition of any matrix, its geometry, and best low-rank approximation; and tensors as multi-dimensional arrays, with outer products, contraction, broadcasting and Einstein summation. *(Drafted)*

<details><summary>Syllabus topics in this chapter (12)</summary>

- `02.05.01` Scalars — [Scalars, Vectors and Matrices](05-linear-algebra/01-scalars-vectors-and-matrices.md)
- `02.05.02` Vectors — [Scalars, Vectors and Matrices](05-linear-algebra/01-scalars-vectors-and-matrices.md)
- `02.05.03` Matrices — [Scalars, Vectors and Matrices](05-linear-algebra/01-scalars-vectors-and-matrices.md)
- `02.05.04` Matrix multiplication — [Matrix Multiplication and Transformations](05-linear-algebra/02-matrix-multiplication-and-transformations.md)
- `02.05.05` Matrix transformations — [Matrix Multiplication and Transformations](05-linear-algebra/02-matrix-multiplication-and-transformations.md)
- `02.05.06` Determinants — [Determinants, Eigenvalues and Eigenvectors](05-linear-algebra/03-determinants-eigenvalues-and-eigenvectors.md)
- `02.05.07` Eigenvalues — [Determinants, Eigenvalues and Eigenvectors](05-linear-algebra/03-determinants-eigenvalues-and-eigenvectors.md)
- `02.05.08` Eigenvectors — [Determinants, Eigenvalues and Eigenvectors](05-linear-algebra/03-determinants-eigenvalues-and-eigenvectors.md)
- `02.05.09` Vector spaces — [Vector Spaces and Linear Independence](05-linear-algebra/04-vector-spaces-and-linear-independence.md)
- `02.05.10` Linear independence — [Vector Spaces and Linear Independence](05-linear-algebra/04-vector-spaces-and-linear-independence.md)
- `02.05.11` Singular value decomposition — [Singular Value Decomposition and Tensors](05-linear-algebra/05-singular-value-decomposition-and-tensors.md)
- `02.05.12` Tensor algebra — [Singular Value Decomposition and Tensors](05-linear-algebra/05-singular-value-decomposition-and-tensors.md)

</details>

### Chapter 6: Probability

10 topics · status: **Drafted**

Chapter index: [Chapter 6](06-probability/index.md)

- [Random Variables and Probability Distributions](06-probability/01-random-variables-and-probability-distributions.md) — Sample spaces, events and the axioms of probability; random variables, mass functions and distribution functions; the uniform, Bernoulli, binomial and geometric distributions; and continuous random variables with the normal distribution. *(Drafted)*
- [Conditional Probability, Bayes' Theorem and Independence](06-probability/02-conditional-probability-bayes-theorem-and-independence.md) — Conditional probability, the multiplication rule and the law of total probability; Bayes' theorem with the base-rate fallacy, the Monty Hall problem and a naive Bayes spam filter; and independent events, including pairwise versus mutual independence and the reliability of systems. *(Drafted)*
- [Expected Value, Variance and Standard Deviation](06-probability/03-expected-value-variance-and-standard-deviation.md) — Expected value and linearity of expectation, variance and standard deviation, Markov's and Chebyshev's inequalities, the law of large numbers and the central limit theorem, and the expected running time of randomized quicksort. *(Drafted)*
- [Markov Chains and Bayesian Inference](06-probability/04-markov-chains-and-bayesian-inference.md) — Markov chains with transition matrices, multi-step probabilities, stationary distributions and absorbing chains such as the gambler's ruin; and Bayesian inference, updating a prior with data, with grid and Beta posteriors and the effect of the prior. *(Drafted)*

<details><summary>Syllabus topics in this chapter (10)</summary>

- `02.06.01` Random variables — [Random Variables and Probability Distributions](06-probability/01-random-variables-and-probability-distributions.md)
- `02.06.02` Probability distributions — [Random Variables and Probability Distributions](06-probability/01-random-variables-and-probability-distributions.md)
- `02.06.03` Conditional probability — [Conditional Probability, Bayes' Theorem and Independence](06-probability/02-conditional-probability-bayes-theorem-and-independence.md)
- `02.06.04` Bayes' theorem — [Conditional Probability, Bayes' Theorem and Independence](06-probability/02-conditional-probability-bayes-theorem-and-independence.md)
- `02.06.05` Independent events — [Conditional Probability, Bayes' Theorem and Independence](06-probability/02-conditional-probability-bayes-theorem-and-independence.md)
- `02.06.06` Expected values — [Expected Value, Variance and Standard Deviation](06-probability/03-expected-value-variance-and-standard-deviation.md)
- `02.06.07` Variance — [Expected Value, Variance and Standard Deviation](06-probability/03-expected-value-variance-and-standard-deviation.md)
- `02.06.08` Standard deviation — [Expected Value, Variance and Standard Deviation](06-probability/03-expected-value-variance-and-standard-deviation.md)
- `02.06.09` Markov chains — [Markov Chains and Bayesian Inference](06-probability/04-markov-chains-and-bayesian-inference.md)
- `02.06.10` Bayesian inference — [Markov Chains and Bayesian Inference](06-probability/04-markov-chains-and-bayesian-inference.md)

</details>

### Chapter 7: Statistics

11 topics · status: **Not started**

*Planned location:* `docs/01-computer-science-foundations/02-mathematics-for-computer-science/07-statistics/`. No lessons yet.

<details><summary>Syllabus topics in this chapter (11)</summary>

- `02.07.01` Descriptive statistics — *not started*
- `02.07.02` Inferential statistics — *not started*
- `02.07.03` Sampling — *not started*
- `02.07.04` Hypothesis testing — *not started*
- `02.07.05` Confidence intervals — *not started*
- `02.07.06` Correlation — *not started*
- `02.07.07` Regression — *not started*
- `02.07.08` ANOVA — *not started*
- `02.07.09` Statistical significance — *not started*
- `02.07.10` Experimental design — *not started*
- `02.07.11` Bayesian statistics — *not started*

</details>

### Chapter 8: Calculus

9 topics · status: **Not started**

*Planned location:* `docs/01-computer-science-foundations/02-mathematics-for-computer-science/08-calculus/`. No lessons yet.

<details><summary>Syllabus topics in this chapter (9)</summary>

- `02.08.01` Limits — *not started*
- `02.08.02` Continuity — *not started*
- `02.08.03` Differentiation — *not started*
- `02.08.04` Integration — *not started*
- `02.08.05` Partial derivatives — *not started*
- `02.08.06` Multivariable calculus — *not started*
- `02.08.07` Gradients — *not started*
- `02.08.08` Gradient descent — *not started*
- `02.08.09` Vector calculus — *not started*

</details>

### Chapter 9: Numerical mathematics

7 topics · status: **Not started**

*Planned location:* `docs/01-computer-science-foundations/02-mathematics-for-computer-science/09-numerical-mathematics/`. No lessons yet.

<details><summary>Syllabus topics in this chapter (7)</summary>

- `02.09.01` Numerical approximation — *not started*
- `02.09.02` Numerical integration — *not started*
- `02.09.03` Numerical differentiation — *not started*
- `02.09.04` Error analysis — *not started*
- `02.09.05` Floating-point errors — *not started*
- `02.09.06` Numerical optimization — *not started*
- `02.09.07` Iterative algorithms — *not started*

</details>

### Chapter 10: Advanced mathematics

12 topics · status: **Not started**

*Planned location:* `docs/01-computer-science-foundations/02-mathematics-for-computer-science/10-advanced-mathematics/`. No lessons yet.

<details><summary>Syllabus topics in this chapter (12)</summary>

- `02.10.01` Information theory — *not started*
- `02.10.02` Entropy — *not started*
- `02.10.03` Combinatorial optimization — *not started*
- `02.10.04` Operations research — *not started*
- `02.10.05` Game theory — *not started*
- `02.10.06` Number theory — *not started*
- `02.10.07` Abstract algebra — *not started*
- `02.10.08` Group theory — *not started*
- `02.10.09` Differential equations — *not started*
- `02.10.10` Convex optimization — *not started*
- `02.10.11` Stochastic processes — *not started*
- `02.10.12` Computational geometry — *not started*

</details>

## Recommended reading order

1. Chapter 1 — [Basic mathematics](01-basic-mathematics/index.md)
2. Chapter 2 — [Discrete mathematics](02-discrete-mathematics/index.md)
3. Chapter 3 — [Mathematical logic](03-mathematical-logic/index.md)
4. Chapter 4 — [Graph theory](04-graph-theory/index.md)
5. Chapter 5 — [Linear algebra](05-linear-algebra/index.md)
6. Chapter 6 — [Probability](06-probability/index.md)
7. Chapter 7 — Statistics
8. Chapter 8 — Calculus
9. Chapter 9 — Numerical mathematics
10. Chapter 10 — Advanced mathematics

Within a chapter, read lessons in numeric order. Pick the later chapters only when the earlier ones feel comfortable; the syllabus orders them from fundamental to advanced.

## Related subjects

- [9. Data Structures and Algorithms (DSA)](../../02-programming-and-software-development/09-data-structures-and-algorithms/index.md)
- [35. Mathematics for Machine Learning](../../09-artificial-intelligence-and-machine-learning/35-mathematics-for-machine-learning/index.md)
- [31. Cybersecurity and Software Security](../../07-software-quality-and-cybersecurity/31-cybersecurity-and-software-security/index.md)
- [54. Quantum Computing](../../10-specialized-software-engineering-domains/54-quantum-computing/index.md)

## Suggested practical projects

- Matrix operations and Gaussian elimination from scratch
- Monte Carlo simulations of probability puzzles

*Full project write-ups (requirements, architecture, stages, tests, extensions) are planned; see [ROADMAP.md](../../../ROADMAP.md).*

---

**Previous subject:** [1. Computer Fundamentals](../01-computer-fundamentals/index.md) · **Up:** [Part I](../index.md) · **Next subject:** [3. Digital Logic and Computer Organization](../03-digital-logic-and-computer-organization/index.md)
