---
type: theorem
title: "Functoriality of the global reciprocity map under the norm"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. VI, Prop. (5.2), §5, p. 387 (PDF p. 399), proof p. 387-388 (PDF p. 399-400), extension to infinite abelian extensions p. 388 (PDF p. 400); idele norm: Ch. VI, Prop. (2.2), p. 370 (PDF p. 382); identification with ( , L|K): Cor. (5.7), p. 393 (PDF p. 405)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Fix an algebraic closure $`\overline{\mathbb Q}`$ of $`\mathbb Q`$, and let $`K\subseteq L\subseteq\overline{\mathbb Q}`$ be number fields with $`L/K`$ finite. For a number field $`M\subseteq\overline{\mathbb Q}`$ let $`I_M`$ be its idele group, $`M^{\mathrm{ab}}\subseteq\overline{\mathbb Q}`$ its maximal abelian extension, and
```math
(\,\cdot\,,M^{\mathrm{ab}}/M)\colon I_M\longrightarrow\mathrm{Gal}(M^{\mathrm{ab}}/M)
```
the global norm residue symbol, the product of the local norm residue symbols. Let $`\mathrm{N}_{L/K}\colon I_L\to I_K`$ be the idelic norm, given at a place $`v`$ of $`K`$ by
```math
\bigl(\mathrm{N}_{L/K}\alpha\bigr)_v=\prod_{w\mid v}\mathrm{N}_{L_w/K_v}(\alpha_w),
```
the product over the places $`w`$ of $`L`$ above $`v`$ of the local field norms. Then $`K^{\mathrm{ab}}\subseteq L^{\mathrm{ab}}`$, and for every $`\alpha\in I_L`$
```math
\bigl(\mathrm{N}_{L/K}\alpha,\,K^{\mathrm{ab}}/K\bigr)=\bigl(\alpha,\,L^{\mathrm{ab}}/L\bigr)\big|_{K^{\mathrm{ab}}}.
```
