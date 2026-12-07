---
type: lemma
title: "Nonvanishing of the relative different generator"
status: draft
source:
  kind: note
depends_on: [grh_rel_different_gen_dvd_n1]
uses_definitions: [grh_rel_different_gen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.relDifferentGen_ne_zero"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "321-322"
  statement_hash: "e23dd51431a7"
  proof_hash: "075568554b1c"
---

## Statement

Let $`P=(N_0,d)`$ be a pair of natural numbers satisfying $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, put $`c(0)=5`$ and $`c(s)=\lfloor\log_3 s\rfloor+5`$ for $`s\ge 1`$, and set $`N_1=N_0\,3^{c(s)}2^s`$. Let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E=K(\zeta_{N_1})`$, the extension obtained by adjoining a primitive $`N_1`$-th root of unity. Write $`\zeta`$ for the chosen primitive root regarded as an element of the ring of integers $`\mathcal O_E`$. If $`\Phi_{N_1}`$ is the $`N_1`$-th cyclotomic polynomial over $`\mathcal O_E`$, then the image of the [relative different generator](../definitions/grh_rel_different_gen.md) $`\delta_{E/K}=\Phi_{N_1}'(\zeta)`$ under the inclusion $`\mathcal O_E\hookrightarrow E`$ is nonzero.

## Proof

Fix $`P`$ and $`s`$, and write $`\delta_{E/K}=\Phi_{N_1}'(\zeta)\in\mathcal O_E`$. [The divisibility](grh_rel_different_gen_dvd_n1.md) $`\delta_{E/K}\mid N_1`$ gives a $`u\in\mathcal O_E`$ with $`N_1\cdot 1_{\mathcal O_E}=\delta_{E/K}u`$. Since $`N_0\mid 2(d+1)`$ and $`2(d+1)>0`$, we have $`N_0\ne 0`$. Both $`3^{c(s)}`$ and $`2^s`$ are positive, so $`N_1>0`$, including when $`s=0`$. The number field $`E`$ has characteristic zero, so $`N_1\cdot 1_E\ne 0`$. Applying the inclusion $`\iota\colon\mathcal O_E\hookrightarrow E`$ to the divisibility identity gives $`N_1\cdot 1_E=\iota(\delta_{E/K})\iota(u)`$. If $`\iota(\delta_{E/K})=0`$, the right-hand side is zero, contradicting the nonzero natural-number image on the left.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L321-L322)

```lean
@[simp↓] lemma relDifferentGen_ne_zero P s :
  (relDifferentGen P s).val ≠ 0 := mod_cast ne_zero_of_dvd_ne_zero out relDifferentGen_dvd_N₁
```
