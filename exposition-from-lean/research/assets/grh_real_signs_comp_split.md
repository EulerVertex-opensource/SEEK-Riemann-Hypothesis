---
type: lemma
title: "Coordinate signs under a disjoint-union splitting"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weil_data, grh_real_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realSigns_comp_split"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "71-73"
  statement_hash: "5da57dba8587"
  proof_hash: "c8d93506a25a"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, consisting of a choice of complex embedding inducing each infinite place of $`E`$. Write $`V_E^\infty`$ for the set of infinite places of $`E`$. Let $`N,N_1,N_2`$ be arbitrary sets, let $`s:N\to\mathbb Z^\times`$ and $`s_i:N_i\to\mathbb Z^\times`$ for $`i=1,2`$, and let $`e:N_1\sqcup N_2\to N`$ be a bijection. Write $`[f,g]`$ for the function defined by $`f`$ on the first summand and $`g`$ on the second. Suppose $`s\circ e=[s_1,s_2]`$, and assume $`E`$ is equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$.

For any set $`M`$ and function $`t:M\to\mathbb Z^\times`$, let $`t_\infty(w,x)=t(x)`$ for $`(w,x)\in V_E^\infty\times M`$ be the [sign function on pairs of an infinite place and a coordinate](../definitions/grh_real_signs.md). Let $`D:(V_E^\infty\times N_1)\sqcup(V_E^\infty\times N_2)\to V_E^\infty\times N`$ be the bijection given by $`D(\iota_i(w,x))=(w,e(\iota_i(x)))`$, where $`\iota_i`$ denotes the injection into the indicated disjoint union. Then the following equality holds as functions from $`(V_E^\infty\times N_1)\sqcup(V_E^\infty\times N_2)`$ to $`\mathbb Z^\times`$.

```math
s_\infty\circ D=[s_{1,\infty},s_{2,\infty}].
```

## Proof

Both sides send $`\iota_i(w,x)`$, with $`w\in V_E^\infty`$ and $`x\in N_i`$, to $`s_i(x)`$: the left side gives $`s_\infty(w,e(\iota_i(x)))=s(e(\iota_i(x)))`$, which is $`s_i(x)`$ by the hypothesis $`s\circ e=[s_1,s_2]`$. Since every point of the domain has this form, the two functions are equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L71-L73)

```lean
lemma realSigns_comp_split (hs : s ∘ e = s₁ ⊕ᵥ s₂) [WeilData E] :
  realSigns E s ∘ (Equiv.prodSumDistrib ..).symm.trans
  (.prodCongr (.refl _) e) = realSigns E s₁ ⊕ᵥ realSigns E s₂ := by simp_all [_root_.funext_iff]
```
