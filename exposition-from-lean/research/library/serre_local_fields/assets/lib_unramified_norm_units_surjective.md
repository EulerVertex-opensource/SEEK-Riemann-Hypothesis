---
type: theorem
title: "Norm on units is surjective in unramified extensions"
status: draft
source:
  kind: textbook
  paper_id: serre_local_fields
  location: "Ch. V, §2, Prop. 3 a), its Corollary and Remark 1, p. 82 (PDF p. 89); setting: Ch. V intro p. 80 (PDF p. 87)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a field complete with respect to a discrete valuation, with finite residue field, and let $`L/K`$ be a finite unramified extension. Let $`\mathfrak m_K`$ and $`\mathfrak m_L`$ be the maximal ideals of the rings of integers of $`K`$ and $`L`$, respectively. Write $`U_K=\mathcal O_K^\times`$ and $`U_L=\mathcal O_L^\times`$ for the unit groups, and $`U_K^{(n)}=1+\mathfrak m_K^n`$, $`U_L^{(n)}=1+\mathfrak m_L^n`$ for $`n\ge1`$. Then the norm $`N_{L/K}`$ maps $`U_L`$ onto $`U_K`$, and it maps $`U_L^{(n)}`$ onto $`U_K^{(n)}`$ for every $`n\ge1`$.
