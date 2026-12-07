---
type: lemma
title: "Full energy bound from cut link energy"
status: draft
source:
  kind: note
depends_on: [grh_amplitude_sum_split, grh_energy_add_le, grh_energy_sub_cut_le, grh_energy_le_of_level_pairs, grh_energy_le_of_level_lt, grh_exists_has_level, grh_frame_disc_frame_gram_bessel_u_mul, grh_has_level_last]
uses_definitions: [grh_tail_scale, grh_main_energy, grh_link_energy, grh_term_disc, grh_unip_covolume, grh_energy, grh_amplitude_sum, grh_filling_is_stable, grh_filling_has_level, grh_filling_is_admissible, grh_bessel_energy, grh_g_res, grh_filling_classes, grh_terms_over, grh_is_normal_form, grh_fixes_norm_at_least, grh_chars_agree]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.energy_le_of_linkEnergy_le"
  module: "New.Filling.CrudeEnergy"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeEnergy.lean"
  lines: "180-191"
  statement_hash: "ae7737d7328a"
  proof_hash: "15be6d2277f5"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and suppose that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes and a finite middle index set $`\kappa`$ with distinguished index $`k_0`$. Put $`k=|\kappa|`$ and $`M=\kappa\sqcup\{z\}`$. Let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$ that is [admissible](../definitions/grh_filling_is_admissible.md). Write $`b`$ for the real scale of $`S`$ and $`\tau=\tau_S=b^{kf/4}`$ for its [tail scale](../definitions/grh_tail_scale.md), where $`f`$ is the number of infinite places of $`E`$, and set $`d_1`$ for the [Bessel energy](../definitions/grh_bessel_energy.md), $`d=d_{\mathrm{main}}`$ for the [main energy](../definitions/grh_main_energy.md) and $`\nu=d_{\mathrm{unip}}(S)`$ for the [unipotent covolume](../definitions/grh_unip_covolume.md).

Write $`G=G_S(E)`$ for the unitary group over $`E`$ of the filling form, whose middle Gram matrix is $`\mathrm{diag}(I_\kappa,-N)`$ with $`N`$ the prime of $`S`$. Write $`\mathsf G_S`$ for the [finite residue group](../definitions/grh_g_res.md), the product, over $`i\in\{0,1\}`$ and $`v\in \mathcal P_i`$ (the chosen places over the $`i`$-th level prime), of the general linear groups on the whole-space basis over the residue field at $`v`$. For $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$ and $`V\subseteq G`$, write $`A_V^\sigma=A_{S,\sigma,V}`$ for the [amplitude sum](../definitions/grh_amplitude_sum.md) on side $`\sigma`$. Its value at $`(c,s,c')`$ is the sum of the side-$`\sigma`$ amplitudes over $`\gamma\in V\cap \mathcal T(c,s,c')`$, with the sum equal to zero if the family is nonsummable. Here $`c,c'`$ range over the column [double-coset space](../definitions/grh_filling_classes.md) $`\mathcal C_S`$ and $`s`$ ranges over $`\mathsf G_S`$. The [set of terms](../definitions/grh_terms_over.md) $`\mathcal T(c,s,c')`$ consists of the $`\gamma`$ for which $`h_c^{-1}\gamma_f h_{c'}`$ belongs to the finite adelic lattice stabilizer and reduces to $`s`$, with $`\gamma_f`$ the finite adelic image in the lattice basis. The normalized [energy](../definitions/grh_energy.md) and the cut [link energy](../definitions/grh_link_energy.md) are
```math
\mathcal E_S(A,\Omega)=\sum_{c,c'}\sum_{s\in\Omega}\frac{\|A(c,s,c')\|^2}{\nu^2},
\qquad
\mathcal E^{\mathrm{link}}_{S,\mathrm{cut}}(V,\Omega,R)=\sum_{c,c'}\sum_{s\in\Omega}\sum_{\Lambda\in R}\bigl\|A^{\mathrm{cut}}_{V\cap\mathrm{link}^{-1}(\{\Lambda\})}(c,s,c')\bigr\|^2.
```
The first sum is real, with division by zero giving zero, and the second is a sum in $`[0,\infty]`$. The link of $`\gamma`$ is the $`E`$-subspace of pairs $`([y],[\gamma^{-1}y])`$ for $`y`$ orthogonal to both $`L`$ and $`\gamma L`$, where $`L`$ is the span of the first isotropic frame vectors and the two copies of $`L^\perp/L`$ are identified with $`E^M`$. Let $`\mathfrak d_S(\gamma)`$ be the [term discriminant](../definitions/grh_term_disc.md). If $`D_j(\gamma)`$ is the leading principal minor of order $`j`$ of the frame-product matrix, then $`\mathfrak d_S(\gamma)=D_{\varrho+1}(\gamma)\overline{D_{\varrho+1}(\gamma)}-N^2D_\varrho(\gamma)\overline{D_\varrho(\gamma)}`$ in $`E`$.

