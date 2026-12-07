---
type: theorem
title: "Ideles and the ideal class group"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. VI, §1, text after Def. (1.2), p. 359-360 (PDF p. 371-372), and Prop. (1.3), p. 360 (PDF p. 372); S-ideles notation: p. 358 (PDF p. 370)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field with idele group $`I_K`$ and group of fractional ideals $`J_K`$. For a finite place $`\mathfrak p`$ let $`v_{\mathfrak p}`$ be the normalized valuation of $`K_{\mathfrak p}`$ and $`U_{\mathfrak p}=\mathcal O_{\mathfrak p}^\times`$, and put

```math
I_K^{S_\infty}=\prod_{v\mid\infty}K_v^\times\times\prod_{\mathfrak p\nmid\infty}U_{\mathfrak p}.
```

The map $`I_K\to J_K`$, $`\alpha\mapsto\prod_{\mathfrak p\nmid\infty}\mathfrak p^{v_{\mathfrak p}(\alpha_{\mathfrak p})}`$, is a surjective homomorphism with kernel $`I_K^{S_\infty}`$; it carries the principal ideles $`K^\times`$ onto the principal ideals and induces an isomorphism

```math
I_K/I_K^{S_\infty}K^\times\;\cong\;\mathrm{Cl}_K
```

onto the ideal class group.
