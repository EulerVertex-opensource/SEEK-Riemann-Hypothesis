---
type: lemma
title: "The Schrödinger action of the part supported on $S$ is translation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_schrodinger_act, grh_is_schwartz_bruhat_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSchwartzBruhat.schrodingerAct_idem"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "200-202"
  statement_hash: "70bcec5e87b5"
  proof_hash: "8fd09e4383ca"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and let $`n`$ be a finite index set. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles and $`V=A^n`$. Let $`S`$ be a set of finite places with $`S\cap\overline S=\varnothing`$, where $`\overline S`$ is its image under complex conjugation. Let $`e_S\in A`$ be the idempotent adele, with component $`1`$ at each place in $`S`$ and $`0`$ elsewhere. Write $`e_Sz`$ for coordinatewise multiplication by $`e_S`$ on $`V`$.

Let $`\Psi:V\to\mathbb C`$ be [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`S`$, meaning that $`\Psi(e_Sz)=\Psi(z)`$ for every $`z\in V`$, that $`\Psi`$ is locally constant, and that there is a compact set $`C\subseteq V`$ containing $`e_Sz`$ whenever $`\Psi(z)\ne 0`$. Equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Then for every $`y\in V`$, the [Schrödinger operator](../definitions/grh_schrodinger_act.md) $`\sigma_S`$ satisfies the following equality as functions on $`V`$:

```math
\sigma_S(e_Sy)\Psi=(x\mapsto\Psi(x+y)).
```

## Proof

For $`u=e_Sy`$, each term $`\overline{u_i}\,e_S(2x_i+u_i)`$ vanishes at every place, because $`\overline{u_i}`$ is supported on $`\bar S`$, $`e_S`$ on $`S`$, and $`S\cap\bar S=\varnothing`$; so the [additive character](../definitions/grh_std_lattice_psi0.md) gives the factor $`\psi_0(0)=1`$. Since $`e_S^2=e_S`$, we have $`e_S(x+e_Sy)=e_S(x+y)`$, and the invariance $`\Psi(e_Sz)=\Psi(z)`$ gives $`\Psi(x+e_Sy)=\Psi(x+y)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L200-L202)

```lean
/-- Let S be disjoint from its conjugate and Ψ Schwartz–Bruhat above S. In the Schrödinger model
above S, the part of y at the places of S acts on Ψ by translation, giving x ↦ Ψ(x + y). -/
lemma schrodingerAct_idem y : schrodingerAct S (idem S • y) Ψ = (Ψ <| · + y) := by
  simp
  grind [map_zero_eq_one]
```
