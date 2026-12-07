---
type: lemma
title: "Integrality of a unitary matrix difference after row and column scaling"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_congruence_gl, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.isIntMatrix_scaleAt_sub_one"
  module: "New.Filling.LatticeChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LatticeChart.lean"
  lines: "49-55"
  statement_hash: "a0395d6cfb99"
  proof_hash: "47f6319b53ee"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`A=\mathbb A_{E,f}`$ for its finite adele ring and $`O=\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Write $`\bar a`$ for adelic conjugation and $`\bar w`$ for the conjugate of a finite place $`w`$. Let $`v_w`$ be the multiplicative valuation on the completion $`E_w`$, so local integrality means valuation at most $`1`$.

Let $`\kappa`$ be a finite index type, let $`p\in A^\times`$, and let $`o\in\kappa`$. Assume that for every finite place $`w`$ of $`E`$, either $`v_w(p_w)=1`$ or $`v_{\bar w}(p_{\bar w})=1`$. Then for every $`k\in\mathrm{GL}_\kappa(A)`$ with $`k^*k=I`$, where $`k^*`$ is the conjugate transpose, assume that $`k`$ and $`k^{-1}`$ have entries in $`O`$ and that $`(k-I)_{oj}\in pO`$ for every $`j\in\kappa`$. Under these hypotheses, every entry of

```math
\mathrm{diag}_o(p^{-1})(k-I)\mathrm{diag}_o(\overline{p^{-1}})
```

lies in $`O`$. Here $`\mathrm{diag}_o(a)`$ is the diagonal matrix with entry $`a`$ at $`o`$ and entry $`1`$ at every other index, and $`pO=\{pa:a\in O\}`$ is the $`O`$-submodule of $`A`$ spanned by $`p`$.

## Proof

Set $`B=k-I`$ and $`q=p^{-1}`$. Every entry of $`B`$ lies in $`O`$, since the entries of $`k`$ and $`I`$ lie in the subring $`O`$. The row congruence gives $`qB_{oj}\in O`$ for every $`j`$, by membership in the span of a unit.

The [row congruence subgroup](../definitions/grh_congruence_gl.md) is closed under inversion. Thus the same row congruence holds for $`k^{-1}`$, and $`q(k^{-1}-I)_{oi}\in O`$ for every $`i`$. Since the inverse of a unitary matrix is its conjugate transpose, $`k^{-1}=k^*`$, so $`(k^{-1}-I)_{oi}=\overline{B_{io}}`$. Conjugation preserves $`O`$ and preserves multiplication in the commutative ring $`A`$. Conjugating $`q\overline{B_{io}}\in O`$ therefore gives $`\bar q B_{io}\in O`$ for every $`i`$.

Left multiplication by $`\mathrm{diag}_o(q)`$ scales row $`o`$ by $`q`$, and right multiplication by $`\mathrm{diag}_o(\bar q)`$ scales column $`o`$ by $`\bar q`$. Entries outside both the row and the column are unchanged and lie in $`O`$. Entries in row $`o`$ away from column $`o`$ lie in $`O`$ by the row congruence. Entries in column $`o`$ away from row $`o`$ lie in $`O`$ by the conjugated congruence. The entry at $`(o,o)`$ is $`q B_{oo}\bar q`$.

Fix a finite place $`w`$. By the components of the inverse of a finite idele, $`p_w`$ is nonzero and $`q_w=(p_w)^{-1}`$. The adelic involution is the map on finite adeles induced by complex conjugation, so $`(\bar q)_w`$ is the image of $`q_{\bar w}`$ under the local conjugation map $`E_{\bar w}\to E_w`$. This map preserves valuations. Hence $`v_w((\bar q)_w)=v_{\bar w}(q_{\bar w})`$.

If $`v_w(p_w)=1`$, then $`v_w(q_w)=1`$. The adele $`B_{oo}\bar q`$ lies in $`O`$ by the column congruence and commutativity, so its $`w`$-component has valuation at most $`1`$ by the valuative description of $`O`$. Multiplying that component by $`q_w`$ leaves the valuation unchanged. If $`v_{\bar w}(p_{\bar w})=1`$, then $`v_{\bar w}(q_{\bar w})=1`$, and thus $`v_w((\bar q)_w)=1`$. Now $`qB_{oo}\in O`$ by the row congruence, so multiplying its $`w`$-component by $`(\bar q)_w`$ again gives valuation at most $`1`$. The hypothesis ensures at least one case at each $`w`$, including when $`w=\bar w`$. Thus the valuative description of $`O`$ gives $`qB_{oo}\bar q\in O`$, completing the entrywise proof.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LatticeChart.lean#L49-L55)

```lean
/-- Let the finite idele p be a unit at w or w̄ for each w, and k integral unitary with row o
congruent to that of 1 modulo pÔ. Then k − 1, with row o divided by p and column o by p̄, is
integral. -/
lemma isIntMatrix_scaleAt_sub_one {κ} [Fintype κ] (p : (𝔸f E)ˣ) o (hp : ∀ w, Valued.v (p.1 w) = 1 ∨
  Valued.v (p.1 (star w)) = 1) {k : Gf E κ} (h : k.1 ∈ congruenceGL (Ô E ∙ ↑p) fun () ↦ o) :
  IsIntMatrix (Ô E) (scaleAt p⁻¹.1 o * ((k.1.1 - 1) * scaleAt (star p⁻¹.1) o)) := by
  rcases h.2, star_mem_Ô ∘' mem_span_unit_iff.1 ∘'
    (U.inv_val_eq_conjTranspose k ▸ (inv_mem h).2 ()), h.1.isIntMatrix.sub .one
  simp_all [star_mul, ← Matrix.conjTranspose_apply, mem_Ô, ↓mem_span_unit_iff]; intros
  cases hp ‹_› <;> simp_all [v_inv]
```
