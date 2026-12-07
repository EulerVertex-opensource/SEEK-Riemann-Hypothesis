---
type: definition
title: "Algebraic modular forms of weight κ on a definite unitary space"
status: draft
depends_on: [grh_smooth_form, grh_emb_fin, grh_weight_rep, grh_space_2, grh_weyl_index, grh_conj_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.forms"
  module: "Lib.Adelic.CuspForms.SmoothFormPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/SmoothFormPairing.lean"
  lines: "37-37"
  statement_hash: "3e87e97e56a3"
  proof_hash: "3456b6e744cc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, at each infinite place $`w`$, with a complex embedding $`\Phi_w`$ inducing $`w`$. Write $`V_E^\infty`$ for the set of infinite places and $`\mathbb A_{E,f}`$ for the ring of finite adeles. Put $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, and let $`\iota:E\to\mathbb A_E`$ be the diagonal map with infinite components $`\Phi_w`$ and the usual finite adelic component.

Let $`n`$ be a finite index set. A [Hermitian space with a chosen adelic point](grh_space_2.md) $`V`$ of signature $`1`$ consists of a matrix $`J\in\mathrm{Mat}_n(E)`$ and an invertible matrix $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*\iota(J)x=I_n`$ at every infinite place and in the finite adelic component, where $`\iota`$ acts entrywise and $`*`$ denotes conjugate transpose. Let $`\kappa=(\kappa_1,\kappa_2)`$ with $`\kappa_1:V_E^\infty\to(\mathbb N\to\mathbb N)`$ giving the column multiplicities by height and $`\kappa_2:V_E^\infty\to\mathbb Z`$ giving the determinant exponent at each place. Put $`W_\kappa=\mathbb C^{I_{n,\kappa_1}}`$, the complex coordinate space indexed by the [set](grh_weyl_index.md) $`I_{n,\kappa_1}`$ of families of the chosen standard tableaux, one at each infinite place, with row index set $`n`$ and multiplicities specified by $`\kappa_1`$.

Write $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\}`$ with its finite adelic topology, and write $`U(J)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^*J\gamma=J\}`$. For $`\gamma\in U(J)(E)`$, let $`(x^{-1}\gamma x)_f`$ be the [finite component](grh_emb_fin.md) of $`x^{-1}\iota(\gamma)x`$. Let $`\rho^V_{\kappa_1,\kappa_2}(\gamma)`$ be the operator on $`W_\kappa`$ given by the [weight representation](grh_weight_rep.md) of $`V`$: apply the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa_1,\kappa_2}`$ to the tuple of infinite components of that same conjugate.

We write $`\mathcal A_\kappa(V)`$ for the complex linear subspace of functions $`f:G_f(E,n)\to W_\kappa`$ with pointwise operations, defined by the following two conditions; it is the space of [smooth equivariant forms](grh_smooth_form.md) for the embedding $`\gamma\mapsto(x^{-1}\gamma x)_f`$ and the representation $`\rho^V_{\kappa_1,\kappa_2}`$. The right stabilizer
```math
\{k\in G_f(E,n): f(gk)=f(g)\ \text{for every }g\in G_f(E,n)\}
```
is open in $`G_f(E,n)`$, and the left equivariance identity
```math
f((x^{-1}\gamma x)_fg)=\rho^V_{\kappa_1,\kappa_2}(\gamma)f(g)
\qquad\text{holds for every }\gamma\in U(J)(E)\text{ and every }g\in G_f(E,n).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/SmoothFormPairing.lean#L37-L37)

```lean
/-- Algebraic modular forms of weight κ on a definite space V: functions f on G_f with open
right stabiliser and f(γg) = ρ_κ(γ)f(g) for rational γ, ρ_κ = `Space.weightRep`. -/
def Space.forms := SmoothForm V.embFin (V.weightRep κ.1 κ.2)
```
