---
type: lemma
title: "Exponent-lattice membership is preserved when the exponents decrease"
status: draft
source:
  kind: note
depends_on: [grh_mem_with_exponents_of_mem_hodge_fil]
uses_definitions: [grh_with_exponents, grh_step_back, grh_kisin_loc_ainf, grh_letter_part, grh_forms_of_type]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.mem_withExponents_of_le"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "127-128"
  statement_hash: "c612d3505ee7"
  proof_hash: "e4732e235469"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$. Let $`O`$ be a coefficient datum for $`k`$ and $`L`$ a jump lattice over $`O`$. For each letter $`j`$, write $`U_L(j)\subseteq\mathbb Z`$ for its finite set of allowed jumps. The letters are the elements of $`\mathbb F_{p^f}^{\times}`$ in the chart, where $`f`$ is the chart degree parameter. Under the Frobenius permutation $`j\mapsto j^p`$, write $`i^{p^{-a}}`$ for the letter $`a`$ [steps back](../definitions/grh_step_back.md) from $`i`$.

For a letter $`i`$ and a function $`d\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, write $`X^d_i(L)`$ for the [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md). It consists of the elements $`y`$ of $`V=W(C^\flat)\otimes_{\mathbb Z_p}L`$ that belong to both the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md) $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ and the [letter eigensubmodule](../definitions/grh_letter_part.md) $`V^{\zeta=[i]}`$ and satisfy

```math
\mu(\varphi^{-a}y)\in t^{d(a,u)}B_{\mathrm{dR}}^+
\quad\text{for every }a\in\mathbb N,\ u\in U_L(i^{p^{-a}}),\ \mu\in\mathcal F_L(i^{p^{-a}},u).
```

Here $`L`$ in the tensor product denotes the underlying $`\mathbb Z_p`$-module, and the forms are the $`A_{\inf}`$-linear maps to $`B_{\mathrm{dR}}`$ in the indicated set $`\mathcal F_L(i^{p^{-a}},u)`$ of [forms of type](../definitions/grh_forms_of_type.md) $`(i^{p^{-a}},u)`$. The filtration step $`t^mB_{\mathrm{dR}}^+`$ is taken inside $`B_{\mathrm{dR}}`$ for every integer $`m`$.

Fix a letter $`i`$, functions $`c,c'\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, and $`x\in V`$. Suppose $`x\in X^c_i(L)`$ and, for every $`a\in\mathbb N`$ and every $`u\in U_L(i^{p^{-a}})`$, suppose $`c'(a,u)\le c(a,u)`$. Then $`x\in X^{c'}_i(L)`$.

## Proof

Apply [the criterion for changing the exponents at a fixed letter](grh_mem_with_exponents_of_mem_hodge_fil.md) to the given membership $`x\in X^c_i(L)`$. Its remaining premise requires the filtration condition at exponent $`c'(a,u)`$ for every form of the indicated type at each pair $`(a,u)`$ with $`u\in U_L(i^{p^{-a}})`$ and $`c(a,u)< c'(a,u)`$. Fix $`a\in\mathbb N`$ and $`u\in U_L(i^{p^{-a}})`$ and suppose this strict inequality holds. The hypothesis gives $`c'(a,u)\le c(a,u)`$, so transitivity gives $`c(a,u)< c(a,u)`$, contrary to irreflexivity of the strict order on $`\mathbb Z`$. Thus the required implication holds for every such pair, and the lemma yields $`x\in X^{c'}_i(L)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L127-L128)

```lean
lemma mem_withExponents_of_le (h : x ∈ withExponents i c) (H : ∀ a, ∀ u ∈ L.U (i.stepBack a), c' a
  u ≤ c a u := by grind) : x ∈ withExponents i c' := mem_withExponents_of_mem_hodgeFil h (by grind)
```
