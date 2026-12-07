---
type: lemma
title: "Integral coordinates in the finite frame of an odd grading"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_space_2, grh_grading_2, grh_spans_lattice, grh_graded_lattice_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inv_xFin_mulVec_mem_of_spansLattice"
  module: "New.Seesaw.AdmissibleEvaluation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleEvaluation.lean"
  lines: "32-42"
  statement_hash: "c269ba983865"
  proof_hash: "18c9ce60e36c"
---

## Statement

Let $`n`$ and $`n_0`$ be finite index sets, let $`q\in\mathbb N`$, and let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`R=\mathbb A_{E,f}`$ for its finite adele ring, $`\bar r`$ for its CM involution, and $`O=\widehat{\mathcal O}_E\subset R`$ for the subring of adeles integral at every finite place. Let $`s\colon n\to\mathbb Z^\times`$, $`N\in E`$, $`a,\pi\in R^\times`$, $`u\in R^\times`$ with $`\bar u u=1`$, and $`c\in R`$. Let $`V`$ be a [Hermitian space with an adelic point](../definitions/grh_space_2.md) over $`E`$ with index set $`n`$ and signature $`s`$, and let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameter $`N`$, base index set $`S=n_0\sqcup\{*\}`$, and string length $`q`$. Write $`x_{V,f}\in\mathrm{GL}_n(R)`$ for the finite component of the adelic frame and $`e_Y\colon S\sqcup\{0,\ldots,q-1\}\to n`$ for the grading bijection. Assume that $`Y`$ [spans the graded lattice](../definitions/grh_spans_lattice.md) of $`(a,\pi,u)`$, meaning that $`x_{V,f}=Bk`$ for some $`k\in\mathrm{GL}_n(O)`$ viewed in $`\mathrm{GL}_n(R)`$, where $`B=\mathbf B_{e_Y}(a,\pi,u)`$ is the [graded lattice basis matrix](../definitions/grh_graded_lattice_basis.md).

Let $`x\colon S\to R`$, assume $`c\in O`$, and assume $`q`$ is odd. Let $`v\colon n\to R`$. Suppose $`x(j)\in O`$ for every $`j\in n_0`$, $`\bar\pi x(*)\in O`$, and the coordinates of $`v`$ are given by

```math
 v(e_Y(t))=x(t)\quad(t\in S),\qquad
 v(e_Y(b))=\begin{cases}
 u\bigl(\pi^{-1}x(*)+c\bigr),&2b+1=q,\\
 0,&2b+1\ne q
 \end{cases}
 \quad(b\in\{0,\ldots,q-1\}).
```

Here each argument of $`e_Y`$ or $`x`$ from a summand is taken via its disjoint-union inclusion. Then $`(x_{V,f}^{-1}v)_i\in O`$ for every $`i\in n`$.

## Proof

Since $`Y`$ spans the graded lattice, choose $`k`$ in the integral general linear group $`\mathrm{GL}_n(O)`$ such that $`x_{V,f}=Bk`$. Since this group is the image of $`\mathrm{GL}_n(O)`$ under the inclusion $`O\hookrightarrow R`$, we can regard both $`k`$ and $`k^{-1}`$ as matrices with entries in $`O`$.

Define $`w\in O^n`$ in the coordinates indexed by $`e_Y`$ by

```math
 w(e_Y(j))=x(j)\quad(j\in n_0),\qquad
 w(e_Y(*))=\bar\pi x(*),\qquad
 w(e_Y(b))=\begin{cases}c,&2b+1=q,\\0,&2b+1\ne q\end{cases}
 \quad(b\in\{0,\ldots,q-1\}).
```

The three integrality hypotheses and $`0\in O`$ put every coordinate in $`O`$. Use the inclusion $`O\hookrightarrow R`$ when multiplying $`w`$ by $`B`$.

In the coordinates given by $`e_Y`$, the odd branch of the definition of $`\mathbf B_{e_Y}(a,\pi,u)`$ has upper-left block diagonal with entries $`1`$ on $`n_0`$ and $`\bar\pi^{-1}`$ at $`*`$. The upper-right block is zero, and the lower-right block is $`uI`$. In the lower-left block, the only possible nonzero entry of row $`b`$ is in column $`*`$, where it is $`u(\bar\pi\pi)^{-1}`$ if $`b=b^{\mathrm{rev}}`$. Since $`q`$ is odd, write $`q=2m+1`$. Reversal sends $`b`$ to $`q-1-b`$, so the reversal condition is equivalent to $`b=m`$, or $`2b+1=q`$. Computing the row products in these coordinates is justified by reindexing the finite sums along $`e_Y`$, entry by entry.

The $`n_0`$ coordinates of $`Bw`$ are therefore $`x(j)`$, and its coordinate at $`*`$ is $`\bar\pi^{-1}\bar\pi x(*)=x(*)`$. The string coordinates away from $`m`$ vanish. At $`m`$ the row product is

```math
 u(\bar\pi\pi)^{-1}\bar\pi x(*)+uc
 =u\bigl(\pi^{-1}x(*)+c\bigr),
```

because $`\bar\pi`$ and $`\pi`$ are units and commute in $`R`$. The prescribed coordinates of $`v`$ now give $`Bw=v`$. From $`x_{V,f}=Bk`$ we get $`B=x_{V,f}k^{-1}`$ and hence $`x_{V,f}^{-1}v=k^{-1}w`$. Each coordinate of $`k^{-1}w`$ is a finite sum of products of two elements of $`O`$. The subring axioms put each such sum in $`O`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleEvaluation.lean#L32-L42)

```lean
lemma inv_xFin_mulVec_mem_of_spansLattice {E : Type} [Field E] [CMType E]
    [Fintype n₀] {s N a π u c} {V :
  Space E n s} {Y : Grading V N (n₀ ⊕ _) q} (hL : Y.SpansLattice a π u) (x : _ → _) (h₂ :
  c ∈ Ô E) (hs : Odd q) {v} (h : ∀ i, x (.inl i) ∈ Ô E) (h₁ : star ↑π * x (.inr ()) ∈ Ô E) (hv :
  ∀ i, v (Y.indexEquiv i) = i.elim x (if 2 * ·.1 + 1 = q then u *
  (π⁻¹ * x (.inr ()) + c) else 0)) i : (V.xFin⁻¹.1 *ᵥ v) i ∈ Ô E := hL.elim fun k _ ↦ by
  simp [show v = V.xFin.1 *ᵥ k⁻¹ *ᵥ Subtype.val ∘ (((⟨_, h ·⟩) ⊕ᵥ fun _ ↦
    ⟨_, h₁⟩) ⊕ᵥ (if 2 * ·.1 + 1 = q then ⟨_, h₂⟩ else 0)) ∘
    Y.indexEquiv.symm by simp [funext_iff, reindex_equiv Y.indexEquiv, gradedLatticeBasis, *,
    diagonal, -mul_ite, entrywise, apply_ite Subtype.val]; grind [star_mul, star_one, π.inv_mul]]
  exact sum_mem (by aesop)
```
