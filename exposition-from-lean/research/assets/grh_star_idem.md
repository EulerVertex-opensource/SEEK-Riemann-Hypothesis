---
type: lemma
title: "Conjugation sends the idempotent of a set of finite places to the idempotent of the conjugate set"
status: draft
source:
  kind: note
  location: "Appendix A, item A.99 of the paper"
depends_on: [grh_idem_mul_self_2, grh_reduce_at_eq_zero]
uses_definitions: [grh_idem_2]
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "star_idem"
  module: "Lib.Adelic.Adeles.AdeleIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleIdempotent.lean"
  lines: "74-74"
---

## Statement

Let $`E`$ be a number field that is a CM field. Let $`\mathbb{A}_{E,f}=\mathbb A_f(\mathcal{O}_E,E)`$ be the finite adele ring. Let $`c`$ be the complex conjugation of $`E`$. Let $`\Sigma_f(E)=\mathrm{Spec}^{(1)}(\mathcal{O}_E)`$, with the conjugation $`w\mapsto w^\star`$ of finite places: $`w^\star`$ is the place of the prime ideal $`c^{-1}(\mathfrak p_w)`$. The ring $`\mathbb{A}_{E,f}`$ carries the involution $`x\mapsto x^\star`$ induced by $`c`$, given by $`(x^\star)_w=c_{w^\star,w}(x_{w^\star})`$, where $`c_{w^\star,w}:E_{w^\star}\to E_w`$ is the map of completions induced by $`c`$. For $`S\subseteq \Sigma_f(E)`$ let $`e_S\in\mathbb{A}_{E,f}`$ be the idempotent attached to $`S`$ (see the [definition of an idempotent finite adele attached to a set of places](../definitions/grh_idem_2.md)). This is the finite adele with $`(e_S)_w=1`$ if $`w\in S`$ and $`(e_S)_w=0`$ if $`w\notin S`$. Then for every $`S\subseteq\Sigma_f(E)`$,

```math
(e_S)^\star \;=\; e_{\,\star^{-1}(S)},\qquad \star^{-1}(S)=\{\,w\in\Sigma_f(E) : w^\star\in S\,\}.
```

The equality holds in $`\mathbb{A}_{E,f}`$. The quantifier order is: $`E`$ and the structures just described are fixed first, then $`S`$ is arbitrary.

## Proof

Fix $`S`$ and a finite place $`w`$. Since $`c`$ fixes $`\mathbb Z`$, it sends each root of a monic polynomial over $`\mathbb Z`$ to a root of the same polynomial. Thus $`c`$ preserves $`\mathcal O_E`$, and since it is an involution, it maps $`\mathcal O_E`$ onto itself. The relation $`\mathfrak p_{w^\star}=c^{-1}(\mathfrak p_w)`$ gives $`c(\mathfrak p_{w^\star})=\mathfrak p_w`$. A ring automorphism preserves products of ideals, so for every integer $`n\ge 0`$,

```math
c(\mathfrak p_{w^\star}^{\,n})=\mathfrak p_w^{\,n}.
```

For nonzero $`a\in\mathcal O_E`$, the normalized additive valuation $`v_w(a)`$ is the exponent of $`\mathfrak p_w`$ in $`(a)`$, equivalently the largest $`n`$ for which $`a\in\mathfrak p_w^{\,n}`$. The equality of ideal powers gives $`v_w(c(a))=v_{w^\star}(a)`$. Every $`x\in E^\times`$ is a fraction of two nonzero elements of $`\mathcal O_E`$, so subtracting their valuations gives $`v_w(c(x))=v_{w^\star}(x)`$.

Conjugation induces an isomorphism $`\mathcal O_E/\mathfrak p_{w^\star}\to\mathcal O_E/\mathfrak p_w`$, so the residue-field cardinalities satisfy $`q_{w^\star}=q_w`$. With the normalization $`|x|_w=q_w^{-v_w(x)}`$ on $`E^\times`$, it follows that $`|c(x)|_w=|x|_{w^\star}`$. The equality also holds at $`x=0`$. Applying it to differences shows that $`c`$ is an isometry from the $`w^\star`$-adic metric to the $`w`$-adic metric. Thus it extends to $`c_{w^\star,w}\colon E_{w^\star}\to E_w`$ by applying $`c`$ termwise to Cauchy sequences. This extension preserves addition and multiplication because both operations are defined termwise on the sequences. The constant sequences show that it sends $`0`$ to $`0`$ and $`1`$ to $`1`$.

By the coordinate formula for the involution,

```math
\bigl((e_S)^\star\bigr)_w
=c_{w^\star,w}\bigl((e_S)_{w^\star}\bigr)
=\begin{cases}
1,& w^\star\in S,\\
0,& w^\star\notin S.
\end{cases}
```

Since $`w\in\star^{-1}(S)`$ exactly when $`w^\star\in S`$, this is $`(e_{\star^{-1}(S)})_w`$. The place $`w`$ was arbitrary, and elements of the restricted product are determined by their components. Therefore $`(e_S)^\star=e_{\star^{-1}(S)}`$. $`\qquad\blacksquare`$

This argument is a human reconstruction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleIdempotent.lean#L74-L74)

```lean
lemma star_idem S : star (idem S : 𝔸f E) = idem (star ⁻¹' S) := by aesop
```
