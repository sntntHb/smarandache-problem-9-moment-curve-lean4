# FORM-21610: Refutation of Smarandache's Unsolved Problem 9 (`arXiv:math/0010143`)

[![Verify Lean 4](https://github.com/sntntHb/smarandache-problem-9-moment-curve-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/smarandache-problem-9-moment-curve-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264760.svg)](https://doi.org/10.5281/zenodo.25264760)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234960-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4960)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Source Problem
From Florentin Smarandache, *"Thirty-Six Unsolved Problems in Number Theory"*, [`arXiv:math/0010143`](https://arxiv.org/abs/math/0010143) (DOI: `10.48550/arxiv.math/0010143`), **Unsolved Problem 9** (p. 11):

- **(a)** Let $m \ge 5$ be an integer. Find a minimum $n$ (depending on $m$) having the property: no matter how one chooses $n$ points in space, four by four non-coplanar, there exist $m$ ones among these which belong to a surface of a sphere.
- **(b)** Same question for an arbitrary spatial figure (for example: cone, cube, etc.).
- **(c)** Similar problems in plane (for $m \ge 4$, and the points: three by three non-collinear).

## Resolution Summary
We prove that no such $n$ exists for **Problem 9(a) (all $m \ge 5$) and Problem 9(c) (all $m \ge 4$), and we also refute Problem 9(b)** for every polyhedron / union of $F$ planes with $m \ge 3F + 1$ (in particular, every cube for $m \ge 19$).

1. Problem 9(a) (3D Spheres, all $m \ge 5$): Over any ordered commutative ring $R$ with $0 < 1$ (including $\mathbb{R}$, $\mathbb{Q}$, $\mathbb{Z}$), for any $n \in \mathbb{N}$, the $n$ points on the 3D moment curve (twisted cubic)
   $$P_k = (k+1,\ (k+1)^2,\ (k+1)^3) \in R^3 \qquad (k = 0, 1, \dots, n-1)$$
   are pairwise distinct, four-by-four non-coplanar, and have at most $4$ points on any sphere (beating the naive Bézout bound of $6$). The proof uses the exact divided-difference identity for complete homogeneous symmetric polynomials $`h_d(x_1,\dots,x_k)`$ and the sum-of-squares identity
   $$2\,h_2(t_1,t_2,t_3,t_4,t_5) = \left(\sum_{i=1}^5 t_i\right)^2 + \sum_{i=1}^5 t_i^2 \ge 0,$$
   which forces the 4th divided difference of any sphere equation restricted to $(t, t^2, t^3)$ to equal $`1 + h_2(t_1,t_2,t_3,t_4,t_5) \ge 1 > 0`$.
2. Problem 9(c) (2D Circles, all $m \ge 4$): For any $n \in \mathbb{N}$, the $n$ points on the positive half-parabola
   $$Q_k = (k+1,\ (k+1)^2) \in R^2 \qquad (k = 0, 1, \dots, n-1)$$
   are pairwise distinct, three-by-three non-collinear, and have at most $3$ points on any circle (the 3rd divided difference of any circle equation restricted to $(t, t^2)$ is $`t_1 + t_2 + t_3 + t_4 > 0`$).
3. **Problem 9(b) (Polyhedra / Cubes):** By pigeonhole, for any $F \in \mathbb{N}$ and any $m \ge 3F + 1$ (e.g. $m \ge 19$ for any cube, $F = 6$), no $m$ distinct points of $`P_0, \dots, P_{n-1}`$ lie on any union of $F$ planes.

## Files
- `SmarandacheProblem9.lean` — Self-contained pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, 1,370 lines) formalizing all theorems from first principles.
- `lean-toolchain` — Specifies `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable stdlib-only Python verification script (exact rational determinants, algebraic identity checks, source hygiene audit, Lean 4 compilation, and `#print axioms` verification).
- `REPORT.md` — Detailed technical report and literature audit.

## Verification
```bash
python verify_all.py
```
All theorems compile with zero errors, zero warnings, and standard Lean axioms only (`[propext, Quot.sound]` for 9(a) and 9(c); `[propext, Classical.choice, Quot.sound]` for 9(b)).
