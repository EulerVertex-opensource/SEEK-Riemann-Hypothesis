---
type: lemma
title: "Continuity of the normalized cut Bessel correlation"
status: draft
source:
  kind: note
depends_on: [grh_exists_gauge_is_head, grh_is_cut_complex_level, grh_cell_chart_mem_2, grh_big_cell_measurable_and_conv_sfinite, grh_mem_unitri_group_of_mem_bessel_u, grh_of_floor_group_mul, grh_unipotent_below_eq_bessel_u, grh_has_mat_size_of_is_head, grh_is_haar_measure_haar_u]
uses_definitions: [grh_sieve_vector, grh_cell_chart_2, grh_is_cut_pair, grh_real_place_sizes, grh_weyl_elem, grh_open_cell_const, grh_is_head, grh_real_place_sizes_gauge, grh_has_mat_size, grh_formalization_conventions, grh_is_near]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCutBessel.continuous_sieveVector"
  module: "New.RealPlace.BandLimits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/BandLimits.lean"
  lines: "26-35"
  statement_hash: "6b48d0edb30e"
  proof_hash: "d4c96088b336"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`k=|\kappa|`$. Let $`G_1`$ be the complex unitary group of the Hermitian form with $`\varrho`$ hyperbolic pairs, the identity form on $`X_0=\mathbb C^\kappa`$, and the form $`-1`$ on the line $`\mathbb Cz`$; write $`T=\mathrm{diag}(I_\kappa,-1)`$ for its Gram matrix on $`X_0\oplus\mathbb Cz`$. Let $`I`$ be a finite index set, $`\pi:U(X_0)\to U(\mathbb C^I)`$ a monoid homomorphism, $`\rho,b\in\mathbb R`$, $`s,n\in\mathbb N`$, and $`F,W:G_1\to\mathbb C^I`$ continuous maps, with the Euclidean norm on $`\mathbb C^I`$. Assume that $`F`$ is a cut Bessel function for these data. This means that $`(W,F)`$, with full function $`W`$ and cut function $`F`$, is a [cut pair](../definitions/grh_is_cut_pair.md) for $`(b,n,\pi)`$, and that $`\mathfrak s,\rho,s,b`$ satisfy the [numerical size conditions at a real place](../definitions/grh_real_place_sizes.md). Explicitly, with $`N=\varrho+1`$ and $`r=k+2\varrho+1`$, the latter conditions are $`\rho=b^{6N+2}`$, $`8r\le\rho`$, $`k=s+3N+2`$, $`10^9N^3< s`$, $`N^7\le k`$, $`10^8\le\varrho`$, and $`2\le b`$.

Then the [sieve vector](../definitions/grh_sieve_vector.md) $`\Xi=\mathbf s_F`$, a map from $`(\mathbb C^\times)^{\mathbb N}`$ with the product topology to the Euclidean space $`\mathbb C^{I\times I}`$, is continuous. Writing $`p_a=p(a)`$, its coordinates are

```math
\Xi(p)_{ij}=\omega(p)\int_{G_1}F_i(y)\,\overline{F_j(\gamma_p^{-1}y)}\,d\mu(y),\qquad i,j\in I,
```

where $`\mu`$ is the project's compact-dual Haar measure on $`G_1`$, $`\gamma_p=w_{T,\varrho}(p)\,s^{\mathrm{cell}}_\varrho(p_\varrho)`$ is the product of the [Weyl element](../definitions/grh_weyl_elem.md) and the [cell chart](../definitions/grh_cell_chart_2.md) at floor $`\varrho`$, and

```math
\omega(p)=\frac{\sqrt{c_G}\,\bigl(\sqrt{|p_\varrho|^2-1}\bigr)^{k-1}}{|I|}\prod_{a=0}^{\varrho-1}|p_a|^{k+1+2(\varrho-a-1)},\qquad c_G=c_{G,\mathfrak s},
```

with $`c_{G,\mathfrak s}`$ the [open-cell constant](../definitions/grh_open_cell_const.md). Real square roots, field division, and the Bochner integral use items 5, 2, and 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md), respectively. The finite set $`I`$ may be empty. The displayed exponent differences are nonnegative because $`k_0\in\kappa`$ and $`a<\varrho`$.

## Proof

