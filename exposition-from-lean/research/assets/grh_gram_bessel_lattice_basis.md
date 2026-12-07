---
type: lemma
title: "Gram matrix in the Bessel lattice basis"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_lattice_basis, grh_middle_gram, grh_lat_middle_gram, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gram_besselLatticeBasis"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "45-48"
  statement_hash: "74f63d52d1ca"
  proof_hash: "5ba1b9b3781e"
---

## Statement

Let $`R`$ be a commutative ring with a star-ring involution $`r\mapsto r^*`$. Fix a shape $`\mathfrak{s}`$ consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Put $`F=\{0,\ldots,\varrho-1\}`$, $`M=\kappa\sqcup\{z\}`$, and $`I=F\sqcup M\sqcup F`$, with the two copies of $`F`$ distinguished. For an $`M`$-indexed matrix $`T`$, let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md), the $`I`$-indexed matrix
```math
J_T=\begin{pmatrix}0&0&I_F\\0&T&0\\I_F&0&0\end{pmatrix}.
```
For each unit $`p\in R^\times`$, identified with its image in $`R`$, let $`B=B^{\mathrm{lat}}(p)`$ be the invertible $`I`$-indexed [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md) for $`\mathfrak{s}`$ and $`p`$. Its columns agree with those of the identity except at $`k_0`$, where the column is $`(p^{-1})^*x_{k_0}+(pp^*)^{-1}z`$, with $`x_i`$ and $`z`$ denoting the corresponding standard coordinate vectors. The inverse in $`(pp^*)^{-1}`$ is the inverse of a unit. For every $`N\in R`$, let $`T_N=\mathrm{diag}(I_\kappa,-N)`$ be the [middle Gram matrix](../definitions/grh_middle_gram.md) and let
```math
T^{\mathrm{lat}}_{\mathfrak s}(N)=\begin{pmatrix}D&c\\c^{\mathsf T}&-N\end{pmatrix},
```
be the [lattice-basis middle Gram matrix](../definitions/grh_lat_middle_gram.md), where $`D`$ is diagonal with entry $`0`$ at $`k_0`$ and $`1`$ at every other index, and $`c`$ has entry $`-1`$ at $`k_0`$ and $`0`$ elsewhere. If $`pp^*=N`$, then
```math
B^{\mathrm H}J_{T_N}B=J_{T^{\mathrm{lat}}_{\mathfrak s}(N)},
```
where $`B^{\mathrm H}`$ is the conjugate transpose.

## Proof

By the definitions of $`B^{\mathrm{lat}}(p)`$ and of the diagonal scaling $`\mathrm{diag}_{k_0}(p)`$, $`B=\mathrm{diag}(I_F,C,I_F)`$, where $`C`$ is its restriction to the middle coordinates. Multiplication with the block matrix $`J_{T_N}`$ gives
```math
B^{\mathrm H}J_{T_N}B=\begin{pmatrix}0&0&I_F\\0&C^{\mathrm H}T_NC&0\\I_F&0&0\end{pmatrix}.
```
It remains to compute the middle block.

Write $`a=(p^{-1})^*`$ and $`b=(pp^*)^{-1}`$. The star of a unit inverse is the inverse of the starred unit, since applying star to the two inverse identities gives the two inverse identities for the starred elements. Hence $`a^*=p^{-1}`$ and, by commutativity, $`a^*a=p^{-1}(p^*)^{-1}=b`$. Also $`(pp^*)^*=(p^*)^*p^*=pp^*`$, so $`b^*=b`$. The hypothesis $`N=pp^*`$ gives $`Nb=bN=1`$.

On the indices $`\kappa\setminus\{k_0\}`$, the columns of $`C`$ are standard coordinate vectors. Their pairings for $`T_N`$ give the identity matrix, and their pairings with the two columns at $`k_0`$ and $`z`$ vanish in both orders. Indeed, those two columns are supported on $`\{k_0,z\}`$, and $`T_N`$ is diagonal. In the ordered coordinates $`(k_0,z)`$, the remaining block is
```math
\begin{pmatrix}a^*&b^*\\0&1\end{pmatrix}
\begin{pmatrix}1&0\\0&-N\end{pmatrix}
\begin{pmatrix}a&0\\b&1\end{pmatrix}
=\begin{pmatrix}a^*a-b^*Nb&-b^*N\\-Nb&-N\end{pmatrix}
=\begin{pmatrix}0&-1\\-1&-N\end{pmatrix}.
```
Here $`b^*Nb=b(Nb)=b=a^*a`$, and $`b^*N=bN=1`$. These entries, together with the identity and zero pairings on the other indices, give exactly $`C^{\mathrm H}T_NC=T^{\mathrm{lat}}_{\mathfrak s}(N)`$ by the definition of $`T^{\mathrm{lat}}_{\mathfrak s}(N)`$. Substitution yields the asserted equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L45-L48)

```lean
lemma gram_besselLatticeBasis : p * star ↑p = N → (besselLatticeBasis 𝔰 p).1ᴴ *
  (𝔰.middleGram N).splitGram * besselLatticeBasis 𝔰 p = (latMiddleGram 𝔰 N).splitGram := by
  simp [besselLatticeBasis, splitGram, middleGram]
  grind [p.mul_inv, star_mul, star_one, star_star, star_zero]
```
