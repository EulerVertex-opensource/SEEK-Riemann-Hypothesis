---
type: lemma
title: "The naming operator of a Schrödinger combination equals the Heisenberg combination"
status: draft
source:
  kind: note
depends_on: [grh_data_inner_heisenberg_comb, grh_eq_zero_of_data_inner_self]
uses_definitions: [grh_name, grh_schrodinger_comb, grh_heisenberg_comb, grh_weil_data, grh_fin_vec_2, grh_space_u3f1, grh_proj_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.name_schrodingerComb"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "81-83"
  statement_hash: "2210fd84a7ef"
  proof_hash: "9d74e086825e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times=\{-1,1\}`$, and let $`S`$ be a set of finite places of $`E`$ with $`S\cap\overline S=\varnothing`$, where $`\overline S`$ is the set of conjugate places. Let $`V`$ be a Hermitian space with a chosen adelic point for $`(E,I,s)`$. Thus $`V`$ consists of a matrix $`J\in M_I(E)`$ and a point $`x\in\mathrm{GL}_I(\mathbb A_E)`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place, with $`J_{\mathbb A}`$ obtained by the diagonal embedding. Write $`\mathcal S(V)`$ for the adelic vacuum model in the $`L^1`$ norm.

Put $`X=\mathbb A_{E,f}^{I}`$. Let $`C^{\mathrm{Sch}}_S`$ be the [Schrödinger combination map](../definitions/grh_schrodinger_comb.md), the linear map from finitely supported complex coefficient families on $`X`$ to complex-valued functions on $`X`$ that takes $`c`$ to the sum of the Schrödinger translates, with coefficients $`c(y)`$, of the indicator of vectors integral at every place of $`S`$. Let $`C^{\mathrm{H}}_{V,S}`$ be the [Heisenberg combination map](../definitions/grh_heisenberg_comb.md), the linear map from the same coefficient space to the continuous complex-linear endomorphisms of $`\mathcal S(V)`$ given by

```math
C^{\mathrm{H}}_{V,S}(c)=\sum_{y\in\mathrm{supp}(c)}c(y)\,\varrho_V\bigl(\lambda_f(e_{S\cup\overline S}\,y)\bigr)\circ P^S_V.
```

Here $`e_{S\cup\overline S}\,y`$ has the components of $`y`$ on $`S\cup\overline S`$ and zero components elsewhere, the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f`$ gives the resulting vector zero infinite part and multiplies its finite part by the Weil idele $`\alpha`$, $`\varrho_V`$ is the [Heisenberg operator](../definitions/grh_space_u3f1.md), and $`P^S_V`$ is the [finite-place averaging operator](../definitions/grh_proj_on.md). The [naming map](../definitions/grh_name.md) $`\mathcal N_S`$ is $`C^{\mathrm{H}}_{V,S}\circ G_S`$, where $`G_S`$ is the chosen linear generalized inverse of $`C^{\mathrm{Sch}}_S`$ satisfying $`C^{\mathrm{Sch}}_S(G_S(C^{\mathrm{Sch}}_S(a)))=C^{\mathrm{Sch}}_S(a)`$ for every coefficient family $`a`$.

For every finitely supported $`c\colon X\to\mathbb C`$ and every $`f\in\mathcal S(V)`$,

```math
\mathcal N_S(C^{\mathrm{Sch}}_S(c))f=C^{\mathrm{H}}_{V,S}(c)f.
```

## Proof

Put $`d=G_S(C^{\mathrm{Sch}}_S(c))-c`$, so that $`C^{\mathrm{Sch}}_S(d)=0`$ by the defining property of $`G_S`$, and the difference of the two sides is $`u=C^{\mathrm{H}}_{V,S}(d)f`$ by linearity. Since $`S\cap\overline S=\varnothing`$, the [factorization of the pairing of Heisenberg combinations](./grh_data_inner_heisenberg_comb.md) gives $`\langle u,u\rangle_V=\langle C^{\mathrm{Sch}}_S(d),C^{\mathrm{Sch}}_S(d)\rangle_S\,\langle P^S_Vf,P^S_Vf\rangle_V=0`$, where $`\langle\cdot,\cdot\rangle_S`$ is the local inner product. A vector of the vacuum model with zero self-pairing vanishes, so $`u=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L81-L83)

```lean
lemma name_schrodingerComb c f : V.name S (schrodingerComb S c) f = V.heisenbergComb S c f :=
  sub_eq_zero.1 (V.eq_zero_of_dataInner_self
  (by grind [name, dataInner_heisenbergComb, LinearMap.comp_apply]))
```
