---
type: lemma
title: "Cut energy bound for character-agreeing terms below a given level"
status: draft
source:
  kind: note
depends_on: [grh_amplitude_sum_eq_zero_of_not_chars_agree, grh_amplitude_sum_split, grh_energy_add_le, grh_energy_le_of_level_pairs, grh_is_stable_has_level]
uses_definitions: [grh_chars_agree, grh_filling_has_level, grh_energy, grh_amplitude_sum, grh_link_energy, grh_filling_is_stable, grh_filling_is_admissible, grh_g_res, grh_filling_classes, grh_bessel_energy, grh_tail_scale, grh_unip_covolume, grh_is_normal_form, grh_fixes_norm_at_least, grh_vector_fixer, grh_unipotent_char, grh_rat_to_fin, grh_frame_products, grh_term_disc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.energy_le_of_level_lt"
  module: "New.Filling.CrudeEnergy"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeEnergy.lean"
  lines: "166-172"
  statement_hash: "70d56e78db84"
  proof_hash: "a5df46a6824f"
---

## Statement

Let $`E`$ be a CM number field equipped, at each infinite place, with a complex embedding inducing that place. Assume that $`E`$ contains a primitive $`5040`$-th root of unity. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$ that is [admissible](../definitions/grh_filling_is_admissible.md).

Write $`G=G_S(E)`$ for the rational unitary group of the filling, $`\mathsf U(E)\le G`$ for its rational Bessel unipotent subgroup, $`\mathsf G_S`$ for its [finite residue group](../definitions/grh_g_res.md), and $`\mathcal C_S`$ for its [column classes](../definitions/grh_filling_classes.md). Let $`b`$ be the real scale of $`S`$, $`d_1`$ its [Bessel energy](../definitions/grh_bessel_energy.md), $`\tau_S`$ its [tail scale](../definitions/grh_tail_scale.md), and $`d_{\mathrm{unip}}(S)`$ its [unipotent covolume](../definitions/grh_unip_covolume.md). For $`H\subseteq G`$, write $`A_H(c,s,c')=A_{S,\mathrm{cut},H}(c,s,c')`$ for the [amplitude sum](../definitions/grh_amplitude_sum.md), the sum of the cut amplitudes over $`H\cap \mathcal T(c,s,c')`$. The sum is assigned the value zero when the family is not summable. For $`\Omega\subseteq \mathsf G_S`$, the [energy](../definitions/grh_energy.md) is

```math
\mathcal E_S(A_H,\Omega)=\sum_{c,c'\in\mathcal C_S}\sum_{s\in\Omega}\frac{\|A_H(c,s,c')\|^2}{d_{\mathrm{unip}}(S)^2}.
```

Real division by zero is assigned the value zero.

Let $`C\in\mathbb R`$ with $`C\ge 0`$. Let $`\Omega\subseteq \mathsf G_S`$, $`T\subseteq G`$, and $`X\in\mathbb N`$. Assume all of the following.

- For every $`u,u'\in \mathsf U(E)`$ and $`\gamma\in G`$, one has $`u^{-1}\gamma u'\in T`$ if and only if $`\gamma\in T`$.
- If there exist $`\gamma\in T`$, $`c,c'\in\mathcal C_S`$, and $`s\in\Omega`$ such that $`\gamma\in \mathcal T(c,s,c')`$ and $`\gamma`$ is [in normal form from index](../definitions/grh_is_normal_form.md) $`0`$, then $`\tau_S^{20}d_1\le C`$.
- $`X\ne 0`$, and every $`s\in\Omega`$ [fixes frame vectors at norm at least](../definitions/grh_fixes_norm_at_least.md) $`X`$. This means that for each such $`s`$ there is a finite set of triples $`(i,w,\epsilon)`$, with $`i\in\{0,1\}`$, $`w\in \mathcal P_i`$ (the chosen places over the $`i`$-th level prime), and $`\epsilon\in\{0,1\}`$, for which the product of the level primes $`g_i`$ over the triples is at least $`X`$. For each triple the component at $`(i,w)`$, taken as it stands when $`\epsilon=0`$ and as its inverse adjoint when $`\epsilon=1`$, fixes a nonzero vector in the span of the frame, that is, lies in the [stabilizer](../definitions/grh_vector_fixer.md) $`\mathrm{Fixer}_S`$ of such a vector.
- $`d_1\le C`$.

Let $`n\in\{0,\ldots,\varrho+1\}`$. Suppose that for every $`\gamma\in T`$ such that $`\chi_S`$ is $`\gamma`$-invariant [↗](../definitions/grh_chars_agree.md) there exists $`j\in\{0,\ldots,\varrho+1\}`$ with $`j< n`$ such that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$. Character agreement means that for every $`u,u'\in \mathsf U(E)`$ with $`u\gamma=\gamma u'`$, the [finite Bessel character](../definitions/grh_unipotent_char.md) $`\chi_S`$ takes equal values on the [finite adelic images](../definitions/grh_rat_to_fin.md) $`u_f`$ and $`u'_f`$. Having level $`j`$ means that $`\gamma`$ is in normal form from index $`j`$, the leading $`j\times j`$ principal minor of the [frame product matrix](../definitions/grh_frame_products.md) $`Z(\gamma)`$ is nonzero, and $`\mathfrak d_S(\gamma)\ne 0`$ if and only if $`j=\varrho+1`$, where $`\mathfrak d_S`$ is the [term discriminant](../definitions/grh_term_disc.md). Normal form from index $`j`$ means that there is one $`a\in E`$ with $`a\bar a=1`$ such that for every frame index $`r\ge j`$, the frames $`F`$ and $`\gamma F`$ have coefficient vectors $`x,y`$ with $`Fx=\gamma Fy`$, $`x_r=a`$, $`y_r=1`$, and both vectors zero at every index above $`r`$. The frame indices run from $`0`$ to $`\varrho`$.

Then

```math
\mathcal E_S(A_T,\Omega)\le \frac{C}{b^{30}4^{\varrho+1-n}}.
```

## Proof

For $`0\le m\le\varrho+1`$ put $`B_m=C/(b^{30}4^{\varrho+1-m})`$. Thus $`B_m`$ is the asserted bound at cutoff $`n=m`$. Fix $`S,C,\Omega,X`$ and induct on the cutoff, with the assertion at each cutoff quantified over all sets $`T`$ satisfying the hypotheses at that cutoff. The conditional hypothesis involving normal form from index $`0`$ passes to every subset of $`T`$, because any witness in the subset is a witness in $`T`$.

At cutoff $`0`$, no level index is strictly below the cutoff. The level hypothesis therefore implies that no member of $`T`$ satisfies character agreement. By [the vanishing of amplitude sums under character disagreement](grh_amplitude_sum_eq_zero_of_not_chars_agree.md) and stability of $`T`$, the cut amplitude sum is zero at every triple $`(c,s,c')`$. Its energy is zero. Since $`C\ge 0`$ and $`b\ge 1`$ (by the size conditions of the filling), we have $`B_0\ge 0`$.

Suppose the assertion holds at cutoff $`m`$ and consider a set $`T`$ satisfying the hypotheses at cutoff $`m+1\le\varrho+1`$. Set

```math
L_m=\{\gamma\in G:\gamma\text{ has level }m\},\qquad T_-=T\setminus L_m,\qquad T_==T\cap L_m.
```

By [the stability of level sets](grh_is_stable_has_level.md), membership in $`L_m`$ is preserved in both directions under $`\gamma\mapsto u^{-1}\gamma u'`$ for $`u,u'\in \mathsf U(E)`$. The same holds for membership in $`T`$, so it holds for the difference $`T_-`$ and the intersection $`T_=`$. If $`\gamma\in T_-`$ satisfies character agreement, the hypothesis on $`T`$ gives a level $`j< m+1`$ for $`\gamma`$. Since $`\gamma\notin L_m`$, this witness satisfies $`j\ne m`$. Thus $`j< m`$, and the induction hypothesis gives $`\mathcal E_S(A_{T_-},\Omega)\le B_m`$.

Every member of $`T_=`$ has level $`m`$. Apply [the energy bound for terms of a fixed level](grh_energy_le_of_level_pairs.md) to $`T_=`$ on the cut side with level $`m`$, $`w=0`$, and $`R=\varnothing`$. Its additional main-energy hypothesis is an implication whose first premise is $`\varrho< m`$. Here $`m\le\varrho`$, so that implication holds. The [link energy](../definitions/grh_link_energy.md) $`\mathcal E^{\mathrm{link}}_{S,\mathrm{cut}}(T_=,\Omega,\varnothing)`$ is zero because its inner sum ranges over $`\Lambda\in R`$, and its required upper bound is also zero, since $`0\cdot d_{\mathrm{unip}}(S)^2=0`$. The normal-form hypothesis passes from $`T`$ to $`T_=`$, and the other standing bounds are the same. The single-level estimate therefore gives $`\mathcal E_S(A_{T_=},\Omega)\le B_m`$.

By [splitting the amplitude sum](grh_amplitude_sum_split.md), $`A_T=A_{T_-}+A_{T_=}`$ pointwise. Apply [the weighted energy bound for a pointwise sum](grh_energy_add_le.md) with $`\varepsilon=1`$, which gives a factor of $`2`$ on each energy. Using the two bounds and $`\varrho+1-m=1+(\varrho+1-(m+1))`$, we obtain

```math
\mathcal E_S(A_T,\Omega)
\le 2\mathcal E_S(A_{T_-},\Omega)+2\mathcal E_S(A_{T_=},\Omega)
\le 4 B_m
= B_{m+1}.
```

This proves the inequality for every cutoff $`n\in\{0,\ldots,\varrho+1\}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeEnergy.lean#L166-L172)

```lean
/-- Letters as in `Filling.energy_le_of_level_pairs`.
T stable, all s ∈ Ω fixing X ≥ 1; C ≥ 𝖽₁, and ≥ τ²⁰𝖽₁ if a term has `IsNormalForm` 0. If each γ
∈ T with `Filling.CharsAgree` has a level below n ≤ ϱ+1, the cut energy is ≤ C/(b³⁰4^(ϱ+1−n)). -/
lemma Filling.energy_le_of_level_lt n (h : ∀ γ ∈ T, S.CharsAgree γ → ∃ j < n, S.HasLevel j γ) :
    energy (S.amplitudeSum T) Ω ≤ C / S.b ^ 30 / 4 ^ n.rev.1 := by
  induction' n using induction with j ih generalizing T
  · simp [energy, amplitudeSum_eq_zero_of_not_charsAgree hT (by grind)]; positivity
  grw [amplitudeSum_split _ {γ | S.HasLevel j.castSucc γ}, energy_add_le one_pos, ih,
    energy_le_of_level_pairs hC _ _ hx _ le_rfl _ j.castSucc ∅ (h := by simp [linkEnergy])]
  simp [rev_castSucc, pow_succ, field]; all_goals grind [IsStable, S.isStable_hasLevel j.castSucc]
```
