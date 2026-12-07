---
type: lemma
title: "The finite adelic matrix of a term position"
status: draft
source:
  kind: note
depends_on: [grh_gram_bessel_lattice_basis]
uses_definitions: [grh_term_position, grh_filling_class_basis, grh_shape_2, grh_filling_2, grh_filling_g_fin, grh_filling_classes, grh_lat_basis, grh_to_bessel_h, grh_to_lat_basis, grh_incl_h_fin, grh_rat_to_fin, grh_adelic_to_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.coe_termPosition"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "59-60"
  statement_hash: "348d0eab5213"
  proof_hash: "3036544b0047"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md), consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles, $`\iota\colon E\to A`$ for the diagonal embedding, and $`I=\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}`$ for the matrix index set.

Write $`G_S(E)`$ for the unitary group of the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(1_\kappa,-N)`$ in the standard basis. Write $`G^{\mathrm{lat}}_f`$ for the corresponding [finite adelic unitary group in the lattice basis](../definitions/grh_filling_g_fin.md). For a unitary group element $`g`$, let $`\underline g`$ denote its image in the ambient general linear group. For a class $`a\in\mathcal C_S`$, the [set of classes](../definitions/grh_filling_classes.md), let $`\tilde a`$ be the chosen representative of that double coset for the identity form on $`\kappa`$, and let $`B^{\mathrm{lat}}`$ be the [lattice basis matrix](../definitions/grh_lat_basis.md) of $`S`$. The matrix $`H_a`$ is the image of $`\tilde a`$ under the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$, viewed in $`\mathrm{GL}_I(A)`$. It acts by $`\tilde a`$ on the $`\kappa`$ block and fixes $`z`$ and both hyperbolic blocks. Thus $`H_aB^{\mathrm{lat}}=B_a`$, the [basis matrix attached to the class](../definitions/grh_filling_class_basis.md) $`a`$.

For every $`c,c'\in\mathcal C_S`$ and every $`\gamma\in G_S(E)`$, the [term position](../definitions/grh_term_position.md) $`\mathrm{pos}_S(c,c',\gamma)`$ satisfies the following identity in $`\mathrm{GL}_I(A)`$, where $`\mathrm{GL}_I(\iota)`$ applies $`\iota`$ entrywise.

```math
\underline{\mathrm{pos}_S(c,c',\gamma)}
= B_c^{-1}\,\mathrm{GL}_I(\iota)(\underline\gamma)\,B_{c'}.
```

## Proof

The [change to the lattice basis](../definitions/grh_to_lat_basis.md) is the inverse of the conjugation isomorphism for the matrix $`B^{\mathrm{lat}}`$, with the Gram matrix identity supplied by the [Gram matrix in the Bessel lattice basis](grh_gram_bessel_lattice_basis.md). Thus

```math
\underline{(B^{\mathrm{lat}})^{-1}gB^{\mathrm{lat}}}=(B^{\mathrm{lat}})^{-1}\underline g B^{\mathrm{lat}}
\qquad(g\in G_S(A)).
```

By definition, the [finite adelic inclusion](../definitions/grh_incl_h_fin.md) first applies $`\iota_{\mathfrak s,N}`$ and then the change to the lattice basis. Since $`h_a`$ is the image of $`\tilde a`$ under this inclusion, this gives

```math
\underline{h_a}=(B^{\mathrm{lat}})^{-1}H_aB^{\mathrm{lat}}.
```

The [rational-to-finite map](../definitions/grh_rat_to_fin.md) $`\gamma\mapsto\gamma_f`$ first applies the diagonal map into the adelic group and then the [finite-part map](../definitions/grh_adelic_to_fin.md). On underlying invertible matrices, the entrywise homomorphism of unitary groups applies its ring homomorphism entrywise. The first map therefore applies the diagonal map into the full adele ring, and the second projects to the finite component before changing basis. The finite component of the diagonal map is $`\iota`$. Writing $`M=\mathrm{GL}_I(\iota)(\underline\gamma)`$, we obtain

```math
\underline{\gamma_f}=(B^{\mathrm{lat}})^{-1}MB^{\mathrm{lat}}.
```

The inclusion of $`G^{\mathrm{lat}}_f`$ into the ambient general linear group preserves multiplication and inverses. Applying it to the defining product $`\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}`$ gives

```math
\begin{aligned}
\underline{\mathrm{pos}_S(c,c',\gamma)}
&=((B^{\mathrm{lat}})^{-1}H_cB^{\mathrm{lat}})^{-1}((B^{\mathrm{lat}})^{-1}MB^{\mathrm{lat}})((B^{\mathrm{lat}})^{-1}H_{c'}B^{\mathrm{lat}})\\
&=(B^{\mathrm{lat}})^{-1}H_c^{-1}MH_{c'}B^{\mathrm{lat}}\\
&=(H_cB^{\mathrm{lat}})^{-1}M(H_{c'}B^{\mathrm{lat}})\\
&=B_c^{-1}MB_{c'}.
\end{aligned}
```

The second equality uses the inverse-of-a-product identity and cancels the adjacent factors $`B^{\mathrm{lat}}(B^{\mathrm{lat}})^{-1}`$. The last equality substitutes the definition of $`B_c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L59-L60)

```lean
lemma coe_termPosition c c' γ : (S.termPosition c c' γ).1 =
  (classBasis c)⁻¹ * .map (algebraMap E _) γ * classBasis c' := by simp [classBasis]
```
