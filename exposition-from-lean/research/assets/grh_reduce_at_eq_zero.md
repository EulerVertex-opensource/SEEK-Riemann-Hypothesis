---
type: lemma
title: "Vanishing of the reduction map on integral finite adeles at a place: kernel is valuation < 1"
status: draft
source:
  kind: note
  location: "Appendix A, item A.110 of the paper"
depends_on: [grh_residue_eq_iff_valuation_sub_lt_one]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "reduceAt_eq_zero"
  module: "Lib.Adelic.Adeles.AdeleIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleIdempotent.lean"
  lines: "57-58"
---

## Statement

Let $`E`$ be a number field and let $`w`$ be a finite place of $`E`$. Let $`\widehat{\mathcal O}_E=\{x\in\mathbb A_{E,f} : v_u(x_u)\le 1\ \text{for all finite places } u\}`$ be the ring of integral finite adeles, let $`\mathcal O_w=\{a\in E_w : v_w(a)\le 1\}`$ be the valuation ring of the completion $`E_w`$ with maximal ideal $`\mathfrak m_w`$, and let $`k_w=\mathcal O_w/\mathfrak m_w`$ be its residue field. Let $`\mathrm{red}_w:\widehat{\mathcal O}_E\to k_w`$ be the ring homomorphism $`x\mapsto x_w \bmod \mathfrak m_w`$ (the evaluation at $`w`$, corestricted to $`\mathcal O_w`$, followed by the residue map). Then for every $`x\in\widehat{\mathcal O}_E`$ (the argument belongs to $`\widehat{\mathcal O}_E`$, with $`\widetilde x\in\mathbb A_{E,f}`$ its underlying adele):

```math
\mathrm{red}_w(x)=0 \iff v_w(x_w)<1 .
```

## Proof

Fix $`x\in\widehat{\mathcal O}_E`$ and write $`x_w=\widetilde x\,w\in E_w`$.

**Step 1 (the reduction is defined on $`x_w`$).** Since $`x\in\widehat{\mathcal O}_E`$, the membership criterion gives $`v_u(x_u)\le 1`$ for all $`u`$, in particular $`v_w(x_w)\le1`$. So $`x_w\in\mathcal O_w`$. Set $`a:=\langle x_w,\cdot\rangle\in\mathcal O_w`$. By definition of $`\mathrm{red}_w`$ as the composite of the evaluation (corestricted to $`\mathcal O_w`$) and the residue map $`\pi:\mathcal O_w\to k_w`$,

```math
\mathrm{red}_w(x)=\pi(a).
```

**Step 2 (kernel of the residue map).** For $`y,b\in\mathcal O_w`$ we have $`\pi(y)=\pi(b)`$ iff $`y-b\in\mathfrak m_w`$ (the quotient-ring equality criterion). The maximal ideal of the valuation ring of $`v_w`$ is $`\mathfrak m_w=\{c\in\mathcal O_w : v_w(c)<1\}`$, since an element of $`\mathcal O_w`$ is a non-unit iff $`v_w(c)<1`$. Hence

```math
\pi(y)=\pi(b)\iff v_w(y-b)<1 .
```

**Step 3 (specialise to $`b=0`$).** Because $`\pi`$ is a ring homomorphism, $`\pi(0)=0`$. Taking $`y=a`$ and $`b=0`$ in Step 2 and using $`a-0=a`$,

```math
\pi(a)=0\iff v_w(a-0)<1\iff v_w(x_w)<1 .
```

Combined with Step 1 this gives $`\mathrm{red}_w(x)=0\iff v_w(x_w)<1`$. $`\qquad\blacksquare`$

The cited lemma (Step 2) is applied with $`b=0`$, and the subtraction-of-zero identity rewrites $`v(x_w-0)`$ to $`v(x_w)`$.

The proof in the formalization also uses the following results.

- [Equality of residues in a valuation ring](grh_residue_eq_iff_valuation_sub_lt_one.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleIdempotent.lean#L57-L58)

```lean
@[simp] lemma reduceAt_eq_zero {x} : reduceAt w x = 0 ↔ v (x.1 w) < 1 :=
  sub_zero (x.1 w) ▸ residue_eq_iff_valuation_sub_lt_one
```
