---
type: lemma
title: "Trivial stabilizers at large congruence level for the standard definite unitary group"
status: draft
source:
  kind: note
depends_on: [grh_mem_level_of, grh_is_signed_frame_for_one, grh_std_space_emb_fin, grh_gap_eq_one_of_congr_large_norm]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_cm_type_2, grh_level_of_2, grh_std_space_2, grh_rat_conj, grh_space_gamma_f, grh_congruence_gl, grh_is_signed_frame_for, grh_fin_place, grh_reduce_at_2, grh_class_aut]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "classAut_eq_bot"
  module: "Lib.Shimura.IntegralModel.NeatLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/IntegralModel/NeatLevel.lean"
  lines: "328-338"
  statement_hash: "88edb0d02d71"
  proof_hash: "c4ba7f5c3d16"
---

## Statement

Let $`n`$ and $`\iota`$ be finite index sets. Let $`E`$ be a CM number field equipped with a [CM type structure](../definitions/grh_cm_type_2.md), consisting of a choice of complex embedding inducing each infinite place, and assume that $`E`$ has at least two infinite places. Let $`w\colon\iota\to\Sigma_f`$ be an injective family of finite places of $`E`$. Write $`\mathfrak p_{w(i)}\subset\mathcal O_E`$ for the prime ideal corresponding to $`w(i)`$ and $`q_{w(i)}`$ for the size of its residue field. Assume that

```math
(2|n|)^{[E:\mathbb Q]}<\prod_{i\in\iota}q_{w(i)},
```

with the empty product equal to $`1`$.

Let $`G_f`$ be the [group of unitary matrices](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) in $`\mathrm{GL}_n(\mathbb A_{E,f})`$ for the identity form, using the involution induced by CM conjugation. Let $`\Gamma_f`$ be the diagonal image in $`G_f`$ of the unitary group of the identity form over $`E`$. Write $`\widehat{\mathcal O}_E`$ for the ring of finite adeles integral at every finite place. For every subgroup $`K\le G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ whose elements reduce to the identity at each $`w(i)`$, and for every $`g\in G_f`$, one has

```math
\Gamma_f\cap gKg^{-1}=\{1\}.
```

## Proof

Fix $`K`$ and $`g`$ as in the statement. If $`n`$ is empty, there is only one $`n\times n`$ matrix, so $`G_f`$ is trivial. Now suppose $`n`$ is nonempty and take $`\delta\in\Gamma_f\cap gKg^{-1}`$. By the definition of the [finite adelic image of the rational unitary group](../definitions/grh_space_gamma_f.md) for the [standard space](../definitions/grh_std_space_2.md) with identity Gram matrix and identity adelic point, and the [entrywise description of its finite-adelic embedding](grh_std_space_emb_fin.md), there is a unitary matrix $`\gamma\in\mathrm{GL}_n(E)`$ whose diagonal image $`\gamma_f`$ equals $`\delta`$. Put $`A=g^{-1}\gamma_f g\in K`$.

Set $`\mathfrak a=\prod_{i\in\iota}\mathfrak p_{w(i)}`$ and let $`J=\bigcap_{i\in\iota}\ker(\mathrm{red}_{w(i)})`$ be the ideal of $`\widehat{\mathcal O}_E`$ cut out by the residue maps $`\mathrm{red}_{w(i)}`$. By [membership in the level subgroup](grh_mem_level_of.md), both $`A`$ and $`A^{-1}`$ have entries in $`\widehat{\mathcal O}_E`$, and $`A`$ reduces to the identity at every $`w(i)`$. The entrywise criterion for a matrix to map to the identity gives $`(A-I_n)_{ab}\in J`$ for every $`a,b\in n`$. Thus $`A`$ belongs to the [principal congruence subgroup](../definitions/grh_congruence_gl.md) $`\Gamma(J)=\Gamma_{\mathrm{id}}(J)`$ for the image of $`J`$ in $`\mathbb A_{E,f}`$, with the identity row map.

The contraction of $`J`$ to $`\mathcal O_E`$ equals $`\mathfrak a`$. Indeed, for $`x\in\mathcal O_E`$, reducing its diagonal image at $`w(i)`$ gives the residue of $`x`$ in the local residue field. Since an integer reduces to zero exactly when it belongs to the prime ideal of the place, this residue vanishes exactly when $`x\in\mathfrak p_{w(i)}`$. Since the $`w(i)`$ are distinct, membership in a product of distinct finite-place ideals identifies simultaneous membership in those prime ideals with membership in their product. The multiplicativity of the absolute ideal norm gives

```math
\mathrm N(\mathfrak a)=\prod_{i\in\iota}\mathrm N(\mathfrak p_{w(i)})=\prod_{i\in\iota}q_{w(i)}.
```

Choose an infinite place $`v_0`$ as the distinguished infinite place used in the definition of signed frames. Since [finite adelic unitary elements are signed frames for the identity](grh_is_signed_frame_for_one.md), $`g`$ is a [signed frame](../definitions/grh_is_signed_frame_for.md) with both the complex and the $`E`$-valued matrices equal to $`I_n`$. Since $`A\in G_f`$, its inverse is unitary, so $`(A^{-1})^*A^{-1}=I_n`$. This verifies that $`A^{-1}`$ is a scalar frame with scalar $`1`$ and profinite unit $`1`$. Also, the [conjugate](../definitions/grh_rat_conj.md) of $`I_n`$ by $`\gamma`$ through the distinguished embedding, $`\gamma_{v_0}I_n\gamma_{v_0}^{-1}`$, equals $`I_n`$, since it is conjugation by the image of $`\gamma`$ under the complex embedding at $`v_0`$.

Apply [the rigidity of signed frames under congruences of large norm](grh_gap_eq_one_of_congr_large_norm.md) to this signed frame and $`\gamma`$, with ideals $`\mathfrak a`$ and $`J`$. The scalar-frame and conjugation conditions hold as above, $`A`$ satisfies the required congruence, and the contraction of $`J`$ is contained in $`\mathfrak a`$ by the equality just proved. The norm identity turns the assumed strict inequality into the lemma's norm bound. Hence $`\gamma=I_n`$ and $`\delta=1`$. The intersection is a subgroup and contains the identity, so it equals $`\{1\}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/IntegralModel/NeatLevel.lean#L328-L338)

