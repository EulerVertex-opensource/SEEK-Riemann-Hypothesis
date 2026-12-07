---
type: lemma
title: "Reduction at a finite place of the idempotent finite adele of a set of places"
status: draft
source:
  kind: note
  location: "Appendix A, item A.109 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "reduceAt_idem"
  module: "Lib.Adelic.Adeles.AdeleIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleIdempotent.lean"
  lines: "39-40"
---

## Statement

Let $`E`$ be a number field, let $`\mathbb A_f^E`$ denote its ring of finite adeles (restricted product of the completions $`E_v`$ at finite places $`v`$ with respect to the local integer rings $`\mathcal O_v`$), and let $`\widehat{\mathcal O}_E=\{x\in\mathbb A_f^E : x_v\in\mathcal O_v\ \forall v\}`$ be the subring of integral finite adeles. Let $`S`$ be any set of finite places of $`E`$, and let $`e_S\in\widehat{\mathcal O}_E`$ be the idempotent finite adele with $`(e_S)_v=1`$ for $`v\in S`$ and $`(e_S)_v=0`$ for $`v\notin S`$. For a finite place $`w`$, let $`\mathrm{red}_w:\widehat{\mathcal O}_E\to k_w`$ be the ring homomorphism $`x\mapsto x_w \bmod \mathfrak m_w`$, where $`k_w`$ is the residue field of $`\mathcal O_w`$. Then for all $`S`$ and all $`w`$:

```math
\mathrm{red}_w(e_S)=\begin{cases}1 & \text{if } w\in S,\\ 0 & \text{if } w\notin S,\end{cases}
```

with $`1,0`$ the identity and zero of the field $`k_w`$.

## Proof

Setup. By definition, $`\mathrm{red}_w`$ is the composite $`\widehat{\mathcal O}_E \to \mathcal O_w \to k_w`$. The first map is $`x\mapsto x_w`$, which is the evaluation ring homomorphism at $`w`$ on $`\mathbb A_f^E`$ restricted to $`\widehat{\mathcal O}_E`$. It lands in $`\mathcal O_w`$ because $`x\in\widehat{\mathcal O}_E`$ means $`|x_v|_v\le 1`$ for every $`v`$. The second map is the residue map of the local ring $`\mathcal O_w`$. The element $`e_S`$ lies in $`\widehat{\mathcal O}_E`$ because its components are $`0`$ or $`1`$, and both have valuation at most $`1`$. The value of the expression depends only on the adele.

The element of $`\mathcal O_w`$ attached to $`e_S`$ is the pair $`\langle (e_S)_w, h\rangle`$, where $`h`$ is the proof that $`(e_S)_w`$ lies in $`\mathcal O_w`$. By definition of $`e_S`$, $`(e_S)_w = 1`$ if $`w\in S`$ and $`(e_S)_w=0`$ otherwise.

Case $`w\in S`$. Then $`(e_S)_w=1`$ in $`E_w`$. Two elements of the subring $`\mathcal O_w\subseteq E_w`$ are equal when their underlying elements of $`E_w`$ are equal, so $`\langle (e_S)_w,h\rangle = 1_{\mathcal O_w}`$. Since the residue map is a ring homomorphism, $`\mathrm{red}_w(e_S)=\mathrm{res}(1)=1`$.

Case $`w\notin S`$. Then $`(e_S)_w=0`$, so $`\langle (e_S)_w,h\rangle=0_{\mathcal O_w}`$. Hence $`\mathrm{red}_w(e_S)=\mathrm{res}(0)=0`$.

Splitting on $`w\in S`$ and applying congruence reduces each case to equality of the underlying elements of $`E_w`$. That equality follows from the definition of the idempotent, $`e_S(w)=\mathrm{ite}(w\in S,1,0)`$, together with the case hypothesis. The local-ring structure of $`\mathcal O_w`$ is needed only to define $`k_w`$ and the residue map. The argument uses only that the residue map is a ring homomorphism. $`\qquad\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleIdempotent.lean#L39-L40)

```lean
@[simp] lemma reduceAt_idem : reduceAt w ⟨_, idem_mem_Ô S⟩ = ite (w ∈ S) 1 0 := by
  split <;> congrm ⟦⟨$(by simpa), _⟩⟧
```
