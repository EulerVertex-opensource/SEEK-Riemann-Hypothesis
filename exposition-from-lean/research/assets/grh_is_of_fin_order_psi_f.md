---
type: lemma
title: "Finite order of values of the standard additive character on finite adeles"
status: draft
source:
  kind: note
depends_on: [grh_exists_sub_mem_ud4]
uses_definitions: [grh_af, grh_psi_f]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isOfFinOrder_ψf"
  module: "Lib.Adelic.Adeles.AdditiveCharBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdditiveCharBasic.lean"
  lines: "15-16"
---

## Statement

Let $`E`$ be a number field and let $`\psi_f \colon \mathbb{A}_{E,f} \to \mathbb{T}`$ be the [standard additive character of the finite adeles](../definitions/grh_psi_f.md) on the [finite adele ring](../definitions/grh_af.md) $`\mathbb{A}_{E,f}`$. Then for every $`x \in \mathbb{A}_{E,f}`$, the complex number $`\psi_f(x) \in \mathbb{C}`$ has finite multiplicative order (that is, $`\psi_f(x)^N = 1`$ for some positive integer $`N`$).

## Proof

By [approximation modulo the integral finite adeles](grh_exists_sub_mem_ud4.md), choose $`a \in E`$ such that $`x-a \in \widehat{\mathcal{O}}_E`$, identifying $`a`$ with its diagonal image. In an integral basis of $`\mathcal{O}_E`$, the coordinates of $`a`$ are rational. Taking a positive common denominator $`N`$ gives $`Na \in \mathcal{O}_E`$. Both the diagonal image of $`Na`$ and the additive multiple $`N(x-a)`$ are everywhere integral, so $`Nx=N(x-a)+Na \in \widehat{\mathcal{O}}_E`$. Since $`\psi_f`$ is an additive character into the unit circle that is trivial on $`\widehat{\mathcal{O}}_E`$, we have $`\psi_f(x)^N = \psi_f(N \cdot x) = 1`$ in $`\mathbb{T}`$ and hence in $`\mathbb{C}`$. Therefore $`\psi_f(x)`$ has finite order.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdditiveCharBasic.lean#L15-L16)

```lean
lemma isOfFinOrder_ψf x : IsOfFinOrder (ψf E x : ℂ) := (fun ⟨_, n, _⟩ ↦ .of_pow
  (mod_cast by simp_all [← map_nsmul_eq_pow]) n) (exists_forall_mul_mem_Ô ![x])
```
