---
type: definition
title: "Conjugate self-duality on traces"
status: draft
depends_on: [grh_data_2, grh_data_e, grh_is_trace_nondeg, grh_conj_gal_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsConjSelfDual"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "21-24"
  statement_hash: "e17b19f40f67"
  proof_hash: "652398dc266b"
---

## Statement

Let $`\ell`$ be a prime, let $`P`$ be a parameter record and $`D`$ an [admissible data record](grh_data_2.md) for $`P`$, and let $`n`$ be a finite index set. Let $`E`$ be the [CM field](grh_data_e.md) of $`D`$, with its fixed embedding into the chosen algebraic closure $`\Omega`$ of $`\mathbb Q`$. Write $`G=\mathrm{Gal}(\Omega/E)`$ and $`L=\overline{\mathbb Q}_\ell`$. Let $`t\in\mathbb N`$ and let $`R\colon G\to\mathrm{GL}_n(L)`$ be a group homomorphism, that is, an element of $`\mathrm{Hom}(G_E,\mathrm{GL}_n(\overline{\mathbb Q}_\ell))`$ in the sense of $`\ell`$-adic Galois representations. We say that $`R`$ is conjugate self-dual of weight $`t`$ if the following three conditions hold.

- $`R`$ is continuous for the topologies on $`G`$ and $`\mathrm{GL}_n(L)`$.
- The [trace form is nondegenerate on the span](grh_is_trace_nondeg.md) of $`R(G)`$: for every $`X`$ in the $`L`$-linear span of the matrices $`R(g)`$ for $`g\in G`$, if $`\mathrm{tr}(XR(g))=0`$ for every $`g\in G`$, then $`X=0`$.
- For every $`g\in G`$,

  $`\displaystyle \mathrm{tr}(R(g^{\mathsf c}))=\chi_{\ell,L}^{-1}(g)^{\max\{t-1,0\}}\mathrm{tr}(R(g^{-1})).`$

  Here $`g^{\mathsf c}=\mathsf c g\mathsf c`$ is [conjugation by the fixed complex conjugation](grh_conj_gal_2.md) $`\mathsf c\in\mathrm{Gal}(\Omega/\mathbb Q)`$, regarded as an element of $`G`$. The character $`\chi_{\ell,L}^{-1}`$ is the inverse $`\ell`$-adic cyclotomic character of $`G`$, with its values mapped from $`\mathbb Z_\ell^\times`$ to $`L^\times`$. The exponent is subtraction truncated at zero, so the cyclotomic factor is $`1`$ at both $`t=0`$ and $`t=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L21-L24)

```lean
/-- R is continuous, has non-degenerate trace form, and is conjugate self-dual on traces: tr
R(g^c) = cyc(g)^{1−t} tr R(g⁻¹) for all g, with t = 0 read as t = 1. -/
structure IsConjSelfDual {D : Data P} {n} [Fintype n] t (R : GalRep ℓ D.E n) where
  continuous : Continuous R
  nondeg : IsTraceNondeg R
  trace_conj g : (R (conjGal g)).1.trace = cycInv ℓ _ _ g ^ (t - 1) * (R g⁻¹).1.trace
```
