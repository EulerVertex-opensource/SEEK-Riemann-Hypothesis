---
type: lemma
title: "Positivity of the row index, saturation index, and class gauge"
status: draft
source:
  kind: note
depends_on: [grh_exists_lifts_link_disc_sq_le]
uses_definitions: [grh_terms_over, grh_filling_has_level, grh_x_rows_index, grh_term_position, grh_saturation_index, grh_class_gauge, grh_filling_classes, grh_g_res, grh_rat_to_fin, grh_is_normal_form, grh_term_disc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.one_le_xRowsIndex_and_saturationIndex"
  module: "New.Filling.LinkPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LinkPairing.lean"
  lines: "181-184"
  statement_hash: "5ee20587d994"
  proof_hash: "556e7a62a83f"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a shape of hyperbolic rank $`\varrho`$, let $`S`$ be filling data over $`E`$ of shape $`\mathfrak s`$, and let $`c\in\mathcal C_S`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Fix $`c'\in\mathcal C_S`$, $`\gamma\in G_S(E)`$, $`j\in\{0,\ldots,\varrho+1\}`$, and $`s\in\mathsf G_S`$. Here $`\mathcal C_S`$ is the [double-coset set](../definitions/grh_filling_classes.md) for the standard unitary group on $`X_0`$ at the column level, $`G_S(E)`$ is the rational unitary group of the filling form, and $`\mathsf G_S`$ is the [product of the general linear groups](../definitions/grh_g_res.md) on the full basis index set over the residue fields at the chosen places.

Put $`k=h_c^{-1}\gamma_fh_{c'}=\mathrm{pos}_S(c,c',\gamma)`$, the [term position](../definitions/grh_term_position.md), in the finite adelic unitary group written in the lattice basis; here $`\gamma\mapsto\gamma_f`$ is the [rational-to-finite map](../definitions/grh_rat_to_fin.md). Assume $`\gamma\in\mathcal T(c,s,c')`$, the [set of terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$, meaning that $`k`$ lies in the integral lattice stabilizer and reduces to $`s`$. Assume also that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$, meaning that $`\gamma`$ is [in normal form from the frame index](../definitions/grh_is_normal_form.md) $`j`$, that the leading $`j\times j`$ minor $`D_j`$ of the rational frame-product matrix $`Z(\gamma)`$ is nonzero, and that $`\varrho< j`$ if and only if the [term discriminant](../definitions/grh_term_disc.md) $`\mathfrak d_S(\gamma)`$ is nonzero. The empty leading minor is $`1`$.

Write $`i_j(u)`$ for the [row-span index](../definitions/grh_x_rows_index.md): the additive index of the $`\widehat{\mathcal O}_E`$-span of the conjugates of the first $`\min(j,\varrho)`$ rows of the adelic frame-product matrix of $`u`$, viewed as columns, in the corresponding span of the first $`\varrho`$ rows. Write $`\mathrm{sat}(k)`$ for the [saturation index](../definitions/grh_saturation_index.md): the additive relative index of the $`\widehat{\mathcal O}_E`$-span of the columns $`e_1,\ldots,e_\varrho,ke_1,\ldots,ke_\varrho`$ in the intersection of their finite adelic span with the standard integral coordinate module. Both indices are natural numbers, with an infinite index recorded as $`0`$. With $`N`$ the prime of $`S`$ and $`f`$ the number of infinite places of $`E`$, set

```math
m_j(\gamma)=\frac{|\mathrm{Norm}_{E/\mathbb Q}(D_j)|}{N^{2\max(j-\varrho,0)f}},\qquad
\mathfrak d^{*}_j(c,c',\gamma)=\frac{\max\left\{\prod_{v\mid\infty}|\Phi_v(\mathfrak d_S(\gamma))|,\ N^f m_j(\gamma)\right\}}{i_j(k)i_j(k^{-1})}.
```

The products and quotient in the [class gauge](../definitions/grh_class_gauge.md) $`\mathfrak d^{*}_j(c,c',\gamma)`$ are taken in $`\mathbb R`$, with division by zero defined to be zero. Then $`1\le i_j(k)`$, $`1\le \mathrm{sat}(k)`$, and $`0<\mathfrak d^{*}_j(c,c',\gamma)`$.

## Proof

The rational link $`\mathrm{link}(\gamma)`$ is the image in two copies of the middle coordinate space of the subspace orthogonal to $`X`$ and $`\gamma X`$, where $`X=\mathrm{span}_E(e_1,\ldots,e_\varrho)`$. The map takes a vector to the middle coordinates of that vector and of its image under $`\gamma^{-1}`$. In particular, the link is a subspace of a finite-dimensional $`E`$-vector space. By the existence of a left-invertible basis matrix for every subspace of a finite coordinate space, it has a column basis represented by a matrix $`v`$ over $`E`$ with a finite column index set and a left inverse. Thus $`v`$ has a left inverse and its column span equals the link.

Apply [integral lifts of a link basis with a squared discriminant bound](grh_exists_lifts_link_disc_sq_le.md) using the term-membership and level hypotheses and this matrix $`v`$. Its conclusion gives an adelic change of basis with integral lifts and a discriminant bound, together with the nonvanishing

```math
w=i_j(k)i_j(k^{-1})\mathrm{sat}(k)\ne 0
```

for the product of the three indices cast to $`\mathbb R`$. If any of the three natural numbers were zero, its real cast would be zero and so would $`w`$. Hence each is nonzero. A nonzero natural number is at least $`1`$, giving the two claimed index bounds. The same argument gives $`1\le i_j(k^{-1})`$, so the denominator of the class gauge is strictly positive in $`\mathbb R`$.

By positivity of the normalized minor norm for an element of level $`j`$, $`m_j(\gamma)>0`$. Also $`N`$ is prime by the filling data, so $`N>0`$ and $`N^f>0`$. The maximum in the numerator of the class gauge is at least $`N^f m_j(\gamma)`$, which is strictly positive. Dividing by the positive denominator proves $`\mathfrak d^{*}_j(c,c',\gamma)>0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LinkPairing.lean#L181-L184)

```lean
lemma one_le_xRowsIndex_and_saturationIndex (h : γ ∈ S.termsOver c s c') (hc : S.HasLevel j γ) : 1 ≤
  S.xRowsIndex j (S.termPosition c c' γ) ∧ 1 ≤ S.saturationIndex (S.termPosition c c' γ) ∧ 0 <
  S.classGauge j c c' γ := (exists_basis_matrix _).choose_spec.elim (exists_lifts_linkDiscSq_le h
  hc) |>.elim (by simp_all [classGauge, hc.minorNorm_pos, ← not_lt, zero_lt_iff])
```
