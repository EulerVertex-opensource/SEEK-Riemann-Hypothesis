---
type: lemma
title: "Matrix formula for the adelic coordinate flip"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_flip_coords, grh_mat_to_vec, grh_flip_idele, grh_std_form_2, grh_vec_to_mat, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "flipCoords_apply"
  module: "Lib.Weil.DualPair.Flip"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Flip.lean"
  lines: "39-40"
  statement_hash: "03713edb5a7e"
  proof_hash: "3e573fb18442"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and let $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the finite idele in these data. Write $`\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$ and let $`\widehat{\mathcal O}_E`$ be the subring of finite adeles integral at every finite place. Let $`n`$ and $`a`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$ and $`t,t'\colon a\to\mathbb Z^\times`$ be sign functions, and let $`c\in\widehat{\mathcal O}_E^\times`$. Assume $`\bar c c=-1`$ in $`\mathbb A_{E,f}`$ and $`t'=-t`$ pointwise. Write $`\phi`$ for the adelic component of the [adelic coordinate flip](../definitions/grh_flip_coords.md) $`\mathfrak F_{c,s,t}`$ constructed from these hypotheses, with domain $`(a\times n\to\mathbb A_E)`$ and codomain $`(n\times a\to\mathbb A_E)`$. For a sign function $`r`$, let $`J_{r,\mathbb A}`$ be the [standard form](../definitions/grh_std_form_2.md), the diagonal adelic matrix with diagonal $`r`$ at each infinite place and the identity matrix at the finite places. Let $`u=\mathfrak f_{c,1}`$ be the [flip idele](../definitions/grh_flip_idele.md), with component $`1`$ at each infinite place and finite component $`c\alpha\bar\alpha^{-1}`$.

For every $`x\colon a\times n\to\mathbb A_E`$, put $`X_{ij}=x(i,j)`$ and let $`X^*`$ denote its conjugate transpose for the adelic involution. Then, as a function on $`n\times a`$,
```math
\phi(x)=\mathrm{vec}\!\left(u\cdot(J_{s,\mathbb A} X^*J_{t,\mathbb A})\right).
```
Here the scalar acts entrywise and $`\mathrm{vec}`$ [reads a matrix as a function](../definitions/grh_mat_to_vec.md) of its row and column indices.

## Proof

By definition $`\phi(x)(j,i)=\mathfrak f_{c,s(j)t(i)}\,\overline{x(i,j)}`$, where the flip idele $`\mathfrak f_{c,q}`$ has component $`q`$ at every infinite place and finite component $`c\alpha\bar\alpha^{-1}`$. Since $`J_{s,\mathbb A}`$ and $`J_{t,\mathbb A}`$ are diagonal, the $`(j,i)`$ entry of $`u\cdot(J_{s,\mathbb A}X^*J_{t,\mathbb A})`$ is $`u\,(J_{s,\mathbb A})_{jj}(J_{t,\mathbb A})_{ii}\,\overline{x(i,j)}`$, and the scalar $`u\,(J_{s,\mathbb A})_{jj}(J_{t,\mathbb A})_{ii}`$ has component $`s(j)t(i)`$ at every infinite place and $`c\alpha\bar\alpha^{-1}`$ at the finite places, so it is $`\mathfrak f_{c,s(j)t(i)}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Flip.lean#L39-L40)

```lean
/-- Let c be a unit of Ô with c̄c = −1 and t' = −t. The change of coordinates `flipCoords` sends
an adelic matrix x to u·ε_s x* ε_t, with ε_s, ε_t the standard forms and u the idele (1,
cα/ᾱ), 1 at infinity. -/
lemma flipCoords_apply x : (flipCoords (s := s) hc ht).φ x = matToVec ((flipIdele c 1).1 • (stdForm
  E s * (vecToMat x)ᴴ * stdForm E t)) := by simp [flipCoords, stdForm, matToVec, vecToMat, field]
```
