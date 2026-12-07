---
type: theorem
title: "Isomorphisms of small subfields extend to algebraically closed fields of equal uncountable cardinality"
status: draft
source:
  kind: textbook
  paper_id: marker_model_theory
  location: "Prop. 2.2.5 and its proof, §2.2, p. 41 (PDF p. 48), for the abstract isomorphism (k the prime field); extending a given σ between subfields of cardinality < κ is not stated: it follows by extending σ along a bijection of transcendence bases (both of cardinality κ) and then to the algebraic closures"
depends_on: [lib_extension_isomorphism_algebraically_closed]
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ and $`K'`$ be algebraically closed fields of the same uncountable cardinality $`\kappa`$. Let $`k\subseteq K`$ and $`k'\subseteq K'`$ be subfields of cardinality less than $`\kappa`$, and let $`\sigma\colon k\to k'`$ be a field isomorphism. Then the transcendence degrees of $`K`$ over $`k`$ and of $`K'`$ over $`k'`$ both equal $`\kappa`$, and $`\sigma`$ extends to a field isomorphism $`K\to K'`$.

In particular, if $`K`$ is an algebraically closed field with $`|K|=|\mathbb C|`$, then every isomorphism from a countable subfield of $`\mathbb C`$ onto a subfield of $`K`$ extends to a field isomorphism $`\mathbb C\to K`$.
