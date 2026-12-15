# Technical Report — FORM-21610 (`arXiv:math/0010143`, Unsolved Problem 9)

## 1. Target Problem & Scope
- **Paper:** Florentin Smarandache, *"Thirty-Six Unsolved Problems in Number Theory"*, `arXiv:math/0010143` (DOI: `10.48550/arxiv.math/0010143`), p. 11.
- **Problem:** **Unsolved Problem 9**:
  - **(a)** Let $m \ge 5$ be an integer. Find a minimum $n$ (depending on $m$) having the property: no matter how one chooses $n$ points in space, four by four non-coplanar, there exist $m$ ones among these which belong to a surface of a sphere.
  - **(b)** Same question for an arbitrary spatial figure (for example: cone, cube, etc.).
  - **(c)** Similar problems in plane (for $m \ge 4$, and the points: three by three non-collinear).
- **Exclusions Respected:** Completely distinct from Problem 27 conjecture (ii) and Problem 34 Case 12.
- **Status Classification:** `SOLVED_PART` (complete refutation of Problem 9(a) for all $m \ge 5$ and Problem 9(c) for all $m \ge 4$, plus refutation of Problem 9(b) for every $F$-face polyhedron with $m \ge 3F+1$ including cubes for $m \ge 19$; general non-polyhedral figures in 9(b) and the remaining problems in the 36-problem collection remain open).

## 2. Literature Audit (2000–2026)
Targeted searches across arXiv, ResearchGate, Semantic Scholar, *Smarandache Notions Journal*, *Scientia Magna*, MathOverflow, and OEIS confirmed:
- Problem 30 ($\forall a, b \in \mathbb{N}^, \exists c: \varphi(a)\varphi(b) = \varphi(c)$) was *rejected** because $22 \cdot 22 = 484 = \varphi(23)\varphi(23)$ being a nontotient is already well-known in the literature.
- Problem 28 ($`\sum 1/a_n \le 2`$ for 3-AP-free sequences) was **rejected** because Gerver (1977) and Wróblewski (1984) already proved $`\sup \sum 1/a_n > 3.0079`$.
- **Problem 9** (also appearing as "Surface points" in *Only Problems, Not Solutions!*) has **no prior published proof or disproof** through December 2026.
- While Bézout's theorem gives the standard upper bound of $2 \cdot 3 = 6$ intersections between a sphere and the twisted cubic $(t, t^2, t^3)$ (which does not rule out $m = 5$ or $m = 6$), our exact divided-difference + sum-of-squares proof establishes the **sharp bound of at most 4 intersections** over every ordered commutative ring, refuting Problem 9(a) for all $m \ge 5$.

## 3. Mathematical Proof Architecture
Let $R$ be any ordered commutative ring with $0 < 1$ (including $\mathbb{R}$, $\mathbb{Q}$, $\mathbb{Z}$, and every ordered field).

### 3.1 Complete Homogeneous Symmetric Polynomials & Divided Differences
Define $`h_d(xs)`$ recursively for $d \in \mathbb{N}$ and $xs \in \mathrm{List}\ R$:
- $`h_0(xs) = 1`$,
- $`h_{d+1}([]) = 0`$,
- $`h_{d+1}(x :: xs) = x \cdot h_d(x :: xs) + h_{d+1}(xs)`$.

We prove two exact ring identities by induction (requiring zero divisions and zero calculus):
1. **Divided-Difference Identity (`hSym_sub`):**
   $$h_{d+1}(x :: xs) - h_{d+1}(y :: xs) = (x - y) \cdot h_d(x :: y :: xs).$$
2. **Sum-of-Squares Identity (`two_mul_hSym_two`):**
   $$2 \cdot h_2(xs) = (h_1(xs))^2 + \sum_{x \in xs} x^2.$$
   Consequently, $`1 + h_2(xs) \neq 0`$ (`one_add_hSym_two_ne_zero`), since $`2(1 + h_2(xs)) = 2 + (h_1(xs))^2 + \sum x^2 \ge 2 > 0`$.

