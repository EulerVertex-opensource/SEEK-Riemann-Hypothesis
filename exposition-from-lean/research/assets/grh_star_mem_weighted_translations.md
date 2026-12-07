---
type: lemma
title: "Weighted translations under conjugation, reindexing, and integral scaling"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weighted_translations]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "star_mem_weightedTranslations"
  module: "New.Seesaw.AdmissibleEvaluation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleEvaluation.lean"
  lines: "28-30"
  statement_hash: "e9a92e53a48e"
  proof_hash: "629dce94af0e"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$ and ring of finite adeles $`\mathbb A_{E,f}`$. Write $`\bar z`$ for the involution on finite adeles induced by complex conjugation. For a finite place $`w`$, write $`\mathfrak p_w`$ for its prime ideal, $`z_w`$ for the component of an adele $`z`$ at $`w`$, and $`v_w`$ for the multiplicative valuation on $`E_w`$. Fix $`q\in\mathbb N`$, including the possibility $`q=0`$. For a family $`a\colon J\to\mathbb A_{E,f}`$, let $`\mathcal T_q(a)`$ be the additive subgroup of [weighted translations](../definitions/grh_weighted_translations.md), the families $`b\colon J\to\mathbb A_{E,f}`$ satisfying
```math
v_w\bigl((a(j)b(j))_w\bigr)\le 1
\quad\text{for every }j\in J\text{ and every finite place }w\text{ with }q\notin\mathfrak p_w,
```
where $`q`$ is viewed in $`\mathcal O_E`$. Let $`\iota`$ and $`X`$ be arbitrary sets. Suppose $`c\in\mathbb A_{E,f}`$ is integral at every finite place. Let $`d,x\colon\iota\to\mathbb A_{E,f}`$ satisfy $`x\in \mathcal T_q(d)`$. Then for every map $`f\colon X\to\iota`$,
```math
\bigl(i\mapsto c\,\overline{x(f(i))}\bigr)\in \mathcal T_q\bigl(i\mapsto\overline{d(f(i))}\bigr).
```

## Proof

Write $`\bar w`$ for the conjugate of a finite place $`w`$. This is the pullback of $`w`$ under complex conjugation and is an involution on finite places. By membership in a conjugate finite-place ideal, an element of $`\mathcal O_E`$ belongs to $`\mathfrak p_{\bar w}`$ exactly when its conjugate belongs to $`\mathfrak p_w`$. The image of $`q`$ in $`\mathcal O_E`$ is fixed by conjugation. Thus $`q\notin\mathfrak p_w`$ implies $`q\notin\mathfrak p_{\bar w}`$.

For any finite adele $`z`$, its conjugate has component at $`w`$ obtained by applying the local conjugation map $`E_{\bar w}\to E_w`$ to $`z_{\bar w}`$. Indeed, the adelic involution is the map on finite adeles induced by complex conjugation. At a target place $`w`$, this map reads the component at the pullback place $`\bar w`$ and applies the induced map on completions for conjugation. Since $`\overline{\bar w}=w`$, this local map is the complex conjugation between completions $`E_{\bar w}\to E_w`$. Since conjugation preserves the valuation, we have
```math
v_w\bigl((\bar z)_w\bigr)=v_{\bar w}(z_{\bar w}).
```

Now fix a map $`f\colon X\to\iota`$, an index $`i\in X`$, and a finite place $`w`$ with $`q\notin\mathfrak p_w`$. Set $`j=f(i)`$. Applying $`x\in \mathcal T_q(d)`$ at $`j`$ and $`\bar w`$ gives $`v_{\bar w}((d(j)x(j))_{\bar w})\le 1`$. By the valuation criterion for integrality, the integrality of $`c`$ gives $`v_w(c_w)\le 1`$. The finite adele ring is commutative, conjugation preserves products, and evaluation at $`w`$ is a ring homomorphism. By multiplicativity of $`v_w`$ and the identity above,
```math
\begin{aligned}
v_w\bigl((\overline{d(j)}\,c\,\overline{x(j)})_w\bigr)
&=v_w(c_w)\,v_w\bigl((\overline{d(j)x(j)})_w\bigr)\\
&=v_w(c_w)\,v_{\bar w}\bigl((d(j)x(j))_{\bar w}\bigr)\\
&\le 1.
\end{aligned}
```
The last step holds because both valuation values are at most $`1`$. This verifies the defining condition for the requested membership. If $`q=0`$, every $`\mathfrak p_w`$ contains $`q`$, so the condition is vacuous. It is also vacuous if $`X`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleEvaluation.lean#L28-L30)

```lean
lemma star_mem_weightedTranslations {ι X c} (h : c ∈ Ô E) {d x} (hx : x ∈ weightedTranslations q d)
  (f : X → ι) : (fun i ↦ c * star (x (f i))) ∈ weightedTranslations q (star <| d <|
  f ·) := by simp_all [mul_left_comm, mul_le_one', mem_Ô]
```
