---
type: lemma
title: "Discharging the size bounds for a filling datum"
status: draft
source:
  kind: note
depends_on: [grh_bessel_degree_pos, grh_unip_covolume_pos, grh_pow_le_tail_scale, grh_mass_pos]
uses_definitions: [grh_filling_g, grh_tail_scale, grh_bessel_energy, grh_main_energy, grh_unip_covolume, grh_reduced_image, grh_g_res, grh_bessel_index, grh_column_dim, grh_bessel_degree]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.of_size_bounds"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "288-293"
  statement_hash: "b6629636a684"
  proof_hash: "d734dd7723f7"
---

## Statement

Let $`\mathfrak s`$ be a shape, let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$. Write $`g`$ for the [product of the level primes](../definitions/grh_filling_g.md) and $`N`$ for the prime of $`S`$, the natural-number parameters. Write $`b`$ for the real scale, $`\tau_S`$ for the [tail scale](../definitions/grh_tail_scale.md), $`d_1(S)`$ for the [Bessel energy](../definitions/grh_bessel_energy.md), $`d_{\mathrm{main}}`$ for the [main energy](../definitions/grh_main_energy.md), and $`\nu=d_{\mathrm{unip}}(S)`$ for the [unipotent covolume](../definitions/grh_unip_covolume.md), the real parameters. Let $`\overline{\mathsf S}=\mathrm{red}(\mathsf S\cap K^{\mathrm{lat}})`$ be the [reduced image](../definitions/grh_reduced_image.md) of the Bessel subgroup, the image under reduction of the intersection of the finite adelic Bessel subgroup $`\mathsf S`$ with the lattice stabilizer $`K^{\mathrm{lat}}`$ of $`S`$. Its cardinality is taken in $`\mathbb N`$.

For every proposition $`P`$, suppose the following nested implication holds.

```math
\begin{aligned}
(2\le g)&\ \Longrightarrow\ (2\le\tau_S)\ \Longrightarrow\ (1000\le b)\ \Longrightarrow\ (2\le b)\\
&\ \Longrightarrow\ (0\le d_1(S))\ \Longrightarrow\ (0\le d_{\mathrm{main}})\ \Longrightarrow\ (0< N)\\
&\ \Longrightarrow\ (0<\nu)\ \Longrightarrow\ (0< b)\ \Longrightarrow\ (1\le b)\\
&\ \Longrightarrow\ (0<|\overline{\mathsf S}|)\ \Longrightarrow\ P.
\end{aligned}
```

Then $`P`$ holds.

## Proof

Write $`g_i`$ for the level primes of $`S`$, $`i\in\{0,1\}`$. Both $`g_i`$ are prime by the filling data, so each is at least $`2`$. Thus $`g=g_0g_1\ge4\ge2`$. The filling data require $`N`$ to be prime, which gives $`0< N`$. They also give $`1000\le b`$, which implies $`2\le b`$, $`0< b`$, and $`1\le b`$.

Set $`n=\varrho+1`$, $`k=|\kappa|`$, and $`f=\#\mathrm{Inf}(E)`$, the number of infinite places of $`E`$. The distinguished index $`k_0`$ gives $`k\ge1`$, and the filling data give $`k\le f`$. Since $`n\ge1`$ and $`f\ge1`$, the exponent $`e=1`$ satisfies $`e\le 10^5 n^9 f`$. Applying [the bound on powers of the filling parameter by the tail scale](grh_pow_le_tail_scale.md) with this exponent gives $`b=b^1\le\tau_S`$, so $`2\le\tau_S`$.

The [residue group](../definitions/grh_g_res.md) $`\mathsf G_S`$ is a product over the two finite sets of chosen places of general linear groups on the finite [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$. Each residue field is finite. Each general linear group is therefore finite, since its matrices form a subset of the matrices indexed by this finite basis over a finite field. Hence the subgroup $`\overline{\mathsf S}`$ is finite. It contains the identity, so its natural-number cardinality is positive.

Let $`C=\dim_{\mathrm{col}}S\in\mathbb N`$ be the [column dimension](../definitions/grh_column_dim.md). By the definition of the Bessel energy, $`d_1(S)=|\overline{\mathsf S}|C`$, with both factors viewed as real numbers. Both are nonnegative. By the definition of the main energy,

```math
d_{\mathrm{main}}=\frac{C^2}{\deg S\,\mathrm{mass}(E,r)},
```

where $`\deg S`$ is the [global Bessel degree](../definitions/grh_bessel_degree.md) and $`r`$ is the rank of the shape. The numerator is nonnegative, and the denominator is positive by [the positivity of the Bessel degree](grh_bessel_degree_pos.md) and the positivity of the mass. Thus $`0\le d_{\mathrm{main}}`$. Finally, [the positivity of the unipotent covolume](grh_unip_covolume_pos.md) gives $`0<\nu`$. Applying the assumed implication to these eleven facts in the displayed order yields $`P`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L288-L293)

```lean
lemma of_size_bounds {p : Prop} (h : 2 ≤ S.g → 2 ≤ S.tailScale → 1000 ≤ S.b → 2 ≤ S.b → 0 ≤
  S.besselEnergy → 0 ≤ S.mainEnergy → 0 < S.N →
  0 < S.unipCovolume → 0 < S.b → 1 ≤ S.b → 0 < .card (S.reducedImage besselS) → p) : p := by
  have : 0 ≤ S.mainEnergy := div_nonneg (by simp) (mul_pos S.besselDegree_pos (mass_pos ..)).le
  apply h <;> simp [this, besselEnergy, field, two_le_iff,
    Nat.Prime.ne_one, unipCovolume_pos] <;> grind [S.pow_le_tailScale NeZero.one_le, thousand_le_b]
```
