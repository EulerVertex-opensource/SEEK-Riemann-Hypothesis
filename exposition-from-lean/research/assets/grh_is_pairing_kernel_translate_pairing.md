---
type: lemma
title: "A Weyl-translated Bessel pairing is a pairing kernel"
status: draft
source:
  kind: note
depends_on: [grh_ae_desc_conv_mem, grh_ae_floor_measure_mem, grh_upper_measure_is_near_le, grh_floor_mass_le_one, grh_has_fibre_bound_floor_quadric, grh_unipotent_below_le_bessel_u, grh_conj_mem_unipotent_below, grh_superdiag_conj_eq, grh_bessel_frame_cast_succ, grh_weyl_elem_mul_left_comm, grh_of_floor_group_mul]
uses_definitions: [grh_is_bessel, grh_is_pairing_kernel, grh_translate_pairing, grh_simple_root_sum, grh_place_2, grh_split_gram, grh_level_2, grh_gauge, grh_bessel_u, grh_floor_measure, grh_upper_measure, grh_is_near, grh_floor_mass_le]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.isPairingKernel_translatePairing"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "231-251"
  statement_hash: "9578371c9c3a"
  proof_hash: "614663c42b4c"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$, with unitary additive character $`\psi`$. Let $`\iota`$ and $`I`$ be finite index types, let $`m\in\mathbb N`$, and let $`\mathfrak s`$ be a shape of hyperbolic rank $`\varrho`$. Let $`T`$ be an $`A`$-valued matrix indexed by the middle basis of $`\mathfrak s`$, and assume its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G`$ for the unitary group of $`J_T`$. Fix a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, with box $`B_{\mathrm{box}}`$, and let $`\eta\in A`$ be the underlying ring element of the inverse of the unit $`g_F`$ of $`F`$. Fix maps $`W,W'\colon G\to\mathbb C^I`$ and a [gauge](../definitions/grh_gauge.md) $`\Gamma`$ for $`F`$, with parameter $`\Lambda`$ and size sets $`B_i`$.

