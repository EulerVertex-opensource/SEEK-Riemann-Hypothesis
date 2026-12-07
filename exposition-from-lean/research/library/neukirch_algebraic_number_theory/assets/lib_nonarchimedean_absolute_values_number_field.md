---
type: theorem
title: "Nonarchimedean absolute values of a number field"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Not stated as a numbered result for number fields. Case K = Q: Ch. II, Prop. (3.7) with proof, p. 119 (PDF p. 134); extension step: Ch. II, §8, paragraph after Prop. (8.5), p. 165 (PDF p. 180); used implicitly in Ch. III, Def. (1.1) and the paragraph after it, p. 183 (PDF p. 197)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with ring of integers $`\mathcal O_K`$, and let $`|\cdot|`$ be a nontrivial nonarchimedean absolute value on $`K`$. Then $`\mathfrak p=\{a\in\mathcal O_K:|a|<1\}`$ is a nonzero prime ideal of $`\mathcal O_K`$, and $`|\cdot|`$ is equivalent to the $`\mathfrak p`$-adic absolute value $`|a|_{\mathfrak p}=\mathfrak N(\mathfrak p)^{-v_{\mathfrak p}(a)}`$ (using the [absolute ideal norm and normalized valuation](lib_ideal_theory_ring_of_integers.md)), that is, $`|\cdot|=|\cdot|_{\mathfrak p}^{\,c}`$ for some real $`c>0`$.