Fix $`p\in(\mathbb C^\times)^{\mathbb N}`$. We first check continuity of the group element entering the correlation. The full Gram matrix $`J_1`$ interchanges the two vectors in each hyperbolic pair and acts by $`T`$ on the middle block, so $`J_1^*=J_1`$ and $`J_1^2=1`$. Thus the complex place and $`J_1`$ satisfy the hypotheses of [continuity of the full Weyl element, part 4](grh_big_cell_measurable_and_conv_sfinite.md), giving continuity of $`q\mapsto w_{T,\varrho}(q)`$. For the chart at $`\varrho`$, let $`c\in\mathbb C^\times`$ and set $`a(c)=c/\min(1,|c|)`$ and $`t(c)=\sqrt{|a(c)|^2-1}`$. The denominator is positive and $`|a(c)|\ge1`$, so the boost branch of the cell chart applies throughout $`\mathbb C^\times`$. Its matrix is the identity on the other basis vectors and has block

```math
\begin{pmatrix}\overline{a(c)} & t(c)\\ -t(c) & -a(c)\end{pmatrix}
```

on the ordered basis $`(x_{k_0},z)`$. Each entry is continuous in $`c`$, including at $`|c|=1`$, by continuity of the minimum, division with nonzero denominator, conjugation, and the real square root. By continuity of maps into the unitary group via their matrix entries, the chart is continuous as a map into $`G_1`$. Evaluation at $`\varrho`$ is continuous in the product topology. Thus $`q\mapsto\gamma_q`$ is continuous by continuity of group multiplication. For each $`i,j\in I`$, the function $`f_{ij}(q,y)=F_i(y)\overline{F_j(\gamma_q^{-1}y)}`$ is jointly continuous by continuity of inversion, multiplication, and the coordinate maps of $`F`$.

For $`0\le\ell\le\varrho`$, write $`D_\ell(q)=\prod_{a=0}^{\ell-1}q_a`$, with $`D_0(q)=1`$. Apply [the common complex gauge for two heads](grh_exists_gauge_is_head.md) with head length $`\varrho`$, both sequences equal to $`p`$, and power parameter zero. It gives $`L\ge\rho`$ with $`|D_\ell(p)^{-1}|\le L`$ for every $`\ell\le\varrho`$. This says that $`p`$ is a [head of length](../definitions/grh_is_head.md) $`\varrho`$ for the complex gauge whose size-one set is the closed disk of radius $`L`$. Each function $`q\mapsto |D_\ell(q)^{-1}|`$ is continuous because it uses finitely many evaluations and the products are nonzero. Since the bounds at $`p`$ are strictly below $`L+1`$, intersecting the finitely many neighborhoods for these inequalities gives an open neighborhood $`V`$ of $`p`$ on which all the bounds $`|D_\ell(q)^{-1}|\le L+1`$ hold. Consequently every $`q\in V`$ is a head of length $`\varrho`$ for the single [closed-disk gauge](../definitions/grh_real_place_sizes_gauge.md) $`\mathsf G_{L+1}`$ of radius $`L+1`$.

Let $`K\subseteq G_1`$ be the set whose matrices have [size](../definitions/grh_has_mat_size.md) $`60N^2`$ for this gauge. In other words, every matrix entry has absolute value at most $`(L+1)^{60N^2}`$. The matrix inclusion of $`G_1`$ is a closed embedding since $`J_1`$ is invertible, so the preimage $`K`$ of the finite product of these closed disks is compact.

