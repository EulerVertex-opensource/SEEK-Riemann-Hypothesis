---
type: lemma
title: "The integral-box indicator names the adelic projection"
status: draft
source:
  kind: note
depends_on: [grh_name_schrodinger_act_box_indicator]
uses_definitions: [grh_name, grh_proj_on, grh_schrodinger_act, grh_weil_data, grh_space_2, grh_fin_vec_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.name_boxIndicator"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "91-92"
  statement_hash: "7f9fae4683e9"
  proof_hash: "84bd4f600f28"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip it with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`s\colon n\to\mathbb Z^\times`$ a sign function. Let $`S\subseteq\Sigma_f`$ be a subset of the finite places of $`E`$ satisfying $`S\cap\overline S=\varnothing`$, where $`\overline S`$ is the set of conjugates of the places in $`S`$.

For every [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$, the following equality holds in the space of continuous complex-linear endomorphisms of the adelic Heisenberg model $`\mathcal S(V)`$:

```math
\mathcal N_S(\mathbf 1_{\Lambda_S})=P_V^S.
```

Here $`\mathcal N_S`$ is the [naming map](../definitions/grh_name.md) of $`V`$, the linear map from complex-valued functions on $`\mathbb A_{E,f}^n`$ to those endomorphisms. The function $`\mathbf 1_{\Lambda_S}`$ is the complex-valued indicator of the set $`\Lambda_S`$ of finite adelic vectors whose every coordinate is integral at every place of $`S`$. The operator $`P_V^S`$ is the [finite-place averaging operator](../definitions/grh_proj_on.md), defined by the strong integral of the finite Heisenberg operators over the standard integral lattice with Haar mass one, retaining the components of the integration vector at $`S\cup\overline S`$.

## Proof

Write $`\sigma_S(y)`$ for the [Schrödinger translation above](../definitions/grh_schrodinger_act.md) $`S`$ and $`\varrho_V`$ for the adelic Heisenberg representation on $`\mathcal S(V)`$. For any $`f\in\mathcal S(V)`$, apply [the operator associated to a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md) with the given conjugate-disjointness hypothesis and the zero finite adelic vector. It gives

```math
\bigl(\mathcal N_S(\sigma_S(0)\mathbf 1_{\Lambda_S})\bigr)(f)
=\varrho_V\bigl(\lambda_f(e_{S\cup\overline S}\cdot 0)\bigr)(P_V^S f).
```

In the formula for $`\sigma_S(y)`$, the function is evaluated at $`x+y`$ and multiplied by the additive character $`\psi_0`$ of a dot product with a factor $`\overline y`$. At $`y=0`$ the evaluation point is $`x`$ and the dot product is zero. Since $`\psi_0(0)=1`$, the operator $`\sigma_S(0)`$ fixes every function, in particular $`\mathbf 1_{\Lambda_S}`$.

On the right, multiplication by the adelic idempotent $`e_{S\cup\overline S}`$ sends zero to zero. The [finite-place vector embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f`$ sends that zero vector to the zero adelic vector, since its archimedean part is zero by definition and its finite part is obtained by multiplying by the finite idele $`\alpha`$. Since a Heisenberg representation acts as the identity at zero, $`\varrho_V(0)`$ acts as the identity. The displayed equality therefore gives $`\mathcal N_S(\mathbf 1_{\Lambda_S})(f)=P_V^S f`$ for every $`f`$. Two continuous linear maps that agree at every vector are equal, which gives the operator equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L91-L92)

```lean
/-- For a set S of finite places disjoint from its conjugate, the indicator of the vectors
integral at all places of S names the operator P^S = `Space.projOn` S. -/
lemma name_boxIndicator : V.name S (boxIndicator n S) = V.projOn S := by
  simpa [schrodingerAct] using funext (V.name_schrodingerAct_boxIndicator hS 0)
```
