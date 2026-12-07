---
type: definition
title: "Common link on the non-z middle coordinates"
status: draft
depends_on: [grh_link_2, grh_z_form_pair, grh_isotropic_frame_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "commonLink"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "51-52"
  statement_hash: "39742087990e"
  proof_hash: "8a70112d3f2f"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring with involution, and let $`\mathfrak s`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$, where $`z`$ denotes the index in the singleton summand. Let $`T`$ be any $`M\times M`$ matrix over $`R`$. On the full index set $`I=\{0,\ldots,\varrho-1\}\sqcup(M\sqcup\{0,\ldots,\varrho-1\})`$, let $`J`$ be the split Gram matrix with middle block $`T`$ and identity blocks pairing the first and last summands. Take $`\gamma,\gamma'\in U(J)=\{g\in\mathrm{GL}_I(R)\mid g^*Jg=J\}`$, where $`g^*`$ is the conjugate transpose.

For $`\eta\in U(J)`$, write $`F_\eta=(f_X\mid\eta f_X)`$ for the [isotropic frame pair](grh_isotropic_frame_pair.md) of $`\eta`$, the matrix with columns $`e_1,\ldots,e_\varrho,\eta e_1,\ldots,\eta e_\varrho`$, and let $`\pi_M`$ be the projection onto the middle coordinates. The [link](grh_link_2.md) used in the definition is the submodule
```math
L_\eta=\{(\pi_M y,\pi_M(\eta^{-1}y))\mid y\in R^I,\ F_\eta^*Jy=0\}\subseteq R^M\oplus R^M.
```
Define the row map $`\ell_z:R^M\to R`$ by $`\ell_z(u)=\sum_{m\in M}T_{z,m}u_m`$. The block-diagonal matrix $`\mathrm{diag}(T_{z\bullet},T_{z\bullet})`$, the [doubled](grh_z_form_pair.md) $`z`$-row of $`T`$, acts by $`(u,v)\mapsto(\ell_z(u),\ell_z(v))`$. We write $`\mathrm{link}^\circ(\gamma,\gamma')`$ for the common link, the following $`R`$-submodule of $`R^\kappa`$:
```math
\bigl\{u|_\kappa\mid u,v\in R^M,\ (u,v)\in L_\gamma\cap L_{\gamma'},\ \ell_z(u)=0,\ \ell_z(v)=0\bigr\}.
```
Here $`u|_\kappa`$ restricts the first component to the $`\kappa`$ summand. The same pair $`(u,v)`$ must lie in both links.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L51-L52)

```lean
/-- The space T° of x for which some pair (x, x'), both components orthogonal to z, lies in the
links of both γ and γ'. -/
def commonLink :=
  (link γ ⊓ link γ' ⊓ (Filling.zFormPair T).mulVecLin.ker).map (.funLeft R R (.inl ∘ .inl))
```
