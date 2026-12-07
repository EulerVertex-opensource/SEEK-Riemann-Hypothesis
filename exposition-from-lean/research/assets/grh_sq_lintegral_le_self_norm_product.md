---
type: lemma
title: "Squared nonnegative integral bound by the gauge self-norm product"
status: draft
source:
  kind: note
depends_on: [grh_is_pairing_kernel_self, grh_is_pairing_kernel_translate_pairing, grh_lintegral_stack_measure_mul_left, grh_stack_measure_zero_eq, grh_lintegral_mul_inv_weight_le, grh_weyl_elem_mul_left_comm, grh_mem_unitri_group_of_mem_floor_group, grh_measurable_weighted_square_sum, grh_weighted_square_sum_invariant_support, grh_measurable_set_is_near, grh_is_near_mul_iff, grh_floor_weight_mul_left, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite, grh_self_norm_le_self_norm_zero]
uses_definitions: [grh_global_const, grh_weighted_square_sum, grh_translate_pairing, grh_floor_weight, grh_weyl_ratio, grh_weyl_elem, grh_stack_measure, grh_self_norm_product, grh_self_norm, grh_inv_weight, grh_place_2, grh_split_gram, grh_level_2, grh_gauge, grh_is_bessel, grh_bessel_u, grh_simple_root_sum, grh_is_head, grh_group_measure, grh_floor_modulus, grh_is_near, grh_desc_conv, grh_floor_measure, grh_asc_conv, grh_heisenberg_measure, grh_bessel_index, grh_volume_exponent, grh_e_star, grh_close_pairs, grh_floor_values]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.sq_lintegral_le_selfNormProduct"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "349-363"
  statement_hash: "25a93bb0a9f3"
  proof_hash: "c5fb5eecf011"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md) $`P`$, with additive character $`\psi`$ and modulus $`\mathrm{mod}_A`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s`$ a shape with $`\varrho`$ hyperbolic pairs, and $`j\in\mathbb N`$. Let $`T`$ be a matrix over $`A`$ indexed by the middle indices of $`\mathfrak s`$, with Hermitian and invertible [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$. Write $`G`$ for the unitary group of $`J_T`$. Take a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, with unit $`g_F`$, box $`B_{\mathrm{box}}`$ and positions $`C_{\mathrm{pos}}`$, sequences $`p,q\colon\mathbb N\to A^\times`$, a finite index set $`I`$, functions $`W,W'\colon G\to\mathbb C^I`$ with the standard Euclidean inner product, $`x\in G`$, and a [gauge](../definitions/grh_gauge.md) $`\Gamma`$ for $`F`$, with parameter $`\Lambda`$.