```lean
/-- Neatness, for E with at least two infinite places:
let w_i be distinct finite places with (2n)^[E:ℚ] < ∏ q_{w_i}, and K ⊂ G_f ∩
GL_n(Ô) a subgroup reducing to 1 modulo every w_i. Then Γ_f ∩ gKg⁻¹ is trivial for all g,
Γ_f the rational unitary group of the definite space I_n. -/
lemma classAut_eq_bot {E : Type} [Field.{0} E] [CMType E] {w : ι → FinPlace E}
    [Nontrivial (InfinitePlace E)] (hw : w.Injective) (b :
  (2 * card n) ^ finrank ℚ E < ∏ i, (w i).q) {K} (hK : K ≤ levelOf w ⊥) g :
  classAut (stdSpace E n).Γf K g = ⊥ := bot_unique (by
  rintro _ ⟨⟨γ, rfl⟩, k⟩; obtain ⟨⟨hk, h⟩, _ : CMBase E⟩ := mem_levelOf.1 (hK k),
    ⟨Classical.ofNonempty⟩
  simp [((isEmpty_or_nonempty n).rec (by subsingleton) fun _ ↦ Subtype.ext ((isSignedFrameFor_one
    g).eq_one_of_congr_large_norm (⨅ i, ker (reduceAt (w i))) (by simpa [← stdSpace_embFin]
    using mod_cast (isSignedFrameFor_one _).1) (stdSpace_embFin γ ▸ ⟨hk, (⟨_,
    mem_iInf.2 fun a ↦ intGL.map_eq_one.1 congr($h a) · ·, rfl⟩)⟩) _ (by rwa [map_prod]) _) :
    γ = 1), ratConj, IsConcreteLE.le_iff, mem_prod_finPlace_iff hw])
```
