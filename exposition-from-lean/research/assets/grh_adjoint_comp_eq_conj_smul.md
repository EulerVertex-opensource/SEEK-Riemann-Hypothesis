---
type: lemma
title: "Adjoint of a scalar-multiple composition"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.adjoint_comp_eq_conj_smul"
  module: "New.Rows.LiftVolumeHeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LiftVolumeHeight.lean"
  lines: "31-32"
  statement_hash: "d8127ee03b8c"
  proof_hash: "095437b4329e"
---

## Statement

Let $`T,U,V`$ be finite-dimensional complex inner product spaces. For all complex-linear maps $`g:T\to V`$, $`u:U\to V`$, and $`A:T\to U`$, and all $`\gamma\in\mathbb C`$, if
```math
u^*\circ g=\gamma A,
```
then
```math
g^*\circ u=\overline\gamma A^*.
```
Here $`B^*`$ denotes the adjoint of a linear map $`B`$, and scalar multiplication of maps is pointwise.

## Proof

Use the complex inner product convention that the first argument is conjugate-linear and the second is linear. The adjoint satisfies $`\langle Bx,y\rangle=\langle x,B^*y\rangle`$; conjugate symmetry also gives $`\langle B^*y,x\rangle=\langle y,Bx\rangle`$.

For arbitrary $`x\in U`$ and $`y\in T`$, the hypothesis therefore gives
```math
\begin{aligned}
\langle g^*u x,y\rangle
&=\langle u x,g y\rangle\\
&=\langle x,u^*g y\rangle\\
&=\langle x,\gamma A y\rangle\\
&=\gamma\langle x,A y\rangle\\
&=\gamma\langle A^*x,y\rangle\\
&=\langle\overline\gamma A^*x,y\rangle.
\end{aligned}
```
Thus $`g^*u x-\overline\gamma A^*x`$ has zero inner product with every $`y\in T`$. Taking $`y`$ equal to this difference and using positive definiteness shows that the difference is zero. Since $`x`$ was arbitrary, the two linear maps are equal. This also covers $`\gamma=0`$ and zero-dimensional spaces.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LiftVolumeHeight.lean#L31-L32)

```lean
lemma adjoint_comp_eq_conj_smul (h : u.adjoint ∘ₗ gl = γ • A) :
  gl.adjoint ∘ₗ u = conj γ • A.adjoint := by simpa [map_smulₛₗ] using congr(adjoint $h)
```
