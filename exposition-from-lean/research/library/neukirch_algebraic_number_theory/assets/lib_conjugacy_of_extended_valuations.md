---
type: theorem
title: "Existence and conjugacy of extensions of places"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. II, Prop. (9.1), p. 167 (PDF p. 182) (transitivity, L|K Galois); existence: Ch. II, Extension Theorem (8.1) and §8, p. 160-162 (PDF p. 175-177)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

1. Let $`L/K`$ be a normal algebraic extension, possibly infinite, and let $`v`$ be a nonarchimedean valuation of $`K`$ with valuation ring $`\mathcal O_v`$. Then $`v`$ extends to $`L`$, that is, there is a valuation ring $`\mathcal O_w`$ of $`L`$ with $`\mathcal O_w\cap K=\mathcal O_v`$, and any two extensions $`w,w'`$ of $`v`$ to $`L`$ are conjugate: $`w'=w\circ\sigma`$ for some $`\sigma\in\mathrm{Aut}(L/K)`$.
2. Let $`L/K`$ be a finite Galois extension of number fields with group $`G`$ and let $`v`$ be a place of $`K`$, archimedean or not. Then $`G`$ acts transitively on the set of places of $`L`$ above $`v`$, and this set is nonempty.
