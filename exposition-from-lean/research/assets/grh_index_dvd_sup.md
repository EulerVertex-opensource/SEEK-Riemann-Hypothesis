---
type: lemma
title: "Determinantal index bound for a finite sum of linear images"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_index_dvd]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IndexDvd.sup"
  module: "New.Core.ModuleIndex"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Core/ModuleIndex.lean"
  lines: "46-48"
  statement_hash: "b9bd393bb927"
  proof_hash: "be4c7380fd1a"
---

## Statement

Let $`O`$ be a commutative ring, let $`U`$ and $`V`$ be $`O`$-modules, let $`\iota`$ be any index type, and let $`M\subseteq V`$ and $`N'\subseteq U`$ be submodules. Fix $`z\in O`$ and a family of $`O`$-linear maps $`f_i:V\to U`$, indexed by $`i\in\iota`$.

For submodules $`A,B`$ of the same $`O`$-module, we say that [the index](../definitions/grh_index_dvd.md) of $`B`$ in $`A`$ divides $`c`$, and write $`[A:B]\mid c`$, if for every $`n\in\mathbb N`$ and every family $`(x_k)_{k\in\mathrm{Fin}(n)}`$ in $`A`$, there exists a matrix $`a\in\mathrm{Mat}_{n\times n}(O)`$ such that $`\det(a)\mid c`$ and
```math
\sum_{k\in\mathrm{Fin}(n)}a_{jk}x_k\in B
\qquad\text{for every }j\in\mathrm{Fin}(n).
```
Assume that for every $`i\in\iota`$,
```math
[M:f_i^{-1}(N')]\mid z.
```
Then for every finite subset $`s\subseteq\iota`$, putting
```math
Q_s=\mathrm{span}_O\bigl(\{f_i(x):i\in s,\ x\in M\}\cup N'\bigr),
```
we have
```math
[Q_s:N']\mid z^{|s|}.
```
Here $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$; the assertion includes $`n=0`$ and $`s=\varnothing`$, with the empty determinant and $`z^0`$ both equal to $`1`$.

## Proof

We use induction on the finite set $`s`$, adding one element at a time.

For $`s=\varnothing`$, the defining span is $`Q_s=N'`$. For any finite family in $`N'`$, the identity matrix leaves every vector in $`N'`$ and has determinant $`1`$, which divides $`z^0=1`$. Thus the assertion holds.

Suppose the assertion holds for $`s`$, and let $`i\notin s`$. Since each $`f_j(M)`$ is a submodule, the definition of the span gives
```math
Q_{s\cup\{i\}}=f_i(M)+Q_s.
```
Indeed, the right-hand side contains every generator of the left-hand side, and both summands on the right are contained in the left. Moreover, $`N'\subseteq Q_s`$.

We first prove
```math
[Q_{s\cup\{i\}}:Q_s]\mid z.
```
Fix $`n\in\mathbb N`$ and vectors $`u_k\in Q_{s\cup\{i\}}`$ for $`k\in\mathrm{Fin}(n)`$. Choose decompositions
```math
u_k=f_i(x_k)+y_k,\qquad x_k\in M,\quad y_k\in Q_s.
```
The hypothesis for $`i`$ supplies a matrix $`a`$ with $`\det(a)\mid z`$ such that $`\sum_k a_{jk}x_k\in f_i^{-1}(N')`$ for every $`j`$. By linearity,
```math
\sum_k a_{jk}u_k
=f_i\left(\sum_k a_{jk}x_k\right)+\sum_k a_{jk}y_k\in Q_s.
```
The first summand belongs to $`N'\subseteq Q_s`$, and the second belongs to $`Q_s`$ because it is a submodule. This is precisely the required intermediate assertion. It is also an instance of the behaviour of index divisibility under the linear map $`f_i`$: the image condition follows from $`Q_{s\cup\{i\}}=f_i(M)+Q_s`$, and the target condition follows from
```math
f_i\bigl(f_i^{-1}(N')\bigr)=\mathrm{range}(f_i)\cap N'\subseteq Q_s,
```
since the image of a preimage is the intersection of the range with the submodule.

Apply the induction hypothesis to the vectors $`v_j=\sum_k a_{jk}u_k\in Q_s`$. It supplies a matrix $`b`$ with $`\det(b)\mid z^{|s|}`$ and $`\sum_j b_{\ell j}v_j\in N'`$ for every $`\ell`$. Hence
```math
\sum_k(ba)_{\ell k}u_k=\sum_j b_{\ell j}v_j\in N'.
```
To check divisibility explicitly, choose $`r,t\in O`$ such that $`z=\det(a)r`$ and $`z^{|s|}=\det(b)t`$. Commutativity and multiplicativity of the determinant give
```math
z\,z^{|s|}=\det(ba)\,rt.
```
Thus $`\det(ba)\mid z\,z^{|s|}`$. This is the matrix argument underlying transitivity of index divisibility.

Finally, $`|s\cup\{i\}|=|s|+1`$ because $`i\notin s`$, and $`z^{|s|+1}=z\,z^{|s|}`$. The matrix $`ba`$ therefore proves the required assertion for $`s\cup\{i\}`$. Induction completes the proof.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Core/ModuleIndex.lean#L46-L48)

```lean
lemma IndexDvd.sup {f : ι → V →ₗ[O] U} (h : ∀ i, IndexDvd M (.comap (f i) N') z) (s : Finset ι) :
    IndexDvd (span O (.image2 (f ·) s M ∪ N')) N' (z ^ #s) := s.cons_induction (by simp) fun i _
  _ ↦ by simp [pow_succ', *]; use ((h i).map _ (by order) (by simp [map_comap_eq])).trans
```
