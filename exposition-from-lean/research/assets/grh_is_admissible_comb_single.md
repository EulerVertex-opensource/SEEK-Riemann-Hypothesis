---
type: lemma
title: "A single vector is an admissible combination with bound one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_admissible_comb, grh_integral_away]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsAdmissibleComb.single"
  module: "New.Seesaw.AdmissibleComb"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleComb.lean"
  lines: "24-25"
  statement_hash: "fbe1b71905f8"
  proof_hash: "47462ca03fea"
---

## Statement

Let $`\alpha`$ be a set, let $`Z`$ be a complex module, and fix a map $`v\colon\alpha\to Z`$, a subset $`A\subseteq\alpha`$, natural numbers $`n,d`$, and a proposition $`p`$. For every $`x\in A`$, the vector $`v(x)`$ is an [admissible combination](../definitions/grh_is_admissible_comb.md) of $`v`$ on $`A`$ for $`(n,d,p,1)`$: there is a finitely supported function $`r\colon\alpha\to\mathbb C`$ with $`\mathrm{supp}(r)\subseteq A`$ such that $`d\,r(y)\in\mathbb C^{\mathrm{int},n}`$ for every $`y\in\alpha`$, where $`d`$ is viewed as a complex number. If $`p`$ holds, then for every ring automorphism $`\sigma\colon\mathbb C\to\mathbb C`$,
```math
\sum_{y\in\mathrm{supp}(r)}\lvert\sigma(r(y))\rvert\le 1.
```
The coefficients represent $`v(x)`$ in the sense that
```math
v(x)=\sum_{y\in\mathrm{supp}(r)}r(y)\cdot v(y),
```
where the dot denotes scalar multiplication in $`Z`$. Here $`\mathbb C^{\mathrm{int},n}`$ is the [subring of complex numbers integral away](../definitions/grh_integral_away.md) from $`n`$, consisting of the $`z\in\mathbb C`$ such that $`\|\iota(z)\|\le 1`$ for every prime $`\ell`$ coprime to $`n`$ and every unital ring homomorphism $`\iota\colon\mathbb C\to\mathbb C_\ell`$, where $`\mathbb C_\ell`$ is the completion of an algebraic closure of $`\mathbb Q_\ell`$.

## Proof

Take $`r`$ to be the finitely supported function with value $`1`$ at $`x`$ and $`0`$ elsewhere. Its coefficient at $`x`$ is $`1`$ and every other coefficient is $`0`$. Since $`1\ne 0`$ in $`\mathbb C`$, its support is exactly $`\{x\}`$, which is contained in $`A`$ by hypothesis.

For any $`y\in\alpha`$, the product $`d\,r(y)`$ is the complex image of $`d`$ if $`y=x`$ and is $`0`$ otherwise. The subring $`\mathbb C^{\mathrm{int},n}`$ contains $`0`$ and $`1`$ and is closed under addition. It therefore contains the complex image of every natural number, by induction on the number. This proves the required membership for every $`y`$.

Assume $`p`$ and fix any ring automorphism $`\sigma`$ of $`\mathbb C`$. The support sum has only the term at $`x`$. Since $`\sigma(1)=1`$, that term is $`\lvert\sigma(1)\rvert=1`$, which gives the required bound. The vector sum over the same singleton is $`1\cdot v(x)=v(x)`$ by the unit axiom for scalar multiplication. Thus $`r`$ satisfies all the coefficient conditions and witnesses the claimed admissible combination.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleComb.lean#L24-L25)

```lean
lemma single x (hx : x ∈ A) : IsAdmissibleComb v A n d p 1 (v x) :=
  ⟨.single x 1, by simp_all [apply_ite]⟩
```
