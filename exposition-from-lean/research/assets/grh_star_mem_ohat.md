---
type: lemma
title: "Complex conjugation preserves everywhere-integral finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "star_mem_Ô"
  module: "Lib.Adelic.Adeles.AdeleTopology"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleTopology.lean"
  lines: "161-161"
---

## Statement

Let $`E`$ be a CM number field and let $`x \in \mathbb{A}_{E,f}`$ be a [finite adele](../definitions/grh_af.md), with $`x \mapsto \bar{x}`$ denoting the involution induced by complex conjugation on $`E`$. Write $`\widehat{\mathcal{O}}_E`$ for the subring of everywhere-integral finite adeles. Write $`\widehat{\mathcal{O}}_E`$ for the subring of everywhere-integral finite adeles. If $`x \in \widehat{\mathcal{O}}_E`$, then $`\bar{x} \in \widehat{\mathcal{O}}_E`$.

## Proof

For each finite place $`w`$, write $`v_w`$ for the canonical multiplicative valuation on $`E_w`$. A finite adele $`x`$ belongs to $`\widehat{\mathcal{O}}_E`$ if and only if $`v_w(x_w) \le 1`$ at every finite place $`w`$. Fix $`w`$ and write $`c_w:E_{\bar w}\to E_w`$ for local conjugation, so that $`(\bar x)_w=c_w(x_{\bar w})`$. The prime at $`\bar w`$ is the inverse image of the prime at $`w`$ under conjugation. If $`e`$ is the ramification index, the valuation formula on $`E`$ gives $`v_w(\bar a)=v_{\bar w}(a)^e`$ for $`a\in E`$. Since $`E`$ is dense in $`E_{\bar w}`$ and both sides are continuous, $`v_w(c_w(y))=v_{\bar w}(y)^e`$ for every $`y\in E_{\bar w}`$. Conjugation is surjective on $`E`$, and the normalized valuation at $`w`$ takes every value in its discrete value group on $`E^\times`$. Thus a generator of this infinite cyclic group is an $`e`$th power. As $`e`$ is a positive integer, $`e=1`$. Since $`v_{\bar{w}}(x_{\bar{w}}) \le 1`$, we have $`v_w((\bar{x})_w) \le 1`$ for every $`w`$, so $`\bar{x} \in \widehat{\mathcal{O}}_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleTopology.lean#L161-L161)

```lean
lemma star_mem_Ô {x} (h : x ∈ Ô E) : star x ∈ Ô E := by simp_all [mem_Ô]
```
