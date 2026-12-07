---
type: definition
title: "An integral finite adele and its conjugate on a disjoint union"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "selfOrConj"
  module: "New.Seesaw.AdmissibleEvaluation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleEvaluation.lean"
  lines: "20-20"
  statement_hash: "2d8f080d3a77"
  proof_hash: "51574f4cda96"
---

## Statement

Let $`E`$ be a CM number field and let $`\iota`$ and $`\kappa`$ be arbitrary sets. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Thus an adele belongs to $`\widehat{\mathcal O}_E`$ exactly when its component in each completion $`E_w`$ lies in the local ring of integers $`\mathcal O_{E_w}`$. For $`\beta\in\widehat{\mathcal O}_E`$, let $`b\in\mathbb A_{E,f}`$ be its underlying adele, and let $`\overline b`$ be its image under the involution on finite adeles induced by CM conjugation on $`E`$. We write $`\beta\sqcup\bar\beta\colon\iota\sqcup\kappa\to\mathbb A_{E,f}`$ for the function
```math
(\beta\sqcup\bar\beta)(j)=
\begin{cases}
b & \text{if }j=i\text{ for }i\in\iota,\\
\overline b & \text{if }j=k\text{ for }k\in\kappa,
\end{cases}
```
where $`\iota`$ and $`\kappa`$ are viewed as the two summands of $`\iota\sqcup\kappa`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleEvaluation.lean#L20-L20)

```lean
/-- For an integral finite adele β, the function on ι ⊕ κ equal to β on ι and to its conjugate
β̄ on κ. -/
noncomputable def selfOrConj {ι κ} (β : Ô E) (j : ι ⊕ κ) := ite j.isLeft β.1 (star β)
```
