---
type: lemma
title: "Bessel-unipotent equivariance of amplitude sums"
status: draft
source:
  kind: note
depends_on: [grh_exists_rat_approx_unipotent_char_eq, grh_amplitude_sum_move, grh_mem_unitri_group_of_mem_bessel_u, grh_bessel_kernel_bessel_u_mul, grh_has_sum_amplitude_sum_change_of_weight]
uses_definitions: [grh_amplitude_sum, grh_unipotent_char, grh_cm_type_2, grh_stably_unram, grh_filling_is_admissible, grh_filling_is_stable, grh_self_dual_char, grh_g_idele, grh_simple_root_sum, grh_filling_g_fin, grh_g_res, grh_bessel_index, grh_filling_classes, grh_amplitude, grh_terms_over, grh_bessel_coord, grh_term_position, grh_rat_to_fin, grh_bessel_kernel, grh_rat_to_inf, grh_filling_reduction, grh_lat_stabilizer, grh_bessel_u, grh_bessel_frame, grh_fi_level, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.amplitudeSum_besselU_mul"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "181-187"
  statement_hash: "033b4a41f4b2"
  proof_hash: "6997f9a8cac5"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) that is [stably unramified](../definitions/grh_stably_unram.md), let $`\mathfrak s`$ be a shape, and let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$ satisfying the [admissibility conditions](../definitions/grh_filling_is_admissible.md). Fix a side $`\sigma`$ and a subset $`T\subseteq G_S(E)`$ that is [stable](../definitions/grh_filling_is_stable.md) under $`\mathsf U(E)`$ on both sides. Write $`K^{\mathrm{lat}}`$ for the lattice stabilizer, $`\mathrm{red}:K^{\mathrm{lat}}\to\mathsf G_S`$ for the reduction at the chosen places, and $`\chi_S`$ for the [unipotent character](../definitions/grh_unipotent_char.md), where

```math
\chi_S(v)=\psi_S\bigl(g^{-1}\,\sigma_{T^{\mathrm{lat}}_{S,\mathbb A_f}}(v)\bigr),\qquad v\in G^{\mathrm{lat}}_f.
```

