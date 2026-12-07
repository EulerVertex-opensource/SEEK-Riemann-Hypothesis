---
type: lemma
title: "The name operator is unchanged by projecting its input"
status: draft
source:
  kind: note
depends_on: [grh_proj_on_union]
uses_definitions: [grh_name, grh_proj_on, grh_weil_data, grh_space_2, grh_schrodinger_comb, grh_fin_vec_2, grh_heisenberg_comb]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.name_projOn"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "35-35"
  statement_hash: "d37fd733b903"
  proof_hash: "ab0258daccbc"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, let $`S`$ be any subset of the finite places of $`E`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Write $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md) and $`\mathcal N_S(\Psi)`$ for the operator assigned to $`\Psi`$ by the [naming map](../definitions/grh_name.md); both are continuous linear operators on the adelic Heisenberg model $`\mathcal S(V)`$. For every function $`\Psi\colon \mathbb A_{E,f}^n\to\mathbb C`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$, and every $`f\in\mathcal S(V)`$,

```math
\mathcal N_S(\Psi)(P^S_V f)=\mathcal N_S(\Psi)(f).
```

## Proof

For any two sets of finite places $`T`$ and $`U`$, the [projection on a union of finite places](grh_proj_on_union.md) gives $`P^{T\cup U}_Vg=P^T_V(P^U_V g)`$ for every $`g\in\mathcal S(V)`$. Taking $`T=U=S`$ and using $`S\cup S=S`$ gives $`P^S_V(P^S_V f)=P^S_V f`$.

Let $`G_S`$ be the linear generalized inverse of the [Schrödinger combination map](../definitions/grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_S`$ chosen in the definition of $`\mathcal N_S`$, and set $`c=G_S(\Psi)`$. This is a finitely supported coefficient function on $`\mathbb A_{E,f}^n`$. Both operator evaluations use the same $`c`$ because the coefficients are chosen from $`\Psi`$ alone.

For a finite adelic vector $`y`$, let $`e_{S\cup\bar S}`$ be the finite adele equal to $`1`$ at the places in $`S\cup\bar S`$ and $`0`$ elsewhere, with $`\bar S`$ the set of conjugates of places in $`S`$. Set $`A_y=\varrho_V(\lambda_f(e_{S\cup\bar S}y))`$, where the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f(z)`$ has zero infinite part and finite part $`\alpha z`$ for the finite idele $`\alpha`$ from the Weil datum. By the definitions of $`\mathcal N_S`$ and of the [Heisenberg combination map](../definitions/grh_heisenberg_comb.md) $`C^{\mathrm H}_{V,S}`$, the latter defined by the linear extension from the finitely supported basis, for every $`g\in\mathcal S(V)`$ we have

```math
\mathcal N_S(\Psi)(g)=\sum_{y\in\mathrm{supp}(c)} c(y)\,A_y(P^S_V g).
```

At $`g=P^S_V f`$, idempotence makes each summand $`c(y)\,A_y(P^S_V f)`$, which is the corresponding summand at $`g=f`$. The two finite sums are therefore equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L35-L35)

```lean
lemma name_projOn f : V.name S Ψ (V.projOn S f) = V.name S Ψ f := by simp [name, ← projOn_union]
```
