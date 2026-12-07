---
type: lemma
title: "The lift of the constant one function is the integral box indicator"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_modulus_lift_fn, grh_modulus_2, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.liftFn_one"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "119-119"
  statement_hash: "a45f52670b63"
  proof_hash: "92d460e8446b"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be an arbitrary index type, and let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$, given by a nonzero ideal, also written $`\mathfrak m\subseteq\mathcal O_E`$, such that $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\nsubseteq\overline w`$ for every finite place $`w`$, viewed as a prime ideal. Write $`S=\mathrm{places}(\mathfrak m)=\{w:\mathfrak m\subseteq w\}`$ for the set of places dividing $`\mathfrak m`$ and let $`\mathbb A_{E,f}`$ be the ring of finite adeles of $`E`$. The [inflation](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}(1)`$ of the constant function $`1\colon(n\to\mathcal O_E/\mathfrak m)\to\mathbb C`$ is the indicator $`\mathbf 1_{\Lambda_S}`$ of the integral box at $`S`$. In other words, as a function on $`n\to\mathbb A_{E,f}`$, it takes the value $`1`$ exactly on the families whose every coordinate is integral at every place in $`S`$, and takes the value $`0`$ elsewhere.

## Proof

At $`x`$, the inflation tests whether $`e_Sx_i\in\widehat{\mathcal O}_E`$ for every $`i`$, which is membership in $`\Lambda_S`$, and if so evaluates the constant function $`1`$; otherwise it is $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L119-L119)

```lean
lemma liftFn_one : 𝔪.liftFn 1 = boxIndicator n 𝔪.places := by aesop
```