Here $`\psi_S`$ is the [self-dual additive character](../definitions/grh_self_dual_char.md), $`g`$ is the [level element viewed as a finite idele](../definitions/grh_g_idele.md), $`\sigma_{T^{\mathrm{lat}}_{S,\mathbb A_f}}(v)`$ is the [sum of the superdiagonal frame entries](../definitions/grh_simple_root_sum.md) with $`T^{\mathrm{lat}}_{S,\mathbb A_f}`$ the [finite adelic lattice-basis middle Gram matrix](../definitions/grh_lat_middle.md), $`G^{\mathrm{lat}}_f`$ is the [finite adelic unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md), $`K^{\mathrm{lat}}`$ is the subgroup of $`G^{\mathrm{lat}}_f`$ consisting of matrices in $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$, and $`\mathsf G_S`$ is the [residue group](../definitions/grh_g_res.md)
```math
\mathsf G_S=\prod_i\prod_{w\in \mathcal P_i}\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w),
```
with $`\mathcal P_i`$ the chosen places over the level prime $`g_i`$, $`I_{\mathrm{Bessel}}`$ the [Bessel index set](../definitions/grh_bessel_index.md), and $`k_w`$ the residue field at $`w`$.
For every $`u,u'\in K^{\mathrm{lat}}`$ whose underlying elements belong to the finite-adelic Bessel unipotent subgroup, and for every $`c\in \mathcal C_S`$, $`s\in \mathsf G_S`$, and $`c'\in \mathcal C_S`$, one has
```math
A_{S,\sigma,T}\bigl(c,\mathrm{red}(u)s \mathrm{red}(u')^{-1},c'\bigr)
=\bigl(\chi_S(u)^{-1}\chi_S(u')\bigr)\,\mathbin{\bullet}\,A_{S,\sigma,T}(c,s,c').
```
Here $`\mathcal C_S`$ is the [set of classes](../definitions/grh_filling_classes.md) of $`S`$, the character is evaluated on the underlying elements of $`K^{\mathrm{lat}}`$, and $`\bullet`$ denotes complex scalar multiplication. The [amplitude sum](../definitions/grh_amplitude_sum.md) is the vector-valued sum
```math
A_{S,\sigma,T}(c,s,c')
=\sum_{\gamma\in T\cap \mathcal T(c,s,c')}A_{S,\sigma}(c,c',\gamma)
```
of [Bessel amplitudes](../definitions/grh_amplitude.md) over the [terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$, interpreted as an unconditional sum (zero for a nonsummable family), with values in $`\mathbb C^{I_S\times I_S}`$ for the fixed side, where $`I_S`$ is the set of [Bessel coordinate tuples](../definitions/grh_bessel_coord.md).

## Proof

Put $`\lambda=\chi_S(u)^{-1}\chi_S(u')`$. Apply [rational approximation preserving the unipotent character](grh_exists_rat_approx_unipotent_char_eq.md) first to $`c,u`$ and then to $`c',u'`$. This gives rational elements $`x,x'\in G_S(E)`$ in the Bessel unipotent subgroup such that
```math
u^{-1}\mathrm{pos}_S(c,c,x)\in K(g),\qquad
(u')^{-1}\mathrm{pos}_S(c',c',x')\in K(g),
```
where $`\mathrm{pos}_S`$ is the [finite adelic position](../definitions/grh_term_position.md) and $`K(g)`$ is the principal congruence subgroup, and
```math
\chi_S(x_f)=\chi_S(u),\qquad
\chi_S(x'_f)=\chi_S(u'),
```
where $`\gamma\mapsto\gamma_f`$ is the [finite adelic image in lattice coordinates](../definitions/grh_rat_to_fin.md).
By definition, the principal level is the image of $`\ker \mathrm{red}`$ under the inclusion $`K^{\mathrm{lat}}\hookrightarrow G^{\mathrm{lat}}_f`$. Consequently there are $`k,k'\in K^{\mathrm{lat}}`$ with $`\mathrm{red}(k)=\mathrm{red}(k')=1`$ and, in the finite-adelic group,
```math
\mathrm{pos}_S(c,c,x)=uk,\qquad
\mathrm{pos}_S(c',c',x')=u'k'.
```
Since $`\mathrm{red}`$ is a group homomorphism, $`\mathrm{red}(uk)=\mathrm{red}(u)`$ and $`\mathrm{red}(u'k')=\mathrm{red}(u')`$. The definition of the sets of terms, using the witnesses $`uk`$ and $`u'k'`$, therefore gives
```math
x\in \mathcal T(c,\mathrm{red}(u),c),\qquad
x'\in \mathcal T(c',\mathrm{red}(u'),c').
```
Both rational elements also belong to the rational Bessel subgroup $`\mathsf S \le G_S(E)`$. Write $`\mathfrak s = (\varrho, \kappa, k_0)`$ for the shape of $`S`$, so the [Bessel index set](../definitions/grh_bessel_index.md) is $`I_{\mathrm{Bessel}} = \{0,\dots,\varrho-1\}\sqcup((\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\})`$, where the first and last copies of $`\{0,\dots,\varrho-1\}`$ index $`e_1,\dots,e_\varrho`$ and $`e_1^*,\dots,e_\varrho^*`$ (with index $`a`$ corresponding to $`e_{a+1}`$ and $`e_{a+1}^*`$) and the [Bessel frame](../definitions/grh_bessel_frame.md) consists of the $`\varrho+1`$ indices for $`e_1,\dots,e_\varrho,z`$. In the rational filling basis, $`\mathsf S`$ is defined as the subgroup of $`G_S(E)`$ whose elements are unitriangular on the Bessel frame, meaning that each frame column equals the corresponding column of the identity matrix modulo the span of strictly earlier frame vectors. We identify $`\mathsf S`$ with the subgroup $`Q_{\varrho+1}`$ from [the containment of the Bessel unipotent subgroup in every](grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_l`$, where $`Q_l`$ consists of all $`g\in G_S(E)`$ satisfying $`g_{ij}=\delta_{ij}`$ whenever

```math
\mathrm{lev}(j)\le\mathrm{lev}(i)\quad\text{and}\quad\bigl(\max\{\mathrm{fl}(j),\mathrm{lev}(j)\}< l\ \text{or}\ \varrho+1< l\bigr),
```

with [level](../definitions/grh_fi_level.md) $`\mathrm{lev}`$ and [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$. At $`l=\varrho+1`$, the alternative $`\varrho+1< l`$ is false, and the values of $`(\mathrm{fl}(j),\mathrm{lev}(j))`$ are $`(a,a)`$ on $`e_{a+1}`$ ($`0\le a<\varrho`$), $`(\varrho,\varrho)`$ on $`z`$, $`(\varrho+1,\varrho)`$ on $`\kappa`$, and $`(a,2\varrho-a)`$ on $`e_{a+1}^*`$ ($`0\le a<\varrho`$, where $`2\varrho-a\ge\varrho+1`$). Hence the condition $`\max\{\mathrm{fl}(j),\mathrm{lev}(j)\}<\varrho+1`$ selects precisely the frame columns $`e_1,\dots,e_\varrho,z`$ (just $`z`$ when $`\varrho=0`$). For each such frame column $`j`$, the unconstrained rows $`i`$ are those with $`\mathrm{lev}(i)<\mathrm{lev}(j)`$: when $`j`$ indexes $`e_{a+1}`$ (so $`\mathrm{lev}(j)=a<\varrho`$), these are precisely the strictly earlier first-block indices (corresponding to $`b< a`$, empty when $`a=0`$), and when $`j=z`$ (so $`\mathrm{lev}(z)=\varrho`$), these are precisely all first-block indices (empty when $`\varrho=0`$), because every middle-block index has level $`\varrho`$ and every last-block index has level at least $`\varrho+1`$. Thus $`Q_{\varrho+1}`$ imposes precisely the defining column condition of $`\mathsf S`$, so $`\mathsf S=Q_{\varrho+1}`$. Applying [the containment of the Bessel unipotent subgroup in every](grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_l`$ at $`l=\varrho+1`$ to $`x,x'\in\mathsf U(E)`$ therefore gives $`x,x'\in Q_{\varrho+1}=\mathsf S`$.

The stability hypothesis supplies the membership equivalence required by the [transport of amplitude sums under left and right Bessel translations](grh_amplitude_sum_move.md):
```math
\gamma\in T\quad\Longleftrightarrow\quad x\gamma(x')^{-1}\in T
\qquad(\gamma\in G_S(E)).
```
Concretely, apply stability with $`a=x^{-1}`$ and $`b=(x')^{-1}`$, which both belong to the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) by closure under inversion. This gives

```math
x\gamma(x')^{-1}\in T\quad\Longleftrightarrow\quad\gamma\in T.
```

Reversing the equivalence gives the form required by the transport lemma.

Let $`V=\mathbb C^{I_S\times I_S}`$, and let $`L:V\to V`$ be the continuous complex-linear map $`L(v)=\lambda\bullet v`$. By the [unipotent equivariance of the Bessel kernel](grh_bessel_kernel_bessel_u_mul.md), for every $`\gamma\in G_S(E)`$ and every $`y\in\prod_{v\in V_E^\infty}G_1`$,
```math
\begin{aligned}
&\mathcal K_{S,\sigma}\bigl(x\gamma(x')^{-1},x_\infty y\bigr)\\
&\quad=\bigl(\chi_S(x_f)^{-1}\chi_S(x'_f)\bigr)
\bullet \mathcal K_{S,\sigma}(\gamma,y)\\
&\quad=L\bigl(\mathcal K_{S,\sigma}(\gamma,y)\bigr).
\end{aligned}
```
Here $`\mathcal K_{S,\sigma}`$ is the [Bessel kernel](../definitions/grh_bessel_kernel.md) and $`\gamma\mapsto\gamma_\infty`$ the [rescaled archimedean image](../definitions/grh_rat_to_inf.md). The last equality uses the two character equalities furnished by rational approximation.

All hypotheses of the transport of amplitude sums now hold with rational translating elements $`x,x'`$, source and target classes respectively $`c,c`$ and $`c',c'`$, residue elements $`\mathrm{red}(u),\mathrm{red}(u')`$, and linear map $`L`$. That lemma yields
```math
A_{S,\sigma,T}\bigl(c,\mathrm{red}(u)s \mathrm{red}(u')^{-1},c'\bigr)
=L\bigl(A_{S,\sigma,T}(c,s,c')\bigr).
```
Substituting the definition of $`L`$ proves the asserted identity. No additional summability hypothesis is imposed: the transport lemma establishes the required summation and integration step through the [change of weight for amplitude sums](grh_has_sum_amplitude_sum_change_of_weight.md) under the stated admissibility, unramifiedness, and stability hypotheses.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L181-L187)

```lean
lemma amplitudeSum_besselU_mul {u u' : S.latStabilizer} (hu : u.1 ∈ besselU) (hu' :
  u'.1 ∈ besselU) c s c' : S.amplitudeSum T c (S.reduction u * s * (S.reduction u')⁻¹) c' =
  ((S.unipotentChar u)⁻¹ * S.unipotentChar u') • S.amplitudeSum T c s c' := by
  obtain ⟨⟨x, _, ⟨k, _⟩, _⟩, _, a', ⟨k', _⟩, _⟩ := exists_rat_approx_unipotentChar_eq c hu,
    exists_rat_approx_unipotentChar_eq c' hu'
  apply amplitudeSum_move hT _ ⟨u * k, _⟩ (mem_unitriGroup_of_mem_besselU a') ⟨u' * k', _⟩
    (hT x⁻¹ _ _ _ · |>.symm) (.lsmul ℂ ℂ _) <;> simp_all [↓besselKernel_besselU_mul]
```
