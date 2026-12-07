---
type: lemma
title: "Floor subgroup membership, last frame coordinates, and Weyl equivariance of the term position"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_apply, grh_mem_floor_group, grh_coe_term_position]
uses_definitions: [grh_term_position, grh_index_x0, grh_shape_z, grh_frame_products, grh_shape_top, grh_orbit_point, grh_tail_vector, grh_weyl_elem, grh_bessel_lattice_basis, grh_weyl_on, grh_shape_2, grh_filling_2, grh_filling_classes, grh_lat_middle_gram, grh_filling_class_basis, grh_form_frame_gram, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termPosition_floorGroup_spec"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "159-173"
  statement_hash: "959028c62ee5"
  proof_hash: "32ab902642ca"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md) with $`\rho`$ hyperbolic pairs, a finite index set $`\kappa`$ for the basis $`(x_j)_{j\in\kappa}`$ of $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak{s}`$, with level $`N`$. Write $`A=\mathbb A_{E,f}`$, $`P=\bar\pi\in A^\times`$ for the conjugate generator of the split prime of $`S`$, and $`\phi\colon E\to A`$ for the canonical map. Write a bar for the involution on either ring. The filling data give $`P\bar P=N`$ in $`A`$, with $`N`$ cast to the coefficient ring wherever it occurs.

Let $`G_{\mathrm{rat}}`$ be the unitary group over $`E`$ for the Gram matrix with $`\rho`$ hyperbolic pairs $`(e_a,e_a^*)_{0\le a<\rho}`$ and middle block $`T_N=\mathrm{diag}(I_\kappa,-N)`$ in the basis $`(x_j)_{j\in\kappa},z`$. Over $`A`$, let $`B=B^{\mathrm{lat}}(P)`$ be the change-of-basis matrix whose columns are the lattice basis in standard coordinates. It replaces $`x_{k_0}`$ by $`\bar P^{-1}x_{k_0}+(P\bar P)^{-1}z`$ and leaves every other basis vector unchanged. Let $`G_{\mathrm{lat}}`$ be the finite adelic unitary group for this form in lattice coordinates, whose middle block is $`T^{\mathrm{lat}}=T^{\mathrm{lat}}_{\mathfrak s}(N)`$. In each group write $`GT(\rho)`$ for the subgroup fixing every $`e_a`$ and $`e_a^*`$.

The [class set](../definitions/grh_filling_classes.md) $`\mathcal C_S`$ is the double quotient $`\Gamma\backslash U(I_\kappa)(A)/K_c`$, where $`\Gamma`$ is the image of $`U(I_\kappa)(E)`$ in $`U(I_\kappa)(A)`$ and $`K_c`$ is the column level of $`S`$. For a class $`c`$, let $`r_c`$ be its fixed representative, and let $`H_c`$ act by $`r_c`$ on $`X_0`$ and fix $`z`$ and all hyperbolic basis vectors. For $`\gamma\in G_{\mathrm{rat}}`$, write $`\gamma_A`$ for its entrywise image under $`\phi`$. The [term position](../definitions/grh_term_position.md) $`\mathrm{pos}_S(c,c',\gamma)\in G_{\mathrm{lat}}`$ has matrix $`(H_cB)^{-1}\gamma_A(H_{c'}B)`$.

Suppose $`\sigma\in G_{\mathrm{rat}}`$ satisfies $`\sigma\in GT(\rho)`$. For every $`c,c'\in \mathcal C_S`$, set $`L=\mathrm{pos}_S(c,c',\sigma)`$, $`\omega_j=\sigma_{x_j,z}`$ for $`j\in\kappa`$, and $`t=Z(\sigma)_{\rho\rho}`$, the entry of the [frame products](../definitions/grh_frame_products.md) at the [top index](../definitions/grh_shape_top.md) $`\rho`$, the last index of the zero-indexed frame $`(e_0,\ldots,e_{\rho-1},z)`$. Then $`L\in GT(\rho)`$ and

```math
(L^{-1})^{-1}f_\rho=B^{\mathrm{lat}}(P)^{-1}\bigl(r_c^{-1}(\phi\circ\omega)-(P\bar P)^{-1}\phi(t)z\bigr),
\qquad
N\sum_{j\in\kappa}\overline{\omega_j}\,\omega_j=t\bar t-N^2.
```

Here $`g^{-1}f_\rho=g^{-1}z`$ is the [moved frame vector](../definitions/grh_orbit_point.md) in lattice coordinates, and the right-hand side is the [tail vector](../definitions/grh_tail_vector.md), the lattice-coordinate column of $`\sum_{j\in\kappa}v_jx_j-(P\bar P)^{-1}\phi(t) z`$ with $`v=r_c^{-1}(\phi\circ\omega)`$. The second identity is in $`E`$. Finally, for every $`p\colon\mathbb N\to E^\times`$, let $`p_A(a)=\phi^\times(p(a))`$, where $`\phi^\times`$ is the induced map on units. Then

```math
\mathrm{pos}_S\bigl(c,c',w_{T_N,\rho}(p)\sigma\bigr)=w_{T^{\mathrm{lat}},\rho}(p_A)L.
```

Here $`w_{T,\rho}(q)`$ is the [Weyl element](../definitions/grh_weyl_elem.md) of length $`\rho`$. For each $`0\le a<\rho`$ it sends $`e_a`$ to $`q(a)e_a^*`$ and $`e_a^*`$ to $`\overline{q(a)}^{-1}e_a`$, and it fixes the middle block. On the left it acts in standard coordinates over $`E`$, and on the right it acts in lattice coordinates over $`A`$.

## Proof

Write $`J`$ for the standard Gram matrix over $`E`$, and let $`M`$ be the middle block spanned by $`(x_j)_{j\in\kappa}`$ and $`z`$. The formula for $`B`$ is the definition of the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md). In the new basis the replacement vector has norm $`(P\bar P)^{-1}-N(P\bar P)^{-2}=0`$, and its pairing with $`z`$ is $`-N(P\bar P)^{-1}=-1`$, since $`P\bar P=N`$. The other $`x_j`$ still have identity Gram matrix and are orthogonal to the replacement vector and $`z`$. The norm of $`z`$ is still $`-N`$, and the hyperbolic pairs retain their original Gram matrix. This gives the [lattice-basis middle Gram matrix](../definitions/grh_lat_middle_gram.md) $`T^{\mathrm{lat}}_{\mathfrak s}(N)`$ with the same hyperbolic blocks. By the definition of the [class basis matrix](../definitions/grh_filling_class_basis.md) $`B_c=H_cB`$ and the [matrix of a term position](grh_coe_term_position.md), the matrix of the term position of any $`\gamma\in G_{\mathrm{rat}}`$ is $`B^{-1}H_c^{-1}\gamma_A H_{c'}B`$. Each of $`B`$, $`H_c`$, and $`H_{c'}`$ preserves $`M`$ and is the identity on the hyperbolic summand.

By the [entrywise criterion for membership in the floor subgroup](grh_mem_floor_group.md), the hyperbolic columns of $`\sigma`$ are the corresponding identity columns. By the [identity entries in the low-floor columns and hyperbolic rows](grh_floor_group_apply.md), its hyperbolic rows are also the corresponding identity rows, since every hyperbolic index has floor strictly below $`\rho`$. In particular, $`\sigma z`$ belongs to $`M`$. The term-position formula also shows that $`L`$ fixes every hyperbolic basis vector, because each factor fixes every such vector. Applying the entrywise criterion in lattice coordinates gives $`L\in GT(\rho)`$.

Put $`a=\sigma_{z,z}`$. The last frame index selects $`z`$. The definition of the [frame Gram matrix](../definitions/grh_form_frame_gram.md) and the $`z`$-row of $`J`$ give $`t=(J\sigma)_{z,z}=-Na`$. The standard-coordinate column of $`\sigma z`$ therefore has $`X_0`$ entries $`\omega_j`$ and $`z`$ entry $`a`$. Since $`Bz=z`$ and $`H_{c'}z=z`$, the moved frame vector of $`L^{-1}`$ is

```math
Lz=B^{-1}H_c^{-1}\sigma_A z
=B^{-1}\left(\sum_{j\in\kappa}[r_c^{-1}(\phi\circ\omega)]_j x_j+\phi(a)z\right).
```

The identity $`P\bar P=N`$ in $`A`$ makes $`N`$ a unit there, and $`\phi(t)=-N\phi(a)`$ gives $`\phi(a)=-(P\bar P)^{-1}\phi(t)`$. Substitution gives the stated tail vector.

Taking the $`(z,z)`$ entry of $`\sigma^*J\sigma=J`$, where $`\sigma^*`$ is the conjugate transpose, yields

```math
\sum_{j\in\kappa}\overline{\omega_j}\,\omega_j-N\bar a a=-N.
```

Only the middle block contributes because the hyperbolic entries of $`\sigma z`$ vanish. Multiply by $`N`$ and use $`t=-Na`$ and $`\bar N=N`$ to get the identity in $`E`$.

For any $`p\colon\mathbb N\to E^\times`$, the definition of the Weyl element gives $`(w_{T_N,\rho}(p))_A=w_{T^{\mathrm{lat}},\rho}(p_A)`$ entry by entry. Indeed, $`\phi`$ preserves conjugation and carries inverses of units to inverses. The resulting matrix acts as the identity on $`M`$ and preserves the hyperbolic summand. It therefore commutes with $`(H_cB)^{-1}`$, which preserves $`M`$ and acts as the identity on the hyperbolic summand. Applying the term-position formula to $`w_{T_N,\rho}(p)\sigma`$ and using this commutation gives

```math
(H_cB)^{-1}w_{T^{\mathrm{lat}},\rho}(p_A)\sigma_A(H_{c'}B)
=w_{T^{\mathrm{lat}},\rho}(p_A)(H_cB)^{-1}\sigma_A(H_{c'}B)
=w_{T^{\mathrm{lat}},\rho}(p_A)L.
```

Both sides are elements of $`G_{\mathrm{lat}}`$, so equality of their matrices proves the asserted equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L159-L173)

```lean
lemma termPosition_floorGroup_spec {σ} (u :
  σ ∈ GT 𝔰.ϱ) c c' : let L := S.termPosition c c' σ; let φ := algebraMap E (𝔸f E)
    let ω j := σ.1.1 (𝔰.indexX₀ j) 𝔰.z
    let t := S.frameProducts σ 𝔰.top 𝔰.top; L ∈ GT 𝔰.ϱ ∧ orbitPoint 𝔰.top L⁻¹ = tailVector S.piBar
      (φ t) (c.out⁻¹.1.1 *ᵥ φ ∘ ω) ∧ S.N * star ω ⬝ᵥ ω = t * star t - S.N ^ 2 ∧ ∀ p,
      S.termPosition c c' (weylElem 𝔰.ϱ p * σ) = weylElem 𝔰.ϱ (Units.map φ ∘ p) * L := by
  have := floorGroup_apply u; simp [Sum.forall] at this
  refine ⟨by simp [mem_floorGroup, Sum.forall, this], ?_, ?_, ?_⟩
  · simp [orbitPoint, tailVector, ← mulVec_mulVec, -mulVec_single, -besselLatticeBasis]
    congr; simp [funext_iff, Sum.forall, splitGram, middleGram, mulVec, ← piBar_mul_star,
      ← mul_assoc, ← star_mul, this]
  · have := congr(diag $(σ.2) 𝔰.z)
    simp_all [middleGram, splitGram]; grind
  simp [Subtype.ext_iff, ← mul_assoc, Units.ext_iff, Sum.forall, weylElem, weylOn]
  bound
```