Let $`C,w\in\mathbb R`$ with $`C\ge0`$. For $`\Omega\subseteq \mathsf G_S`$, $`T\subseteq G`$ and $`X\in\mathbb N`$, assume the following in order.

- $`T`$ is stable under left and right multiplication by the rational Bessel unipotent subgroup $`U=\mathsf U(E)`$, that is, $`T`$ is [stable](../definitions/grh_filling_is_stable.md) under $`U`$ on both sides: $`u^{-1}\gamma u'\in T`$ if and only if $`\gamma\in T`$ for all $`u,u'\in U`$ and $`\gamma\in G`$.
- If there exist $`\gamma\in T`$, $`c,c'\in \mathcal C_S`$ and $`s\in\Omega`$ such that $`\gamma\in \mathcal T(c,s,c')`$ and $`\gamma`$ is [in normal form from index](../definitions/grh_is_normal_form.md) $`0`$, then $`\tau^{20}d_1\le C`$. The normal-form condition means that one scalar $`a\in E`$ with $`a\bar a=1`$ works at every frame index $`j=0,\ldots,\varrho`$. At each $`j`$ the frame and its $`\gamma`$-image express a common vector with coefficients $`a`$ and $`1`$, respectively, at $`j`$, and with all coefficients above $`j`$ zero.
- $`X\ne0`$.
- Every $`s\in\Omega`$ [fixes frame vectors at norm at least](../definitions/grh_fixes_norm_at_least.md) $`X`$. Thus for each such $`s`$ there is a finite set of triples $`(i,v,e)`$ with $`i\in\{0,1\}`$, $`v\in \mathcal P_i`$ and $`e\in\{0,1\}`$, whose product of factors $`g_i`$ (the level primes) is at least $`X`$. For each selected triple, the component of $`s`$ at $`(i,v)`$, or its inverse adjoint when $`e=1`$, fixes a nonzero vector in the frame span over the residue field at $`v`$. The empty product is $`1`$.
- $`w\ge0`$ and $`d_1\le C`$.

Now let $`R`$ be any set of $`E`$-subspaces of $`E^{M\sqcup M}`$. Assume that if some $`E`$-subspace of $`E^{M\sqcup M}`$ lies outside $`R`$, then
```math
\frac{\tau^{12}}{X^k}\,d\le C,
```
where $`X`$ is viewed as a real number in the denominator. If the cut link energy satisfies
```math
\mathcal E^{\mathrm{link}}_{S,\mathrm{cut}}(T\cap\{\gamma\in G:\mathfrak d_S(\gamma)\ne0\},\Omega,R)\le \max(w\nu^2,0),
```
where the right side is viewed in $`[0,\infty]`$, then
```math
\mathcal E_S(A_T^{\mathrm{full}},\Omega)\le (1+b^{-4})^2w+b^{-12}C.
```

## Proof

Put $`T_0=T\cap\{\mathfrak d_S=0\}`$, $`T_*=T\cap\{\mathfrak d_S\ne0\}`$ and $`m=\varrho+1`$, the last index in $`\{0,\ldots,\varrho+1\}`$. [The invariance of the frame discriminant under Bessel unipotent multiplication](grh_frame_disc_frame_gram_bessel_u_mul.md) gives $`\mathfrak d_S(u^{-1}\gamma u')=\mathfrak d_S(\gamma)`$ for $`u,u'\in U`$, since the frame-product matrix is the frame Gram matrix used in that identity. Together with stability of $`T`$, this gives stability of both $`T_0`$ and $`T_*`$. Both subsets inherit the conditional normal-form bound because any witness in either subset is also a witness in $`T`$. The hypotheses on $`C`$, $`X`$, $`\Omega`$, $`w`$ and $`d_1`$ are independent of this restriction.

Every element of $`T_*`$ [has level](../definitions/grh_filling_has_level.md) $`m`$ by [the last-level criterion](grh_has_level_last.md). Apply [the energy bound for terms of a fixed level](grh_energy_le_of_level_pairs.md) to $`T_*`$ at level $`m`$ on the cut side. Its conditional size bound follows from the hypothesis on a subspace outside $`R`$, and its link-energy bound is the given one for $`T_*`$. Since $`\varrho+1-m=0`$, the extra factor in the denominator is $`4^0=1`$. This gives
```math
\mathcal E_S(A_{T_*}^{\mathrm{cut}},\Omega)\le w+b^{-30}C.
```
For $`\gamma\in T_0`$ such that $`\chi_S`$ is $`\gamma`$-invariant [↗](../definitions/grh_chars_agree.md), the zero discriminant and [the existence of a level under character agreement](grh_exists_has_level.md) give a level $`j\in\{0,\ldots,\varrho+1\}`$. The last clause in the definition of having level $`j`$ says that $`\varrho< j`$ if and only if $`\mathfrak d_S(\gamma)\ne0`$. Hence $`j\le\varrho< m`$. This verifies the level hypothesis of [the energy bound below a given level](grh_energy_le_of_level_lt.md) on $`T_0`$ with cutoff $`m`$. Again $`\varrho+1-m=0`$, and the cut-amplitude estimate is
```math
\mathcal E_S(A_{T_0}^{\mathrm{cut}},\Omega)\le b^{-30}C.
```

