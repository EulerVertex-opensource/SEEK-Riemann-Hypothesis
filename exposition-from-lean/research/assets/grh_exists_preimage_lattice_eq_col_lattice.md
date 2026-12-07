---
type: lemma
title: "An invertible matrix whose columns span the preimage lattice"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_is_primitive_matrix_mul]
uses_definitions: [grh_is_adelic, grh_is_valuation_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_preimageLattice_eq_colLattice"
  module: "Lib.General.Algebra.LatticeComplement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/LatticeComplement.lean"
  lines: "68-71"
  statement_hash: "55c9b58542d6"
  proof_hash: "d644b315e8c1"
---

## Statement

Let $`A`$ be a commutative ring equipped with a ring involution $`x\mapsto x^*`$ and a topology, and let $`R\subseteq A`$ be a subring such that $`R\subseteq A`$ [is adelic](../definitions/grh_is_adelic.md). This means that $`R`$ is open, compact, and stable under the involution, and that for every $`x,y\in A`$ there is an idempotent $`e\in R`$ such that

```math
Rx+Ry\subseteq R\bigl(x-e(x-y)\bigr).
```

It also means that there are $`i,\tau\in R`$ with $`(-i)i=1`$, $`i^*=-i`$, and $`\tau+\tau^*=1`$, and that there is $`c\in R`$ with $`c^*c=-1`$.

Let $`\pi`$ and $`\sigma`$ be finite index sets. Suppose $`m\in A^{\pi\times\sigma}`$ has a left inverse over $`A`$, meaning that there is $`L\in A^{\sigma\times\pi}`$ with $`Lm=I_\sigma`$. Then there exists $`a\in\mathrm{GL}_\sigma(A)`$ such that the preimage lattice of $`m`$ equals the column lattice of $`a`$:

```math
\{y\in A^\sigma\mid my\in R^\pi\}
=\{av\mid v\in R^\sigma\}.
```

Writing $`m^{-1}R^\pi`$ for the preimage lattice and $`aR^\sigma`$ for the $`R`$-span of the columns of $`a`$, this reads $`m^{-1}R^\pi=aR^\sigma`$. Moreover, $`ma`$ is primitive relative to $`R`$, meaning that its entries lie in $`R`$ and that there exists $`B\in R^{\sigma\times\pi}`$ with $`B(ma)=I_\sigma`$.

## Proof

Since $`R\subseteq A`$ is adelic, $`R\subseteq A`$ [is a valuation pair](../definitions/grh_is_valuation_pair.md). Apply the [primitivity theorem for valuation pairs](grh_gap_exists_is_primitive_matrix_mul.md) to $`m`$ and its left-invertibility hypothesis with the default zero weight on $`\sigma`$. The theorem yields an invertible matrix $`a\in\mathrm{GL}_\sigma(A)`$ such that $`ma`$ is primitive relative to $`R`$. By the definition of primitivity, $`ma`$ has entries in $`R`$ and admits a left inverse $`B`$ with entries in $`R`$.

If $`v\in R^\sigma`$, then $`m(av)=(ma)v`$ lies in $`R^\pi`$. Each coordinate is a finite sum of products of entries in $`R`$. Thus every vector in the column lattice $`aR^\sigma`$ belongs to the preimage lattice $`m^{-1}R^\pi`$.

Conversely, let $`y\in A^\sigma`$ satisfy $`my\in R^\pi`$. Put $`v=B(my)`$. Since both $`B`$ and $`my`$ have entries in $`R`$, the same finite-sum argument gives $`v\in R^\sigma`$. By associativity, $`B(ma)=I_\sigma`$ gives $`(Bm)a=I_\sigma`$. Multiplying on the right by $`a^{-1}`$ yields $`Bm=a^{-1}`$, and hence

```math
av=a\bigl(B(my)\bigr)=a(Bm)y=y.
```

This proves the reverse inclusion. The equality and the primitivity obtained from the theorem hold for the same $`a`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/LatticeComplement.lean#L68-L71)

```lean
/-- For an adelic pair R ⊂ A and a left invertible matrix m over A, there is an invertible a
whose columns span {y | my integral} over R, with ma primitive over R. -/
lemma exists_preimageLattice_eq_colLattice (h : HasLeftInv m) : ∃ a : GL σ A, preimageLattice R m =
  colLattice R a.1 ∧ IsPrimitiveMatrix R (m * a.1) :=
  (ad.isValuationPair.exists_isPrimitiveMatrix_mul h).imp fun a ⟨_, p@⟨i, q, j, k⟩⟩ ↦ ⟨le_antisymm
  (fun _ ↦ (⟨_, j.mulVec ·, by simp_all [mul_eq_one_comm.1]⟩)) (colLattice_le i.isInt_transpose), p⟩
```
