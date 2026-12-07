---
type: lemma
title: "Integrality of the Adelic Extension at a Prime Above $p$"
status: draft
source:
  kind: note
depends_on: [grh_mem_local_level, grh_mem_int_gl]
uses_definitions: [grh_cm_type_2, grh_gf, grh_int_gl_2, grh_adele_extension]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "adeleExtension_mem_intGL"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "15-17"
---

## Statement

Let $`E`$ be a [CM number field with a CM type](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index set, let $`p`$ be a rational prime, and let $`\sigma \colon E \to \mathbb{C}_p`$ be a field embedding. If $`k \in`$ $`G_f(E, n)`$ [↗](../definitions/grh_gf.md) is integral at all finite places above $`p`$, then applying the [adelic extension](../definitions/grh_adele_extension.md) of $`\sigma`$ entrywise to the matrix underlying $`k`$ gives an element of the [integral subgroup](../definitions/grh_int_gl_2.md) $`\mathrm{GL}_n(\mathcal{O}_{\mathbb{C}_p})`$ of $`\mathrm{GL}_n(\mathbb{C}_p)`$.

## Proof

Let $`w`$ be the finite place induced by $`\sigma`$. It lies above $`p`$ since $`|\sigma(p)|_p<1`$. Integrality at $`w`$ gives $`k_w\in\mathrm{GL}_n(\mathcal O_w)`$ by the [local level membership criterion](grh_mem_local_level.md). By the [entrywise criterion](grh_mem_int_gl.md), every entry of $`k_w`$ and $`k_w^{-1}`$ lies in $`\mathcal O_w`$.

The [adelic extension](../definitions/grh_adele_extension.md) evaluates at $`w`$ and then applies the continuous ring homomorphism $`\varphi\colon E_w\to\mathbb C_p`$ extending $`\sigma`$. On $`E`$, the absolute values $`x\mapsto|\sigma(x)|_p`$ and $`x\mapsto|x|_w`$ induce the same place $`w`$, so there is a real $`c>0`$ with $`|\sigma(x)|_p=|x|_w^c`$ for every $`x\in E`$. Both sides extend continuously to $`E_w`$, and $`E`$ is dense there, so $`|\varphi(t)|_p=|t|_w^c`$ for every $`t\in E_w`$. Thus $`|\varphi(t)|_p\le 1`$ whenever $`t\in\mathcal O_w`$. Applying $`\varphi`$ entrywise to $`k_w`$ and $`k_w^{-1}`$ therefore gives two integral matrices. They are inverse to each other because $`\varphi`$ preserves multiplication and the identity. The entrywise criterion over $`\mathcal O_{\mathbb C_p}`$ now gives the conclusion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L15-L17)

```lean
lemma adeleExtension_mem_intGL (hk : k ∈ integralAbove n p) : .map (adeleExtension σ) k.1 ∈ intGL n
  valuation.integer := mem_intGL.2 (by convert mem_intGL.1 (hk (placeOfEmb σ) (by simp)) <;>
  exact (exists_placeOfEmb_extension σ).choose_spec.2.2.2.le_one_iff_le_one)
```
