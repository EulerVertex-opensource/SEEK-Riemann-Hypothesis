---
type: definition
title: "Pair invariant from the common-link discriminant and two lattice indices"
status: draft
depends_on: [grh_lattice_disc, grh_common_link, grh_frame_value_index, grh_term_position, grh_saturation_index, grh_filling_classes, grh_rat_to_fin, grh_lat_middle, grh_sublattice_basis, grh_gen_index_2, grh_form_frame_gram, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.pairInvariant"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "353-354"
  statement_hash: "b73c3fce551e"
  proof_hash: "4f477226d9e6"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding inducing each infinite place. Assume that $`E`$ contains a primitive root of unity of order $`5040`$. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum of shape $`\mathfrak s`$ over $`E`$, with prime parameter $`N`$. Write $`A=\mathbb A_{E,f}`$ for the finite adeles and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place.

Take $`c,c'\in\mathcal C_S`$, the [class set](grh_filling_classes.md): the double cosets of the finite adelic unitary group of the identity form on $`X_0=E^\kappa`$, with the rational unitary group acting on the left and the column level of $`S`$ on the right. Take $`\gamma,\gamma'\in G_S(E)`$, the unitary group over $`E`$ of the form given by $`\rho`$ hyperbolic pairs and the middle block $`\mathrm{diag}(I_\kappa,-N)`$ on $`X_0\oplus Ez`$. Let $`V`$ be the [common link](grh_common_link.md) and $`k`$ the [finite adelic position](grh_term_position.md):

```math
V=\mathrm{link}^\circ(\gamma,\gamma')\subseteq X_0,
\qquad k=\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}\in G^{\mathrm{lat}}_f.
```

Here $`h_c`$ and $`h_{c'}`$ are the images of the chosen double-coset representatives, and $`\gamma_f`$ is the [finite adelic image](grh_rat_to_fin.md) of $`\gamma`$ expressed in the lattice basis. To describe $`V`$, let $`X=\mathrm{span}_E(e_1,\ldots,e_\rho)`$ be the standard isotropic subspace. The link of $`g`$ consists of the pairs $`([y],[g^{-1}y])`$ in $`(X^\perp/X)^2`$ with $`y\in X^\perp\cap(gX)^\perp`$. In the middle-coordinate identification $`X^\perp/X\cong X_0\oplus Ez`$, the common link consists of the first coordinates $`x`$ for which there exists $`x'\in X_0`$ such that the pair $`(x,x')`$ belongs to both links.

The pair invariant, denoted $`\Pi_{c,c'}(\gamma,\gamma')`$, has value in $`\mathbb R`$ and is

```math
\Pi_{c,c'}(\gamma,\gamma')
 = \mathrm{disc}(L_c\cap V)\,
   o_c(k,1,V)\,
   \mathrm{sat}(k),
```

the product of the [lattice discriminant](grh_lattice_disc.md), the [frame-value index](grh_frame_value_index.md) and the [saturation index](grh_saturation_index.md), where the two natural-number indices are viewed in $`\mathbb R`$. The factors use the following data. Set $`C=B_c^{-1}|_{X_0}`$, the class coordinates restricted to $`X_0`$, and $`J=T^{\mathrm{lat}}_{S,A}`$, the [middle Gram matrix in the lattice basis](grh_lat_middle.md). Let $`m=B_C(V)`$ be the [chosen adelic basis matrix](grh_sublattice_basis.md) of $`V`$, selected using the left-inverse identity $`(C^*J)C=I`$. Its columns are indexed by $`\{0,\ldots,\dim_E V-1\}`$, and $`m`$ is the entrywise adelic image of an $`E`$-basis matrix of $`V`$ multiplied on the right by an invertible adelic matrix. The matrix $`Cm`$ has integral entries and a left inverse with integral entries. The first factor is $`\sqrt{\mathrm{ind}_A(\det(m^*m))}`$, with $`\mathrm{ind}_A`$ the [generalised index](grh_gen_index_2.md) and the real square root taking value zero on negative inputs. Here $`^*`$ denotes conjugate transpose.

For an adelic matrix $`B`$, write $`\mathrm{col}_{\widehat{\mathcal O}_E}(B)`$ for its integral column span and $`\mathrm{col}_A(B)`$ for its adelic column span. Put $`f=(e_1,\ldots,e_\rho,z)`$. Let $`Z_k=Z_J(k)`$ be the [frame Gram matrix](grh_form_frame_gram.md), obtained by restricting the full lattice Gram matrix times $`k`$ to the frame rows and columns. Let $`Z_{k,X}`$ be its first $`\rho`$ rows with all columns, and let $`F_k`$ be the matrix of the middle coordinates of $`kf`$. Then

```math
\begin{aligned}
M'&=\mathrm{col}_{\widehat{\mathcal O}_E}(Z_{k,X}^*),
& M&=\mathrm{col}_{\widehat{\mathcal O}_E}(F_k^*JCm),\\
o_c(k,1,V)&=[M:M\cap M'].
\end{aligned}
```

Let $`B_k`$ have columns $`e_1,\ldots,e_\rho,ke_1,\ldots,ke_\rho`$ in the full lattice basis, and let $`\Lambda_0=\widehat{\mathcal O}_E^{I_{\mathrm{Bessel}}}`$ in that basis, where $`I_{\mathrm{Bessel}}`$ is the [Bessel basis index set](grh_bessel_index.md). The last factor is

```math
\mathrm{sat}(k)
 = [\Lambda_0\cap\mathrm{col}_A(B_k):
     (\Lambda_0\cap\mathrm{col}_A(B_k))\cap
      \mathrm{col}_{\widehat{\mathcal O}_E}(B_k)].
```

Both indices are additive-group indices, with value $`0`$ when the index is infinite. The adelic position $`k`$ uses $`\gamma`$, and the common link $`V`$ uses both $`\gamma`$ and $`\gamma'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L353-L354)

```lean
/-- The product disc(L_c ∩ T)·o·𝔡, where T = `commonLink` γ γ', k = h_c⁻¹γh_c', o =
`Filling.frameValueIndex` for k, a = 1, V = T, and 𝔡 = `Filling.saturationIndex` k. -/
def pairInvariant c c' γ γ' := S.latticeDisc c (commonLink γ γ') * S.frameValueIndex c
  (S.termPosition c c' γ) 1 (commonLink γ γ') * S.saturationIndex (S.termPosition c c' γ)
```
