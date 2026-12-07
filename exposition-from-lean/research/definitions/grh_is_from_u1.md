---
type: definition
title: "Galois characters arising from finite ideles via $x/\\bar x$"
status: draft
depends_on: [grh_artin_map_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsFromU1"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "56-60"
  statement_hash: "772196820832"
  proof_hash: "5aa9f2502b1f"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`E`$ be a CM number field with a chosen embedding into $`\Omega`$, and put $`G=\mathrm{Gal}(\Omega/E)`$. Let $`C`$ be a commutative monoid, let $`S`$ and $`I`$ be subsets of the finite places of $`E`$, and let $`\chi\colon G\to C`$ be a monoid homomorphism. Write $`\mathbb A_{E,f}^\times`$ for the group of finite ideles and $`D=S\cup\{w\mid \bar w\in S\}`$ for the union of $`S`$ with its complex conjugate. For $`a\in\mathbb A_{E,f}^\times`$, write $`a_w\in E_w^\times`$ for its component at $`w`$, and let $`v_w`$ be the multiplicative valuation on $`E_w`$. Write $`\mathrm{Art}\colon\mathbb A_{E,f}^\times\to G^{\mathrm{ab,top}}`$ for the [global Artin map](grh_artin_map_2.md) and $`q\colon G\to G^{\mathrm{ab,top}}`$ for the quotient map to the topological abelianization.

We say that $`\chi`$ comes from $`U(1)`$ relative to $`(S,I)`$ if the following two requirements hold.

- It is required that $`\chi`$ is locally constant on $`G`$ with its profinite topology.
- It is required that there exists a monoid homomorphism $`\eta\colon\mathbb A_{E,f}^\times\to C`$ satisfying all three conditions below.

  1. For every $`t\in E^\times`$, $`\eta(t_f)=1_C`$, where $`t_f`$ is the diagonal finite idele of $`t`$.
  2. For every $`a\in\mathbb A_{E,f}^\times`$ with $`v_w(a_w)=1`$ at every finite place $`w\notin D`$, if $`v_w(a_w-1)<1`$ for every $`w\in I\setminus D`$, then $`\eta(a)=1_C`$. The first valuation condition says that $`a_w`$ is a local unit outside $`D`$. The second says that $`a_w`$ is congruent to $`1`$ modulo the maximal ideal at each indicated place.
  3. For every $`x\in\mathbb A_{E,f}^\times`$ and every $`g\in G`$,

     $`\displaystyle \mathrm{Art}(x)=q(g)\quad\Longrightarrow\quad \chi(g)=\eta(x/\bar x),`$

     where $`\bar x`$ is the complex conjugate of the finite idele $`x`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L56-L60)

```lean
/-- χ is locally constant and χ(Art x) = η(x/x̄), η a character of finite ideles trivial on E^× and
on ideles that off S ∪ S̄ are units and ≡ 1 at the places of I outside S ∪ S̄. -/
structure IsFromU1 S I (χ : Gal(Ω/E) →* C) where
  isLocallyConstant : IsLocallyConstant χ
  exists_ideleChar : ∃ η : _ →* C, (∀ x, η (principalIdele x) = 1) ∧ (∀ a ∈ idelesUnitOff
    (.conjClosure S), (∀ w ∈ I \ S.conjClosure, Valued.v ((ideleAt w a).1 - 1) < 1) → η a = 1) ∧
    ∀ x (g : Gal(Ω/E)), artinMap Gal(Ω/E) x = g → χ g = η (x / star x)
```
