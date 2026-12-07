---
type: definition
title: "Reduction of integral finite adeles at a chosen place with optional conjugation"
status: draft
depends_on: [grh_shape_2, grh_filling_2]
uses_definitions: [grh_reduce_at_2, grh_shape_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.reduceAboveG"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "125-126"
  statement_hash: "52778bf356ec"
  proof_hash: "a0bb801603f7"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Fix a [shape](grh_shape_2.md) $`\mathfrak{s}`$ and a [filling datum](grh_filling_2.md) $`S`$ over $`E`$ of shape $`\mathfrak{s}`$. For each $`i\in\{0,1\}`$, let $`g_i`$ be the level prime and $`\mathcal P_i`$ the set of chosen finite places specified by $`S`$ at index $`i`$. The filling datum requires each $`w\in\mathcal P_i`$ to have absolute norm $`g_i`$. The input is $`x=((i,w),\varepsilon)`$, where $`i\in\{0,1\}`$, $`w\in\mathcal P_i`$, and $`\varepsilon\in\{\mathrm{false},\mathrm{true}\}`$.

Let $`\widehat{\mathcal O}_E`$ be the subring of finite adeles integral at every finite place. Let $`\mathcal O_w`$ be the ring of integers of the completion $`E_w`$, let $`\mathfrak m_w`$ be its maximal ideal, and write $`k_w=\mathcal O_w/\mathfrak m_w`$. Denote by $`c`$ the CM conjugation automorphism on the finite adeles, restricted to $`\widehat{\mathcal O}_E`$. This restriction is defined because conjugation exchanges conjugate places and preserves the local valuations under the induced isomorphisms of completions. We write $`\mathrm{red}^{\varepsilon}_w`$ for the unital ring homomorphism from $`\widehat{\mathcal O}_E`$ to $`k_w`$ given, for every $`a\in\widehat{\mathcal O}_E`$, by

```math
\mathrm{red}^{\varepsilon}_w(a)=
\begin{cases}
a_w\bmod\mathfrak m_w, & \varepsilon=\mathrm{false},\\
(c(a))_w\bmod\mathfrak m_w, & \varepsilon=\mathrm{true}.
\end{cases}
```

Here the subscript $`w`$ denotes evaluation at the chosen place, so $`\mathrm{red}^{\mathrm{false}}_w`$ is the reduction modulo $`w`$ $`\mathrm{red}_w`$. In the true branch, conjugation acts on the entire adele before evaluation and reduction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L125-L126)

```lean
/-- For a chosen place w above q₀ or q₁ and a Boolean, the ring homomorphism from the integral
finite adeles to the residue field at w: reduction modulo w, preceded by conjugation if the
Boolean is true. -/
def reduceAboveG (x : (Σ i, S.chosenPlaces i) × _) :=
  (reduceAt x.1.2.1).comp (cond x.2 starRingAut 1).toRingHom
```
