---
type: lemma
title: "A block determinant valuation bound from the length of an annihilator"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_dvr]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_rows_addVal_det_le"
  module: "Lib.General.Algebra.BlockFittingBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/BlockFittingBound.lean"
  lines: "14-30"
  statement_hash: "90e826d60dfc"
  proof_hash: "c4ecb48bf6f6"
---

## Statement

Let $`O`$ be a [discrete valuation ring](../definitions/grh_dvr.md) with normalized additive valuation $`\mathrm{ord}_O\colon O\to\mathbb N\cup\{\infty\}`$, with $`\mathrm{ord}_O(0)=\infty`$. Let $`\iota`$ and $`d`$ be finite index sets, let $`A`$ be a ring equipped with an $`O`$-algebra structure, and let $`\psi\colon A\to\mathrm{Mat}_{d\times d}(O)`$ be a surjective $`O`$-algebra homomorphism. Let $`N\subseteq A^\iota`$ be a left $`A`$-submodule. Fix $`p\in O`$ with $`p\ne 0`$ and $`b\in\mathbb N\cup\{\infty\}`$ with $`b<\mathrm{ord}_O(p)`$. Write $`R=O/pO`$ for the quotient ring, and let $`Z`$ be an $`O`$-submodule of $`(R^d)^\iota`$ with $`\mathrm{length}_O Z\le b`$. Assume that every $`w=(w_j)_{j\in\iota}\in(R^d)^\iota`$ satisfying

```math
\sum_{j\in\iota}\psi(t_j)w_j=0\quad\text{for every }t=(t_j)_{j\in\iota}\in N
```

belongs to $`Z`$. Here each $`\psi(t_j)`$ acts on the column vector $`w_j`$ by reducing its entries modulo $`pO`$. Then there is an $`\iota\times\iota`$ matrix $`B`$ over $`A`$ whose every row belongs to $`N`$ and for which

```math
\mathrm{ord}_O(\det C)\le b,\qquad C_{(i,c),(j,\ell)}=\psi(B_{ij})_{c\ell}\quad(i,j\in\iota,\ c,\ell\in d).
```

## Proof

Put $`I=\iota\times d`$. Define the $`O`$-linear map $`F\colon A^\iota\to O^I`$ by $`F(t)_{(j,\ell)}=\sum_{c\in d}\psi(t_j)_{c\ell}`$ and set $`L=pO^I+F(N)`$, viewing $`N`$ as an $`O`$-submodule by restriction of scalars. The annihilator representation with a determinant valuation bound applies to $`L`$ because $`p\ne 0`$ and $`pu\in L`$ for every $`u\in O^I`$. It gives a matrix $`M`$ over $`O`$ indexed by $`I\times I`$ and an $`O`$-submodule $`S\subseteq R^I`$ such that each row of $`M`$ is in $`L`$, every $`x\in L`$ satisfies $`\sum_{a\in I}x_a w_a=0`$ in $`R`$ for every $`w\in S`$, and $`\mathrm{ord}_O(\det M)\le\mathrm{length}_O S`$.

For $`c\in d`$, let $`P_c`$ be the diagonal matrix whose only nonzero entry is a $`1`$ at $`(c,c)`$. By surjectivity choose $`e_c\in A`$ with $`\psi(e_c)=P_c`$. Fix $`w\in S`$, and write $`\widetilde w_j(\ell)=w_{(j,\ell)}`$. For any $`t\in N`$ and $`c\in d`$, we have $`e_ct\in N`$ by left scalar multiplication, so $`F(e_ct)\in L`$. Since $`P_c\psi(t_j)`$ retains precisely row $`c`$ of $`\psi(t_j)`$ and sets all other rows to zero, $`F(e_ct)_{(j,\ell)}=\psi(t_j)_{c\ell}`$. Its pairing with $`w`$ therefore gives

```math
0=\sum_{j\in\iota}\sum_{\ell\in d}\psi(t_j)_{c\ell}\widetilde w_j(\ell)=\left(\sum_{j\in\iota}\psi(t_j)\widetilde w_j\right)_c.
```

This holds in every coordinate and for every $`t\in N`$, so the hypothesis gives $`\widetilde w\in Z`$. Consequently $`S`$ is contained in the image of $`Z`$ under the $`O`$-linear identification $`(R^d)^\iota\to R^I`$ given by flattening the two indices. By the length bound for submodules of a linear image,

```math
\mathrm{ord}_O(\det M)\le\mathrm{length}_O S\le\mathrm{length}_O Z\le b<\mathrm{ord}_O(p).
```

