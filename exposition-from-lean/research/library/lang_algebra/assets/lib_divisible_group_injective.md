---
type: theorem
title: "Divisible abelian groups are injective"
status: draft
source:
  kind: textbook
  paper_id: lang_algebra
  location: "Lemma 4.2, Ch. XX §4, p. 784 (PDF p. 792); definition of injective (I 1) on pp. 782-783 (PDF pp. 790-791)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`D`$ be a divisible abelian group: for every $`d\in D`$ and every integer $`n\ge1`$ there is $`x\in D`$ with $`nx=d`$. Then $`D`$ is an injective $`\mathbb Z`$-module. That is, for every abelian group $`A`$, every subgroup $`B\le A`$ and every group homomorphism $`f\colon B\to D`$, there is a group homomorphism $`F\colon A\to D`$ with $`F|_B=f`$.
