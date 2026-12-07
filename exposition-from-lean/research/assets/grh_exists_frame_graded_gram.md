---
type: lemma
title: "A complex frame for the graded Gram matrix with prescribed signs"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_graded_gram, grh_graded_blocks, grh_neg_count]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_frame_gradedGram"
  module: "New.Seesaw.FramesForY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/FramesForY.lean"
  lines: "29-36"
  statement_hash: "a28f2a711dc3"
  proof_hash: "870fc1266343"
---

## Statement

Let $`R`$ be a commutative ring with identity, let $`X`$ and $`\iota`$ be finite sets, and let $`s,N\in\mathbb N`$. Write $`F_s=\{0,\ldots,s-1\}`$, with $`F_0=\varnothing`$, and let $`e\colon (X\sqcup\{*\})\sqcup F_s\xrightarrow{\sim}\iota`$ be a bijection. Let $`\varphi\colon R\to\mathbb C`$ be a unital ring homomorphism and assume $`N>0`$. Let $`J=J_{e,N\cdot 1_R}`$ be the [graded Gram matrix](../definitions/grh_graded_gram.md), described as follows. In the coordinates given by $`e`$, its block on $`X\sqcup\{*\}`$ is the identity, the two off-diagonal blocks are zero, and the block indexed by $`F_s`$ has entries

```math
J_{e(a),e(b)}=\begin{cases}
-N\cdot 1_R & a=b=s-1-b,\\
1_R & a=s-1-b\text{ and }a\ne b,\\
0 & a\ne s-1-b,
\end{cases}
```

where $`a,b`$ are read in the $`F_s`$ summand. For every $`\varepsilon\colon\iota\to\mathbb Z^\times=\{-1,1\}`$ with exactly $`\lfloor(s+1)/2\rfloor`$ negative values, there exists a complex matrix $`Y`$ with rows and columns indexed by $`\iota`$ such that

```math
Y^*\varphi(J)Y=J_\varepsilon
\qquad\text{and}\qquad
(N=1\implies Y^*Y=I_\iota).
```

Here $`\varphi(J)`$ applies $`\varphi`$ entrywise, $`Y^*`$ is the conjugate transpose, and $`J_\varepsilon`$ is the diagonal matrix of signs, whose diagonal entries are the signs viewed in $`\mathbb C`$.

## Proof

Put $`D=(X\sqcup\{*\})\sqcup F_s`$, $`k=\lfloor(s+1)/2\rfloor`$, and $`A=\varphi(J)`$. For $`d\in D`$, let $`u_d`$ denote the standard coordinate vector at $`e(d)`$ in $`\mathbb C^\iota`$. Since $`\varphi`$ preserves $`0`$, $`1`$, addition, and negation, $`A`$ has the same block description as $`J`$ with the entries interpreted in $`\mathbb C`$. Define a sign function $`\tau`$ on $`D`$ by assigning $`+1`$ on $`X\sqcup\{*\}`$ and assigning $`-1`$ precisely at the string indices $`b< k`$. Since $`0\le k\le s`$, there are exactly $`k`$ such indices, including zero when $`s=0`$. The bijection $`e`$ gives $`|D|=|\iota|`$. The existence of sign-preserving bijections from equal sizes and equal negative counts, applied to $`\varepsilon`$ and $`\tau`$, therefore gives a bijection $`f\colon\iota\to D`$ such that $`\tau(f(i))=\varepsilon(i)`$ for every $`i\in\iota`$.

Construct vectors $`v_d`$ for $`d\in D`$. On $`X\sqcup\{*\}`$ set $`v_d=u_d`$. On the string, reversal is the involution $`b\mapsto s-1-b`$. For each two-element orbit, write its indices as $`b< c`$ with $`c=s-1-b`$ and set

```math
v_b=\frac{-u_b+u_c}{\sqrt{2}},\qquad v_c=\frac{u_b+u_c}{\sqrt{2}}.
```

