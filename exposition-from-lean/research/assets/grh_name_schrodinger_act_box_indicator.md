---
type: lemma
title: "The operator associated to a Schrödinger translate of the box indicator"
status: draft
source:
  kind: note
depends_on: [grh_name_schrodinger_comb]
uses_definitions: [grh_name, grh_schrodinger_act, grh_space_u3f1, grh_fin_vec_2, grh_proj_on, grh_weil_data, grh_schrodinger_comb, grh_heisenberg_comb]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.name_schrodingerAct_boxIndicator"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "85-87"
  statement_hash: "d6553acc2b77"
  proof_hash: "096ce8c8217b"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and let $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the finite idele in that datum. Let $`n`$ be a finite index set and $`s:n\to\mathbb Z^\times`$ a sign function. Let $`S`$ be a set of finite places of $`E`$ with $`S\cap\overline S=\varnothing`$, where $`\overline S=\{w:\overline w\in S\}`$. For every Hermitian space with a chosen adelic point $`V`$ for $`(E,n,s)`$, every $`y\in\mathbb A_{E,f}^n`$, and every $`f\in\mathcal S(V)`$, one has the following equality in the adelic Heisenberg model $`\mathcal S(V)`$.

```math
\mathcal N_S\bigl(\sigma_S(y)\mathbf 1_{\Lambda_S}\bigr)f
=\varrho_V\!\left(\lambda_f(e_{S\cup\overline S}\,y)\right)\bigl(P^S_Vf\bigr).
```

Here $`\Lambda_S`$ is the set of finite adelic vectors whose coordinates are integral at every place in $`S`$, and $`\mathbf 1_{\Lambda_S}`$ is its complex-valued indicator. The finite [Schrödinger operator](../definitions/grh_schrodinger_act.md) $`\sigma_S(y)`$ acts by

```math
(\sigma_S(y)\Psi)(x)
=\chi\!\left(\tfrac12\sum_{i\in n}\overline{y_i}\,e_S(2x_i+y_i)\right)\Psi(x+y),
\qquad \chi(u)=\psi_f(j\alpha\overline\alpha\,u),
```

where $`j`$ is from the Weil datum and $`\psi_f`$ is the standard finite adelic additive character. For any set $`T`$ of finite places, $`e_T`$ is the finite adele equal to $`1`$ at the places in $`T`$ and $`0`$ at the other finite places. It acts on vectors coordinatewise. The [finite-place vector embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f`$ sends a finite adelic vector $`z`$ to the adelic vector with zero archimedean part and finite part $`\alpha z`$. The maps $`\mathcal N_S`$, $`\varrho_V`$, and $`P^S_V`$ are the [naming map](../definitions/grh_name.md), the [Heisenberg operator](../definitions/grh_space_u3f1.md), and the [finite-place averaging operator](../definitions/grh_proj_on.md), respectively.

## Proof

Let $`c`$ be the finitely supported complex coefficient function on $`\mathbb A_{E,f}^n`$ with $`c(y)=1`$ and $`c(z)=0`$ for every $`z\ne y`$. Write $`C^{\mathrm{Sch}}_S`$ for the [Schrödinger combination map](../definitions/grh_schrodinger_comb.md) and $`C^{\mathrm{H}}_{V,S}`$ for the [Heisenberg combination map](../definitions/grh_heisenberg_comb.md). Both maps send a coefficient family to the finite sum of its coefficients times the corresponding generator images. Since $`c`$ has the single support point $`y`$ and its coefficient there is $`1`$, these sums give

```math
\begin{aligned}
C^{\mathrm{Sch}}_S(c)&=\sigma_S(y)\mathbf 1_{\Lambda_S},\\
C^{\mathrm{H}}_{V,S}(c)&=\varrho_V\!\left(\lambda_f(e_{S\cup\overline S}\,y)\right)\circ P^S_V.
\end{aligned}
```

By [the identity between the naming operator of a Schrödinger combination and the Heisenberg combination](grh_name_schrodinger_comb.md), applied under $`S\cap\overline S=\varnothing`$ to $`V`$, $`c`$, and $`f`$, we have $`\mathcal N_S(C^{\mathrm{Sch}}_S(c))f=C^{\mathrm{H}}_{V,S}(c)f`$. Substituting the two singleton evaluations and evaluating the operator composition at $`f`$ gives the asserted identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L85-L87)

```lean
@[local simp] lemma name_schrodingerAct_boxIndicator y f :
  V.name S (schrodingerAct S y (boxIndicator n S)) f = V.ϱ (finVec (idem S.conjClosure • y))
  (V.projOn S f) := by simpa using V.name_schrodingerComb hS (.single y 1) f
```
