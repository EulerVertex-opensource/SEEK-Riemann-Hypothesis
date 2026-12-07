---
type: lemma
title: "Entrywise predicates for the finite adelic lattice embedding"
status: draft
source:
  kind: note
depends_on: [grh_gram_bessel_lattice_basis]
uses_definitions: [grh_incl_h_fin, grh_middle_base_change, grh_to_lat_basis, grh_bessel_lattice_basis, grh_to_bessel_h, grh_shape_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.forall_inclHFin_sub_one_iff"
  module: "New.Filling.LatticeChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LatticeChart.lean"
  lines: "40-43"
  statement_hash: "6d0c3275c82b"
  proof_hash: "91be337d42c2"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md) with $`\varrho`$ hyperbolic pairs, finite index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$, with level $`N`$. Write $`R=\mathbb A_{E,f}`$ for the ring of finite adeles with its CM involution $`x\mapsto\bar x`$, and let $`p=\bar\pi\in R^\times`$ be the conjugate generator of the split prime of $`S`$. Put $`M=\kappa\sqcup\{z\}`$ and $`B=\{0,\ldots,\varrho-1\}\sqcup(M\sqcup\{0,\ldots,\varrho-1\})`$.

Let $`k\in U(I_\kappa)`$ over $`R`$, with underlying invertible matrix $`K`$ satisfying $`K^*K=I_\kappa`$, where $`K^*`$ is the conjugate transpose. Write $`G`$ for the underlying $`B\times B`$ matrix of the image of $`k`$ in $`G^{\mathrm{lat}}_f`$ under the [finite adelic inclusion of the unitary group](../definitions/grh_incl_h_fin.md) of $`X_0`$ in the lattice basis. Let $`Q=\mathrm{diag}_{k_0}(\overline{p^{-1}})`$, the diagonal matrix with entry $`\overline{p^{-1}}`$ at $`k_0`$ and entry $`1`$ elsewhere. Let $`C=B^{\mathrm{lat}}(p)^{-1}|_{X_0}`$, the [middle base-change matrix](../definitions/grh_middle_base_change.md): the $`M\times\kappa`$ matrix whose $`\kappa`$-row block is $`\mathrm{diag}_{k_0}(\bar p)`$ and whose $`z`$-row has entry $`-p^{-1}`$ at $`k_0`$ and zero elsewhere. For every property $`P`$ of elements of $`R`$, if $`P(0)`$ holds, then

```math
\bigl(\forall a,b\in B,\ P((G-I_B)_{ab})\bigr)
\quad\Longleftrightarrow\quad
\bigl(\forall a\in M,\ \forall b\in\kappa,\ P((C((K-I_\kappa)Q))_{ab})\bigr).
```

## Proof

Assume $`P(0)`$. Let $`L=B^{\mathrm{lat}}(p)`$ be the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md) for $`\mathfrak{s}`$ and $`p`$. It is block diagonal with identity blocks on both hyperbolic index sets and a middle block $`L_M`$. In the order $`\kappa,z`$, the definition gives

```math
L_M=\begin{pmatrix}Q&0\\ c&1\end{pmatrix},
```

where $`c`$ is the row with entry $`(p\bar p)^{-1}`$ at $`k_0`$ and zero elsewhere. Write $`D=\mathrm{diag}_{k_0}(\bar p)`$ and write $`r`$ for the $`z`$-row of $`C`$, so that $`C=\binom{D}{r}`$. Since the involution preserves inverses of units, $`DQ=QD=I_\kappa`$. The row $`cD`$ is zero away from $`k_0`$ and has entry $`(p\bar p)^{-1}\bar p=p^{-1}`$ at $`k_0`$. Thus $`r=-cD`$, and block multiplication in either order gives

```math
L_M^{-1}=\begin{pmatrix}D&0\\ r&1\end{pmatrix}.
```

By the definition of the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$, the matrix $`H=\iota_{\mathfrak s,N}(K)`$ of the embedding in the standard basis acts by $`K`$ on $`\kappa`$ and by the identity on $`z`$ and both hyperbolic index sets. The [Gram matrix in the Bessel lattice basis](grh_gram_bessel_lattice_basis.md), applied using $`p\bar p=N`$ in $`R`$, gives the change from the standard Gram matrix to the lattice Gram matrix by $`L`$. The [change to lattice coordinates](../definitions/grh_to_lat_basis.md) $`g\mapsto(B^{\mathrm{lat}})^{-1}gB^{\mathrm{lat}}`$ is the inverse of the conjugation isomorphism between unitary groups, so the definition of the inclusion gives $`G=L^{-1}HL`$. Consequently $`G-I_B=L^{-1}(H-I_B)L`$.

The only possibly nonzero block of $`H-I_B`$ is the $`\kappa\times\kappa`$ block $`K-I_\kappa`$. Since $`L`$ and its inverse preserve the decomposition into the two hyperbolic index sets and $`M`$, all entries of $`G-I_B`$ outside $`M\times M`$ vanish. Inside $`M\times M`$, block multiplication gives

```math
\begin{pmatrix}D&0\\ r&1\end{pmatrix}
\begin{pmatrix}K-I_\kappa&0\\ 0&0\end{pmatrix}
\begin{pmatrix}Q&0\\ c&1\end{pmatrix}
=
\begin{pmatrix}D((K-I_\kappa)Q)&0\\ r((K-I_\kappa)Q)&0\end{pmatrix}.
```

Thus the entries on the rows $`M`$ and the columns $`\kappa`$ are exactly those of $`C((K-I_\kappa)Q)`$, and every remaining entry is zero. If $`P`$ holds on every entry of $`G-I_B`$, it holds on that submatrix by restriction. Conversely, if $`P`$ holds on that submatrix, it holds on every remaining entry by $`P(0)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LatticeChart.lean#L40-L43)

```lean
lemma forall_inclHFin_sub_one_iff (P : _ → _) : P 0 → ((∀ a b, P (((S.inclHFin k).1.1 - 1) a b)) ↔
  ∀ a b, P ((middleBaseChange 𝔰 S.piBar * ((k.1.1 - 1) * scaleAt (star S.piBar⁻¹.1) 𝔰.k₀) :) a
  b)) := by simp_all [inclHFin, toLatBasis, besselLatticeBasis, toBesselH, mul_sub, sub_mul,
  ← star_mul]; congr! 3 <;> grind
```
