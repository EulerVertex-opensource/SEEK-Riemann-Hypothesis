---
type: lemma
title: "Invariance of the generalized determinant index under integral congruence"
status: draft
source:
  kind: note
depends_on: [grh_gen_index_eq_card_2]
uses_definitions: [grh_gen_index_2, grh_is_adelic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "genIndex_det_conj_of_isIntMatrix"
  module: "Lib.General.Algebra.LatticeComplement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/LatticeComplement.lean"
  lines: "53-58"
  statement_hash: "73c97c730865"
  proof_hash: "bc1329e1b997"
---

## Statement

Let $`A`$ be a commutative ring, $`R`$ a subring of $`A`$, and $`\pi`$ and $`\tau`$ index sets with $`\pi`$ finite. Let $`H\in A^{\pi\times\pi}`$ and $`n\in A^{\pi\times\tau}`$. Assume that $`\tau`$ is finite and that $`A`$ has a ring involution $`a\mapsto a^*`$ and a topology for which $`R\subseteq A`$ [is adelic](../definitions/grh_is_adelic.md). Explicitly, $`R`$ is stable under the involution, open, and compact. For every $`a,b\in A`$ there is an $`e\in R`$ with $`e^2=e`$ and $`Ra+Rb\subseteq R(a-e(a-b))`$. There are $`i,t\in R`$ with $`-i^2=1`$, $`i^*=-i`$, and $`t+t^*=1`$, and there is a $`c\in R`$ with $`c^*c=-1`$.

Let $`l\in A^{\tau\times\pi}`$, and assume that $`A`$ is a locally compact, Polish topological ring. Suppose all entries of $`n`$ and $`l`$ lie in $`R`$, and that $`ln=I_\tau`$ and $`nl=I_\pi`$. Write $`n^*`$ for the conjugate transpose of $`n`$. Let $`\mathrm{ind}_A\colon A\to\mathbb R`$ be the [generalized index](../definitions/grh_gen_index_2.md), the multiplicative character that takes a unit to the reciprocal of its additive Haar character value and a nonunit to zero. Then

```math
\mathrm{ind}_A(\det H)=\mathrm{ind}_A\bigl(\det(n^*Hn)\bigr).
```

## Proof

Put $`G=nn^*`$. Since $`n`$ and $`l`$ have entries in the subring $`R`$ and $`R`$ is stable under the involution, both $`G`$ and $`l^*l`$ have entries in $`R`$, and $`(l^*l)G=l^*(ln)n^*=l^*n^*=(nl)^*=I_\pi`$. Taking determinants gives $`\det(l^*l)\det G=1`$ with both $`\det G`$ and $`\det(l^*l)`$ in $`R`$, so $`\det G`$ is a unit of $`R`$ and hence a unit of $`A`$. Because $`A`$ is a locally compact, Polish, commutative topological ring and $`R\subseteq A`$ is an open and compact subring (as $`R\subseteq A`$ [is adelic](../definitions/grh_is_adelic.md)), [the generalized index of an ambient unit equals the cardinality of its principal quotient](grh_gen_index_eq_card_2.md) applies to $`\det G\in R`$ and yields $`\mathrm{ind}_A(\det G)=\lvert R/(\det G)\rvert`$. Since $`\det G`$ is a unit of $`R`$, its principal ideal $`(\det G)`$ equals $`R`$, so the quotient $`R/(\det G)`$ has cardinality $`1`$ and $`\mathrm{ind}_A(\det G)=1`$. Finally, Sylvester's determinant identity $`\det(I_\pi+XY)=\det(I_\tau+YX)`$ with $`X=n`$ and $`Y=n^*H-l`$ gives $`\det(GH)=\det(n^*Hn)`$ (using $`nl=I_\pi`$ and $`ln=I_\tau`$), and multiplicativity of the determinant and of the [generalized index](../definitions/grh_gen_index_2.md) gives $`\mathrm{ind}_A\bigl(\det(n^*Hn)\bigr)=\mathrm{ind}_A(\det G)\mathrm{ind}_A(\det H)=\mathrm{ind}_A(\det H)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/LatticeComplement.lean#L53-L58)

```lean
lemma genIndex_det_conj_of_isIntMatrix [IsTopologicalRing A] [LocallyCompactSpace A] [PolishSpace A]
    (hx : IsIntMatrix R n) (hy : IsIntMatrix R l) (i :
  l * n = 1) (h : n * l = 1) :
  genIndex H.det = genIndex (nᴴ * H * n).det := by grind [=_ det_comm' h i, det_mul,
  genIndex_det_eq_one, ad.exists_topology, isPrimitiveMatrix_iff.1 ⟨hx.mul hx.isInt_conjTranspose,
  _, hy.isInt_conjTranspose.mul hy, by grind [l.one_mul, conjTranspose_one]⟩]
```
