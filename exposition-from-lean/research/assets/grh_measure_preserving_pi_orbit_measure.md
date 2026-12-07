---
type: lemma
title: "Measure preservation for finite products of the subgroup orbit map"
status: draft
source:
  kind: note
depends_on: [grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u]
uses_definitions: [grh_orbit_measure, grh_shape_2, grh_has_cutoff, grh_middle_gram, grh_split_gram]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Filling.measurePreserving_pi_orbitMeasure"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "25-28"
---

## Statement

Let $`\mathfrak s`$ be a [filling shape](../definitions/grh_shape_2.md) and let $`G_1`$ be the complex unitary group of the full [split Gram matrix](../definitions/grh_split_gram.md) with the shape's $`\varrho`$ hyperbolic planes and [middle block](../definitions/grh_middle_gram.md) $`T_1=\mathrm{diag}(I_\kappa,-1)`$. Let $`A \le G_1`$ be a subgroup with a $`\sigma`$-finite Haar measure $`\nu`$ that is right-invariant and invariant under inversion. Assume the left multiplication action of $`A`$ on $`G_1`$ [admits a cutoff](../definitions/grh_has_cutoff.md) with respect to $`\nu`$, meaning there exists a measurable $`\beta\colon G_1\to[0,\infty]`$ such that
```math
\int_A^{-} \beta(ax)\,\mathrm d\nu(a) = 1 \qquad \text{for every } x\in G_1.
```

Let $`P`$ be a finite index set. Denote by $`\mu_{\mathrm{orb}}`$ the [orbit measure](../definitions/grh_orbit_measure.md) on $`G_1`$ associated to $`\nu`$ and the Haar volume on $`G_1`$. Then the coordinatewise multiplication map
```math
(x, a) \longmapsto \bigl(p \mapsto a(p)\,x(p)\bigr), \qquad (G_1)^P \times A^P \longrightarrow (G_1)^P,
```
is measure-preserving from the product measure $`\bigl(\bigotimes_{p\in P} \mu_{\mathrm{orb}}\bigr) \otimes \bigl(\bigotimes_{p\in P} \nu\bigr)`$ to the product Haar volume on $`(G_1)^P`$.

## Proof

Write $`\mu`$ for the volume on $`G_1`$ and $`\beta`$ for the chosen cutoff defining $`\mu_{\mathrm{orb}}=\beta\mu`$. The split Gram matrix is a Hermitian involution because it exchanges the two outer blocks and acts by $`\mathrm{diag}(I,-1)`$ on the middle block. Thus $`\mu`$ is $`\sigma`$-finite by [the Cayley-chart measure, parts 1 and 6](grh_compact_dual_haar_measure.md), and left translations preserve it by [the left Haar property](grh_is_haar_measure_haar_u.md).

The map $`T(x,a)=ax`$ is measurable by continuity of subgroup inclusion and multiplication. Put $`S=\{y:\beta(y)=\infty\}`$, which is measurable since $`\beta`$ is measurable. For each $`x`$, the cutoff integral $`\int_A\beta(ax)\,d\nu(a)=1`$ gives $`\nu\{a:ax\in S\}=0`$. For each $`a`$, left invariance gives $`\mu\{x:ax\in S\}=\mu(S)`$. Tonelli's theorem for $`\mu`$ and $`\nu`$, applied to $`\mathbf 1_S(ax)`$, therefore gives
```math
0=\int_{G_1}\nu\{a:ax\in S\}\,d\mu(x)
 =\int_A\mu\{x:ax\in S\}\,d\nu(a)=\mu(S)\nu(A).
```
The cutoff integral at $`x=1`$ is positive, so $`\nu(A)>0`$. Hence $`\mu(S)=0`$, and absolute continuity of $`\beta\mu`$ with respect to $`\mu`$ gives $`\mu_{\mathrm{orb}}(S)=0`$.

If $`(E_n)`$ is a countable cover of $`G_1`$ by measurable sets of finite $`\mu`$-measure, the sets $`E_n\cap\{\beta\le m\}`$ for positive integers $`m`$ have orbit measure at most $`m\mu(E_n)`$ and cover $`G_1\setminus S`$. Together with $`S`$ they give the required cover.

For a Borel set $`B\subseteq G_1`$, Tonelli's theorem and the substitution $`y=ax`$ for fixed $`a`$ give
```math
\begin{aligned}
T_*(\mu_{\mathrm{orb}}\otimes\nu)(B)
&=\int_A\int_{G_1}\mathbf 1_B(ax)\,\beta(x)\,d\mu(x)\,d\nu(a)\\
&=\int_B\left(\int_A\beta(a^{-1}y)\,d\nu(a)\right)d\mu(y).
\end{aligned}
```
Inversion invariance of $`\nu`$ turns the inner integral into $`\int_A\beta(ay)\,d\nu(a)=1`$ by the cutoff identity. Hence $`T_*(\mu_{\mathrm{orb}}\otimes\nu)=\mu`$.

Take the finite product of these maps over $`p\in P`$ and precompose with the inverse of the canonical measure-preserving equivalence $`(G_1 \times A)^P \simeq (G_1)^P \times A^P`$. This inverse sends $`(x,a)`$ to $`p\mapsto(x(p),a(p))`$, giving the stated map. When $`P=\varnothing`$, each empty product carries unit point mass.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L25-L28)

```lean
lemma measurePreserving_pi_orbitMeasure {P} [Fintype P] :
  MeasurePreserving (fun p ↦ (p.2 · |>.1) * p.1) (.prod (.pi fun _
  ↦ orbitMeasure ν volume) (.pi fun _ ↦ ν)) (@volume (P → 𝔰.G₁) _) := (measurePreserving_pi _ _
  fun _ ↦ measurePreserving_orbitMeasure).comp (measurePreserving_arrowProdEquivProdArrow ..).symm
```
