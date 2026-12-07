---
type: lemma
title: "A common complex gauge for two heads with a head-weight bound"
status: draft
source:
  kind: note
depends_on: [grh_ten_le]
uses_definitions: [grh_head_weight, grh_damped_power, grh_is_head, grh_real_place_sizes_gauge, grh_is_cut_pair, grh_real_place_sizes]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCutBessel.exists_gauge_isHead"
  module: "New.RealPlace.ComplexShells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexShells.lean"
  lines: "38-48"
  statement_hash: "51834f462c35"
  proof_hash: "2f2099aa0d31"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Write $`G_1`$ for the complex unitary group of the form with $`\varrho`$ hyperbolic planes, the identity form on $`X_0=\mathbb C^\kappa`$, and the form $`-1`$ on the line spanned by $`z`$. Let $`I`$ be a finite index set, let $`F,F_0:G_1\to\mathbb C^I`$ be continuous with $`\mathbb C^I`$ equipped with its Euclidean norm, and let $`\pi:U(X_0)\to U(\mathbb C^I)`$ be a monoid homomorphism. Let $`s,n\in\mathbb N`$ and $`\rho,b\in\mathbb R`$, and assume that $`F`$ is a cut Bessel function for these data: $`(F_0,F)`$ is a [cut pair](../definitions/grh_is_cut_pair.md) for $`(b,n,\pi)`$, with full function $`F_0`$ and cut function $`F`$, and $`\mathfrak s,\rho,s,b`$ satisfy the [numerical size conditions at a real place](../definitions/grh_real_place_sizes.md).

For any $`j\in\mathbb N`$, any sequences $`p,q:\mathbb N\to\mathbb C^\times`$, and any $`K\in\mathbb N`$, put

```math
P_l=\prod_{a=0}^{l-1}p(a),\qquad Q_l=\prod_{a=0}^{l-1}q(a),\qquad d_K(t)=t^K\min(1,t)^6,
```

the latter being the [damped power](../definitions/grh_damped_power.md), and consider the [head weights](../definitions/grh_head_weight.md)

```math
\Lambda^{\infty}_K(j,p)=\prod_{l=1}^{j}d_K(|P_l|^{-1}),\qquad \Lambda^{\infty}_K(j,q)=\prod_{l=1}^{j}d_K(|Q_l|^{-1}).
```

Empty products equal $`1`$. There exists a real $`L\ge\rho`$ such that $`p`$ and $`q`$ are both [heads of length](../definitions/grh_is_head.md) $`j`$ for the [closed-disk gauge](../definitions/grh_real_place_sizes_gauge.md) $`\mathsf G_L`$ of size $`L`$ constructed from the size conditions. This means that $`|P_l|^{-1}\le L`$ and $`|Q_l|^{-1}\le L`$ for every $`l\in\mathbb N`$ with $`l\le j`$. Moreover, for this same $`L`$, every real $`R\ge\rho`$ satisfying $`|P_l|\le R`$ and $`|Q_l|\le R`$ for all $`l\in\mathbb N`$ with $`l\le j`$ satisfies

```math
L^K\le R^{(K+6)(2j+1)}\Lambda^{\infty}_K(j,p)\Lambda^{\infty}_K(j,q).
```

## Proof

The [size conditions give](grh_ten_le.md) $`4\le\rho`$. For every $`L\ge\rho`$, the closed-disk gauge $`\mathsf G_L`$ has size-$`i`$ set $`\{z\in\mathbb C:|z|\le L^i\}`$. By the definition of a head, the head condition requires each inverse partial product through length $`j`$ to lie in the size-$`1`$ set. Since the partial products are units, their moduli are positive and $`|P_l^{-1}|=|P_l|^{-1}`$ and $`|Q_l^{-1}|=|Q_l|^{-1}`$. This yields the head conditions in the statement.

First, let $`M,R\ge1`$ and let $`x\in\mathbb C^\times`$ satisfy $`|x|\le R`$. Set $`t=|x|^{-1}`$. Then $`Rt\ge1`$. If $`t\le1`$, we have $`R^{K+6}d_K(t)=(Rt)^{K+6}\ge1\ge t^K`$. If $`t\ge1`$, we have $`R^{K+6}d_K(t)=R^{K+6}t^K\ge t^K\ge1`$. Thus the factor $`R^{K+6}d_K(t)`$ is at least both $`1`$ and $`t^K`$. Since $`M^K\ge1`$, multiplication by $`M^K`$ gives a bound for both $`M^K`$ and $`t^K`$. Powers with natural exponent are nondecreasing on the nonnegative reals, so

