---
type: lemma
title: "Coprimality of the enlarged modulus and the prime parameter"
status: draft
source:
  kind: note
depends_on: [grh_chi_k_eq_one_of_dvd]
uses_definitions: [grh_parameters_n1, grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Parameters.coprime_N₁_d"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "74-75"
  statement_hash: "b561ee7a5b76"
  proof_hash: "86a761744bf1"
---

## Statement

Let $`P`$ be a parameter record consisting of natural numbers $`N_0,d`$ satisfying
```math
18480\mid N_0,\qquad d\text{ is prime},\qquad N_0\mid 2(d+1),\qquad N_0\nmid d+1.
```
For every $`s\in\mathbb N`$, define
```math
N_1(s)=N_0\,3^{\ell_3(s)+5}2^s,
```
where $`\ell_3(s)=\lfloor\log_3 s\rfloor`$ for $`s\ge1`$ and $`\ell_3(0)=0`$, following the natural-number logarithm convention. Then
```math
\gcd(N_1(s),d)=1.
```

## Proof

Fix a parameter record $`P`$ and $`s\in\mathbb N`$. By [the triviality of the quadratic character at prime divisors](grh_chi_k_eq_one_of_dvd.md) of $`N_1(s)`$, every prime $`p`$ dividing $`N_1(s)`$ satisfies $`\chi_K(p)=1`$, where $`\chi_K`$ is the integer-valued quadratic character on $`\mathbb Z/d\mathbb Z`$.

Suppose that $`d\mid N_1(s)`$. Since $`d`$ is prime by the definition of a parameter record, applying that lemma with $`p=d`$ gives $`\chi_K(d)=1`$. On the other hand, the residue class of $`d`$ in $`\mathbb Z/d\mathbb Z`$ is zero. This ring is a nontrivial field because $`d`$ is prime, so zero is not a unit. Since a Dirichlet character vanishes on non-units, its value at zero is zero. Hence $`\chi_K(d)=0`$, contradicting $`\chi_K(d)=1`$ in $`\mathbb Z`$.

Thus $`d\nmid N_1(s)`$. For a prime $`d`$, this condition is equivalent to $`\gcd(d,N_1(s))=1`$, and hence $`\gcd(N_1(s),d)=1`$, as claimed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L74-L75)

```lean
lemma coprime_N₁_d : (P.N₁ s).Coprime P.d :=
  (P.4.coprime_iff_not_dvd.2 ((P.chiK_eq_one_of_dvd P.4).mt (by simp [chiK]))).symm
```