Fix $`q\in V`$ and suppose that $`F(y)`$ and $`F(\gamma_q^{-1}y)`$ are both nonzero. Write $`w=w_{T,\varrho}(q)`$ and $`x=s^{\mathrm{cell}}_\varrho(q_\varrho)`$, so $`\gamma_q^{-1}y=x^{-1}w^{-1}y`$. By [the cut condition at the complex level](grh_is_cut_complex_level.md), there are $`u,v`$ in the Bessel unipotent subgroup $`\mathsf U`$ with $`uy`$ and $`vx^{-1}w^{-1}y`$ in the level box $`B=\{g\in G_1:\|g\|_{\mathrm{op}}\le\rho\}`$. Both $`u`$ and $`v`$ belong to $`Q_\varrho`$ by [the inclusion of the Bessel unipotent subgroup in every](grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_\ell`$. Thus $`x^{-1}w^{-1}y`$ is [near at floor](../definitions/grh_is_near.md) $`\varrho`$, with witness $`v`$. Since [the cell chart lies in the floor subgroup](grh_cell_chart_mem_2.md), $`x^{-1}\in G_T(\varrho)`$. Applying [removal of a left floor-group factor](grh_of_floor_group_mul.md) at $`i=j=\varrho`$ gives $`\eta\in Q_\varrho`$ with $`\eta w^{-1}y\in B`$.

At $`j=\varrho`$, [the equality](grh_unipotent_below_eq_bessel_u.md) $`\mathcal N_{<\varrho}=\mathsf U`$ gives $`u\in\mathcal N_{<\varrho}`$. Each matrix in $`B`$ has gauge size one because each entry has modulus at most its operator norm, hence at most $`\rho\le L+1`$. With $`q`$ a head of length $`\varrho`$, $`uy\in B`$, and $`\eta w^{-1}y\in B`$, the first conclusion of the [size bound from a head and two near-box conditions](grh_has_mat_size_of_is_head.md) gives size $`60N^2`$ for $`y`$. Thus $`y\in K`$. A nonzero coordinate product $`f_{ij}(q,y)`$ requires both vectors to be nonzero. Hence every $`f_{ij}(q,\cdot)`$ with $`q\in V`$ vanishes outside the same compact set $`K`$.

Since $`J_1`$ is a Hermitian involution and $`K`$ is compact, [the Haar measure theorem for the Cayley-chart measure](grh_is_haar_measure_haar_u.md) gives $`\mu(K)<\infty`$, so each of these continuous compactly supported functions is integrable. To see continuity of its integral at $`p`$, fix $`i,j`$ and $`\varepsilon>0`$. The continuous function $`(q,y)\mapsto f_{ij}(q,y)-f_{ij}(p,y)`$ vanishes on $`\{p\}\times K`$. For each $`y\in K`$, continuity gives a product neighborhood of $`(p,y)`$ on which its absolute value is below $`\varepsilon/(1+\mu(K))`$. A finite subcover of $`K`$ by the second factors and intersection of the corresponding first factors give one neighborhood of $`p`$ in $`V`$ on which this bound holds for every $`y\in K`$. Both integrands vanish off $`K`$, so the absolute difference of their integrals is bounded by $`\mu(K)\varepsilon/(1+\mu(K))<\varepsilon`$. This proves continuity at $`p`$ of each correlation coordinate. The coordinates assemble into a map continuous at $`p`$ in the Euclidean norm because $`I\times I`$ is finite.

Finally, $`\omega`$ is continuous because its variable factors are finite products of powers of continuous absolute values and a continuous real square root. The division is by the fixed real number $`|I|`$, and if $`|I|=0`$ the factor containing that division is identically zero under the stated convention. Real scalar multiplication is continuous, so $`\Xi`$ is continuous at $`p`$. Since $`p`$ was arbitrary, $`\Xi`$ is continuous on the whole product.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/BandLimits.lean#L26-L35)

```lean
/-- If F satisfies `IsCutBessel`, the normalised Bessel integral Ξ(p) = `sieveVector` F p is a
continuous function of p. -/
lemma IsCutBessel.continuous_sieveVector : Continuous (sieveVector F) := .of_at fun p ↦ by
  choose L _ a _ using hF.exists_gauge_isHead _ p p 0
  refine have : Continuous fun c : (_ → ℂˣ) × 𝔰.G₁ ↦ cellChart 𝔰 𝔰.ϱ (c.1 𝔰.ϱ) :=
      continuous_U_iff_matrix.2 (.congr ?_ fun _ ↦ by simp [cellChart, field]; rfl); .smul
      (M := ℝ) ?_ (((PiLp.continuous_toLp ..).comp_continuousOn (continuousOn_pi.2 fun i ↦
      continuousOn_integral_of_compact_support (hF.gauge (by grind : _ ≤ L + 1)
    ).isCompact_hasMatSize ?_ fun c y m ↦ not_imp_comm.1 fun n ↦
      hasMatSize_of_ne_zero _ hF.isCut_complexLevel m cellChart_mem (n <| · ▸ by simp) (n <|
    · ▸ by simp))).continuousAt ((Set.finite_Iic _).eventually_all.2 fun i l ↦ (ContinuousAt.norm
    ?_).eventually_le_const ((a i l).trans_lt (by simp)))) <;> fun_prop (disch := simp [ne_of_gt])
```
