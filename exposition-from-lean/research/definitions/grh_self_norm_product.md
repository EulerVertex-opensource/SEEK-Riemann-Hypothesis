---
type: definition
title: "Gauge-normalized product of two self-norms"
status: draft
depends_on: [grh_floor_modulus, grh_global_const, grh_self_norm, grh_translate_pairing, grh_weyl_ratio, grh_place_2, grh_split_gram, grh_level_2, grh_gauge, grh_weyl_elem, grh_weighted_square_sum, grh_weighted_square, grh_floor_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.selfNormProduct"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "80-81"
  statement_hash: "5cf3a051d808"
  proof_hash: "10fa19bf8bee"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Fix a finite index set $`\iota`$, $`m\in\mathbb N`$, and a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$ with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`j\in\mathbb N`$ be arbitrary. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and assume that its [split Gram matrix](grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic pairs, is Hermitian and invertible. Write $`G=\{h\in\mathrm{GL}(J_T):h^*J_Th=J_T\}`$, where $`\mathrm{GL}(J_T)`$ denotes the invertible matrices on the index set of $`J_T`$. Fix a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m)`$, two sequences $`p,q:\mathbb N\to A^\times`$, a finite index set $`I`$, arbitrary maps $`W,W':G\to\mathbb C^I`$ with the Euclidean inner product on $`\mathbb C^I`$, a point $`x\in G`$, and a [gauge](grh_gauge.md) $`\Gamma`$ of $`F`$.

For a sequence $`r:\mathbb N\to A^\times`$, put $`w_r=w_{T,j}(r)`$, the [Weyl element](grh_weyl_elem.md) of length $`j`$. On the hyperbolic pairs with zero-based indices $`a< j`$, it sends $`e_a`$ to $`r(a)e_a^*`$ and $`e_a^*`$ to $`\overline{r(a)}^{-1}e_a`$. It fixes the remaining basis vectors. Put $`d=w_q^{-1}w_p`$, the [ratio of the two Weyl elements](grh_weyl_ratio.md), and define the two kernels on $`G\times G`$ by
```math
K_0(u,v)=\langle W(u),W(v)\rangle_{\mathbb C},\qquad
K_d(u,v)=\langle W(u),W'(dv)\rangle_{\mathbb C}.
```
Thus $`K_0=\langle W,W\rangle_1`$ and $`K_d=\langle W,W'\rangle_d`$ are [inner-product kernels for left translates](grh_translate_pairing.md). The inner product is conjugate-linear in its first argument. For $`a\in\mathbb N`$ and a unit $`u\in A^\times`$, the [floor modulus](grh_floor_modulus.md) is
```math
\mathrm{mod}^{(a)}(u)=\mathrm{mod}_A(u)^{|\kappa|+1+2\max(\varrho-(a+1),0)}\,\mathrm{mod}_A(u)^{1/2},
```
where $`\mathrm{mod}_A`$ is the place modulus evaluated on the underlying element of $`A`$. The first power has a natural exponent and the second has real exponent $`1/2`$, both in $`[0,\infty]`$.

For a kernel $`K:G\times G\to\mathbb C`$, let $`\mathsf b_\ell(K,x;g)`$ denote the [weighted square sum](grh_weighted_square_sum.md) of $`F`$ for $`K`$ and $`x`$, and $`\mathsf A_\ell(K,x;g)`$ the [weighted square](grh_weighted_square.md). With $`\theta_\ell`$ the [floor measures](grh_floor_measure.md) of $`F`$, the function $`\mathsf b_\ell`$ is zero for $`\ell\ge\varrho+1`$. For $`\ell<\varrho+1`$ it is given by
```math
\mathsf b_\ell(K,x;g)=\int_G^{-}\bigl(\mathsf A_\ell(K,x;\sigma g)+\mathsf b_{\ell+1}(K,x;\sigma g)\bigr)\,d\theta_\ell(\sigma).
```
Define the descending convolution by $`\nu_{b,0}=\delta_1`$ and $`\nu_{b,t+1}=\nu_{b+1,t}*\theta_b`$. The [self-norm](grh_self_norm.md) is the nonnegative lower integral
```math
\mathsf Z_\ell(K;x)=\int_G^{-} \mathsf b_\ell(K,x;g)\,d\nu_{0,\ell}(g).
```
Writing $`\Lambda\in[0,\infty]`$ for the number that is part of the gauge $`\Gamma`$, we write $`\mathsf D_j(p,q,W,W';x)`$, with $`\Gamma`$ fixed, for the gauge-normalized product in $`[0,\infty]`$:
```math
\mathsf D_j(p,q,W,W';x)
=\left(\prod_{a=0}^{j-1}\mathrm{mod}^{(a)}\bigl(p(a)^{-1}\bigr)\right)^2
\Lambda^{3\cdot10^6(\varrho+1)^3}\,\mathsf Z_0(K_0;x)\,\mathsf Z_j(K_d;x).
```
Here $`p(a)^{-1}`$ is the inverse in $`A^\times`$, and $`\Lambda^{3\cdot10^6(\varrho+1)^3}=C_\Gamma^3`$ is the cube of the [global constant](grh_global_const.md) of $`\Gamma`$. For $`j=0`$ the product is empty and equals $`1`$, and $`\nu_{0,0}`$ is the unit point mass. For $`j\ge\varrho+1`$ the factor $`\mathsf Z_j(K_d;x)`$ is zero. Multiplication uses the extended nonnegative real convention $`0\cdot\infty=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L80-L81)

```lean
/-- The number 𝖣_j(x) = Λ^{3·10⁶(ϱ+1)³} ∏_{a<j} fl_a(p_{a+1}⁻¹)² 𝖹₀(x) 𝖹'_j(x), the 𝖹 being
`Level.selfNorm` for the kernels ⟨Wy, Wy'⟩ and ⟨Wy, W'(w_q⁻¹w_p y')⟩. -/
def Gauge.selfNormProduct := (∏ a ∈ .range j, F.floorModulus a (p a)⁻¹) ^ 2 * Γ.globalConst ^ 3 *
  F.selfNorm 0 (translatePairing W W 1) x * F.selfNorm j (translatePairing W W' (weylRatio j p q)) x
```
