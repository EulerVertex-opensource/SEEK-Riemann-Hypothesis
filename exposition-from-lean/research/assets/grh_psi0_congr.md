---
type: lemma
title: "Invariance of the finite adelic character under integral adeles and conjugate sums"
status: draft
source:
  kind: note
depends_on: [grh_forall_psi0_mul_eq_one_iff]
uses_definitions: [lib_standard_additive_character_adeles, grh_std_lattice_psi0, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLattice.psi₀_congr"
  module: "Lib.Weil.Construction.FiniteHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteHeisenberg.lean"
  lines: "66-67"
  statement_hash: "a5e5ee9ecd7e"
  proof_hash: "48f91ff43564"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles, $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place, and $`t^\ast`$ for the involution on $`\mathbb A_{E,f}`$ induced by CM conjugation. With $`j`$ and $`\alpha`$ from the Weil datum, let $`\psi_0`$ be the complex-valued [additive character](../definitions/grh_std_lattice_psi0.md) given by $`\psi_0(u)=\psi_{E,f}(j\alpha\alpha^\ast u)`$, where $`j`$ is embedded diagonally and $`\psi_{E,f}`$ is the [standard finite adelic additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md), viewed as complex-valued. For every $`a,b,o,t\in\mathbb A_{E,f}`$, if $`o\in\widehat{\mathcal O}_E`$ and $`a=b+(t+t^\ast)+o`$, then $`\psi_0(a)=\psi_0(b)`$.

## Proof

We first verify that $`\psi_{E,f}`$ is invariant under the CM involution $`y\mapsto y^\ast`$ on $`\mathbb A_{E,f}`$. By the description of the [standard finite adelic additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md), any $`y\in\mathbb A_{E,f}`$ can be written $`y=r+v`$ with $`r\in E`$ (embedded diagonally) and $`v\in\widehat{\mathcal O}_E`$, and then $`\psi_{E,f}(y)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(r))`$. The map $`x\mapsto x^\ast`$ is a ring involution on $`\mathbb A_{E,f}`$ that restricts to CM conjugation on the diagonal image of $`E`$ and preserves $`\widehat{\mathcal O}_E`$ (since CM conjugation permutes the finite places and carries each local ring of integers to that at the conjugate place). Thus $`y^\ast=r^\ast+v^\ast`$ with $`r^\ast\in E`$ and $`v^\ast\in\widehat{\mathcal O}_E`$. Because CM conjugation is a $`\mathbb Q`$-algebra automorphism of $`E`$, it preserves the trace, so $`\mathrm{Tr}_{E/\mathbb Q}(r^\ast)=\mathrm{Tr}_{E/\mathbb Q}(r)`$ and therefore

```math
\psi_{E,f}(y^\ast)=\exp\bigl(2\pi i\mathrm{Tr}_{E/\mathbb Q}(r^\ast)\bigr)=\exp\bigl(2\pi i\mathrm{Tr}_{E/\mathbb Q}(r)\bigr)=\psi_{E,f}(y).
```

Put $`c=j\alpha\alpha^\ast\in\mathbb A_{E,f}`$, with $`j\in E`$ embedded diagonally. By the [Weil datum](../definitions/grh_weil_data.md) condition $`j^\ast=-j`$ and commutativity of $`\mathbb A_{E,f}`$, we have $`c^\ast=j^\ast\alpha^\ast(\alpha^\ast)^\ast=(-j)\alpha^\ast\alpha=-c`$, so $`(ct^\ast)^\ast=c^\ast(t^\ast)^\ast=-ct=c(-t)`$. Applying conjugation invariance of $`\psi_{E,f}`$ to $`y=ct^\ast`$ yields

```math
\psi_0(t^\ast)=\psi_{E,f}(ct^\ast)=\psi_{E,f}\bigl((ct^\ast)^\ast\bigr)=\psi_{E,f}\bigl(c(-t)\bigr)=\psi_0(-t).
```

Since $`\psi_0`$ is an additive character, it follows that $`\psi_0(t+t^\ast)=\psi_0(t)\psi_0(t^\ast)=\psi_0(t)\psi_0(-t)=\psi_0(0)=1`$.

Next, since $`1\in\widehat{\mathcal O}_E`$ and the hypotheses on $`E`$, its CM type, and the Weil datum match those of [self-duality of the integral finite adeles under the Weil character](grh_forall_psi0_mul_eq_one_iff.md), applying that lemma with $`z=1`$ gives $`\psi_0(1\cdot u)=1`$ for every $`u\in\widehat{\mathcal O}_E`$. Taking $`u=o\in\widehat{\mathcal O}_E`$ yields $`\psi_0(o)=1`$.

Finally, since $`a=b+(t+t^\ast)+o`$ and $`\psi_0`$ is an additive character, $`\psi_0(a)=\psi_0(b)\psi_0(t+t^\ast)\psi_0(o)=\psi_0(b)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteHeisenberg.lean#L66-L67)

```lean
lemma psi₀_congr {a b o} t : o ∈ Ô E → a = b + (t + star t) + o → psi₀ E a = psi₀ E b := by
  simp_all [map_add_eq_mul, psi₀_star, ← map_add_eq_mul _, psi₀_eq_one_of_mem]
```