The inequality $`b< c`$ gives $`2b\le s-2`$ and $`2c\ge s`$, so $`b< k\le c`$. In the ordered basis $`(u_b,u_c)`$ the matrix of the restriction of $`A`$ is $`\left(\begin{smallmatrix}0&1\\1&0\end{smallmatrix}\right)`$, so it exchanges $`u_b`$ and $`u_c`$. Thus $`Av_b=-v_b`$ and $`Av_c=v_c`$. The vectors have ordinary squared norms $`(1+1)/2=1`$ and ordinary inner product $`(-1+1)/2=0`$. It follows that their diagonal pairings under $`(v,w)\mapsto v^*Aw`$ are $`-1`$ and $`+1`$, and both cross pairings vanish.

If reversal has a fixed point $`b`$, then $`s=2b+1`$ and $`b=k-1`$. Set $`v_b=u_b/\sqrt N`$, where the square root is the positive real square root. The hypothesis $`N>0`$ makes the denominator nonzero. Here $`Au_b=-Nu_b`$, so $`v_b^*Av_b=-N/N=-1=\tau(b)`$, and its ordinary squared norm is $`1/N`$. This norm is $`1`$ when $`N=1`$.

The coordinates on $`X\sqcup\{*\}`$ and the separate reversal orbits of the string have disjoint supports and are preserved by $`A`$. Consequently the pairings between vectors from distinct such blocks vanish both for $`v^*Aw`$ and for the ordinary inner product. On $`X\sqcup\{*\}`$ the coordinate vectors have pairings given by the identity for both forms. Together with the orbit computations, this proves that $`v_d^*Av_{d'}`$ is zero for $`d\ne d'`$ and equals $`\tau(d)`$ for $`d=d'`$. When $`N=1`$, the vectors $`v_d`$ are also orthonormal for the ordinary inner product.

Take the column of $`Y`$ indexed by $`i`$ to be $`v_{f(i)}`$. The $`(i,j)`$ entry of $`Y^*AY`$ is $`v_{f(i)}^*Av_{f(j)}`$. For distinct $`i,j`$ this vanishes because $`f`$ is injective, and for $`i=j`$ it is $`\tau(f(i))=\varepsilon(i)`$. If $`N=1`$, the ordinary inner products of the same columns give $`Y^*Y=I_\iota`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/FramesForY.lean#L29-L36)

```lean
/-- Let N > 0 be an integer, φ: R → ℂ a ring homomorphism, ε signs with exactly ⌊(s+1)/2⌋ minus
signs. Some complex matrix y has yᴴφ(J)y = diag(ε), J the Gram matrix `gradedGram` of X ⊕ point
plus string, and yᴴy = 1 if N = 1. -/
lemma exists_frame_gradedGram (φ : R →+* ℂ) (hN : 0 < N) {ε} (h : negCount ε = (s + 1) / 2) :
    ∃ y, yᴴ * (gradedGram e ↑N).map φ * y = signMatrix ε ∧ (N = 1 → yᴴ * y = 1) := by
  let σ (b : Fin s) := ite (b < (s + 1) / 2) (-1) (1 : ℤˣ)
  obtain ⟨f, rfl⟩ := exists_equiv_of_card_neg (b := 1 ⊕ᵥ σ) (card_congr e.symm) (h.trans (by
    simp (disch := lia) [σ, ↓negCount_sumElim, card_fin_lt_of_le]))
  use gradedBlocks e f.symm 1 (of fun a b ↦ ite (a = b) ↑(σ b / √2) 0 + ite (a = b.rev) ↑(√2⁻¹ + ite
    (a = b) √N⁻¹ 0) 0), ?_, (·.symm ▸ ?_) <;> simp [σ, reindex_equiv f.symm, mul_add, apply_ite
    star, apply_ite φ] <;> intros <;> split_ifs <;> (try lia) <;> norm_cast <;> grind [Nat.cast_pos]
```
