---
type: definition
title: "Determinant-twisted Weyl representation"
status: draft
depends_on: [grh_schur_2, grh_std_tableau, grh_is_std_tableau_set, grh_tableau_poly, grh_schur_det_exp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylRep"
  module: "Lib.GLn.SchurModule.RationalRep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/RationalRep.lean"
  lines: "11-13"
  statement_hash: "c5ca5ed539e1"
  proof_hash: "69d5949ad880"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`n_\tau`$ be a finite set for each $`\tau\in\Phi`$. Fix $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ and $`e\colon\Phi\to\mathbb Z`$. Write $`N_\tau=|n_\tau|`$ and set

```math
I=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n_\tau,N_\tau,\kappa_\tau).
```

An element of the set $`\mathcal T^{\mathrm{std}}(m,N,k)`$ of [chosen standard tableaux](grh_std_tableau.md) is a filling $`T`$, with $`T(h,j,a)\in m`$ for each $`h\in\{0,\ldots,N-1\}`$, $`j\in\{0,\ldots,k(h)-1\}`$, and $`a\in\{0,\ldots,h-1\}`$, that belongs to a fixed finite set chosen once among the [standard tableau sets](grh_is_std_tableau_set.md) for $`(m,N,k)`$. The choice is arbitrary if no finite set is a standard tableau set for $`(m,N,k)`$.

We write $`\rho_{\kappa,e}`$ for the determinant-twisted Weyl representation, the monoid homomorphism

```math
\rho_{\kappa,e}\colon\prod_{\tau\in\Phi}\mathrm{GL}(n_\tau,R)\longrightarrow\mathrm{Mat}_{I\times I}(R),\qquad
\rho_{\kappa,e}(g)=\left(\prod_{\tau\in\Phi}\det(g_\tau)^{e_\tau}\right)\cdot S_\kappa(A),
```

where $`A=(A_\tau)_\tau`$ and $`A_\tau`$ is the underlying matrix of $`g_\tau`$. The determinants, integer powers, and product are computed in the unit group $`R^\times`$, and the resulting unit multiplies every entry of $`S_\kappa(A)`$. Empty products equal $`1`$.

To define the [Schur matrix](grh_schur_2.md) $`S_\kappa(A)`$, use the polynomial ring $`P=R[y_{(\tau,a),q}\mid\tau\in\Phi,\ a\in n_\tau,\ q\in\mathbb N]`$. For $`i\in I`$, let $`b_i\in P`$ be the product over $`\tau`$ of the [tableau minor products](grh_tableau_poly.md) of the underlying filling of $`i_\tau`$, with rows embedded by $`a\mapsto(\tau,a)`$. The source and target row types coincide, so the [Schur determinant exponent](grh_schur_det_exp.md) $`e^{\mathrm{sch}}_\tau`$ is zero at every $`\tau`$ and the determinant factor in the coefficient map is $`1`$. Define $`L\colon R^I\to P`$ by $`L(c)=\sum_{j\in I}c_jb_j`$. Let $`\sigma_A\colon P\to P`$ be the $`R`$-algebra homomorphism given on the variables by

```math
\sigma_A(y_{(\tau,b),q})=\sum_{a\in n_\tau}A_\tau(b,a)y_{(\tau,a),q}.
```

Let $`\lambda_L\colon P\to R^I`$ be a chosen section of $`L`$ (so $`L(\lambda_L(f))=f`$ for $`f`$ in the image of $`L`$), arbitrary off the image of $`L`$. The entry in row $`i`$ and column $`j`$ is

```math
S_\kappa(A)_{ij}=\bigl(\lambda_L(\sigma_A(b_i))\bigr)_j.
```

The domain uses componentwise multiplication and the codomain uses matrix multiplication. It is required that $`\rho_{\kappa,e}(1)=1`$, with the identity matrix on the right, and $`\rho_{\kappa,e}(gg')=\rho_{\kappa,e}(g)\rho_{\kappa,e}(g')`$ for every pair $`g,g'`$ in the domain.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/RationalRep.lean#L11-L13)

```lean
/-- The monoid homomorphism from ∏_τ GL(n_τ,R) to square matrices sending g to ∏_τ
det(g_τ)^{e_τ} times the Schur matrix of g, for integers e_τ. -/
noncomputable def weylRep {Φ R} [CommRing R] [Fintype Φ] {n : Φ → _}
    [∀ τ, Fintype (n τ)] κ (e : Φ → ℤ) := MonoidHom.mk ⟨fun g : ∀ τ, GL (n τ) R ↦
  (∏ τ, (g τ).det ^ e τ) • schur κ (g · |>.1), by simp⟩ (by simp [mul_zpow, smul_mul_smul])
```
