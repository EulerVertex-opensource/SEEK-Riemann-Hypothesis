---
type: definition
title: "Admissible finite linear combination"
status: draft
depends_on: [grh_is_admissible_coeffs, grh_integral_away]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsAdmissibleComb"
  module: "New.Seesaw.AdmissibleComb"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleComb.lean"
  lines: "12-13"
  statement_hash: "15e945cf81bd"
  proof_hash: "37f3b4371627"
uses_definitions: []
---

## Statement

An admissible combination is a finite complex linear combination of the vectors $`v(x)`$ whose coefficients satisfy the specified support, integrality, and conditional size constraints.

Let $`\alpha`$ be a set, let $`Z`$ be a complex module, and let $`v:\alpha\to Z`$. For $`A\subseteq\alpha`$, $`n,d\in\mathbb N`$, a proposition $`p`$, $`B\in\mathbb R`$, and $`z\in Z`$, we say that $`z`$ is an admissible combination of $`v`$ on $`A`$ for $`(n,d,p,B)`$ if there is a finitely supported $`r:\alpha\to\mathbb C`$ that is an [admissible coefficient vector](grh_is_admissible_coeffs.md) for $`(A,n,d,p,B)`$ and expresses $`z`$, that is,
```math
\exists r:\alpha\to\mathbb C\text{ finitely supported},\quad
\begin{cases}
\mathrm{supp}(r)\subseteq A,\\
\forall x\in\alpha,\quad d\,r(x)\in\mathbb C^{\mathrm{int},n},\\
p\ \Longrightarrow\ \forall\sigma\in\mathrm{Aut}_{\mathrm{Ring}}(\mathbb C),\quad
\displaystyle\sum_{x\in\mathrm{supp}(r)}|\sigma(r(x))|\le B,\\
z=\displaystyle\sum_{x\in\mathrm{supp}(r)}r(x)\,v(x).
\end{cases}
```
Here $`\mathrm{supp}(r)=\{x:r(x)\ne0\}`$, $`d`$ is viewed in $`\mathbb C`$, and multiplication of $`v(x)`$ by $`r(x)`$ denotes the module scalar action. The subring appearing in this definition is the [subring of complex numbers integral away](grh_integral_away.md) from $`n`$
```math
\mathbb C^{\mathrm{int},n}
=
\left\{c\in\mathbb C:
\forall\text{ primes }\ell\in\mathbb N,\quad
\gcd(\ell,n)=1\ \Longrightarrow\
\forall\iota:\mathbb C\to\mathbb C_{\ell}\text{ unital ring homomorphisms},\quad
\|\iota(c)\|\le1
\right\},
```
where $`\mathbb C_{\ell}`$ is the completion of an algebraic closure of $`\mathbb Q_\ell`$. The automorphisms $`\sigma`$ are arbitrary ring automorphisms, with no continuity requirement. All sums are finite support sums, with empty sum zero. There is no positivity assumption on $`n`$, $`d`$, or $`B`$; the size constraint is required only when $`p`$ holds.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleComb.lean#L12-L13)

```lean
def IsAdmissibleComb A n d p B z := ∃ r, IsAdmissibleCoeffs A n d p B r ∧ z = r.sum fun x ↦
  (· • v x)
```
