---
type: definition
title: "The valuation-ring submodule of algebraic forms integral at a finite adelic element"
status: draft
depends_on: [grh_weyl_gauge, grh_alg_form, grh_gauge_le, grh_std_tableau, grh_weight_rep, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integralFormsAt"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "62-64"
  statement_hash: "211577e814e1"
  proof_hash: "83f2b7b49108"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\tau:E\hookrightarrow\mathbb C`$ inducing each infinite place $`\tau\in V_E^\infty`$. Let $`n`$ be a finite index set, and fix $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$. Write $`G_f(E,n)`$ for the group of invertible $`n\times n`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=I_n`$, where $`*`$ is conjugate transpose for the CM involution. Let $`I_{n,\kappa}`$ be the Weyl index set, whose elements choose at each $`\tau`$ a filling in the set $`\mathcal T^{\mathrm{std}}(n,|n|,\kappa(\tau))`$ of [chosen standard tableaux](grh_std_tableau.md). The complex vector space $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ of [algebraic forms](grh_alg_form.md) consists of functions $`\phi:G_f(E,n)\to\mathbb C^{I_{n,\kappa}}`$ with open right-translation stabilizer and $`\phi(\gamma_f g)=\rho^{I_n}_{\kappa,e}(\gamma)\phi(g)`$ for every rational unitary element $`\gamma\in U(I_n)(E)`$ and every $`g\in G_f(E,n)`$. Here $`\gamma_f`$ is its finite adelic image and $`\rho^{I_n}_{\kappa,e}`$ is the [weight representation](grh_weight_rep.md) of the standard Hermitian space $`I_n`$.

Let $`p\in\mathbb N`$ be prime and fix a unital ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$. Let $`\mathcal O_{\iota_p}`$ be the valuation ring
```math
\mathcal O_{\iota_p}=\{a\in\mathbb C\mid |\iota_p(a)|_p\le 1\}.
```
For each $`\tau`$, let $`A_\tau:\mathbb A_{E,f}\to\mathbb C_p`$ be the map given by projection to the completion at the prime induced by $`x\mapsto\iota_p(\Phi_\tau(\bar x))`$, followed by the chosen continuous extension of that embedding. On matrices, $`A_\tau`$ acts entrywise. Let $`\rho_{\kappa,e}`$ denote the [determinant-twisted Weyl representation](grh_weyl_rep.md) over $`\mathbb C_p`$, the Schur matrix of a tuple $`(B_\tau)_\tau`$ multiplied by $`\prod_\tau\det(B_\tau)^{e(\tau)}`$.

For a complex subspace $`S\subseteq\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ and $`d\in G_f(E,n)`$, we write $`S^{\mathrm{int}}_{\iota_p,d}`$ for the $`\mathcal O_{\iota_p}`$-submodule of $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ with underlying set
```math
\left\{\phi\in S\ \middle|\ \forall g\in G_f(E,n),\quad
\left\|\rho_{\kappa,e}\!\left((A_\tau((gd)^{-1}))_\tau\right)
\bigl(\iota_p\circ\phi(g)\bigr)\right\|_\infty\le 1\right\}.
```
The norm is the maximum of the $`p`$-adic absolute values of the coordinates, with value $`0`$ for an empty coordinate set. This submodule inherits the zero form and pointwise addition. A scalar $`a\in\mathcal O_{\iota_p}`$ acts by pointwise multiplication by $`a`$ through the inclusion $`\mathcal O_{\iota_p}\subseteq\mathbb C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L62-L64)

```lean
/-- The O_ι-module of forms φ in S that are integral at d: the value φ(g) has gauge at most 1 at
gd for every g. -/
noncomputable def integralFormsAt (S : Submodule ℂ (AlgForm n κ e)) d := S.restrictScalars
  embValRing ⊓ by use! .ofPred (GaugeLe d 1), ?_, ?_, fun a ↦ (weylGauge_smul .. |>.trans_le <|
  mul_le_one₀ a.2 ?_ <| · ·) <;> simp_all [GaugeLe, weylGauge, (norm_add_le_max ..).trans]
```
