---
type: lemma
title: "Schrödinger action of the component at the conjugate places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_schrodinger_act, grh_is_schwartz_bruhat_2, grh_weil_data, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSchwartzBruhat.schrodingerAct_star"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "207-210"
  statement_hash: "d36ce13da40c"
  proof_hash: "834c8d3b7a52"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`I`$ be a finite index set. Write $`A=\mathbb A_{E,f}`$ and let $`\star`$ denote CM conjugation on finite places and finite adeles, applied coordinatewise to vectors in $`A^I`$. Let $`S`$ be a set of finite places with $`S\cap\star^{-1}(S)=\varnothing`$. Write $`e_S`$ for the idempotent finite adele equal to $`1`$ on $`S`$ and $`0`$ elsewhere, acting by coordinatewise multiplication.

Let $`\Psi:A^I\to\mathbb C`$ be [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`S`$, meaning that $`\Psi(e_Sx)=\Psi(x)`$ for every $`x\in A^I`$, that $`\Psi`$ is locally constant, and that there is a compact subset $`C\subseteq A^I`$ such that $`e_Sx\in C`$ whenever $`\Psi(x)\ne 0`$. Fix [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and write $`\psi_0(u)=\psi_f(j\alpha\alpha^\star u)`$ for its complex-valued [additive character](../definitions/grh_std_lattice_psi0.md), where $`j`$ and $`\alpha`$ are from the Weil data and $`\psi_f`$ is the standard finite-adelic additive character of $`E`$. Then for every $`y\in A^I`$, the [Schrödinger action](../definitions/grh_schrodinger_act.md) $`\sigma_S`$ satisfies the following equality of functions on $`A^I`$:

```math
\sigma_S(e_S^\star y)\Psi
=\left(x\longmapsto \psi_0\!\left(\sum_{i\in I} y_i^\star(e_Sx)_i\right)\Psi(x)\right).
```

## Proof

Fix $`y\in A^I`$ and set $`z=e_S^\star y`$. At a finite place $`w`$, adelic conjugation transports the component at $`w^\star`$ to the completion at $`w`$ by the induced local ring map. This follows from the componentwise construction of the map on finite adeles induced by CM conjugation. Since this map preserves $`0`$ and $`1`$, the component of $`e_S^\star`$ at $`w`$ is $`1`$ if $`w^\star\in S`$ and $`0`$ otherwise. The disjointness hypothesis therefore gives $`e_Se_S^\star=0`$ componentwise. Hence $`e_Sz=0`$. Also $`e_S^2=e_S`$ by its component values, and $`z_i^\star=e_Sy_i^\star`$ by multiplicativity and involutivity of conjugation.

Fix $`x\in A^I`$. By the invariance condition $`\Psi(e_Sx)=\Psi(x)`$ in the definition of Schwartz–Bruhat functions and the equality $`e_Sz=0`$,

```math
\Psi(x+z)=\Psi(e_S(x+z))=\Psi(e_Sx)=\Psi(x).
```

By the definition of $`\sigma_S`$, the value of $`\sigma_S(z)\Psi`$ at $`x`$ is $`\Psi(x+z)`$ multiplied by $`\psi_0`$ evaluated at the dot product of $`\tfrac12 z^\star`$ with $`e_S(x+(x+z))`$. The latter vector is $`2e_Sx`$ because $`e_Sz=0`$. The finite adele $`\tfrac12`$ is the image of $`2^{-1}\in E`$, so its product with $`2`$ is $`1`$. The character argument thus simplifies to

```math
\sum_{i\in I}\tfrac12 z_i^\star\,2(e_Sx)_i
=\sum_{i\in I}e_Sy_i^\star(e_Sx)_i
=\sum_{i\in I}y_i^\star(e_Sx)_i,
```

where the last equality uses $`e_S^2=e_S`$. Substituting the simplified character argument and the equality for $`\Psi(x+z)`$ proves the formula at every $`x`$, hence the equality of functions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L207-L210)

```lean
/-- Let S be disjoint from its conjugate and Ψ Schwartz–Bruhat above S. In the Schrödinger model
above S, the part of y at the conjugate places multiplies Ψ(x) by ψ_f(ȷαᾱ y*x_S), x_S the
part of x at S. -/
lemma schrodingerAct_star y : schrodingerAct S (star (idem S) • y) Ψ = fun x ↦
  psi₀ E (star y ⬝ᵥ idem S • x) * Ψ x := by
  simp
  grind [zero_smul]
```
