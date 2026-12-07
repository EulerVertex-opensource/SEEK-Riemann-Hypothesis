---
type: definition
title: "Base level data for algebraic modular forms"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_space_forms, grh_component_on, grh_space_gamma_f, grh_space_2, grh_emb_fin, grh_weyl_index, grh_weight_rep, grh_class_aut, grh_level_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BaseLevel"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "142-148"
  statement_hash: "b9cd57cb4a0b"
  proof_hash: "95e00b3e1053"
uses_definitions: [grh_fin_place, grh_kf]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Fix a [space](grh_space_2.md) $`V=(J,x)`$ with all signs equal to $`1`$, so $`J`$ is an $`n\times n`$ matrix over $`E`$ and $`x`$ is an invertible adelic matrix such that $`x^*Jx`$ is the identity at every place, with $`J`$ embedded adelically. Fix a weight $`\kappa=(\kappa_1,\kappa_2)`$, where $`\kappa_1`$ assigns a function $`\mathbb N\to\mathbb N`$ to each infinite place and $`\kappa_2`$ assigns an integer to each infinite place. Fix $`m\in\mathbb N`$.

Write $`G_f`$ for the group of invertible matrices over the finite adeles of $`E`$ satisfying $`g^*g=I`$, and let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ be its [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place. Write $`\gamma\mapsto(x^{-1}\gamma x)_f`$ for the [finite component of the rational embedding](grh_emb_fin.md), the map from $`U(J)(E)`$ to $`G_f`$ and set $`\Gamma_f=\{(x^{-1}\gamma x)_f:\gamma\in U(J)(E)\}`$, the [finite adelic image of the rational unitary group](grh_space_gamma_f.md). Let $`F=\mathcal A_\kappa(V)`$ be the complex vector space of [algebraic modular forms of weight](grh_space_forms.md) $`\kappa`$, the functions $`f\colon G_f\to\mathbb C^{I_{n,\kappa_1}}`$ with open right stabilizer and with $`f((x^{-1}\gamma x)_fh)=\rho^V_{\kappa_1,\kappa_2}(\gamma)f(h)`$ for all $`\gamma\in U(J)(E)`$ and $`h\in G_f`$, where $`I_{n,\kappa_1}`$ is the [index set of families of standard fillings](grh_weyl_index.md) and $`\rho^V_{\kappa_1,\kappa_2}`$ is the [weight representation](grh_weight_rep.md) of $`V`$. Right translation $`R=R_{V,\kappa}`$ acts on $`F`$ by $`(R(g)f)(h)=f(hg)`$.

A base-level datum $`B`$ for $`(V,\kappa,m)`$ consists of the following data, subject to the following requirements.

1. A finite set $`S`$ of finite places of $`E`$, viewed as nonzero prime ideals of its ring of integers. For this $`S`$, let $`g\mapsto g_S`$ be the [component cutoff](grh_component_on.md) $`G_f\to G_f`$, which keeps the components at $`S\cup\overline S`$, where $`\overline S`$ consists of the conjugate places, and replaces all other components by the identity. Set $`\pi_S(g)=R(g_S)`$.
2. A complex linear subspace $`Y\subseteq F`$.
3. It is required that for every complex-linear endomorphism $`T`$ of $`F`$, if $`\pi_S(k)T=T\pi_S(k)`$ for every $`k\in K_0`$, then $`T(Y)\subseteq Y`$.
4. It is required that there exist a subgroup $`K\le G_f`$ and a unital monoid homomorphism $`\chi\colon K\to(\mathbb C,\cdot,1)`$ such that $`K`$ is open in $`G_f`$ and $`Y`$ lies in the level space of $`\pi_S`$ for $`(K,\chi)`$:

   $`\displaystyle Y\subseteq\{f\in F\mid \forall k\in K,\ \pi_S(k)f=\chi(k)f\}.`$

5. It is required that for every $`g\in G_f`$ the intersection $`\Gamma_f\cap gK_0g^{-1}`$ satisfies

   $`\displaystyle \#(\Gamma_f\cap gK_0g^{-1})\mid m.`$

   Here $`\#`$ is the ordinary number of elements for a finite group and is $`0`$ for an infinite group. In the latter case, divisibility requires $`m=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L142-L148)

```lean
/-- Base data: places S; a space Y of forms with an open-level character above S ∪ S̄, stable
under operators commuting with K₀ there; all orders |Γ ∩ gK₀g⁻¹| divide m. -/
structure BaseLevel where
  S : Finset (FinPlace E)
  Y : Submodule ℂ (V.forms κ)
  map_mem_Y T : (∀ k : Kf E n, Commute (V.formTranslation κ (componentOn n S k)) T) → Y ≤ Y.comap T
  exists_level : ∃ K χ, K.IsOpen ∧ Y ≤
    levelSpace (.comp (V.formTranslation κ) (componentOn n S)) K χ
  card_aut_dvd g : Nat.card (classAut V.Γf (Kf ..) g) ∣ m
```