```math
\bigl(\max\{M,t\}\bigr)^K\le M^K R^{K+6}d_K(t).
```

We now induct on $`j`$, with $`p,q,K`$ fixed. At $`j=0`$, take $`L_0=\rho`$. Both inverse partial products have modulus $`1`$, so both head conditions hold. Both weights equal $`1`$. For every $`R\ge\rho`$, we have $`\rho^K\le R^K\le R^{K+6}`$ because $`R\ge1`$, giving the required bound.

Suppose $`L_j\ge\rho`$ satisfies the conclusions at length $`j`$. Set $`u=|P_{j+1}|^{-1}`$, $`v=|Q_{j+1}|^{-1}`$, and take

```math
M=\max\{L_j,u\},\qquad L_{j+1}=\max\{M,v\}.
```

Then $`L_{j+1}\ge L_j\ge\rho`$. The old inverse partial products are bounded by $`L_j`$, and the two new ones are bounded by $`L_{j+1}`$. Hence both sequences are heads of length $`j+1`$ at the new scale.

Fix any $`R\ge\rho`$ that bounds all the partial-product moduli through length $`j+1`$. Apply the one-factor inequality first with scale $`L_j`$ and unit $`P_{j+1}`$ and then with scale $`M`$ and unit $`Q_{j+1}`$. The factors are positive, so these two inequalities and the induction hypothesis give

```math
\begin{aligned}
L_{j+1}^K
&\le M^K R^{K+6}d_K(v)\\
&\le L_j^K R^{2(K+6)}d_K(u)d_K(v)\\
&\le R^{(K+6)(2j+1)+2(K+6)}\Lambda^{\infty}_K(j,p)\Lambda^{\infty}_K(j,q)d_K(u)d_K(v).
\end{aligned}
```

Multiplying each head weight by its new factor gives the corresponding weight at length $`j+1`$. The exponent is $`(K+6)(2(j+1)+1)`$. The choice of $`L_{j+1}`$ precedes the choice of $`R`$, so the bound holds for every such $`R`$. This completes the induction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexShells.lean#L38-L48)

```lean
/-- For F satisfying `IsCutBessel`, some L ≥ ρ makes p, q heads of length j for the gauge of size
L, and L^K ≤ R^{(K+6)(2j+1)}·𝗁(p)𝗁(q), 𝗁 = `headWeight` K j, for every R ≥ ρ bounding all
|p₁⋯p_l|, |q₁⋯q_l|, l ≤ j. -/
lemma exists_gauge_isHead j p q K : ∃ L, ∃ h : ρ ≤ L, (hF.gauge h).IsHead j p ∧ (hF.gauge h).IsHead
  j q ∧ ∀ R ≥ ρ, (∀ l ≤ j, ‖(∏ a ∈ range l, p a).1‖ ≤ R ∧ ‖(∏ a ∈ range l, q a).1‖ ≤ R) →
  L ^ K ≤ R ^ ((K + 6) * (2 * j + 1)) * (headWeight K j p * headWeight K j q) := by
  have n {L B R} {x : ℂˣ} (c : L ^ K ≤ B) (h : ‖x.1‖ ≤ R) (_ : 1 ≤ L) (_ : 1 ≤ R) :
      max L ‖x.1‖⁻¹ ^ K ≤ B * (R ^ (K + 6) * dampedPower K ‖x.1‖⁻¹) := by
    grw [dampedPower, ← c, max_def, min_def]
    split_ifs <;> simp [field, pow_add] <;> (try grw [h]) <;> bound
  simp [IsHead, RealPlaceSizes.gauge, headWeight, -Units.coe_prod]
  refine' j.rec ⟨ρ, by simp; grw [← le_self_add]; bound [hF.ten_le]⟩
    fun j ⟨L, a, b, h, c⟩ ↦ ⟨_, _, _, _, fun R r z ↦ (n (n (c R r _) (z _ .refl).1 ..) (z _
    .refl).2 ..).trans_eq (by simp [prod_range_succ]; ring)⟩ <;> clear n <;> grind [hF.ten_le]
```
