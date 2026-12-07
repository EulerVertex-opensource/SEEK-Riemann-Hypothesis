---
type: lemma
title: "Unimodularity of the Gram Matrix in the Graded Lattice Basis"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_graded_lattice_basis, grh_graded_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isUnimodular_gradedLatticeBasis_gram"
  module: "New.Seesaw.FramesForY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/FramesForY.lean"
  lines: "15-24"
  statement_hash: "2464cc7b7000"
  proof_hash: "3de6043b1d41"
---

## Statement

Let $`X`$ and $`\iota`$ be finite sets, let $`s,N\in\mathbb N`$, and let $`R`$ and $`S`$ be commutative rings, with a ring involution $`x\mapsto\bar x`$ on $`R`$. Fix a bijection $`e:(X\sqcup\{*\})\sqcup\mathrm{Fin}(s)\to\iota`$, a subring $`O\subseteq R`$, a ring homomorphism $`f:S\to R`$, units $`a,\pi\in R^\times`$, and a unitary element $`u\in R`$, so that $`\bar u u=u\bar u=1`$. Assume $`f(N\cdot 1_S)=\pi\bar\pi`$.

Write $`b^{\mathrm{rev}}=s-1-b`$ for $`b\in\mathrm{Fin}(s)=\{0,\ldots,s-1\}`$. Let $`G_S=J_{e,N\cdot 1_S}`$ be the [graded Gram matrix](../definitions/grh_graded_gram.md) with parameter $`N\cdot 1_S`$, indexed via $`e`$. It has the identity block on $`X\sqcup\{*\}`$ and zero mixed blocks. Its string entry at $`(b,c)`$ is $`-N\cdot 1_S`$ if $`b=c=c^{\mathrm{rev}}`$, is $`1`$ if $`b=c^{\mathrm{rev}}`$ and $`b\ne c`$, and is $`0`$ otherwise.

Let $`B=\mathbf B_e(a,\pi,u)`$ be the [graded lattice basis matrix](../definitions/grh_graded_lattice_basis.md), also indexed via $`e`$. If $`s`$ is even, $`B`$ is diagonal, with entries $`1`$ on $`X\sqcup\{*\}`$ and string entries $`ua^{-1}`$ for $`2b< s`$ and $`u\bar a`$ for $`2b\ge s`$. If $`s`$ is odd, put $`m=\lfloor s/2\rfloor`$ and denote the coordinate vectors at $`*`$ and at string index $`m`$ by $`v`$ and $`z`$. Then $`B`$ fixes the coordinate vectors from $`X`$, multiplies each string coordinate vector by $`u`$, and sends $`v`$ to $`(\bar\pi)^{-1}v+u(\bar\pi\pi)^{-1}z`$. All the displayed inverses are inverses of units.

Then $`B^*f(G_S)B`$, where $`f`$ acts entrywise and $`B^*`$ is the conjugate transpose, is Hermitian and is the image of an invertible $`\iota\times\iota`$ matrix over $`O`$ under the inclusion $`O\hookrightarrow R`$.

## Proof

Compute on $`(X\sqcup\{*\})\sqcup\mathrm{Fin}(s)`$ using the indexing bijection $`e`$. Reindexing rows and columns in this way commutes with matrix products because it bijectively relabels the finite sum over the intermediate index. It also commutes with entrywise maps and conjugate transpose. Write $`G=f(G_S)`$, $`n=N\cdot 1_R`$, and $`T=B^*GB`$. Since $`f`$ preserves natural-number casts, the string diagonal at a reversal fixed point is $`-n`$. The hypothesis gives $`n=\pi\bar\pi`$, so $`n`$ is a unit and $`\bar n=n`$. Use the pairing $`\langle x,y\rangle_G=x^*Gy`$, which is conjugate-linear in the first variable and linear in the second. The entries of $`T`$ are the pairings of the columns of $`B`$.

For $`b\in\mathrm{Fin}(s)`$, the equality $`b=b^{\mathrm{rev}}`$ is equivalent to $`2b=s-1`$. If $`s`$ is even, there are no fixed points, and reversal exchanges the indices with $`2b< s`$ and those with $`2b\ge s`$. If $`s`$ is odd, the unique fixed point is $`m=\lfloor s/2\rfloor`$. When $`s=0`$, the string is empty and all assertions about its entries are vacuous.