### 3.2 Problem 9(a): 3D Moment Curve vs. Planes and Spheres
For any $n \in \mathbb{N}$, define $`P_k = (k+1, (k+1)^2, (k+1)^3) \in R^3`$ (`config3 n`).
- **4-by-4 Non-Coplanarity (`moment3_non_coplanar`):** Any plane $Ax + By + Cz + D = 0$ restricted to $(t, t^2, t^3)$ yields $`C h_3([t]) + B h_2([t]) + A h_1([t]) + D h_0([t]) = 0`$. Three sequential applications of `hSym_sub` at 4 distinct parameters $`t_1, t_2, t_3, t_4`$ force $C = B = A = 0$, contradicting non-degeneracy.
- **Sharp Non-Cosphericity (`moment3_no_five_on_sphere`):** Any sphere $`(x - c_x)^2 + (y - c_y)^2 + (z - c_z)^2 = r^2`$ expands to $x^2 + y^2 + z^2 + Ax + By + Cz + D = 0$. Restricted to $(t, t^2, t^3)$, this is $`h_6([t]) + h_4([t]) + C h_3([t]) + (B+1) h_2([t]) + A h_1([t]) + D h_0([t]) = 0`$. Four sequential applications of `hSym_sub` at 5 distinct parameters $`t_1, \dots, t_5`$ yield $`h_2([t_5, t_4, t_3, t_2, t_1]) + 1 = 0`$, contradicting `one_add_hSym_two_ne_zero`.
- **Conclusion (`refutation_problem_9a`):** For every $m \ge 5$ and every $n \in \mathbb{N}$, $`P_0, \dots, P_{n-1}`$ are $n$ distinct points, four-by-four non-coplanar, with no $m$ distinct points on any sphere.

### 3.3 Problem 9(c): 2D Positive Half-Parabola vs. Lines and Circles
For any $n \in \mathbb{N}$, define $`Q_k = (k+1, (k+1)^2) \in R^2`$ (`config2 n`).
- **3-by-3 Non-Collinearity (`parabola2_non_collinear`):** Two applications of `hSym_sub` force $B = A = 0$.
- **Sharp Non-Concyclicity (`parabola2_no_four_pos_on_circle`):** Any circle restricted to $(t, t^2)$ yields $`h_4([t]) + (B+1) h_2([t]) + A h_1([t]) + D h_0([t]) = 0`$. Three applications of `hSym_sub` at 4 distinct positive parameters $`t_1, t_2, t_3, t_4 > 0`$ yield $`h_1([t_4, t_3, t_2, t_1]) = t_4 + t_3 + t_2 + t_1 = 0`$, contradicting positivity.
- **Conclusion (`refutation_problem_9c`):** For every $m \ge 4$ and every $n \in \mathbb{N}$, $`Q_0, \dots, Q_{n-1}`$ are $n$ distinct points, three-by-three non-collinear, with no $m$ distinct points on any circle.

### 3.4 Problem 9(b): Polyhedra and Cubes
- **Pigeonhole (`pigeonhole_four`):** Any function $\mathrm{Fin}\ m \to \mathrm{Fin}\ F$ with $m \ge 3F + 1$ has a fiber of size $\ge 4$.
- **Conclusion (`refutation_problem_9b_polyhedra`, `refutation_problem_9b_cube`):** For every $F \in \mathbb{N}$, $m \ge 3F + 1$ ($m \ge 19$ for cubes, $F = 6$), and $n \in \mathbb{N}$, no $m$ distinct points of `config3 n` lie on any union of $F$ planes.

## 4. Formal Verification & Metrics
- **Lean 4 file:** `SmarandacheProblem9.lean` (1,370 lines, pure Lean 4 `v4.36.0`, `Init`-only, zero external imports).
- **Python verifier:** `verify_all.py` (204 lines, stdlib-only).
- **Verified Theorems & Exact Axioms (`#print axioms`):**
  - `SmarandacheProblem9.moment3_non_coplanar`: `[propext, Quot.sound]`
  - `SmarandacheProblem9.moment3_no_five_on_sphere`: `[propext, Quot.sound]`
  - `SmarandacheProblem9.parabola2_non_collinear`: `[propext, Quot.sound]`
  - `SmarandacheProblem9.parabola2_no_four_pos_on_circle`: `[propext, Quot.sound]`
  - `SmarandacheProblem9.refutation_problem_9a`: `[propext, Quot.sound]`
  - `SmarandacheProblem9.refutation_problem_9c`: `[propext, Quot.sound]`
  - `SmarandacheProblem9.refutation_problem_9b_polyhedra`: `[propext, Classical.choice, Quot.sound]`
  - `SmarandacheProblem9.refutation_problem_9b_cube`: `[propext, Classical.choice, Quot.sound]`
  - `SmarandacheProblem9.refutation_problem_9a_int`: `[propext, Quot.sound]`
  - `SmarandacheProblem9.refutation_problem_9c_int`: `[propext, Quot.sound]`
- **Hygiene:** Zero custom axioms, zero external imports, zero metaprogramming (`macro`/`macro_rules`/`elab`), zero banned tokens.
