---
type: lemma
title: "The integrated Fock action commutes with the finite-adelic name operator"
status: draft
source:
  kind: note
depends_on: [grh_rho_integrated, grh_proj_on_integrated]
uses_definitions: [grh_integrated, grh_name, grh_weil_data, grh_space_2, grh_real_heis, grh_real_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.integrated_name"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "32-33"
  statement_hash: "8c2428cbdf2d"
  proof_hash: "b9667182aa12"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`S`$ be any set of finite places of $`E`$. Fix a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$, a Hermitian space with an adelic point in the prescribed standard form. Let $`\Psi\colon\mathbb A_{E,f}^n\to\mathbb C`$ be any function. For every $`v`$ in the Fock vacuum model $`\mathcal S(\mathrm{Heis}_{s_\infty})`$ of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_{s_\infty}`$, where $`s_\infty`$ is the [sign function on pairs](../definitions/grh_real_signs.md), and every $`f`$ in the adelic vacuum model $`\mathcal S(V)`$, one has

```math
I_V(v)\bigl(\mathcal N_S(\Psi)f\bigr)=\mathcal N_S(\Psi)\bigl(I_V(v)f\bigr),
```

where $`I_V`$ is the [integrated Heisenberg action](../definitions/grh_integrated.md) and $`\mathcal N_S(\Psi)`$ is the operator assigned to $`\Psi`$ by the [naming map](../definitions/grh_name.md) of $`V`$. The Fock model is on complex coordinates indexed by $`V_E^\infty\times n`$, with sign $`s(i)`$ at $`(w,i)`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$.

## Proof

By definition, $`\mathcal N_S(\Psi)`$ is a finite linear combination $`\sum_{y\in\mathrm{supp}(c)} c(y)\,\bigl(\varrho_V(a_y)\circ P^S_V\bigr)`$, where $`c`$ is a finitely supported coefficient function, $`P^S_V`$ is the finite-place averaging operator, and each $`a_y`$ is the finite-place embedding of the part of $`y`$ at $`S\cup\overline S`$, so $`a_y`$ has zero archimedean component in every coordinate. For any $`v`$ in the Fock vacuum model and any $`f\in\mathcal S(V)`$, [commutation of the finite-place projection with the integrated archimedean Heisenberg action](grh_proj_on_integrated.md) applies directly to $`S`$, $`v`$, and $`f`$, giving $`I_V(v)(P^S_V f)=P^S_V(I_V(v)f)`$. Likewise, since each $`a_y`$ has zero archimedean component in every coordinate and $`P^S_V f\in\mathcal S(V)`$, [commutation of finite adelic Heisenberg operators with the integrated archimedean action](grh_rho_integrated.md) gives $`I_V(v)\bigl(\varrho_V(a_y)(P^S_V f)\bigr)=\varrho_V(a_y)\bigl(I_V(v)(P^S_V f)\bigr)`$. Combining the two identities yields $`I_V(v)\bigl(\varrho_V(a_y)(P^S_V f)\bigr)=\varrho_V(a_y)\bigl(P^S_V(I_V(v)f)\bigr)`$ for every $`y\in\mathrm{supp}(c)`$. Since $`I_V(v)`$ is complex-linear, summing against $`c(y)`$ gives $`I_V(v)\bigl(\mathcal N_S(\Psi)f\bigr)=\mathcal N_S(\Psi)\bigl(I_V(v)f\bigr)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L32-L33)

```lean
/-- For v in the Fock space and f in 𝒮(V), v⊗(Ψ⊗f) = Ψ⊗(v⊗f): the operators `Space.integrated` v
and `Space.name` S Ψ commute. -/
lemma integrated_name v f : V.integrated v (V.name S Ψ f) =
  V.name S Ψ (V.integrated v f) := by simp [name, rho_integrated]
```