Suppose $`s`$ is even. The identity block on $`X\sqcup\{*\}`$ and the zero mixed blocks are preserved by the diagonal change of basis. On the string, the entry in row $`b`$ and column $`b^{\mathrm{rev}}`$ is $`\overline{d_b}d_{b^{\mathrm{rev}}}`$, where $`d_b`$ is the diagonal entry of $`B`$. For $`2b< s`$ this product is $`\bar u(\bar a)^{-1}u\bar a=1`$. For $`2b\ge s`$ it is $`\bar u a u a^{-1}=1`$. Every other string entry is zero. Thus $`T`$ is the image of the matrix over $`O`$ with the identity block and the reversal permutation block. That matrix squares to the identity because reversal is an involution. Its image is Hermitian because it is symmetric with entries fixed by the involution.

Suppose $`s`$ is odd. The coordinate vectors $`v,z`$ span a block orthogonal in both orders to every other coordinate vector for $`G`$, with matrix $`\mathrm{diag}(1,-n)`$ in that order. The new columns on this block are $`\alpha v+\beta z`$ and $`uz`$, where $`\alpha=(\bar\pi)^{-1}`$ and $`\beta=un^{-1}`$. The involution preserves inverses of units, so $`\bar\alpha\alpha=n^{-1}`$ and $`\bar\beta\beta=n^{-2}`$ by unitarity. The first diagonal entry of the new block is therefore $`n^{-1}-nn^{-2}=0`$. Its two off-diagonal entries are $`-n\bar\beta u=-1`$ and $`-n\bar u\beta=-1`$, and its second diagonal entry is $`-n\bar u u=-n`$. The remaining blocks are the identity on $`X`$ and the reversal permutation matrix on the string with $`m`$ removed. Indeed, that shortened index set is stable under reversal, and both columns in each reversal pair are scaled by $`u`$, multiplying the pairing by $`\bar u u=1`$. The mixed blocks remain zero because the columns of $`B`$ stay within their respective blocks.

Put $`n_O=N\cdot 1_O`$. The matrix $`T`$ is thus the image of a matrix over $`O`$ with the same remaining blocks and the following block on $`(v,z)`$. The second displayed matrix is its inverse over $`O`$.

```math
\begin{pmatrix}0&-1\\-1&-n_O\end{pmatrix},\qquad
\begin{pmatrix}n_O&-1\\-1&0\end{pmatrix}.
```

Multiplication in the displayed order gives diagonal entries $`1,1`$ and off-diagonal entries $`0,-n_O+n_O`$. In the reverse order the diagonal entries are again $`1,1`$, and the off-diagonal entries are $`-n_O+n_O,0`$. The identity and the shortened reversal block are their own inverses. These inverses combine to give a two-sided inverse for the entire matrix over $`O`$. The image is Hermitian since the blocks are symmetric and the entries $`0,1,-1,-n`$ are fixed by the involution.

In either parity, transporting the matrix and its inverse over $`O`$ along $`e`$ gives an element of $`\mathrm{GL}_{\iota}(O)`$ whose image has underlying matrix $`T`$. This witnesses membership of $`T`$ in the image of $`\mathrm{GL}_\iota(O)`$ in $`\mathrm{GL}_\iota(R)`$, the integral general linear group. Together with $`T^*=T`$, it proves that $`T`$ is Hermitian unimodular over $`O`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/FramesForY.lean#L15-L24)

```lean
lemma isUnimodular_gradedLatticeBasis_gram {S O} [CommRing S] [StarRing R] {f : S →+* R} {a π :
  Rˣ} {u} (hN : f N = π * star ↑π) : IsUnimodular O
  ((gradedLatticeBasis e a π u)ᴴ * (gradedGram e ↑N).map f * gradedLatticeBasis e a π u) := by
  have (c : Fin s) : c = c.rev ↔ if _ : Odd s then c = ⟨s / 2, by grind⟩ else False := by grind
  let v := e (.inl (.inr ()))
  let H (p q : O) := gradedGram e p + ∑ b, ite (b = b.rev)
    (.single v v (q - 1) - .single v (e (.inr b)) 1 - .single (e (.inr b)) v 1) 0
  refine Eq.subst ?_ ⟨?_, _, ⟨.mkOfMulEqOne (H N 0) (H 0 N) ?_, rfl⟩, rfl⟩ <;> by_cases Odd s <;>
    simp [H, v, *, reindex_equiv e, ← e.sum_comp, apply_ite star,
    apply_ite Subtype.val] <;> grind [star_mul, star_one, Units.mul_inv, u.2.1, map_natCast]
```
