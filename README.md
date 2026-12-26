# Recurrence on a transient graph under vanishing decreases of conductance

**Zhouding Liu** · Research preprint · 6 pages

[Read the paper](Transient_Graph.pdf) · [LaTeX source](Transient_Graph.tex) · [Li and Park, Question 7.4](https://arxiv.org/html/2609.28848v2#S7)

## Question

If deterministic edge conductances decrease to an irreducible transient network and remain within a fixed factor of the initial values, must the changing walk be transient? [Li and Park](https://arxiv.org/abs/2609.28848v2) had given a counterexample without the fixed-factor condition.

## Theorem 1.1

**No.** For every $0<\alpha<1$ there is a deterministic schedule on a fixed simple graph of maximum degree three. All edges start at one. All frozen networks, including the limit, are transient. The changing walk almost surely visits every vertex infinitely often, from every start.

- Each change decreases one previously unchanged edge. One can use just the values $1$ and $\alpha$, even for $\alpha$ arbitrarily close to one.
- A second version keeps all values in $[\alpha,1]$ and makes the successive decreases tend to zero, with uniform convergence on the whole graph.
- The examples work for discrete time and both constant-speed and variable-speed continuous time. Any lower bounds on the gaps between changes can be specified before the graph is built.

## Method

A finite-energy flow follows the top of a sequence of strips. A short right step lowers a second coordinate, whereas long steps preserve it. At each record the walk tends to move down. A superharmonic power for the truncated Cauchy kernel with exponent strictly above one half makes this effect accumulate. The bottom gives access to a ray leading back to the origin.

[Almost sure escape on a recurrent graph](https://github.com/ffxrqyzby954-create/Decreasing-Networks) treats the other direction of the problem. The two papers share the bounded-degree construction. Each includes the necessary estimates.

This is an AI-assisted, unrefereed proof. Independent checks of the record estimates, the unchanged bottom links and the deterministic schedule are welcome.

Build with `latexmk -pdf Transient_Graph.tex` using TeX Live.

**Keywords** — random walks in changing environments, transience, recurrence, decreasing conductances, bounded degree, uniform ellipticity, Cauchy kernel, dynamic networks.
