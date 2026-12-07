---
type: lemma
title: "The naming operator preserves the finite part"
status: draft
source:
  kind: note
depends_on: [grh_rho_fin_vec_mem_finite_part, grh_proj_on_mem_finite_part]
uses_definitions: [grh_name, grh_space_finite_part, grh_heisenberg_comb, grh_weil_data, grh_space_2, grh_schrodinger_comb, grh_proj_on, grh_fin_vec_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.name_mem_finitePart"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "136-138"
  statement_hash: "b9359a265447"
  proof_hash: "159a9c190f88"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ indexed by $`n\times n`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*Jx`$, with $`J`$ viewed adelically, is $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Write $`\mathcal S(V)`$ for the adelic Heisenberg model and $`\mathcal W_f(V)`$ for the [finite part](../definitions/grh_space_finite_part.md), the complex linear span of the finite Heisenberg translates of its vacuum.

For every subset $`S`$ of the finite places of $`E`$, every function $`\Psi:\mathbb A_{E,f}^n\to\mathbb C`$, and every $`f\in\mathcal S(V)`$, if $`f\in\mathcal W_f(V)`$, then $`\mathcal N_S(\Psi)f\in\mathcal W_f(V)`$, where $`\mathcal N_S(\Psi)`$ is the operator assigned to $`\Psi`$ by the [naming map](../definitions/grh_name.md).

## Proof

Set $`X=\mathbb A_{E,f}^n`$ and let $`C^{\mathrm{Sch}}_S:\mathbb C^{(X)}\to\mathbb C^X`$ be the [Schrödinger combination map](../definitions/grh_schrodinger_comb.md), where $`\mathbb C^{(X)}`$ is the space of finitely supported complex functions on $`X`$. The definition of $`\mathcal N_S`$ uses the linear map $`G_S:\mathbb C^X\to\mathbb C^{(X)}`$ chosen by the existence of a linear generalized inverse, which satisfies $`C^{\mathrm{Sch}}_S\circ G_S\circ C^{\mathrm{Sch}}_S=C^{\mathrm{Sch}}_S`$. Thus $`c=G_S(\Psi)`$ is finitely supported for every $`\Psi`$, including those outside the image of $`C^{\mathrm{Sch}}_S`$.

Let $`S\cup\overline S`$ be the conjugation closure of $`S`$, with conjugation acting on the finite places. For $`y\in X`$, set $`y_+=e_{S\cup\overline S}\, y`$, the vector obtained by keeping the components at $`S\cup\overline S`$ and setting all others to zero. Write $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md) and $`\varrho_V`$ for the Heisenberg action. By the definition of the [Heisenberg combination map](../definitions/grh_heisenberg_comb.md) $`C^{\mathrm H}_{V,S}`$, the basis vector supported at $`y`$ with value $`1`$ is sent to the operator $`\varrho_V(\lambda_f(y_+))\circ P^S_V`$. Here the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f(y_+)`$ has zero archimedean component and finite component $`\alpha y_+`$, with $`\alpha`$ from the Weil datum. Expanding $`c`$ in these basis vectors and evaluating the resulting operator at $`f`$ gives

```math
\mathcal N_S(\Psi)f
=\sum_{y\in\mathrm{supp}(c)} c(y)\,\varrho_V(\lambda_f(y_+))(P^S_V f).
```

Since $`f\in\mathcal W_f(V)`$, [the averaging operator preserves the finite part](grh_proj_on_mem_finite_part.md), so $`P^S_V f\in\mathcal W_f(V)`$. For each $`y`$ in the sum, [Heisenberg operators at finite adelic vectors preserve the finite part](grh_rho_fin_vec_mem_finite_part.md); applied to the finite adelic vector $`y_+`$ and the element $`P^S_V f`$, this gives $`\varrho_V(\lambda_f(y_+))(P^S_V f)\in\mathcal W_f(V)`$. The finite part is a complex subspace, so it contains the displayed finite linear combination.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L136-L138)

```lean
/-- For any set S of finite places and any function Ψ on finite adelic vectors, the operator Ψ⊗
named by Ψ at S (`Space.name`) maps the finite part 𝒲_f of 𝒮(V) into itself. -/
lemma Space.name_mem_finitePart S Ψ {f} (h : f ∈ V.finitePart := by simp) :
  V.name S Ψ f ∈ V.finitePart := by
  simp [name, heisenbergComb, sum_smul_mem, rho_finVec_mem_finitePart, projOn_mem_finitePart h]
```
