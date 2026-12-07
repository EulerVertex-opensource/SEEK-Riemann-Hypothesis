---
type: lemma
title: "The algebraic matrix coefficient recovers the original automorphic form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_of_alg_form, grh_to_alg_form, grh_is_hc_param_2, grh_type_kernel, grh_space_form, grh_alg_form, grh_gram_form, grh_highest_vector, grh_conj_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ofAlgForm_toAlgForm"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "87-87"
  statement_hash: "b68ed6e6e595"
  proof_hash: "fd0fa089186c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`V_E^\infty`$ be its set of infinite places, and let $`n`$ be a finite index set with $`N=|n|`$. Fix maps $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$, $`e:V_E^\infty\to\mathbb Z`$, $`l:V_E^\infty\to(n\to\mathbb Z)`$, and $`s:n\to\mathbb Z^\times`$. Let $`V`$ be a standard space for $`(E,n,s)`$, so $`s(i)=1`$ for every $`i\in n`$ and the adelic point of $`V`$ is the identity.

Assume that $`l`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$. This means that for every $`w\in V_E^\infty`$ the map $`l(w)`$ is injective and, for every $`i\in n`$, there is a natural number $`p< N`$ such that
```math
l(w)(i)=2\left(e(w)+\sum_{p< j< N}\kappa(w)(j)\right)+N-1-2p.
```
Let $`e_{l,s}`$ be the [type kernel](../definitions/grh_type_kernel.md), the product of the local discrete-series kernels with parameters $`l(w)`$. Write $`y\mapsto\phi_y`$ for the [complex-linear equivalence](../definitions/grh_to_alg_form.md) from the space $`\mathcal A(V,e_{l,s})`$ of [automorphic forms of type](../definitions/grh_space_form.md) $`e_{l,s}`$ to the space $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ of smooth [algebraic forms](../definitions/grh_alg_form.md). For every $`y\in\mathcal A(V,e_{l,s})`$,
```math
F_{\phi_y}=\underline y
```
as functions on the adelic unitary group $`G(E,s)=G_\infty(E,s)\times G_f(E,n)`$, where $`\underline y`$ is the underlying function of $`y`$. Here $`\phi\mapsto F_\phi`$ is the [highest-vector coefficient map](../definitions/grh_of_alg_form.md), which sends an algebraic form $`\phi`$ to the function whose value at $`(g_\infty,g_f)`$ is $`\langle v^+_{\kappa,l},\overline\rho_{\kappa,e}(g_\infty^{-1})\phi(g_f)\rangle_{G_{n,\kappa}}`$, with $`\langle\cdot,\cdot\rangle_{G_{n,\kappa}}`$ the [Gram form](../definitions/grh_gram_form.md), $`v^+_{\kappa,l}`$ the [highest weight coordinate vector](../definitions/grh_highest_vector.md), and $`\overline\rho_{\kappa,e}`$ the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md).

## Proof

By definition, $`y\mapsto\phi_y`$ is the inverse of the bijection $`\phi\mapsto F_\phi`$ from $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ onto $`\mathcal A(V,e_{l,s})`$, so $`F_{\phi_y}`$ is the underlying function of $`y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L87-L87)

```lean
lemma ofAlgForm_toAlgForm y : ofAlgForm l s (V.toAlgForm h y) = y := congr($((V.toAlgForm h).3 y))
```
