---
type: definition
title: "Weight of a pair of filling terms"
status: draft
depends_on: [grh_filling_classes, grh_filling_g_2, grh_count_weight, grh_lattice_disc, grh_shape_k, grh_inv_pow_weight, grh_g_idele, grh_frame_value_index, grh_saturation_index, grh_filling_g_fin, grh_lat_middle, grh_term_position, grh_tail_scale, grh_reduced_image, grh_class_coord_x0, grh_sublattice_basis, grh_gen_index_2, grh_sublattice_disc, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termWeight"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "380-383"
  statement_hash: "a0166787e14a"
  proof_hash: "0b59ba9cfc03"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place inducing that place. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum of this shape over $`E`$, with prime $`N`$ and real parameter $`b`$. Write $`k=|\kappa|`$ for the [number of indices](grh_shape_k.md) of $`\mathfrak s`$, $`X_0=E^\kappa`$, $`A=\mathbb A_{E,f}`$ for the finite adele ring, and $`O=\widehat{\mathcal O}_E\subset A`$ for the subring of integral finite adeles. Write $`\mathcal C_S`$ for the finite [double coset set](grh_filling_classes.md) $`\Gamma_f\backslash G_f/K_c`$ for the standard hermitian form on $`X_0`$, where $`\Gamma_f`$ is the finite adelic image of the rational unitary group and $`K_c`$ is the column level of $`S`$.

In order, the arguments are $`j\in\{0,\ldots,\varrho+1\}`$, $`i\in\mathbb N`$, $`c\in\mathcal C_S`$, $`p,p'\in\mathcal C_S\times G_S(E)`$, and an $`E`$-linear subspace $`V\subseteq X_0`$. Here $`G_S(E)`$ is the [unitary group](grh_filling_g_2.md) over $`E`$ of the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(1_{\kappa},-N)`$. The group $`G^{\mathrm{lat}}_f`$ is the [unitary group](grh_filling_g_fin.md) over $`A`$ with the same hyperbolic blocks and middle Gram matrix $`T=T^{\mathrm{lat}}_{S,\mathbb A_f}`$ [in the lattice basis](grh_lat_middle.md). For a term $`t=(d,\gamma)`$ set $`u_c(t)=\mathrm{pos}_S(c,d,\gamma)\in G^{\mathrm{lat}}_f`$, the [finite adelic position](grh_term_position.md) $`h_c^{-1}\gamma_f h_d`$.

For additive submodules $`B_1,B_2`$ of a common ambient module, write $`[B_2:B_1\cap B_2]`$ for the index of $`B_1\cap B_2`$ in $`B_2`$, with value $`0`$ if the index is infinite. Set $`g=g_0g_1`$, the product of the two level primes of $`S`$, viewed as a [finite idèle](grh_g_idele.md) via the diagonal embedding, and let $`I_j=\mathrm{Fin}(\varrho)_{< j}=\{a\in\{0,\ldots,\varrho-1\}:a< j\}`$ be the set of indices below $`j`$. Define $`Q_j=[O^{I_j}:gO^{I_j}\cap O^{I_j}]`$. There are $`\min(j,\varrho)`$ coordinates in $`I_j`$, so $`Q_j=[O:gO]^{\min(j,\varrho)}`$ with the natural-number index convention and $`Q_j=1`$ when $`I_j`$ is empty.

Let $`f`$ be the number of infinite places of $`E`$ and let $`\tau_S=b^{kf/4}`$ be the [tail scale](grh_tail_scale.md), with real exponent $`kf/4`$. Use the real [count weight](grh_count_weight.md) $`M_i`$ of $`S`$. Its factor $`|\overline{\mathsf S}|`$ is the cardinality of the [reduced image](grh_reduced_image.md) of the full subgroup of $`G^{\mathrm{lat}}_f`$ consisting of those $`s`$ for which $`sf_a-f_a\in\mathrm{span}_A\{f_b:b< a\}`$ for every $`0\le a\le\varrho`$, where $`(f_0,\ldots,f_{\varrho})=(e_1,\ldots,e_{\varrho},z)`$. This [membership criterion](../assets/grh_mem_bessel_s_iff_frame_image.md) applies over the finite adeles $`A`$ with their involution and the lattice-basis middle form $`T`$. Thus

```math
M_i=\frac{|\overline{\mathsf S}|\,|\mathcal C_S|}{N^{kf}}(2\tau_S^2)^i.
```

Write $`H=B_c^{-1}|_{X_0}`$ for the [matrix of the standard basis](grh_class_coord_x0.md) of $`X_0`$ in the middle lattice coordinates of class $`c`$. It is the middle change-of-basis matrix for the conjugate generator $`\bar\pi`$ of $`S`$ multiplied by the matrix of the inverse of the chosen representative of $`c`$. The identity $`H^*TH=1`$ supplies the left inverse $`H^*T`$ used in the sublattice construction, where $`*`$ denotes conjugate transpose. Let $`m=B_H(V)`$ be the [adelic basis matrix](grh_sublattice_basis.md) selected for this left inverse and $`V`$. It has $`\dim_E V`$ columns, is the product of the adelic image of a basis matrix of $`V`$ and an invertible adelic matrix, and $`Hm`$ has integral entries and an integral left inverse. The real [lattice discriminant](grh_lattice_disc.md) is

```math
\mathrm{disc}(L_c\cap V)=\sqrt{\mathrm{ind}_A\!\left(\det(m^*m)\right)},
```

where $`\mathrm{ind}_A`$ is the [generalised index](grh_gen_index_2.md) used by the [sublattice discriminant](grh_sublattice_disc.md) $`\mathrm{disc}(L_H\cap V)`$, and the real square root is zero on negative inputs.

Write $`\mathrm{col}_O(B)`$ for the $`O`$-span of the columns of $`B`$. For $`u\in G^{\mathrm{lat}}_f`$, let $`Z(u)`$ be the submatrix of $`J u`$ with rows and columns indexed by the frame $`(e_1,\ldots,e_{\varrho},z)`$, where $`J=J_T`$ is the full Gram matrix with middle block $`T`$. Let $`Z_X(u)`$ be the first $`\varrho`$ rows of $`Z(u)`$. Let $`F(u)`$ be the matrix of middle coordinates of $`u e_1,\ldots,u e_{\varrho},uz`$. The [frame value index](grh_frame_value_index.md) at unit parameter $`1`$ is

```math
o_c(u,1,V)=\left[\mathrm{col}_O(F(u)^*THm):\mathrm{col}_O(Z_X(u)^*)\cap\mathrm{col}_O(F(u)^*THm)\right].
```

Let $`P(u)`$ be the matrix with columns $`e_1,\ldots,e_{\varrho},u e_1,\ldots,u e_{\varrho}`$, and let $`I_{\mathrm{Bessel}}`$ be the [Bessel index set](grh_bessel_index.md), the index set of the full space. Put $`L(u)=O^{I_{\mathrm{Bessel}}}\cap\mathrm{col}_A(P(u))`$. The [saturation index](grh_saturation_index.md) is

```math
\mathrm{sat}(u)=\left[L(u):\mathrm{col}_O(P(u))\cap L(u)\right].
```

Let $`\iota\colon\mathbb R\to[0,\infty]`$ be the map that sends $`x`$ to $`\max(x,0)`$. We write $`\mathsf w^{\mathrm{term}}_{j,i}(c;p,p';V)`$ for the term weight, the extended nonnegative real number

```math
\mathsf w^{\mathrm{term}}_{j,i}(c;p,p';V)
=\iota(M_i^{-1})\Bigl(\iota((\mathrm{disc}(L_c\cap V)^{k+1})^{-1})
\bigl(\iota(((Q_j\,o_c(u_c(p),1,V))^k)^{-1})\,\iota((\mathrm{sat}(u_c(p'))^k)^{-1})\bigr)\Bigr).
```

The index values in the last two factors are viewed as real numbers before inversion. Every inverse in the formula is taken in $`\mathbb R`$, where $`0^{-1}=0`$. The converted factors are multiplied in $`[0,\infty]`$.

The field inverses, real square root, and natural-number cardinalities of the quotient groups defining the indices use items 1, 5, and 13, respectively, of the [total-function conventions](grh_formalization_conventions.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L380-L383)

```lean
/-- The weight M_i⁻¹·disc(L_c ∩ V)^(−k−1)·([Ô : gÔ]^min(j,ϱ)·o)^(−k)·𝔡^(−k), with M_i =
`Filling.countWeight` i, o = `Filling.frameValueIndex` (a = 1) at the term p, 𝔡 =
`Filling.saturationIndex` at the term p'. -/
def termWeight i c (p p' : S.Classes × S.G E) V :=
  .ofReal (S.countWeight i)⁻¹ * (.ofReal (S.latticeDisc c V ^ (𝔰.k + 1))⁻¹ *
  (S.invPowWeight c (submoduleIndex (S.gIdele • intVectors (Ô E) (IndexBelow j)) (intVectors ..) *
  S.frameValueIndex c · 1 V) p * S.invPowWeight c S.saturationIndex p'))
```
