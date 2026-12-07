---
type: theorem
title: "Extensions of a valuation and embeddings into the completion"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. II, Extension Theorem (8.1), p. 161-162 (PDF p. 176-177); setup and notation: Ch. II, §8, p. 160-161 (PDF p. 175-176)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L/K`$ be an algebraic field extension and $`v`$ a valuation (absolute value) of $`K`$. Let $`K_v`$ be the completion, $`\overline{K}_v`$ an algebraic closure of $`K_v`$, and $`\bar v`$ the unique extension of $`v`$ to $`\overline{K}_v`$. Then:

1. every extension $`w`$ of $`v`$ to $`L`$ is of the form $`w=\bar v\circ\tau`$ for some $`K`$-embedding $`\tau\colon L\to\overline{K}_v`$;
2. two extensions $`\bar v\circ\tau`$ and $`\bar v\circ\tau'`$ coincide if and only if $`\tau'=\sigma\circ\tau`$ for some $`\sigma\in\mathrm{Aut}(\overline{K}_v/K_v)`$.
