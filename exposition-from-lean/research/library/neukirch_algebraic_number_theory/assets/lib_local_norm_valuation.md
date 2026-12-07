---
type: theorem
title: "Valuation and normalized absolute value of a local norm"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. II, Thm. (4.8), p. 131 (PDF p. 146), and the formula w = (1/n) v∘N_{L|K}, p. 133 (PDF p. 148); v(π) = e w(Π) and Prop. (6.8), p. 150 (PDF p. 165); for completions of number fields: Ch. III, Prop. (1.2)(iv),(v), p. 184 (PDF p. 198)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a field complete with respect to a discrete valuation, with finite residue field of $`q`$ elements, and let $`L/K`$ be a finite separable extension of degree $`n`$, with ramification index $`e`$ and residue degree $`f`$, so that $`n=ef`$ and the residue field of $`L`$ has $`q^f`$ elements. Let $`v_K`$ and $`v_L`$ be the normalized valuations of $`K`$ and $`L`$ (surjective onto $`\mathbb Z`$), and let
```math
|x|_K=q^{-v_K(x)},\qquad |y|_L=(q^f)^{-v_L(y)}
```
be the normalized absolute values. Then the unique extension of $`|\cdot|_K`$ to $`L`$ is $`y\mapsto|\mathrm{N}_{L/K}(y)|_K^{1/n}`$, where $`\mathrm{N}_{L/K}`$ is the field norm, and for every $`y\in L^\times`$
```math
v_K\bigl(\mathrm{N}_{L/K}(y)\bigr)=f\,v_L(y),\qquad |\mathrm{N}_{L/K}(y)|_K=|y|_L.
```