Assume that $`W`$ is cut for $`F`$ and $`W'`$ is a [Bessel function](../definitions/grh_is_bessel.md) of frequency $`\eta`$. Thus both maps are strongly measurable and globally norm-bounded, and for each $`B\in\{W,W'\}`$, every $`u`$ in the [block unitriangular subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$, and every $`x\in G`$, one has $`B(ux)=\psi(\eta\,\sigma_T(u))B(x)`$. Here $`\sigma_T(a)`$ is the [sum of the consecutive superdiagonal entries](../definitions/grh_simple_root_sum.md) of $`a`$ on the ordered frame $`(e_1,\ldots,e_\varrho,z)`$. The cut condition further says that whenever $`W(x)\ne0`$, there exists $`u\in\mathsf U`$ such that $`ux\in B_{\mathrm{box}}`$.

For every $`j\in\mathbb N`$ and every $`p,q\colon\mathbb N\to A^\times`$, put $`d=w_j(q)^{-1}w_j(p)`$. The Weyl element $`w_j(p)`$ sends $`e_{a+1}`$ to $`p(a)e^*_{a+1}`$ and $`e^*_{a+1}`$ to $`\overline{p(a)}^{-1}e_{a+1}`$ for $`0\le a<\min(j,\varrho)`$ and fixes the remaining basis vectors. Define $`k(x,y)=\langle W(x),W'(dy)\rangle_{\mathbb C}`$, the [translate pairing](../definitions/grh_translate_pairing.md) $`\langle W,W'\rangle_d`$, with the inner product conjugate-linear in its first argument. Then $`k`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$.

Explicitly, let $`H_l`$ be the subgroup of $`G`$ fixing the basis below floor $`l`$, let $`\mathcal N_{< l}`$ be the block-unipotent subgroup below floor $`l`$, and let $`Q_l`$ be the subgroup unitriangular on the first $`l`$ frame vectors. Let $`\theta_l`$ be the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at $`l`$ and let $`\theta_{\ge l}=\theta_{\varrho+1}*\cdots*\theta_l`$ for $`l\le\varrho+1`$ be the [upper measure](../definitions/grh_upper_measure.md), with $`\theta_{\ge l}=\delta_1`$ for $`l\ge\varrho+2`$. Set

```math
K_l(x,y)=\int_G k(\sigma x,\sigma y)\,d\theta_{\ge l}(\sigma).
```

The conclusion asserts that $`k`$ is jointly measurable and that, for every $`l\in\mathbb N`$, $`u,v\in\mathcal N_{< l}`$, and $`x,y\in G`$,

```math
K_{l+1}(ux,vy)=\psi\!\left(\eta\bigl[\sigma_T(dvd^{-1})-\sigma_T(u)\bigr]\right)K_{l+1}(x,y).
```

It also asserts that $`dsd^{-1}=s`$ for every $`s\in H_j`$, that for every $`l\in\mathbb N`$ there is a finite $`C_l\in[0,\infty)`$ such that

```math
\int_G^{\!-}|k(\sigma x,\sigma y)|\,d\theta_{\ge l}(\sigma)\le C_l\qquad(x,y\in G),
```

and that for every $`l\in\mathbb N`$ and $`x,y\in G`$, if $`K_l(x,y)\ne0`$ then $`Q_lx\cap B_{\mathrm{box}}\ne\varnothing`$. The integral defining $`K_l`$ uses the convention that the Bochner integral of a nonintegrable integrand is zero. The asserted norm bound ensures integrability here.

## Proof

Fix $`j,p,q`$. The space $`\mathbb C^I`$ has its finite-dimensional Euclidean norm. Strong measurability of $`W`$ and $`W'`$ implies measurability, left multiplication by $`d`$ is continuous on $`G`$, and the complex inner product is continuous. Composing these maps with the coordinate projections on $`G\times G`$ proves joint measurability of $`k`$.

Each $`\theta_l`$ is s-finite and almost every element for $`\theta_l`$ lies in $`H_l`$, by [almost-everywhere membership in the floor subgroup](grh_ae_floor_measure_mem.md). Applying [almost-everywhere membership under descending convolution](grh_ae_desc_conv_mem.md) gives $`\sigma\in H_l`$ for $`\theta_{\ge l}`$-almost every $`\sigma`$. This also applies to the empty convolution, since its mass is at the identity.

Choose nonnegative uniform norm bounds $`M,M'`$ for $`W,W'`$. For $`x\in G`$ let $`E_x=\{\sigma\in G:\sigma x\text{ is near at }\varrho+2\}`$, where $`h`$ is [near](../definitions/grh_is_near.md) at $`i`$ when $`Q_i h\cap B_{\mathrm{box}}\ne\varnothing`$. If $`k(\sigma x,\sigma y)\ne0`$, then $`W(\sigma x)\ne0`$, so, since a cut function is nonzero only at near points, $`\sigma\in E_x`$. Cauchy–Schwarz bounds the absolute value of the integrand by $`MM'`$. The nonnegative integral may therefore be restricted to $`E_x`$, which contains the support of the integrand, and is at most $`MM'\theta_{\ge l}(E_x)`$, with multiplication in the extended nonnegative reals.

Put $`n=\varrho+1`$. For every $`b\in\{0,\ldots,n-1\}`$, the [fibre bound for the floor quadric measure](grh_has_fibre_bound_floor_quadric.md) at size $`7`$ gives the fibre bound $`\Lambda^{99n(7+6)}`$. Applying [the uniform floor-mass bound from a fibre bound at size seven](grh_floor_mass_le_one.md) shows that the constant function $`1`$ has floor-$`b`$ [mass at most](../definitions/grh_floor_mass_le.md) $`V`$, with the same bound for every $`b`$, where

```math
V=\Lambda^{99n(7+6)}\,\mathrm{vol}(B_{11})^{|\iota|}.
```

In other words, for every $`x`$, the $`\theta_b`$-mass of the set of $`\sigma`$ for which $`\sigma x`$ is near at $`b+1`$ is at most $`V`$. The volume factor is finite because the gauge axiom $`\mathrm{vol}(B_j)\le\Lambda^{j+1}`$ bounds it before exponentiation by $`\Lambda^{12}`$, and the gauge axioms give $`\Lambda<\infty`$. Now the [upper convolution mass bound from uniform floor bounds](grh_upper_measure_is_near_le.md) gives $`\theta_{\ge l}(E_x)\le V^{\max(n-l,0)}`$. Thus one can take $`C_l=MM'V^{\max(n-l,0)}`$, independently of $`x,y`$. This includes the exponent-zero case. The integrand defining $`K_l`$ is measurable by joint measurability and continuity of the two right translations. A measurable complex-valued function is strongly measurable, and the finite norm integral therefore gives Bochner integrability.

To prove the transformation law, fix $`l\in\mathbb N`$, $`u,v\in\mathcal N_{< l}`$, and $`x,y\in G`$. For $`\theta_{\ge l+1}`$-almost every $`\sigma`$ we have $`\sigma\in H_{l+1}\subseteq H_l`$. Set $`u_\sigma=\sigma u\sigma^{-1}`$ and $`v_\sigma=\sigma v\sigma^{-1}`$. Since [conjugation by the floor stabilizer preserves the unitriangular subgroup](grh_conj_mem_unipotent_below.md), both elements belong to $`\mathcal N_{< l}`$, and since [the unipotent subgroup below a floor lies in the Bessel unipotent subgroup](grh_unipotent_below_le_bessel_u.md), they belong to $`\mathsf U`$. The matrix of $`d`$ is diagonal. Conjugation by a diagonal matrix with unit diagonal entries preserves the block upper unitriangular conditions defining $`\mathsf U`$. In particular, $`dv_\sigma d^{-1}`$ belongs to that subgroup as well.

By [conjugation invariance of the Bessel-frame superdiagonal entry](grh_superdiag_conj_eq.md), the frame superdiagonal entries of $`u_\sigma`$ equal those of $`u`$, and those of $`v_\sigma`$ equal those of $`v`$. Hence $`\sigma_T(u_\sigma)=\sigma_T(u)`$. On any frame superdiagonal entry with row $`a`$ and column $`b`$, conjugation by $`d`$ multiplies that entry by $`d_{aa}d_{bb}^{-1}`$. The entrywise equality for $`v_\sigma`$ and $`v`$ therefore gives $`\sigma_T(dv_\sigma d^{-1})=\sigma_T(dvd^{-1})`$.

The identities $`\sigma ux=u_\sigma\sigma x`$ and $`d\sigma vy=(dv_\sigma d^{-1})d\sigma y`$ allow the two Bessel laws to be applied inside the inner product. The first scalar is conjugated and the second scalar is unchanged. Since the values of $`\psi`$ have modulus one, conjugating a value of $`\psi`$ inverts it. Additivity of the character and distributivity in $`A`$ now give

```math
k(\sigma ux,\sigma vy)=\psi\!\left(\eta\bigl[\sigma_T(dvd^{-1})-\sigma_T(u)\bigr]\right)k(\sigma x,\sigma y)
```

for $`\theta_{\ge l+1}`$-almost every $`\sigma`$. Integrating the equality and pulling the constant scalar outside the integral proves the claimed law.

For $`s\in H_j`$, [commutation of Weyl elements with the floor subgroup](grh_weyl_elem_mul_left_comm.md) shows that $`w_j(p)`$ and $`w_j(q)^{-1}`$ each commute with $`s`$. Their product $`d`$ thus commutes with $`s`$, giving $`dsd^{-1}=s`$.

Finally, fix $`l,x,y`$ and suppose $`Q_lx\cap B_{\mathrm{box}}=\varnothing`$. For $`\theta_{\ge l}`$-almost every $`\sigma`$ we have $`\sigma\in H_l`$. If $`W(\sigma x)\ne0`$ at such an element, then, since $`W`$ is cut, $`\sigma x`$ is near at $`l`$. [Removing a left floor-group factor from a near element](grh_of_floor_group_mul.md), with both floor indices equal to $`l`$, shows that $`x`$ is near at $`l`$, contrary to the supposition. Hence $`W(\sigma x)=0`$ almost everywhere, and so $`k(\sigma x,\sigma y)=0`$ almost everywhere. Therefore $`K_l(x,y)=0`$. The contrapositive proves the last pairing-kernel condition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L231-L251)

