---
type: definition
title: "Rational unitary elements with a prescribed link and nonzero frame discriminant"
status: draft
depends_on: [grh_term_disc, grh_link_2, grh_filling_is_admissible]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termsOfLink"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "404-406"
  statement_hash: "d33f141e248b"
  proof_hash: "6b4adef04f66"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Fix a shape $`\mathfrak{s}`$ with $`\rho`$ hyperbolic pairs, a finite middle index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Fix filling data $`S`$ over $`E`$ of shape $`\mathfrak{s}`$, and let $`N`$ be its natural number, viewed in $`E`$ where it occurs in the form and discriminant. Set $`M=\kappa\sqcup\{z\}`$, where the extra index labels the basis vector $`z`$. Let $`G_S(E)`$ be the group of $`E`$-linear automorphisms preserving the Hermitian form $`h`$ with $`\rho`$ standard hyperbolic pairs $`(e_j,e_j^*)`$ and middle Gram matrix $`T=\mathrm{diag}(I_\kappa,-N)`$ on $`E^M`$.

For any $`E`$-linear subspace $`\Lambda\subseteq E^{M\sqcup M}`$, we write

```math
\mathcal T_S(\Lambda)=\{\gamma\in G_S(E):\mathfrak d_S(\gamma)\ne 0\ \text{and}\ \mathrm{link}_T(\gamma)=\Lambda\}.
```

Here $`\mathfrak d_S`$ is the [discriminant of the last two leading frame minors](grh_term_disc.md): for the frame $`(f_1,\ldots,f_{\rho+1})=(e_1,\ldots,e_\rho,z)`$, set $`Z(\gamma)=(h(f_i,\gamma f_j))_{i,j=1}^{\rho+1}`$. If $`D_m(\gamma)`$ is the determinant of its leading $`m\times m`$ submatrix, then

```math
\mathfrak d_S(\gamma)=D_{\rho+1}(\gamma)\overline{D_{\rho+1}(\gamma)}-N^2D_\rho(\gamma)\overline{D_\rho(\gamma)},
```

where the bar denotes the CM involution of $`E`$. Let $`X=\mathrm{span}_E(e_1,\ldots,e_\rho)`$ and let $`p_M`$ be the coordinate projection onto the middle summand $`E^M`$. Under the identification $`E^{M\sqcup M}=E^M\times E^M`$, the [link](grh_link_2.md) is the subspace

```math
\mathrm{link}_T(\gamma)=\{(p_M(y),p_M(\gamma^{-1}y)):y\in X^\perp\cap(\gamma X)^\perp\}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L404-L406)

```lean
/-- The set of rational elements γ of the unitary group with 𝗀(γ) ≠ 0 (`frameDisc`) and link
equal to Λ. -/
def termsOfLink Λ := {γ | S.termDisc γ ≠ 0 ∧ link γ = Λ}
```
