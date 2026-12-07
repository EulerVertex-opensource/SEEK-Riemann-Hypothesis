---
type: lemma
title: "A finite place above p contains exactly one of an algebraic integer and its conjugate"
status: draft
source:
  kind: note
depends_on: [grh_nat_cast_not_mem_sq]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.star_mem_iff"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "164-166"
  statement_hash: "0502cb4fd063"
  proof_hash: "82ff92aea745"
---

## Statement

Let $`P`$ consist of natural numbers $`N_0,d`$ with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, put $`K=\mathbb Q(i\sqrt d)`$ and $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, and let $`E=K(\zeta)`$ for a primitive $`N_1`$-th root of unity $`\zeta`$. Here $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ at $`s=0`$. Let $`p\in\mathbb N`$ be prime and let $`w`$ be a finite place of $`E`$, with corresponding nonzero prime ideal $`\mathfrak w`$ of $`\mathcal O_E`$. Suppose that $`p\equiv 1\pmod{N_1d}`$ and that $`p\in\mathfrak w`$. Then for every $`a\in\mathcal O_E`$ for which there exists $`c\in\mathbb N`$ with $`a\bar a=pc`$ and $`\gcd(p,c)=1`$, one has

```math
\bar a\in\mathfrak w\quad\Longleftrightarrow\quad a\notin\mathfrak w.
```

Here $`\bar a`$ denotes CM complex conjugation on $`\mathcal O_E`$.

## Proof

Fix $`a`$ and choose a witness $`c`$ with $`a\bar a=pc`$ and $`\gcd(p,c)=1`$. Since $`p\in\mathfrak w`$, the product $`a\bar a`$ lies in $`\mathfrak w`$. Primality of $`\mathfrak w`$ implies that at least one of $`a`$ and $`\bar a`$ lies in $`\mathfrak w`$.

The congruence gives $`p-1=kN_1d`$ for some $`k\in\mathbb Z`$. If $`p`$ divided $`N_1d`$, it would divide $`p-1`$ and hence $`1`$, which is impossible because $`p`$ is prime. Thus $`p\nmid N_1d`$. Since $`p\in\mathfrak w`$ and $`p\nmid N_1d`$, [a prime avoiding](grh_nat_cast_not_mem_sq.md) $`N_1d`$ lies outside the square of a prime ideal above it, so $`p\notin\mathfrak w^2`$.

By Bézout's identity, there exist integers $`u,v`$ with $`up+vc=1`$. If both $`a`$ and $`\bar a`$ belonged to $`\mathfrak w`$, then $`pc=a\bar a`$ would belong to $`\mathfrak w^2`$ by the definition of the ideal product. Also $`p^2\in\mathfrak w^2`$ since $`p\in\mathfrak w`$. Mapping the Bézout identity into $`\mathcal O_E`$ and multiplying by $`p`$ would then give $`p=up^2+vpc\in\mathfrak w^2`$, a contradiction. Thus at most one of $`a`$ and $`\bar a`$ lies in $`\mathfrak w`$. Together with primality, this gives the claimed equivalence.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L164-L166)

```lean
/-- Let w be a place of E above a prime p ≡ 1 mod N₁d, and a ∈ 𝓞_E with aā = pc, c a natural
number prime to p. Then w divides exactly one of a and ā. -/
lemma star_mem_iff : star a ∈ w.1 ↔ a ∉ w.1 :=
  ha.rec fun _ c ↦ by grind [mul_mem_right, natCast_notMem_sq
  hw (by aesop), sq, mul_mem_mul, w.2.mem_pow_mul, w.2.notMem_of_isCoprime_of_mem c.2.cast hw]
```