```lean
/-- For W cut, W' Bessel of frequency 1/g and 𝗍 = w_q⁻¹w_p, the kernel (y, y') ↦ ⟨Wy, W'(𝗍y')⟩
satisfies `Level.IsPairingKernel` at floor j, with twisting element 𝗍. -/
lemma Gauge.isPairingKernel_translatePairing (hk' : P.IsBessel W' F.g⁻¹) j p q :
  F.IsPairingKernel j (translatePairing W W' (weylRatio j p q)) (weylRatio j p q) := by
  obtain ⟨⟨_, C, b⟩, _, _, b'⟩ := hk.1.1, hk'.1
  refine ⟨by fun_prop, @fun l u v a b g y ↦ .trans (integral_congr_ae
    ((ae_descConv_mem ae_floorMeasure_mem).mono fun σ c ↦ ?_)) (integral_const_mul ..),
    fun s a ↦ by simp [weylRatio, weylElem_mul_left_comm a], fun l ↦ ⟨_, ?_, fun g y ↦ by
    grw [← setLIntegral_eq_of_support_subset, (ofReal_norm _).ge, norm_inner_le_norm, b,
      le_abs_self C, b', setLIntegral_const,
      upperMeasure_isNear_le (Γ.floorMassLe_one · Γ.hasFibreBound_floorQuadric) l g, Γ.volume_le]
    exact fun _ _ ↦ hk.isNear_of_ne_zero (by aesop)⟩, Not.imp_symm fun n ↦ integral_eq_zero_of_ae
    ((ae_descConv_mem ae_floorMeasure_mem).mono fun _ a ↦ by simp [by_contra (n <|
    hk.isNear_of_ne_zero · |>.of_floorGroup_mul a)])⟩
  dsimp
  rw [(congrArg W (by simp)).trans (hk.law _ (unipotentBelow_le_besselU (conj_mem_unipotentBelow c
    (by grind : u ∈ _))) (σ * g)), (congrArg W' (by simp [weylRatio])).trans (hk'.law ((weylRatio j
    q p)⁻¹ * (σ * v * σ⁻¹) * _) (conj_mem_unitriangular (by simp) (unipotentBelow_le_besselU
    (conj_mem_unipotentBelow c (by grind)))) (weylRatio j p q * (σ * y)))]
  simp [mul_sub, ψ.map_sub_eq_div, ← inv_eq_conj, simpleRootSum,
    ← superdiag_conj_eq _ c, *, -besselFrame_castSucc, -mul_assoc]
  ring
  finiteness [Γ.one_le_c_and_ne_top.2]
```
