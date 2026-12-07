---
type: lemma
title: "Determinant identity for a compressed Gram operator"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_compressed_gram_op]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.det_compressedGramOp"
  module: "New.Rows.LiftVolumeHeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LiftVolumeHeight.lean"
  lines: "35-37"
  statement_hash: "22d992ffec72"
  proof_hash: "3e73b16e279c"
---

## Statement

Let $`T,U,V`$ be finite-dimensional complex inner product spaces, let $`g:T\to V`$ and $`u:U\to V`$ be complex-linear maps, and let $`k\in\mathbb C`$. Set $`L=\mathrm{range}(u)`$ and $`r=\dim_{\mathbb C}L`$, equip $`L`$ with its inherited inner product, and let $`P_L:V\to L`$ be the orthogonal projection. Define the [scaled compressed Gram operator](../definitions/grh_compressed_gram_op.md)
```math
C=k(P_L\circ g)\circ(g^*|_L):L\to L.
```
Then
```math
\mathrm{norm\,det}(u)^2\det_{\mathbb C}(C)
=k^r\mathrm{norm\,det}(g^*\circ u)^2.
```
The norm determinant of a linear map $`f:E\to F`$ between finite-dimensional complex inner product spaces is the nonnegative real number $`\mathrm{norm\,det}(f)`$ determined by $`\mathrm{norm\,det}(f)^2=\det_{\mathbb C}(f^*\circ f)`$. Squared norm determinants are viewed as complex numbers. No injectivity or nonzero-scalar hypothesis is imposed. Determinants in dimension zero and zeroth powers, including $`0^0`$, are $`1`$.

## Proof

Put $`B=g^*|_L:L\to T`$. We first show that $`B^*=P_L\circ g`$. For $`x\in T`$ and $`y\in L`$, the defining property of orthogonal projection and the adjoint identity give
```math
\langle P_Lgx,y\rangle_L
=\langle gx,y\rangle_V
=\langle x,g^*y\rangle_T
=\langle x,By\rangle_T.
```
Thus the defining property of the adjoint identifies $`P_L\circ g`$ with $`B^*`$. Consequently $`C=k(B^*\circ B)`$. Taking determinants on the $`r`$-dimensional space $`L`$ and using the identity for the squared norm determinant yields
```math
\det_{\mathbb C}(C)
=k^r\det_{\mathbb C}(B^*\circ B)
=k^r\mathrm{norm\,det}(B)^2.
```
We next prove the squared composition identity
```math
\mathrm{norm\,det}(g^*\circ u)^2
=\mathrm{norm\,det}(B)^2\mathrm{norm\,det}(u)^2
```
in $`\mathbb C`$, i.e., $`\det_{\mathbb C}\bigl((g^*\circ u)^*\circ(g^*\circ u)\bigr)=\det_{\mathbb C}(B^*\circ B)\det_{\mathbb C}(u^*\circ u)`$.

If $`u`$ is not injective, choose a nonzero vector $`x\in U`$ with $`u(x)=0`$. Then $`(u^*\circ u)(x)=0`$ and $`((g^*\circ u)^*\circ(g^*\circ u))(x)=0`$, so neither $`u^*\circ u`$ nor $`(g^*\circ u)^*\circ(g^*\circ u)`$ is invertible as an endomorphism of $`U`$. Hence $`\mathrm{norm\,det}(u)^2=\det_{\mathbb C}(u^*\circ u)=0`$ and $`\mathrm{norm\,det}(g^*\circ u)^2=\det_{\mathbb C}\bigl((g^*\circ u)^*\circ(g^*\circ u)\bigr)=0`$, so both sides of the squared composition identity vanish.

Otherwise $`u`$ is injective. Let $`u_0:U\to L`$ be the corestriction of $`u`$ to its range $`L=\mathrm{range}(u)`$; since $`u`$ is injective and $`u_0`$ is surjective, $`u_0`$ is a complex-linear isomorphism, and $`\dim_{\mathbb C}U=\dim_{\mathbb C}L=r`$. For every $`x\in U`$ we have $`u_0(x)=u(x)\in L`$, so $`B\circ u_0=g^*\circ u`$. Moreover, because $`L`$ carries the inner product inherited from $`V`$, for all $`x,y\in U`$ we have
```math
\langle x,(u_0^*\circ u_0)y\rangle_U
=\langle u_0x,u_0y\rangle_L
=\langle ux,uy\rangle_V
=\langle x,(u^*\circ u)y\rangle_U,
```
and nondegeneracy of the inner product on $`U`$ gives $`u_0^*\circ u_0=u^*\circ u`$. Using $`(B\circ u_0)^*=u_0^*\circ B^*`$, we obtain the endomorphism factorization on $`U`$:
```math
(g^*\circ u)^*\circ(g^*\circ u)
=(B\circ u_0)^*\circ(B\circ u_0)
=u_0^*\circ(B^*\circ B)\circ u_0
=(u_0^*\circ u_0)\circ\bigl(u_0^{-1}\circ(B^*\circ B)\circ u_0\bigr).
```
Taking $`\det_{\mathbb C}`$ on $`\mathrm{End}_{\mathbb C}(U)`$, multiplicativity of the determinant and invariance of the determinant under conjugation by the linear isomorphism $`u_0:U\to L`$ yield
```math
\det_{\mathbb C}\bigl((g^*\circ u)^*\circ(g^*\circ u)\bigr)
=\det_{\mathbb C}(u_0^*\circ u_0)\det_{\mathbb C}\bigl(u_0^{-1}\circ(B^*\circ B)\circ u_0\bigr)
=\det_{\mathbb C}(u^*\circ u)\det_{\mathbb C}(B^*\circ B),
```
which by the defining relation for the squared norm determinant is $`\mathrm{norm\,det}(g^*\circ u)^2=\mathrm{norm\,det}(B)^2\mathrm{norm\,det}(u)^2`$. (When $`r=0`$, $`U=L=\{0\}`$ and every determinant here is $`1`$.)

Multiplying $`\det_{\mathbb C}(C)=k^r\mathrm{norm\,det}(B)^2`$ by $`\mathrm{norm\,det}(u)^2`$ and substituting the squared composition identity gives
```math
\mathrm{norm\,det}(u)^2\det_{\mathbb C}(C)
=k^r\mathrm{norm\,det}(B)^2\mathrm{norm\,det}(u)^2
=k^r\mathrm{norm\,det}(g^*\circ u)^2.
```
Since no division or cancellation is used, the argument also covers $`k=0`$ (including $`r=0`$ with $`0^0=1`$), noninjective maps, and zero-dimensional spaces.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LiftVolumeHeight.lean#L35-L37)

```lean
lemma det_compressedGramOp : u.normDet ^ 2 * (compressedGramOp k u.range gl).det = k ^ finrank ℂ
  u.range * (gl.adjoint ∘ₗ u).normDet ^ 2 := by rw [compressedGramOp, (eq_adjoint_iff (_ ∘ₗ gl)
  (gl.adjoint.domRestrict _)).2, normDet_comp] <;> simp [adjoint_inner_right, ← normDet_sq, field]
```
