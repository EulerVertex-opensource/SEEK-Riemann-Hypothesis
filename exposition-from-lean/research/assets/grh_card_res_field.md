---
type: lemma
title: "Cardinality of the residue field at a finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_res_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "card_ResField"
  module: "Lib.Adelic.Adeles.AdeleTopology"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleTopology.lean"
  lines: "37-38"
---

## Statement

Let $`E`$ be a number field and let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$. The cardinality of the [residue field](../definitions/grh_res_field.md) $`k_w`$ of the completion $`E_w`$ equals $`q_w`$, the absolute norm of the prime ideal $`w`$ of $`\mathcal{O}_E`$.

## Proof

Consider the canonical reduction ring homomorphism $`\mathcal{O}_E \to \mathcal{O}_{E_w} \to k_w = \mathcal{O}_{E_w} / \mathfrak{m}_w`$, where $`\mathfrak{m}_w = \{x \in \mathcal{O}_{E_w} : v_w(x) < 1\}`$ is the maximal ideal of the valuation ring $`\mathcal{O}_{E_w}`$. An element $`a \in \mathcal{O}_E`$ maps to $`0`$ in $`k_w`$ if and only if $`v_w(a) < 1`$, which holds if and only if $`a`$ lies in the prime ideal $`w`$ of $`\mathcal{O}_E`$; hence the kernel of $`\mathcal{O}_E \to k_w`$ is $`w`$.

For surjectivity, let $`x \in \mathcal{O}_{E_w}`$. Since $`E`$ is dense in its completion $`E_w`$ and the ball $`\{z \in E_w : v_w(z - x) < 1\}`$ is an open neighborhood of $`x`$ contained in $`\mathcal{O}_{E_w}`$, there exists $`y \in E`$ with $`v_w(y - x) < 1`$. In particular $`v_w(y) \le 1`$, so $`y`$ lies in the localization $`A = (\mathcal{O}_E)_w`$. Writing $`y = b/s`$ with $`b, s \in \mathcal{O}_E`$ and $`s \notin w`$, the maximality of the prime ideal $`w`$ in $`\mathcal{O}_E`$ gives $`t \in \mathcal{O}_E`$ with $`st \equiv 1 \pmod w`$. Then $`a = bt \in \mathcal{O}_E`$ satisfies $`a - y = b(st - 1)/s \in wA`$, so $`v_w(a - y) < 1`$. By the ultrametric triangle inequality, $`v_w(a - x) < 1`$, so $`a`$ and $`x`$ have the same image in $`k_w`$. Thus $`\mathcal{O}_E \to k_w`$ is surjective.

By the first isomorphism theorem for rings, $`\mathcal{O}_E / w \cong k_w`$, so $`|k_w| = |\mathcal{O}_E / w| = q_w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleTopology.lean#L37-L38)

```lean
lemma card_ResField : .card (ResField w) = w.q := card_congr
    (RingHom.quotientKerEquivOfSurjective (algebraMap_ResField_surjective w)).1 ▸ by rcongr; simp
```
