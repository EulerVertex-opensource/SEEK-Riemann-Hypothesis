---
type: lemma
title: "Smith normal form over a valuation pair"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_valuation_pair, grh_cut_gl, grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsValuationPair.smith_normal_form"
  module: "Lib.General.LinearAlgebra.ColumnLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ColumnLattices.lean"
  lines: "23-44"
  statement_hash: "06b316eb9b94"
  proof_hash: "d2d66f055913"
---

## Statement

Let $`A`$ be a commutative ring, let $`R\subseteq A`$ be a subring, and let $`n`$ be a finite index set, possibly empty. For $`a\in A`$, write $`Ra=\{ra:r\in R\}`$. Assume that $`R\subseteq A`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md): for every $`a,b\in A`$ there is an idempotent $`e\in R`$ such that

```math
Ra+Rb\subseteq R\bigl((1-e)a+eb\bigr).
```

Let $`\mathrm{GL}_n(R)\le\mathrm{GL}_n(A)`$ be the integral general linear group, the image of the invertible matrices over $`R`$ in $`\mathrm{GL}_n(A)`$ under the inclusion $`R\hookrightarrow A`$. Then for every $`y\in M_n(A)`$ there exist $`k,k'\in\mathrm{GL}_n(R)`$ and a function $`d\colon n\to A`$ such that, using $`k`$ and $`k'`$ as matrices over $`A`$,

```math
y=k\,\mathrm{diag}(d)\,k'.
```

## Proof

Identify matrices over $`R`$ with their images over $`A`$. Induct on $`|n|`$, allowing the index set to vary. If $`n`$ is empty, take both factors to be the identity and take $`d`$ to be the empty function. The equality holds because there is only one matrix with empty row and column sets.

Suppose $`n`$ is nonempty and choose $`p\in n`$. For $`U,V\in\mathrm{GL}_n(R)`$, write $`B(U,V)=UyV`$ and $`b(U,V)=B(U,V)_{pp}`$. We first show that any two submodules $`Rb(U_0,V_0)`$ and $`Rb(U_1,V_1)`$ are contained in a third submodule of the same form. Put $`b_i=b(U_i,V_i)`$ and choose $`e`$ from the valuation-pair hypothesis for $`b_0,b_1`$. Define

```math
U=(1-e)U_0+eU_1,\qquad V=(1-e)V_0+eV_1.
```

Idempotence gives $`e(1-e)=0`$ and $`(1-e)^2=1-e`$. Consequently $`U`$ has two-sided inverse $`(1-e)U_0^{-1}+eU_1^{-1}`$ over $`R`$, and $`V`$ has two-sided inverse $`(1-e)V_0^{-1}+eV_1^{-1}`$ over $`R`$. This is the idempotent construction $`eg+(1-e)`$ of the [cut by an idempotent](../definitions/grh_cut_gl.md), applied to the relative matrices $`U_0^{-1}U_1`$ and $`V_0^{-1}V_1`$ and then multiplied by $`U_0`$ and $`V_0`$, respectively. The mixed terms vanish in the product with $`y`$, giving

```math
B(U,V)=(1-e)B(U_0,V_0)+eB(U_1,V_1).
```

Thus $`b(U,V)=(1-e)b_0+eb_1`$, and the hypothesis gives $`Rb_0+Rb_1\subseteq Rb(U,V)`$.

For every $`i,j\in n`$, exchanging rows $`p,i`$ and columns $`p,j`$ of $`y`$ puts $`y_{ij}`$ in position $`(p,p)`$. These exchanges are implemented by invertible permutation matrices over $`R`$, with the identity used for an exchange of an index with itself. The family of entries is finite and nonempty. Starting with one such pair of permutation matrices and repeatedly applying the preceding two-pair construction yields $`U,V\in\mathrm{GL}_n(R)`$ for which every entry of $`y`$ belongs to $`Rb`$, where $`B=UyV`$ and $`b=B_{pp}`$. Each entry of $`B`$ is an $`R`$-linear combination of entries of $`y`$, so each also belongs to $`Rb`$. This supplies the coefficients for clearing the pivot row and column even when $`b=0`$ or $`b`$ is a zero divisor.

Let $`J=n\setminus\{p\}`$. In the block decomposition with $`p`$ first and $`J`$ second, let $`C`$ be the $`J\times J`$ block of $`B`$. Choose a column $`u\in R^{J\times\{p\}}`$ and a row $`v\in R^{\{p\}\times J}`$ with $`B_{ip}=u_i b`$ and $`B_{pj}=b v_j`$ for $`i,j\in J`$. These coefficients exist by the description of membership in $`Rb`$. Put $`Z=C-u b v`$, where $`b`$ denotes a $`1\times1`$ block in the product. Direct block multiplication gives