Assume $`W`$ is cut for $`F`$ and $`W'`$ is [Bessel](../definitions/grh_is_bessel.md) at frequency $`g_F^{-1}`$. Here the Bessel condition means strong measurability, a uniform bound on the norm, and the transformation law $`W'(ug)=\psi(g_F^{-1}\sigma_T(u))W'(g)`$ for every $`u`$ in the [block unitriangular subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ and $`g\in G`$, where $`\sigma_T`$ is the [sum of the superdiagonal frame entries](../definitions/grh_simple_root_sum.md). The cut condition imposes the same Bessel condition on $`W`$ and requires that whenever $`W(g)\ne0`$, some $`u\in\mathsf U`$ has $`ug\in B_{\mathrm{box}}`$. Assume $`j\le\varrho`$, $`p`$ is a [head](../definitions/grh_is_head.md) of length $`j`$ for the size underlying $`\Gamma`$, and $`x\in C_{\mathrm{pos}}`$. The head condition means that for every $`0\le\ell\le j`$, the inverse of $`\prod_{a=0}^{\ell-1}p(a)`$, viewed in $`A`$, belongs to the size-one set of $`\Gamma`$. Assume that the specified [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$ of $`F`$ is Haar.

Write $`w=w_{T,j}(p)`$ and $`w_q=w_{T,j}(q)`$ for the [Weyl elements](../definitions/grh_weyl_elem.md), $`k(y,z)=\langle W(y),W(z)\rangle`$, and $`k'(y,z)=\langle W(y),W'(w_q^{-1}wz)\rangle`$, the [translate pairing](../definitions/grh_translate_pairing.md) by the [Weyl ratio](../definitions/grh_weyl_ratio.md) $`w_q^{-1}w`$. Set $`B(g)=\mathsf b_j(k,x;g)`$ and $`B'(g)=\mathsf b_j(k',x;g)`$, the [weighted square sums](../definitions/grh_weighted_square_sum.md), let $`L(g)=\wp_j(g,gx)`$ be the [floor weight](../definitions/grh_floor_weight.md), and let $`\mathsf m_j=\mathsf m_{0,j}`$ be the [stack measure](../definitions/grh_stack_measure.md). Let $`C_\Gamma=\Lambda^{10^6(\varrho+1)^3}`$ be the [global constant](../definitions/grh_global_const.md) of $`\Gamma`$, and put $`M(r)=\prod_{a=0}^{j-1}\mathrm{mod}^{(a)}(r(a)^{-1})`$ for a sequence of units $`r`$, where $`\mathrm{mod}^{(a)}`$ is the [floor modulus](../definitions/grh_floor_modulus.md). The [gauge self-norm product](../definitions/grh_self_norm_product.md) is

```math
\mathsf D_j(p,q,W,W';x)=M(p)^2 C_\Gamma^3\, \mathsf Z_0(k;x)\, \mathsf Z_j(k';x),
```

where $`\mathsf Z_l`$ is the [self-norm](../definitions/grh_self_norm.md).

For every function $`f\colon G\to[0,\infty]`$ and every $`K\in[0,\infty]`$, suppose that for every $`g\in G`$ with $`f(g)\ne0`$,

```math
f(g)^2\le K C_\Gamma\,\frac{B(g)}{L(g)}\,\frac{B'(w^{-1}g)}{L(w^{-1}g)}.
```

Then

```math
\left(\int_G^- f(g)\,d\mathsf m_j(g)\right)^2\le K\, \mathsf D_j(p,q,W,W';x).
```

The operations here are on the extended nonnegative reals. Division is multiplication by the reciprocal, with $`0^{-1}=\infty`$, $`\infty^{-1}=0`$, and $`0\cdot\infty=\infty\cdot0=0`$. The nonnegative integral is defined for arbitrary $`f`$.

## Proof

Since [the self-pairing of a cut Bessel function is a pairing kernel at every floor](grh_is_pairing_kernel_self.md) and [a Weyl-translated Bessel pairing is a pairing kernel](grh_is_pairing_kernel_translate_pairing.md), $`k`$ and $`k'`$ are pairing kernels at $`j`$ with twists $`1`$ and $`w_q^{-1}w`$, respectively. Apply [joint measurability of weighted square sums](grh_measurable_weighted_square_sum.md) at floor $`j`$ first to $`k`$ with twist $`1`$ and then to $`k'`$ with twist $`w_q^{-1}w`$, using the two pairing-kernel facts just established. Composing the resulting maps $`(y,g)\mapsto\mathsf b_j(k,y;g)`$ and $`(y,g)\mapsto\mathsf b_j(k',y;g)`$ with the measurable map $`g\mapsto(x,g)`$ gives measurability of $`B`$ and $`B'`$. By [invariance and near support of the weighted square sum](grh_weighted_square_sum_invariant_support.md) applied to both pairing kernels at floor $`j`$ and position $`x`$, $`B`$ and $`B'`$ are invariant under left multiplication by the subgroup $`Q_j`$ unitriangular on the first $`j`$ frame vectors and vanish at every point that is not [near](../definitions/grh_is_near.md) at $`j`$. Let $`V(g)=\check\wp_{j,x}(g)`$ be the [inverse floor weight on the near set](../definitions/grh_inv_weight.md), which is $`L(g)^{-1}`$ on the near set and zero elsewhere. We prove directly that $`(u,v)\mapsto\wp_j(u,uv)`$ is jointly measurable on $`G\times G`$, and hence that $`L`$ and $`V`$ are measurable. By the [place structure](../definitions/grh_place_2.md), $`A`$ is a locally compact Polish (hence second-countable) topological ring with continuous involution and its Borel $`\sigma`$-algebra. Being locally compact and second countable, $`A`$ is covered by countably many compact neighborhoods ($`\sigma`$-compact), and its additive Haar measure $`\mathrm{vol}_A`$ is finite on compact sets, hence $`\sigma`$-finite. Since the [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ is finite, $`A^{I_{\mathrm{Bessel}}}`$ and $`\mathrm{Mat}_{I_{\mathrm{Bessel}}}(A)`$ are second countable with their Borel $`\sigma`$-algebras; as a subspace of $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(A)`$ (embedded into $`\mathrm{Mat}_{I_{\mathrm{Bessel}}}(A)^2`$ by $`u\mapsto(u,u^{-1})`$), $`G`$ is also second countable with its Borel $`\sigma`$-algebra. On $`G`$, the defining relation $`u^*J_Tu=J_T`$ yields $`u^{-1}=J_T^{-1}u^*J_T`$, so continuity of the ring operations and involution on $`A`$ implies continuity of scalar multiplication, matrix multiplication, the action of $`G`$ on $`A^{I_{\mathrm{Bessel}}}`$, and inversion on $`G`$. Let $`\mathcal B_F\subseteq A^{I_{\mathrm{Bessel}}}`$ be the open neighborhood of $`0`$ in $`F`$, $`s_F\in\mathbb N`$ the [volume exponent](../definitions/grh_volume_exponent.md), and $`e_b^*`$ the [index](../definitions/grh_e_star.md) of $`b`$ in the last block of $`I_{\mathrm{Bessel}}`$. Fix $`a\in\{0,\dots,\varrho-1\}`$ with $`a< j`$, and set $`I'=I_{\mathrm{Bessel}}\setminus\{e_b^*:b\in\{0,\dots,\varrho-1\},\,b\le a\}`$. For $`(t,z)\in A\times A^{I'}`$, define $`\xi(t,z)\in A^{I_{\mathrm{Bessel}}}`$ by $`\xi(t,z)(e_b^*)=0`$ for all $`b< a`$, $`\xi(t,z)(e_a^*)=t`$, and $`\xi(t,z)(i)=z(i)`$ for $`i\in I'`$; this continuous parametrization bijects $`A\times A^{I'}`$ onto the witnesses $`\zeta\in A^{I_{\mathrm{Bessel}}}`$ with $`\zeta(e_b^*)=0`$ for $`b< a`$. The [close-pair](../definitions/grh_close_pairs.md) constraints $`u^{-1}\xi(t,z)\in\mathcal B_F`$ and $`g_F^{-1}(u^{-1}\xi(t,z)-(uv)^{-1}\xi(t,z))\in\mathcal B_F`$ therefore cut out an open subset $`\widetilde U_a\subseteq G\times G\times A\times A^{I'}`$ by openness of $`\mathcal B_F`$ and continuity of the operations above. The coordinate projection $`(u,v,t,z)\mapsto((u,v),t)`$ is an open map, so its image $`U_a=\{((u,v),t)\in(G\times G)\times A:t\in\mathfrak g_a(u,uv)\}`$ is open in $`(G\times G)\times A`$, where $`\mathfrak g_a`$ is the set of [floor values](../definitions/grh_floor_values.md). By second countability of $`G`$ and $`A`$, the Borel $`\sigma`$-algebra of $`(G\times G)\times A`$ coincides with the product $`\sigma`$-algebra of $`G\times G`$ and $`A`$, so $`U_a`$ is product-measurable. Integrating the indicator $`\mathbf 1_{U_a}((u,v),t)`$ in $`t`$ against the $`\sigma`$-finite measure $`\mathrm{vol}_A`$ gives, by Tonelli's theorem, the measurable function $`(u,v)\mapsto\mathrm{vol}_A(\mathfrak g_a(u,uv))`$ on $`G\times G`$. Since $`s_F\in\mathbb N`$, the power map $`r\mapsto r^{s_F}`$ on $`[0,\infty]`$ is continuous (being constant $`1`$ when $`s_F=0`$), and finite products of measurable $`[0,\infty]`$-valued maps are measurable (the empty product being constant $`1`$); hence $`(u,v)\mapsto\wp_j(u,uv)=\prod_{a\in\{0,\dots,\varrho-1\},\,a< j}\mathrm{vol}_A(\mathfrak g_a(u,uv))^{s_F}`$ is jointly measurable on $`G\times G`$. Composing with the measurable section $`g\mapsto(g,x)`$ yields measurability of $`L`$. Since inversion $`r\mapsto r^{-1}`$ on $`[0,\infty]`$ is continuous (hence measurable) and the [near set at floor](grh_measurable_set_is_near.md) $`j`$ is measurable, $`V`$ is measurable as the function equal to $`L^{-1}`$ on the near set and $`0`$ off it. For $`s\in Q_j`$, [nearness is preserved by left multiplication](grh_is_near_mul_iff.md) and [the floor weight satisfies](grh_floor_weight_mul_left.md) $`L(sg)=L(g)`$ with the position $`x`$ fixed. Hence $`V(sg)=V(g)`$.

Define the two measurable functions

```math
U_1(g)=KC_\Gamma B(g)V(w^{-1}g),\qquad U_2(g)=B'(w^{-1}g)V(g).
```

Measurability follows from measurability of the factors, continuity of left multiplication on $`G`$, and measurability of extended nonnegative multiplication. At any $`g`$ where $`f(g)=0`$, the inequality $`f(g)^2\le U_1(g)U_2(g)`$ follows from nonnegativity. Where $`f(g)\ne0`$, the product on the right of the assumed bound equals $`U_1(g)U_2(g)`$. Indeed, if both $`g`$ and $`w^{-1}g`$ are near, substitute the two reciprocals and rearrange. If either point is outside the near set, the corresponding numerator vanishes, so both products are zero under the extended nonnegative multiplication convention. Thus $`f\le\sqrt{U_1}\sqrt{U_2}`$ pointwise in the extended nonnegative reals. By monotonicity of the lower integral, bound the integral of $`f`$ by that of this product. Cauchy–Schwarz applies to the measurable square roots, whose squared values are $`U_1`$ and $`U_2`$, and gives after squaring

```math
\left(\int_G^- f\,d\mathsf m_j\right)^2\le \left(\int_G^- U_1\,d\mathsf m_j\right)\left(\int_G^- U_2\,d\mathsf m_j\right).
```

Let $`\lambda_j=\theta_{j-1}*\cdots*\theta_0`$ be the [descending convolution](../definitions/grh_desc_conv.md) of the first $`j`$ [floor measures](../definitions/grh_floor_measure.md). The floor measures are s-finite by part 1 of [s-finiteness of the floor measures of a level](grh_level_gauge_measure_sfinite_and_right_invariant.md), so their descending convolution $`\lambda_j`$ is s-finite by [part 6 of the convolution results](grh_big_cell_measurable_and_conv_sfinite.md). By the [factorization of the stack measure starting at floor zero](grh_stack_measure_zero_eq.md), $`\mathsf m_j=(\eta_0*\cdots*\eta_{j-1})*\lambda_j`$, where the first factor is the [ascending convolution](../definitions/grh_asc_conv.md) of the [Heisenberg measures](../definitions/grh_heisenberg_measure.md). The self-norm $`\mathsf Z_j(h;x)`$ of a kernel $`h`$ is the integral of $`g\mapsto\mathsf b_j(h,x;g)`$ against $`\lambda_j`$.

Set $`\Phi(t)=B'(t)V(wt)`$, a measurable function with $`U_2(g)=\Phi(w^{-1}g)`$. For every $`s`$ in the floor subgroup $`H_j`$, the inclusion $`H_j\subseteq Q_j`$ [↗](grh_mem_unitri_group_of_mem_floor_group.md) gives $`s\in Q_j`$, and [commutation of Weyl elements with the floor subgroup](grh_weyl_elem_mul_left_comm.md) gives $`w(st)=s(wt)`$. Thus $`B'(st)=B'(t)`$ and $`V(w(st))=V(s(wt))=V(wt)`$, which proves the left $`H_j`$-invariance of $`\Phi`$. Since $`j\le\varrho+2`$ and $`\mathsf M`$ is Haar, [Weyl translation invariance of stack integrals for left-invariant functions](grh_lintegral_stack_measure_mul_left.md) gives $`\int_G^- U_2\,d\mathsf m_j=\int_G^-\Phi\,d\mathsf m_j`$. Apply the [convolution bound for the inverse weight after a Weyl translation](grh_lintegral_mul_inv_weight_le.md) with head $`p`$, function $`B'`$, support level $`b=j`$, and measure $`\lambda_j`$. Here $`j\le b=j`$, $`x`$ is a position, and $`\lambda_j`$ is s-finite as shown above. The function $`B'`$ is left $`Q_j`$-invariant, vanishes off the near set, and is measurable by the fixed-position argument. Using the convolution formula for $`\mathsf m_j`$ gives

```math
\int_G^- U_2\,d\mathsf m_j\le M(p)C_\Gamma \mathsf Z_j(k';x).
```

For the first factor, put $`p^*(a)=\overline{p(a)}`$. The inverse of each initial product of $`p^*`$ is the involute of the inverse of the corresponding product of $`p`$. The size-one set is invariant under involution, so $`p^*`$ is a head of length $`j`$. On each exchanged pair at floor $`a`$, the Weyl element of $`p^*`$ sends the first basis vector to $`p^*(a)`$ times the dual vector and the dual vector to $`p(a)^{-1}`$ times the first. These are the inverse exchanges for $`w`$, and both maps fix the remaining basis vectors. Thus the Weyl element of $`p^*`$ is $`w^{-1}`$. Pull out the constant $`KC_\Gamma`$, using measurability of $`g\mapsto B(g)V(w^{-1}g)`$. Apply the convolution bound for the inverse weight with head $`p^*`$, function $`B`$, support level $`b=j`$, and measure $`\lambda_j`$. The same floor, position, and s-finiteness conditions hold. The function $`B`$ is left $`Q_j`$-invariant, vanishes off the near set, and is measurable by the fixed-position argument. This yields

```math
\int_G^- U_1\,d\mathsf m_j\le KC_\Gamma M(p^*)C_\Gamma \mathsf Z_j(k;x).
```

Involution commutes with inversion on units, and the place structure requires $`\mathrm{mod}_A(\bar u)=\mathrm{mod}_A(u)`$. Since each floor modulus uses the unit only through its modulus, $`M(p^*)=M(p)`$. Since $`k`$ is a pairing kernel and $`j\le\varrho<\varrho+1=n`$, the [self-norm comparison with floor zero](grh_self_norm_le_self_norm_zero.md) gives $`\mathsf Z_j(k;x)\le\mathsf Z_0(k;x)`$. Multiplying the two integral bounds and using monotonicity of multiplication gives

```math
\left(\int_G^- f\,d\mathsf m_j\right)^2\le K M(p)^2 C_\Gamma^3 \mathsf Z_0(k;x)\mathsf Z_j(k';x)=K\,\mathsf D_j(p,q,W,W';x).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L349-L363)

```lean
/-- Let 𝖬 be Haar, W cut, W' Bessel, p a head of length j ≤ ϱ, x a position. If f(g)² ≤
KΛ^{10⁶(ϱ+1)³}(𝖻_j/℘_j)(g)(𝖻'_j/℘_j)(w_p⁻¹g) for all g, then (∫ f d𝗆_j)² ≤ K 𝖣_j(x). -/
lemma Gauge.sq_lintegral_le_selfNormProduct {f : _ → _} {K} (hf : ∀ g, f g ≠ 0 → f g ^ 2 ≤
  K * Γ.globalConst * (F.weightedSquareSum (translatePairing W W 1) x j g /
  F.floorWeight j g x) * (F.weightedSquareSum (translatePairing W W' (weylRatio j p q)) x j
  ((weylElem j p)⁻¹ * g) / F.floorWeight j ((weylElem j p)⁻¹ * g) x)) :
  (∫⁻ g, f g ∂F.stackMeasure 0 j) ^ 2 ≤ K * Γ.selfNormProduct j p q W W' x := by
  obtain ⟨k, k'⟩ := Γ.isPairingKernel_self hk _, Γ.isPairingKernel_translatePairing hk hk' ..
  obtain ⟨b, c⟩ := k.weightedSquareSum_invariant_support x, k'.weightedSquareSum_invariant_support x
  nth_grw 1 [selfNormProduct, ← k.selfNorm_le_selfNorm_zero hj.step, sq_lintegral_le,
    lintegral_stackMeasure_mul_left p, stackMeasure_zero_eq,
    Γ.lintegral_mul_invWeight_le hj hp hx .refl c, lintegral_const_mul (K * Γ.globalConst),
    stackMeasure_zero_eq, Γ.lintegral_mul_invWeight_le hj hp.star_head hx .refl b] <;> try fun_prop
  simp [selfNorm]; ring_nf; rfl
  simp +contextual [weylElem_mul_left_comm, c.1]
  intro g; by_cases e : f g = 0; simp [e]
  grw [hf g e]; simp [invWeight, Set.indicator]; split_ifs; ring_nf; repeat simp [*]
```
