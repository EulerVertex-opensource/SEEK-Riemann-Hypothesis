---
type: lemma
title: "Rowwise upper bound for the diagram weight"
status: draft
source:
  kind: note
depends_on: [grh_diagram_weight_apply, grh_card_x, grh_n_mono, grh_kappa_le, grh_nat_le_of_has_log_bound]
uses_definitions: [grh_diagram_weight, grh_rank_at, grh_data_x, grh_data_kappa, grh_data_k, grh_data_w, grh_data_b1, grh_data_b2, grh_data_h2, grh_data_n, grh_data_h, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.diagramWeight_le_by_index"
  module: "New.Columns.SizeEstimates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/SizeEstimates.lean"
  lines: "43-48"
  statement_hash: "e72669889474"
  proof_hash: "0a3c93fe7d4c"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and write the quantities of $`D`$ without reference to $`D`$. Let $`j\in\mathbb N`$ satisfy $`j< m`$. For every infinite place $`\tau`$ of $`E`$ and every row index $`i\in\mathbb N`$, let $`W(\tau,i)=\lambda_{N,\kappa}(\tau,i)`$ be the [diagram weight](../definitions/grh_diagram_weight.md) at $`(\tau,i)`$ formed from the constant row type $`X_{j+1}`$, through $`N(\tau)=|I_{X_{j+1}}|`$, and the [column multiplicities](../definitions/grh_data_kappa.md) $`\kappa`$. Equivalently, $`W(\tau,i)=\sum_{i< q<|I_{X_{j+1}}|}\kappa_\tau(q)`$, where the sum is over natural-number heights. Then

```math
W(\tau,i)\le h_2^2+
\begin{cases}
\kappa_\tau(1)+b_1+b_2,& i=0,\\
w_0(\tau),&0< i< k,\\
0,&0< i\text{ and }k\le i.
\end{cases}
```

## Proof

By the [coordinate formula for the diagram weight](grh_diagram_weight_apply.md), the definition of the [rank](../definitions/grh_rank_at.md) $`|n_\tau|`$ at a place, and the [cardinality of the basis index set](grh_card_x.md), the sum for $`W(\tau,i)`$ runs over the natural numbers $`q`$ with $`i< q< N`$, where $`N=n_{j+1}`$. Since $`j< m`$, we have $`j+1\le m`$, so the [monotonicity of the rank sequence](grh_n_mono.md) gives $`N\le n_m`$.

The height $`q=1`$ can occur in the sum only when $`i=0`$, so its contribution is at most $`\mathbf 1_{i=0}\kappa_\tau(1)`$. For every other height, the [upper bound for the modified column count](grh_kappa_le.md), with its replacement value at height $`1`$ set to zero, gives $`\kappa_\tau(q)\le \mathbf 1_{q=k}w_1(\tau)+h`$. There are at most $`N`$ heights in the sum, since they all belong to $`\{0,\ldots,N-1\}`$. The $`w_1(\tau)`$ term can occur at most once, and it requires $`i< k`$. Thus

```math
W(\tau,i)\le \mathbf 1_{i=0}\kappa_\tau(1)+\mathbf 1_{i< k}w_1(\tau)+Nh.
```

By the definition of the [weight](../definitions/grh_data_w.md) $`w`$, we have $`w_1(\tau)=w_0(\tau)+h`$, and $`w_0(\tau)`$ is either $`b_1+h_2`$ or $`b_2+h_2`$, according to whether $`\tau`$ is thick. Since $`h=2h_2`$, for $`i=0`$ the term $`\mathbf 1_{i< k}w_1(\tau)`$ is at most $`b_1+b_2+2h`$. For $`0< i< k`$ it equals $`w_0(\tau)+h`$, and for $`0< i`$ with $`k\le i`$ it is zero. In each case, the stated row-dependent term therefore bounds $`W(\tau,i)`$ up to an additive error of at most $`(N+2)h\le(n_m+2)h`$.

This error can also be bounded by [comparison of natural numbers from logarithmic size bounds](grh_nat_le_of_has_log_bound.md). The same numerical bound follows directly from the conditions on $`D`$. Put $`u=\exp(\log x/2)`$. The power condition $`m=2^{e+1}`$ (for some $`e\in\mathbb N`$) and the size interval $`\sqrt x\le m\le2\sqrt x`$ give $`2\le m\le 2u`$, hence $`u\ge1`$. By the size interval $`x^5\le r\le3x^5`$, $`r\ge\exp(5\log x)=u^{10}\ge u`$, so $`m\le 2r`$. Also $`r\ge3`$, since $`r=3^{e'+1}`$ for some $`e'\in\mathbb N`$. The definitions give $`t=5r`$, $`n_m=k+m(t+1)`$, and $`k=\max(r+1-m,0)\le r+1`$. It follows that

```math
n_m+2\le r+1+2r(5r+1)+2=10r^2+3r+3\le12r^2,
```

where the last inequality uses $`3r\le r^2`$ and $`3\le r^2`$. Since $`r^6\ge 3^6\ge24`$ and $`h_2=r^8`$, we get $`2(n_m+2)\le24r^2\le r^8=h_2`$. Multiplying by $`h_2`$ gives $`(n_m+2)h\le h_2^2`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/SizeEstimates.lean#L43-L48)

```lean
/-- For j < m, row i (from 0) of the weight on X_{j+1} at τ has length at most h₂² plus: κ_τ(1)
+ b₁ + b₂ if i = 0, w_0(τ) if 0 < i < k, and nothing otherwise. -/
lemma diagramWeight_le_by_index {j} (hj : j < D.m) τ i :
  diagramWeight (rankAt (D.X (j + 1))) D.κ (τ, i) ≤ ite (i = 0)
  (D.κ τ 1) (ite (i < D.k) (D.w 0 τ) 0) + (ite (i = 0) (D.b₁ + D.b₂) 0 + D.h₂ ^ 2) := by
  grw [diagramWeight_apply, rankAt, card_X, n_mono _ hj, (ite_self _).ge.trans (κ_le ..)]
  simp [tsub_mul]
  grind [(D.nat_le_of_hasLogBound : (D.n D.m + 2) * D.h ≤ D.h₂ ^ 2)]
```
