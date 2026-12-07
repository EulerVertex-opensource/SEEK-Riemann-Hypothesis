---
type: definition
title: "Image of the period ring Amax in its localization at p"
status: draft
depends_on: [lib_ainf, lib_amax_bmax]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "amaxImage"
  module: "Lib.PadicHodge.PeriodRings.AmaxStructure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/AmaxStructure.lean"
  lines: "166-166"
  statement_hash: "d5bdbe7e4253"
  proof_hash: "8f9701de4ca2"
---

## Statement

Let $`p`$ be a prime natural number. Write $`\mathcal O_C`$ for the ring of integers of $`\mathbb C_p`$ and $`\mathcal O^\flat`$ for the inverse limit of $`\mathcal O_C/p\mathcal O_C`$ along Frobenius $`x\mapsto x^p`$. Set $`A_{\inf}=W(\mathcal O^\flat)`$, the [ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) of $`p`$-typical Witt vectors. Let $`A_{\max}`$ be the $`p`$-adic [completion](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\inf}[X]/(pX-\xi)`$, using the distinguished element $`\xi`$ of $`A_{\inf}`$, and let $`B^+=A_{\max}[1/p]`$, the [localization](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) at the powers of $`p`$. Write $`\iota\colon A_{\max}\to B^+`$ for the canonical localization map $`a\mapsto a/1`$, viewed as an $`A_{\inf}`$-algebra homomorphism through the scalar tower $`A_{\inf}\to A_{\max}\to B^+`$.

We write $`\iota(A_{\max})`$ for the $`A_{\inf}`$-subalgebra of $`B^+`$ with underlying set

```math
\{b\in B^+\mid \exists a\in A_{\max},\ \iota(a)=b\}.
```

Its zero, unit, addition, and multiplication are inherited from $`B^+`$. Zero and one are the images of zero and one in $`A_{\max}`$. If $`\iota(a)`$ and $`\iota(a')`$ belong to $`\iota(A_{\max})`$, their sum and product are $`\iota(a+a')`$ and $`\iota(aa')`$, respectively. The structure map from $`A_{\inf}`$ is the restriction of the ambient structure map to $`\iota(A_{\max})`$. For each $`r\in A_{\inf}`$, its ambient image equals $`\iota`$ of the image of $`r`$ in $`A_{\max}`$, by the scalar tower.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/AmaxStructure.lean#L166-L166)

```lean
/-- The image of the period ring A in B^+ = A[1/p], as an A_inf-subalgebra. -/
def amaxImage := (toAlgHom Ainf Amax BPlus).range
```
