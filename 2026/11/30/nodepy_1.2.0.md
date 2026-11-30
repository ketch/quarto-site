---
title: NodePy Release version 1.2.0
date: '2026-11-30'
categories:
- nodepy
- numerical-analysis
- python
- Runge-Kutta-methods
- software-distribution
---

I've just released a new version of my package NodePy, which is devoted to analysis of numerical ODE solvers. It's a substantial update: it modernizes the test framework, fixes the auto-generation of the docs, and includes a number of important bug fixes. It also overhauls how order conditions are handled. Previously, the order conditions were stored as automatically generated Python code: two modules totaling about 73,000 lines. Those modules turned out to be incomplete. They were missing some conditions of orders 11–14, so NodePy could report an order higher than a method actually has. Now the order conditions are evaluated directly from the structure of the rooted trees, and the generated modules have been removed. This is also much faster: checking the order of Feagin's 14th-order method takes about a quarter of a second, and exact computations of error coefficients are up to about 40 times faster than before. Rooted trees can now be generated for any number of nodes (previously the limit was 10). The new release can be obtained from GitHub, or automatically via package managers from PyPI.

One rather interesting thing did come up in preparing the release.  The package includes
some optimal SSP Runge-Kutta methods, including a 5-stage, 3rd-order and a 5-stage 4th-order method
from the [2002 paper of Spiteri & Ruuth](https://doi.org/10.1137/S0036142901389025).
Because the method coefficients are listed only up to a finite precision in the paper,
they also satisfy the order conditions only to a finite precision.  I decided to see if
Claude (Opus 5.5) could find exact expressions for these coefficients.

Because the methods are obtained by solving an optimization problem subject to a set of polynomial equalities and inequalities,
the set of optimal methods must include some whose coefficients are algebraic numbers.  Typically these are roots of low-degree polynomials
(often rational numbers) with moderately-sized integer coefficients.  

Claude found that there is a 2-parameter family of optimal 5-stage, 3rd-order SSP methods
with the same sparsity pattern as the published method.
Their SSP coefficient is the unique real root of
    $$
      P(r) = r^3 - 5r^2 + 10r - 10 = 0,
    $$
    that is,
    $$
      r = \frac{5 + \sqrt[3]{35+15\sqrt{6}} - \sqrt[3]{15\sqrt{6}-35}}{3}
        = 2.650629191439388218880800967426\ldots
    $$
The coefficients are then rational functions of $r$ and the two free parameters.  What was even nicer is that there's
a member of the family that lies close to the values given in the paper but has two additional
vanishing Shu-Osher coefficients, so I replaced the method from the paper with that candidate.

Then I asked Claude to do the same for the 5-stage, 4th-order case.  The main difference I expected
was that in this second case there is just one isolated solution; that's because after
the sparsity of the canonical Shu-Osher form is accounted for, there are
eight free parameters and eight order conditions to satisfy.  Surprisingly,
Claude found, using the Gröbner basis solver `msolve` together with high-precision numerics,
that the SSP coefficient is the root of an irreducible polynomial of degree 167,
with integer coefficients of up to about 95 digits!
This was quite a shock, given the simplicity of the conditions that determine it.
