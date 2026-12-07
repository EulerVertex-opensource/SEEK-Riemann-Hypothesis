---
type: lemma
title: "Quadratic cost of transferring grid periods"
status: draft
source:
  kind: note
depends_on: [grh_has_route_succ, grh_costs_squares_mul]
uses_definitions: [grh_has_route, grh_ds_kernel, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_grid_datum, grh_is_tidy, grh_grid_period, grh_grid_form, grh_grid_signs, grh_costs_squares, grh_is_fit_family, grh_prime_padic_iso, grh_height_le]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridPeriod_climb"
  module: "New.Exchange.CrudeRows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeRows.lean"
  lines: "109-116"
  statement_hash: "ccfbd53bb624"
  proof_hash: "5fa4ba4b4a71"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`m`$ be its number of lifts. Let $`j\in\mathbb N`$ satisfy $`j\le m`$. Write $`\mathcal T=\mathrm{Twist}^{(m)}`$ for the set of $`m`$-fold [twists](../definitions/grh_m_fold_twist.md) and $`(\mathbb C^{\mathcal S_\vartheta})^{*}`$ for the space of [grid data](../definitions/grh_grid_datum.md) at twist $`\vartheta`$, the complex linear functionals on complex-valued functions of edge tuples. A grid datum family $`A`$ assigns $`A_\vartheta\in(\mathbb C^{\mathcal S_\vartheta})^{*}`$ to every $`\vartheta\in\mathcal T`$. Tidiness of order $`n`$ at stage $`i`$ means that the datum is [tidy](../definitions/grh_is_tidy.md) of order $`n`$ on the edge set $`\mathsf E_i`$ of stage-$`i`$ path edges.

For $`0\le i\le m`$, write $`\mathscr P_i(A;y,g)`$ for the [grid period](../definitions/grh_grid_period.md) at stage $`i`$. Its input $`y=(\vartheta,(\Xi,\phi))`$ ranges over the fixed domain $`Y=\mathcal T\times(\mathcal F_{\mathrm{false}}(0,m)\times\mathcal F_{\mathrm{true}}(0,m))`$, where $`\mathcal F_z(0,m)`$ is the [form space](../definitions/grh_grid_form.md) at node $`(0,m)`$ of grid $`z`$. Write $`\pi(y)=\vartheta`$. The variable $`g`$ ranges over the archimedean unitary group $`G_i=G_\infty(E,\epsilon^{0}_{\mathrm{true},i,i})`$, with $`\epsilon^{0}_{\mathrm{true},i,i}`$ the [signs](../definitions/grh_grid_signs.md) at the node $`(\mathrm{true},i,i)`$. For $`T:Y\to\mathbb C`$, put
```math
\mathcal P_i(A,T)\iff \forall g\in G_i\;\exists\beta\in\mathbb C\;\forall y\in Y,\quad \mathscr P_i(A;y,g)=\beta T(y).
```

There exists a function $`d:\mathcal T\to\mathbb C^\times`$ that [costs](../definitions/grh_costs_squares.md) $`2j^2`$ squares. That is, for every [fit family](../definitions/grh_is_fit_family.md) $`\theta:\mathcal I\to\mathcal T`$, with $`\mathcal I`$ the [set of prime-indexed isomorphisms](../definitions/grh_prime_padic_iso.md), the family $`\iota\mapsto |d(\theta(\iota))/d(1)|^{-2}`$ [has height at most](../definitions/grh_height_le.md) $`(2j^2)(2t\,x^{999})`$, where $`1`$ is the trivial twist. For every $`n\in\mathbb N`$ and every grid datum family $`\Lambda`$ that is tidy of order $`n`$ at stage $`0`$ at every twist, there exists a grid datum family $`\Phi`$ that is tidy of order $`n+2j^2`$ at stage $`j`$ at every twist and satisfies
```math
\forall T:Y\to\mathbb C,\qquad \mathcal P_j(\Phi,T)\ \Longrightarrow\ \mathcal P_0\!\left(\Lambda,y\mapsto \frac{T(y)}{d(\pi(y))}\right).
```

## Proof

Fix $`P`$ and $`D`$ and induct on $`j`$, proving the assertion for every $`j\le m`$. For $`j=0`$, take the constant unit function $`d=1`$, which costs zero squares. Given $`n`$ and $`\Lambda`$, take $`\Phi=\Lambda`$. The order is unchanged since $`n+2\cdot 0^2=n`$, and division by $`d(\pi(y))=1`$ leaves every value of $`T`$ unchanged. Thus the required implication holds for every $`T`$.

Suppose the assertion holds at $`k`$ and $`k+1\le m`$. Then $`k\le m`$ and $`k< m`$. The induction hypothesis gives a multiplier $`c:\mathcal T\to\mathbb C^\times`$ for the route from stage $`0`$ to stage $`k`$ at cost $`2k^2`$. By [the successor route](grh_has_route_succ.md) applied to $`k< m`$, there is a multiplier $`b:\mathcal T\to\mathbb C^\times`$ for the route from stage $`k`$ to stage $`k+1`$ at cost $`4k+2`$. Use the pointwise product $`d=bc`$. The identity
```math
2k^2+(4k+2)=2(k+1)^2
```
allows [the multiplicativity of square costs](grh_costs_squares_mul.md) to be applied to $`b`$ and $`c`$, showing that $`d`$ costs $`2(k+1)^2`$ squares. Both multipliers are available before choosing the order or the input family.

Given $`n`$ and a family $`\Lambda`$ tidy of order $`n`$ at stage $`0`$ at every twist, apply the induction hypothesis to obtain an intermediate family $`\Psi`$ tidy of order $`n+2k^2`$ at stage $`k`$ at every twist. Apply the successor route to $`\Psi`$ at that order. It gives a family $`\Phi`$ tidy of order $`(n+2k^2)+(4k+2)=n+2(k+1)^2`$ at stage $`k+1`$ at every twist.

Now let $`T:Y\to\mathbb C`$ satisfy $`\mathcal P_{k+1}(\Phi,T)`$. The successor route gives $`\mathcal P_k(\Psi,T_b)`$ for the function $`T_b(y)=T(y)/b(\pi(y))`$. The implication supplied with $`\Psi`$ by the induction hypothesis applies to $`T_b`$ and yields $`\mathcal P_0(\Lambda,y\mapsto T_b(y)/c(\pi(y)))`$. Pointwise,
```math
\frac{T_b(y)}{c(\pi(y))}=\frac{T(y)}{b(\pi(y))c(\pi(y))}=\frac{T(y)}{d(\pi(y))}.
```
This is the required implication for the chosen $`\Phi`$ and every $`T`$, completing the induction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeRows.lean#L109-L116)

```lean
/-- For j ≤ m there is a `Data.HasRoute` of cost 2j² from path 0 to path j: tidy data of order
n give tidy data of order n + 2j², and if the new periods are multiples of T, the old are
multiples of T/d. -/
lemma Data.gridPeriod_climb {j} (h : j ≤ D.m) : D.HasRoute zero_le h (2 * j * j) := by
  induction' j with j i
  · use 1, .one, fun _ ↦ (⟨·, ·, by simp⟩)
  obtain ⟨⟨c, g, X⟩, d, g', H⟩ := i (by lia), D.hasRoute_succ h
  use d * c, g'.mul g (by lia), (X · · · |>.elim fun Φ ⟨q, X⟩ ↦ (H _ Φ q).imp fun _ ↦
    .imp (by grind) (by simpa [div_div] using X _ <| · · ·))
```