```math
B=\begin{pmatrix}b&bv\\ub&C\end{pmatrix}
 =\begin{pmatrix}1&0\\u&I_J\end{pmatrix}
  \begin{pmatrix}b&0\\0&Z\end{pmatrix}
  \begin{pmatrix}1&v\\0&I_J\end{pmatrix}.
```

Indeed, the lower-right block of the product is $`u b v+Z=C`$, and the other blocks are $`b`$, $`bv`$, and $`ub`$. The outer matrices are invertible over $`R`$, with inverses obtained by replacing $`u`$ and $`v`$ by $`-u`$ and $`-v`$, respectively.

Since $`|J|<|n|`$, the induction hypothesis gives $`K,L\in\mathrm{GL}_J(R)`$ and $`d_J\colon J\to A`$ with $`Z=K\mathrm{diag}(d_J)L`$. Define $`d(p)=b`$ and $`d(j)=d_J(j)`$ for $`j\in J`$. Substituting for $`Z`$ and multiplying the adjoining block factors yields

```math
B=\begin{pmatrix}1&0\\u&K\end{pmatrix}
   \mathrm{diag}(d)
   \begin{pmatrix}1&v\\0&L\end{pmatrix}.
```

The first block factor is the product of the lower triangular factor above with $`\mathrm{diag}(1,K)`$. The last block factor is the product of $`\mathrm{diag}(1,L)`$ with the upper triangular factor above. Both therefore lie in $`\mathrm{GL}_n(R)`$ after reindexing by the decomposition $`n=\{p\}\sqcup J`$. Multiplying by $`U^{-1}`$ on the left and by $`V^{-1}`$ on the right gives the required expression for $`y`$. The resulting two factors belong to the integral general linear group $`\mathrm{GL}_n(R)\le\mathrm{GL}_n(A)`$ by its definition as the image of the invertible matrices over $`R`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ColumnLattices.lean#L23-L44)

```lean
/-- Smith normal form: if the subring R of a commutative ring A satisfies `IsValuationPair`, every
square matrix y over A is k·D·k' with k, k' in GL_n(R) and D diagonal with entries in A. -/
lemma IsValuationPair.smith_normal_form {A n} [CommRing A] {R} [Fintype n] (val : @IsValuationPair A
  _ R) y : ∃ᵉ (k ∈ intGL n R) (k' ∈ intGL n R) (d), y = k.1 * diagonal d * k'.1 := by
  simp [intGL, -val_map_apply]
  induction' h : card n with _ ih generalizing n
  simp_all [card_eq_zero_iff, ← ext_iff]
  obtain ⟨p⟩ := Finset.card_eq_succ.1 h
  let B (c : Fin 2 → GL n R) := map R.subtype (c 0) * y * map R.subtype (c 1)
  choose c H using (id fun c d ↦ (val (B c p p) (B d p p)).elim fun e h ↦ ⟨c * cutGL (Subtype.ext
    h.1) ∘
    (c⁻¹ * d), by simp [B, cutGL, mul_add, add_mul, Matrix.map_smul, Matrix.map_add,
    R.smul_def] at h ⊢; grind⟩ : Directed LE.le (R ∙ B · p p)).finite_le (.swap _ p ∘ ·)
  choose w W using (mem_span_singleton (x := B c · ·).1 (Set.mem_of_eq_of_mem
    (dotProduct_comm ..) (by repeat apply @sum_smul_mem R; intros
                             simpa [B, -val_map_apply] using H ![_, _])))
  let e := Equiv.sumCompl (· = p)
  choose k l d E using ih ((B c - of (w · p • B c p)).toBlock (· ≠ p) _) (by simp_all)
  use c⁻¹ 0 * .mk'' (reindex e e (fromBlocks 1 0 (of (w · ·)) k)) (by simp), .mk'' (reindex e e
    (fromBlocks 1 (of (w · ·)) 0 l)) (by simp) * c⁻¹ 1, ((B c p ·.1) ⊕ᵥ d) ∘ e.2
  simp [mul_assoc, Units.eq_inv_mul_iff_mul_eq, -coe_units_inv]
  simp_all only [← mul_assoc, Units.eq_mul_inv_iff_mul_eq, R.smul_def, smul_eq_mul]
  apply (B c).ext; simp [e.surjective.forall₂, e, entrywise, ← e.sum_comp, apply_ite,
    ↓mul_diagonal] at E ⊢; grind-linarith
```
