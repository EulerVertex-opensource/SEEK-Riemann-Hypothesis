---
type: lemma
title: "Composition law for the finite adelic Schrödinger operators"
status: draft
source:
  kind: note
depends_on: [grh_psi0_congr]
uses_definitions: [grh_schrodinger_act, grh_fin_heis, grh_weil_data, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schrodingerAct_schrodingerAct"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "182-186"
  statement_hash: "09180e6ca4ef"
  proof_hash: "1600b5e5a20e"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`n`$ be a finite index set, and let $`S`$ be a subset of the finite places of $`E`$ such that $`S\cap\bar S=\varnothing`$, where $`\bar S=\{v:\bar v\in S\}`$. For any [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$, write $`A=\mathbb A_{E,f}`$, $`V=A^n`$, and $`\psi_0(z)=\psi_f(j\alpha\bar\alpha z)`$ for its [additive character](../definitions/grh_std_lattice_psi0.md), where $`j`$ and $`\alpha`$ are from the Weil datum and $`\psi_f`$ is the standard finite adelic additive character. Write $`e_T`$ for the idempotent finite adele with component $`1`$ at places in $`T`$ and $`0`$ elsewhere. Conjugation on $`V`$ acts coordinatewise, $`u\cdot v=\sum_{i\in n}u_i v_i`$, and finite adelic scalars act coordinatewise on $`V`$.

For $`y\in V`$, the [Schrödinger operator](../definitions/grh_schrodinger_act.md) $`\sigma_S(y)`$ on the space of all functions $`V\to\mathbb C`$ and the bicharacter $`\beta`$ of the standard [finite Heisenberg datum](../definitions/grh_fin_heis.md) $`\mathsf H_f`$ are given by

```math
(\sigma_S(y)\Psi)(x)=\psi_0\!\left(\tfrac12\bar y\cdot[e_S(2x+y)]\right)\Psi(x+y),\qquad
\beta(u,v)=\psi_0\!\left(\tfrac12\bar v\cdot u\right).
```

Then for every $`y,y'\in V`$ and every function $`\Psi:V\to\mathbb C`$,

```math
\sigma_S(y)\bigl(\sigma_S(y')\Psi\bigr)
=\beta\bigl(e_{S\cup\bar S}y,e_{S\cup\bar S}y'\bigr)\,\sigma_S(y+y')\Psi,
```

where the complex scalar on the right multiplies the function pointwise.

## Proof

Write $`e=e_S`$, $`c=e_{S\cup\bar S}=e+\bar e`$ (since $`S\cap\bar S=\varnothing`$, so $`e\bar e=0`$ and $`\bar c c=c`$), and $`a=\tfrac12\bar y\cdot y'`$, so that $`\bar a=\tfrac12\bar y'\cdot y`$. Expanding both sides at $`x`$ with the character law $`\psi_0(u+v)=\psi_0(u)\psi_0(v)`$ and bilinearity of the dot product, the argument of $`\psi_0`$ on the right-hand side equals the argument on the left-hand side plus $`c\bar a-e(\bar a-a)=ea+\overline{ea}`$. Since $`0`$ lies in the subring $`\widehat{\mathcal O}_E`$ of everywhere integral finite adeles and the two phase arguments differ by $`(t+\bar t)+0`$ with $`t=ea\in A`$, applying [invariance of the finite adelic character under integral adeles and conjugate sums](grh_psi0_congr.md) gives the same value of $`\psi_0`$ on both sides, establishing the identity at every $`x\in V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L182-L186)

```lean
lemma schrodingerAct_schrodingerAct y y' Ψ : schrodingerAct S y (schrodingerAct S y' Ψ) =
  (stdLattice.finHeis E n).β
  (idem S.conjClosure • y) (idem S.conjClosure • y') • schrodingerAct S (y + y') Ψ := by
  simp [stdLattice.finHeis, ← mul_assoc, ← map_add_eq_mul, add_assoc]
  grind [psi₀_congr (half * idem S * star y ⬝ᵥ y') (zero_mem _), star_dotProduct, star_mul]
```