By [splitting the amplitude sum](grh_amplitude_sum_split.md) with the nonzero-discriminant set as the splitting set, $`A_T^{\mathrm{cut}}=A_{T_0}^{\mathrm{cut}}+A_{T_*}^{\mathrm{cut}}`$. Define $`D=A_T^{\mathrm{full}}-A_T^{\mathrm{cut}}`$. [The energy bound for the difference between full and cut amplitude sums](grh_energy_sub_cut_le.md) gives $`\mathcal E_S(D,\Omega)\le b^{-30}d_1\le b^{-30}C`$. Since $`b\ge1000`$, we may use $`\varepsilon=b^4>0`$ in [the weighted energy bound for a pointwise sum](grh_energy_add_le.md). Write $`\alpha=1+b^4`$ and $`\beta=1+b^{-4}`$. This inequality bounds the energy of an ordered sum $`A+B`$ by $`\alpha\mathcal E_S(A,\Omega)+\beta\mathcal E_S(B,\Omega)`$. Apply it first to $`D+A_T^{\mathrm{cut}}`$ and then to $`A_{T_0}^{\mathrm{cut}}+A_{T_*}^{\mathrm{cut}}`$. The weights are positive, so substituting the three bounds yields
```math
\begin{aligned}
\mathcal E_S(A_T^{\mathrm{full}},\Omega)
&\le \alpha b^{-30}C+\beta\bigl(\alpha b^{-30}C+\beta(w+b^{-30}C)\bigr)\\
&=\beta^2w+b^{-30}C(\alpha+\alpha\beta+\beta^2).
\end{aligned}
```
Since $`b\ge1000`$, we have $`\alpha\le2b^4`$ and $`\beta\le2`$. Thus $`\alpha+\alpha\beta+\beta^2\le6b^4+4\le10b^4\le b^{18}`$, with the last inequality following from $`b^{14}\ge10`$. Multiplying by the nonnegative factor $`b^{-30}C`$ bounds the error by $`b^{-12}C`$, as claimed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeEnergy.lean#L180-L191)

```lean
/-- Crude estimate (letters as in `Filling.energy_le_of_level_pairs`):
T stable, all s ∈ Ω fixing X ≥ 1; C ≥ 𝖽₁, ≥ τ²⁰𝖽₁ if a term has `IsNormalForm`
0, ≥ τ¹²𝖽/X^|κ| if R omits a link. If cut `Filling.linkEnergy` (𝗀 ≠ 0) ≤ wν², the full energy
is ≤ (1+b⁻⁴)²w + b⁻¹²C.

Incoherent and degenerate pairs are negligible. -/
lemma Filling.energy_le_of_linkEnergy_le R (h₂ : (∃ Λ, Λ ∉ R) →
  S.tailScale ^ 12 / X ^ 𝔰.k * S.mainEnergy ≤ C)
  (h : linkEnergy (T ∩ {γ | S.termDisc γ ≠ 0}) Ω R ≤ .ofReal (w * S.unipCovolume ^ 2)) :
  energy (S.amplitudeSum (σ := .full) T) Ω ≤ (1 + (S.b ^ 4)⁻¹) ^ 2 * w + (S.b ^ 12)⁻¹ * C := by
  obtain ⟨⟨y, _, e⟩, p⟩ := exists_nonneg_add_of_le S.thousand_le_b,
    (by bound [S.thousand_le_b] : 0 < S.b ^ 4)
  grw [← sub_add_cancel (S.amplitudeSum (σ := _) T) (S.amplitudeSum T), energy_add_le p,
    energy_sub_cut_le, amplitudeSum_split, energy_add_le p, energy_le_of_level_pairs hC _ _ hx _ _ _
    (last _) R _ _ h, energy_le_of_level_lt hC _ _ hx _ _ (last _), hz, ← e, ← sub_nonneg]
  simp [field, -sub_nonneg]; ring_nf; positivity
  all_goals grind [CharsAgree.exists_hasLevel, HasLevel, IsStable, frameDisc_frameGram_besselU_mul,
    hasLevel_last]
```
