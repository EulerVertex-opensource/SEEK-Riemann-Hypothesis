---
type: lemma
title: "Integrality of the product of a finite adele with the idempotent of a set of places"
status: draft
source:
  kind: note
  location: "Appendix A, item A.103 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "idem_mul_mem_Ô"
  module: "Lib.Adelic.Adeles.AdeleIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleIdempotent.lean"
  lines: "55-55"
---

## Statement

Let $`E`$ be a number field and let $`\mathbb A_f(E)`$ (the finite adele ring $`=`$ the restricted product of the finite completions with respect to their valuation rings) be its ring of finite adeles. For a finite place $`w`$ write $`E_w`$ for the completion, $`v=v_w`$ for its valuation, and $`\mathcal O_w=\{y\in E_w: v(y)\le 1\}`$. Let $`\widehat O_E\subseteq \mathbb A_f(E)`$ be the subring of finite adeles integral at every finite place. For a set $`S`$ of finite places, $`\mathrm{idem}(S)\in\mathbb A_f(E)`$ is the adele with component $`1`$ at each $`w\in S`$ and $`0`$ at each $`w\notin S`$. Then for every $`S\subseteq \Sigma_f(E)`$ and every $`x\in\mathbb A_f(E)`$,

```math
\mathrm{idem}(S)\cdot x\in \widehat O_E\iff \forall w\in S,\; v(x_w)\le 1 .
```

## Proof

**Conventions.** Ring operations on $`\mathbb A_f(E)`$ are componentwise, so $`(a\cdot b)_w=a_w b_w`$. The set $`\widehat O_E`$ is $`\{z\in\mathbb A_f(E): v(z_w)\le 1 \text{ for all finite } w\}`$. By definition $`\mathrm{idem}(S)_w=1`$ if $`w\in S`$ and $`0`$ otherwise. Here $`(1)_w=1`$ and $`0_w=0`$ lie in $`\mathcal O_w`$ for every $`w`$, so this is a valid restricted-product element.

**Step 1 (unfold membership).** By the definition of $`\widehat O_E`$,

```math
\mathrm{idem}(S)\cdot x\in\widehat O_E\iff \forall w,\; v\big(\mathrm{idem}(S)_w\,x_w\big)\le 1 .
```

**Step 2 (componentwise computation).** Fix a finite place $`w`$.

- If $`w\in S`$, then $`\mathrm{idem}(S)_w\,x_w=1\cdot x_w=x_w`$, so the condition at $`w`$ reads $`v(x_w)\le 1`$.
- If $`w\notin S`$, then $`\mathrm{idem}(S)_w\,x_w=0\cdot x_w=0`$. Since $`v(0)=0\le 1`$, the condition at $`w`$ holds automatically.

**Step 3 (conclude).** ($`\Rightarrow`$) Suppose $`\mathrm{idem}(S)x\in\widehat O_E`$ and let $`w\in S`$. By Step 1 the condition holds at $`w`$, and by Step 2 it reads $`v(x_w)\le1`$.

($`\Leftarrow`$) Suppose $`v(x_w)\le 1`$ for all $`w\in S`$, and let $`w`$ be any finite place. If $`w\in S`$, the condition at $`w`$ is the hypothesis. If $`w\notin S`$, it holds trivially by Step 2. By Step 1, $`\mathrm{idem}(S)x\in\widehat O_E`$. $`\qquad\blacksquare`$

The proof unfolds $`\widehat O_E`$ to the pointwise condition, splits the conditional defining the idempotent component into the cases $`w\in S`$ and $`w\notin S`$, discharges the $`0`$ case, and closes the remaining definitional match between $`v(x_w)\le 1`$ and membership in the valuation ring by definition. No non-routine step is involved.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleIdempotent.lean#L55-L55)

```lean
lemma idem_mul_mem_Ô : idem S * x ∈ Ô E ↔ ∀ w ∈ S, v (x w) ≤ 1 := by simp [Ô, ite_mem]; rfl
```
