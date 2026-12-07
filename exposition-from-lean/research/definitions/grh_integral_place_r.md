---
type: definition
title: "The integer subring R of an integral place"
status: draft
depends_on: [grh_integral_place, grh_semilocal_field, grh_place_2, grh_is_adelic, grh_gen_index_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IntegralPlace.R"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "154-154"
  statement_hash: "38922085593f"
  proof_hash: "7fcdc21a8c72"
uses_definitions: []
---

## Statement

Plain description: for an [integral place](./grh_integral_place.md) structure on $`A`$, $`R`$ denotes the distinguished compact open subring $`O`$ of the underlying semilocal field.

**Scope and conventions.** Let $`A`$ carry the following structures.

- A [semilocal field](grh_semilocal_field.md) structure. It makes $`A`$ a commutative ring with a Polish, locally compact, Borel topology and an additive Haar measure $`\mathrm{vol}`$. It supplies a subring $`O\subseteq A`$ and a unit $`\varpi\in A^\times`$ with $`\varpi\in O`$. Also, $`O`$ is compact and open, $`\mathrm{vol}(O)=1`$, $`\varpi`$ is topologically nilpotent, and $`O`$ is a valuation pair.
- A structure of ring with involution, that is, an involution $`\star`$ with $`(r+s)^\star=r^\star+s^\star`$ and $`(rs)^\star=s^\star r^\star`$.
- An [integral place structure](grh_integral_place.md) on $`A`$. It extends a [place structure](grh_place_2.md) on $`A`$, with skew unit $`\delta`$, Haar measure $`\mathrm{vol}_{A^-}`$ on the skew elements $`A^-`$, element $`\tau`$, character $`\psi`$, constant $`c`$ and modulus $`\mathrm{mod}_A`$, and the condition that $`O`$ is [adelic](grh_is_adelic.md). Its remaining requirements are as follows.
  - $`\tau\in O`$, $`\delta\in O`$, $`\delta^{-1}\in O`$, $`c=1`$, and $`\mathrm{vol}_{A^-}\{b\in A^- \mid b\in O\}=1`$.
  - For all $`a`$, $`(\forall r\in O,\ \psi(ra)=1)\iff a\in O`$.
  - For all $`x`$, $`\mathrm{mod}_A(x)=\big(\max(\mathrm{ind}_A(x),0)\big)^{-1}`$ in $`[0,\infty]`$, where $`\mathrm{ind}_A(u)`$ is the positive real scalar $`s(u)`$ defined for a unit $`u`$ by $`(x\mapsto ux)_*\mathrm{vol}=s(u)\,\mathrm{vol}`$, and $`\mathrm{ind}_A(x)=0`$ for every nonunit $`x`$.

**Definition.**

```math
R := O,\qquad R \text{ a subring of } A.
```

By definition $`R`$ is the subring $`O`$ of the semilocal structure. The [integral place](./grh_integral_place.md) structure is a hypothesis only. It is not used in the definition, so it restricts which $`A`$ the notation $`R`$ applies to.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L154-L154)

```lean
abbrev IntegralPlace.R {A} [SemilocalField A] [StarRing A] [_P : IntegralPlace A] : Subring A := O
```