For each $`(i,c)\in I`$, write the corresponding row of $`M`$ as $`pu^{i,c}+F(t^{i,c})`$ with $`u^{i,c}\in O^I`$ and $`t^{i,c}\in N`$, using the definition of $`L`$. Set $`B_{ij}=\sum_{c\in d}e_ct^{i,c}_j`$. Each row of $`B`$ is a sum of left scalar multiples of elements of $`N`$ and hence belongs to $`N`$. For every $`(i,c),(j,\ell)\in I`$, only the summand with projector $`P_c`$ contributes to row $`c`$ of $`\psi(B_{ij})`$. Thus

```math
C_{(i,c),(j,\ell)}=\psi(t^{i,c}_j)_{c\ell},\qquad
M_{(i,c),(j,\ell)}=p u^{i,c}_{(j,\ell)}+\sum_{a\in d}\psi(t^{i,c}_j)_{a\ell}.
```

The displayed row decomposition controls a sum of rows of $`\psi(t^{i,c}_j)`$, whereas the constructed block matrix takes a single row. An alternative assembly recovers the sum using surjectivity. For each $`c\in d`$, let $`U_c`$ be the matrix whose row $`c`$ has every entry equal to $`1`$ and whose other rows are zero, and choose $`f_c\in A`$ with $`\psi(f_c)=U_c`$. Define $`B'_{ij}=\sum_{c\in d}f_ct^{i,c}_j`$. Its rows belong to $`N`$ by the same submodule closure. The $`(c,\ell)`$ entry of $`\psi(B'_{ij})`$ is exactly $`\sum_{a\in d}\psi(t^{i,c}_j)_{a\ell}`$, since the matrices $`U_a`$ for $`a\ne c`$ have zero row $`c`$. Hence the flattened block matrix $`C'`$ of $`B'`$ is congruent entrywise to $`M`$ modulo $`pO`$. Reduction modulo $`pO`$ commutes with the determinant by the Leibniz formula, so $`\det M-\det C'\in pO`$. Every element of $`pO`$ has valuation at least $`\mathrm{ord}_O(p)`$, including zero. Since $`\mathrm{ord}_O(\det M)<\mathrm{ord}_O(p)`$, the unequal-valuation rule for sums gives $`\mathrm{ord}_O(\det C')=\mathrm{ord}_O(\det M)\le b`$. The matrix $`B'`$ is the required witness. The finite sums and block indexing also cover empty index sets, with the empty determinant equal to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/BlockFittingBound.lean#L14-L30)

```lean
/-- Let ψ: A → M_d(O) be onto, N ⊆ A^ι an A-submodule, p ≠ 0, b < v(p). If the w in ((O/p)^d)^ι
killed by N through ψ lie in a submodule of length ≤ b, some square matrix B with rows in N
has v(det ψ(B)) ≤ b. -/
lemma exists_rows_addVal_det_le {O ι A d : Type} [CommRing O] [DVR O] [Fintype ι] [Ring A]
  [Algebra O A] [Fintype d] (ψ : A →ₐ[O] Matrix d d O) (hψ : (⇑ψ).Surjective)
  (N : Submodule A _) {p} (hp : p ≠ 0) {b} (hb : b < addVal O p) {Z : Submodule O (ι → d →
  QuotSpan p)} (hZ : length O Z ≤ b) (h : ∀ w, (∀ t ∈ N, ∑ j, ψ (t j) • w j = 0) → w ∈ Z) : ∃ B :
  Matrix .., (∀ i, B i ∈ N) ∧ addVal O ((comp ..) (B.map ψ)).det ≤ b := by
  choose E hE using hψ
  choose M S m s k using
    exists_matrix_addVal_det_le_length (range (p • .id) ⊔ (N.restrictScalars O).map (.pi
    fun (j, l) ↦ ∑ c, entryLinearMap O O c l ∘ₗ ψ.toLinearMap ∘ₗ proj j)) hp (mem_sup_left ⟨·, rfl⟩)
  choose u t _ ht' using by simpa [mem_sup] using m
  grw [length_le_of_le_map (LinearEquiv.curry ..).symm.1 Z fun w m ↦ ⟨_, h _ fun t h ↦ by
    ext i; simpa [*, sum_prod_type] using (s _).1 (mem_sup_right ⟨_, N.smul_mem
    (E (diagonal (ψ 1 i))) h, rfl⟩) w m, rfl⟩, hZ] at k
  use of (∑ c, E (updateRow 0 c 1) • t · c), fun k ↦ sum_mem (by bound)
  rwa [(addVal O).map_eq_of_lt_sub]
  simp [↓k.trans_lt, hb.trans_le, addVal_le_iff_dvd, ← Quotient.eq_zero_iff_dvd, det_apply, ← ht',
    *, mul_apply, Matrix.sum_apply, updateRow_apply]
```
