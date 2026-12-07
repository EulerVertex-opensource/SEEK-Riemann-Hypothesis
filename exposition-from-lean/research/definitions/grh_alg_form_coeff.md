---
type: definition
title: "Coefficient map for algebraic forms"
status: draft
depends_on: [grh_conj_weyl_rep, grh_weyl_index, grh_alg_form, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "algFormCoeff"
  module: "Lib.GLn.SchurModule.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurOrthogonality.lean"
  lines: "22-24"
  statement_hash: "7cfdbc1e98cf"
  proof_hash: "b0f0fc1b3706"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`V_E^\infty`$ for its set of infinite places. Let $`n`$ be a finite index set, $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$, and $`e\colon V_E^\infty\to\mathbb Z`$. Put $`W=\mathbb C^{I_{n,\kappa}}`$ with pointwise vector space operations, where $`I_{n,\kappa}`$ is the [Weyl index set](grh_weyl_index.md). An index is a family that chooses, at each place $`\tau`$, a filling from the chosen standard set for row set $`n`$, height bound $`|n|`$, and multiplicity data $`\kappa(\tau)`$.

Choose $`s\colon n\to\mathbb Z^\times=\{1,-1\}`$ and a complex-linear functional $`L\colon W\to\mathbb C`$. Set $`G_\infty(E,s)=\prod_{\tau\in V_E^\infty}U(\mathrm{diag}(s))(\mathbb C)`$ and $`G(E,s)=G_\infty(E,s)\times G_f(E,n)`$. Here $`U(J)`$ consists of invertible matrices $`u`$ satisfying $`u^*Ju=J`$, and $`G_f(E,n)=U(I_n)(\mathbb A_{E,f})`$ uses the involution on the finite adeles induced by CM conjugation. Write $`\overline\rho_{\kappa,e}`$ for the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) on $`W`$ (of the group $`G_\infty(E,s)`$, or of the group with all signs positive, as the argument indicates). It acts by the matrix of the [Weyl representation](grh_weyl_rep.md) $`\rho_{\kappa,e}`$ evaluated at the family of entrywise complex conjugates of the archimedean matrices.

The domain is the complex vector space $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ of [algebraic forms](grh_alg_form.md): functions $`\phi\colon G_f(E,n)\to W`$ with open stabilizer under right translation and with $`\phi(\iota_f(\gamma)h)=\overline\rho_{\kappa,e}(\iota_\infty(\gamma))\phi(h)`$ for every $`\gamma\in U(I_n)(E)`$ and $`h\in G_f(E,n)`$. Here the action is that of the group for the all-positive sign vector $`\mathbf 1`$, and $`\iota_f`$ and $`\iota_\infty`$ are the finite and archimedean components of the rational embedding for the standard space with form matrix $`I_n`$ and change of basis equal to the identity.

The coefficient map along $`L`$ (for the signs $`s`$) is the complex-linear map $`\phi\mapsto F^{L}_\phi`$ from $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ to the space of all functions $`G(E,s)\to\mathbb C`$, with pointwise vector space operations, given by

```math
F^{L}_\phi(g_\infty,g_f)
= L\!\left(\overline\rho_{\kappa,e}(g_\infty^{-1})\bigl(\phi(g_f)\bigr)\right).
```

For each $`(g_\infty,g_f)`$, the coordinate map composes evaluation at $`g_f`$ restricted to the algebraic-form subspace, the linear action of $`g_\infty^{-1}`$, and the functional $`L`$, in that order. The product of these coordinate maps gives the stated linear map.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurOrthogonality.lean#L22-L24)

```lean
/-- For a linear functional L on vectors of weight κ, the linear map sending an algebraic form φ
to the function g ↦ L(ḡ_∞⁻¹ φ(g_f)) on G, acting through `conjWeylRep`. -/
@[simps! -isSimp apply] noncomputable def algFormCoeff (s : n → _) (L :
  (WeylIndex n κ → ℂ) →ₗ[ℂ] ℂ) : AlgForm (E :=
  E) n κ e →ₗ[ℂ] G E s → ℂ := .pi fun g ↦ L ∘ₗ conjWeylRep κ e g.1⁻¹ ∘ₗ .domRestrict (.proj g.2) _
```
