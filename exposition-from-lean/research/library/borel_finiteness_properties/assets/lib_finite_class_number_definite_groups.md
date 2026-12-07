---
type: theorem
title: "Finite class numbers and finite stabilizers for definite groups"
status: draft
source:
  kind: paper
  paper_id: borel_finiteness_properties
  location: "Item 1: Theorem 5.1, §5, p. 19 (PDF p. 16), with Proposition 1.7, §1, p. 8 (PDF p. 5) and the notation of §1.2, pp. 6–7 (PDF pp. 3–4). Item 2: §4.1, p. 17 (PDF p. 14), with discreteness in §1.2, p. 7 (PDF p. 4)."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a linear algebraic group defined over a number field $`F`$, let $`\mathbb A_{F,f}`$ be the ring of finite adeles of $`F`$, let $`F_\infty=F\otimes_{\mathbb Q}\mathbb R`$, and let $`K`$ be a compact open subgroup of $`G(\mathbb A_{F,f})`$. Then:

1. the double coset space $`G(F)\backslash G(\mathbb A_{F,f})/K`$ is finite, where $`G(F)`$ is embedded diagonally in $`G(\mathbb A_{F,f})`$;
2. if moreover $`G(F_\infty)`$ is compact, then for every $`g\in G(\mathbb A_{F,f})`$ the group

   $`\displaystyle \Gamma_g=G(F)\cap gKg^{-1}`$

   is finite. Indeed, $`G(F)`$ is discrete in $`G(\mathbb A_F)=G(F_\infty)\times G(\mathbb A_{F,f})`$, so $`\Gamma_g`$ is a discrete subgroup of the compact group $`G(F_\infty)\times gKg^{-1}`$.
