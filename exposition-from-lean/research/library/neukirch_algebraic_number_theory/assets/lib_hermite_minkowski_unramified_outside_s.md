---
type: theorem
title: "Hermite–Minkowski finiteness for extensions unramified outside S"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. III, Thm. (2.13), p. 203 (PDF p. 217); the reformulation for the Galois group G_S follows by infinite Galois theory (Ch. IV, (1.1)-(1.2))"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field, $`\overline K`$ an algebraic closure, $`S`$ a finite set of places of $`K`$ containing the archimedean places, and $`n\ge1`$ an integer. Then there are only finitely many extensions $`L\subseteq\overline K`$ of $`K`$ with $`[L:K]\le n`$ that are unramified outside $`S`$. Equivalently, the Galois group $`G_S=\mathrm{Gal}(K_S/K)`$ of the maximal extension $`K_S\subseteq\overline K`$ of $`K`$ unramified outside $`S`$ has only finitely many open subgroups of index at most $`n`$.
