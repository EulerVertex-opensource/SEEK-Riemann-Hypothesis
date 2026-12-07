---
type: lemma
title: "The infinite place attached to an integer respects natural powers"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_place_of_int, grh_gal_of_place, grh_place_mul_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.placeOfInt_pow"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "196-197"
  statement_hash: "6fb3b85bf222"
  proof_hash: "deeff9f087db"
---

## Statement

Let $`P=(N_0,d)`$ be a pair of natural numbers such that $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$ and $`\nu\in\mathbb Z`$. Put $`c=\lfloor\log_3 s\rfloor+5`$ for $`s\ge 1`$ and $`c=5`$ for $`s=0`$, and set $`N_1=N_0\,3^c2^s`$. Let $`K=\mathbb Q(\sqrt{-d})\subseteq\mathbb C`$, let $`E=K(\zeta)`$ for a primitive $`N_1`$-th root of unity $`\zeta`$, and let $`\Phi`$ be the group of infinite places of $`E`$ with the group law transported from $`\mathrm{Gal}(E/K)`$ by the [isomorphism](../definitions/grh_gal_of_place.md) $`v\mapsto\sigma_v`$. Write $`\mathrm{cyc}\colon\Phi\to(\mathbb Z/N_1\mathbb Z)^\times`$ for the [cyclotomic isomorphism](../definitions/grh_place_mul_equiv.md), the composite of this identification with the cyclotomic character. For $`m\in\mathbb Z`$, the [infinite place attached](../definitions/grh_place_of_int.md) to $`m`$, $`\mathrm{cyc}^{-1}(m)`$, is $`\mathrm{cyc}^{-1}(u)`$ if the residue of $`m`$ is the underlying element of a unit $`u`$, and the identity of $`\Phi`$ if that residue is a nonunit. Then for every $`i\in\mathbb N`$,

```math
\mathrm{cyc}^{-1}(\nu)^i=\mathrm{cyc}^{-1}(\nu^i).
```

## Proof

For $`i=0`$, the left-hand side is the identity of $`\Phi`$. On the right, $`\nu^0=1`$, and the residue of $`1`$ is the underlying element of the identity unit. Since $`\mathrm{cyc}^{-1}`$ preserves the identity, $`\mathrm{cyc}^{-1}(\nu^0)`$ is also the identity.

Now let $`i=j+1`$ with $`j\in\mathbb N`$. Write $`r`$ for the residue of $`\nu`$ in $`R=\mathbb Z/N_1\mathbb Z`$. Reduction modulo $`N_1`$ is a ring homomorphism, so the residue of $`\nu^i`$ is $`r^i`$. If $`r`$ is the underlying element of a unit $`u\in R^\times`$, then $`u^i`$ has underlying element $`r^i`$, and it is the unique unit with that underlying element. The inverse multiplicative isomorphism $`\mathrm{cyc}^{-1}`$ preserves powers, so

```math
\mathrm{cyc}^{-1}(\nu)^i=\mathrm{cyc}^{-1}(u)^i=\mathrm{cyc}^{-1}(u^i)=\mathrm{cyc}^{-1}(\nu^i).
```

If $`r`$ is a nonunit, then $`r^i`$ is a nonunit as well. Indeed, if $`a\in R`$ were an inverse of $`r^{j+1}`$, then $`r(r^j a)=1`$, and commutativity would make $`r^j a`$ an inverse of $`r`$. Thus $`\mathrm{cyc}^{-1}(\nu)`$ and $`\mathrm{cyc}^{-1}(\nu^i)`$ are both the identity by definition, which proves the equality in the remaining case.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L196-L197)

```lean
lemma Parameters.placeOfInt_pow i : P.placeOfInt s ν ^ i =
  P.placeOfInt s (ν ^ i) := by cases i <;> simp [placeOfInt, ← map_pow]; rfl
```
