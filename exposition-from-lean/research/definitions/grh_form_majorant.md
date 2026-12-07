---
type: definition
title: "The form majorant from two pivot moduli"
status: draft
depends_on: [grh_pivot_modulus, grh_translate_pairing, grh_weyl_ratio, grh_weyl_elem, grh_stack_measure, grh_place_2, grh_split_gram, grh_level_2, grh_floor_measure, grh_heisenberg_measure, grh_upper_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.formMajorant"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "74-76"
  statement_hash: "e827506c0b08"
  proof_hash: "abf44675da9a"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md). Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, and $`\mathfrak s`$ a shape with $`\varrho`$ hyperbolic pairs and finite index set $`\kappa`$. For $`j\in\mathbb N`$, let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Assume its [split Gram matrix](grh_split_gram.md) $`J_T`$, formed by adjoining the $`\varrho`$ hyperbolic pairs to $`T`$, is Hermitian and invertible. Write $`G=\{g\in\mathrm{GL}(A):g^*J_Tg=J_T\}`$, with matrices indexed by the basis of the split space, and fix a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m)`$.

Let $`p,q\colon\mathbb N\to A^\times`$, let $`I`$ be a finite index set, let $`W,W'\colon G\to\mathbb C^I`$ take values in complex Euclidean space, and let $`x\in G`$. Put $`w_p=w_{T,j}(p)`$ and $`w_q=w_{T,j}(q)`$, the [Weyl elements](grh_weyl_elem.md) of length $`j`$, and let $`d=w_q^{-1}w_p`$ be their [ratio](grh_weyl_ratio.md). On the hyperbolic pair with index $`a<\min(j,\varrho)`$, $`w_p`$ sends $`e_a`$ to $`p(a)e_a^*`$ and $`e_a^*`$ to $`\overline{p(a)}^{-1}e_a`$, where the bar is the involution of $`A`$. It fixes the other basis vectors. The same rule with $`q`$ defines $`w_q`$. Define the two kernels on $`G\times G`$ by

```math
k_0(u,v)=\langle W(u),W(v)\rangle_{\mathbb C},\qquad
k_1(u,v)=\langle W(u),W'(dv)\rangle_{\mathbb C},
```

where the complex inner product is conjugate-linear in its first argument. Thus $`k_0=\langle W,W\rangle_1`$ and $`k_1=\langle W,W'\rangle_d`$ are [inner-product kernels for left translates](grh_translate_pairing.md).

Write $`\theta_a`$ for the [floor measures](grh_floor_measure.md) of $`F`$, $`\eta_a`$ for the [Heisenberg measures](grh_heisenberg_measure.md), and $`\theta_{\ge a}`$ for the [upper measures](grh_upper_measure.md). The [stack measure](grh_stack_measure.md) $`\mathsf m_j=\mathsf m_{0,j}`$ is the descending convolution of the factors $`\eta_a*\theta_a`$ for $`a=j-1,\ldots,0`$, with the empty convolution equal to the Dirac measure at the identity. For a kernel $`k\colon G\times G\to\mathbb C`$, its [pivot modulus](grh_pivot_modulus.md) is

```math
\lvert k\rvert_j(u,v)=\int_G^{\!-}
\left|\int_G k(t\sigma u,t\sigma v)\,d\theta_{\ge j+1}(t)\right|\,d\theta_j(\sigma).
```

We write $`\mathcal Q^+_j(x)`$ for the form majorant, the element of $`[0,\infty]`$ defined by

```math
\mathcal Q^+_j(x)=\int_G^{\!-}
\lvert k_0\rvert_j(g,gx)\,
\lvert k_1\rvert_j(w_p^{-1}g,w_p^{-1}gx)\,d\mathsf m_j(g).
```

The integrals marked $`\int^{-}`$ are extended nonnegative Lebesgue integrals, and the product uses extended nonnegative multiplication, with $`0\cdot\infty=\infty\cdot0=0`$. The innermost complex integral is the totalized Bochner integral, which takes value zero when its integrand is nonintegrable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L74-L76)

```lean
/-- The majorant 𝓘_j⁺(x): the integral against 𝗆_j of the double integral with moduli inside, a
product of two `Level.pivotModulus` terms, for the kernels ⟨Wy, Wy'⟩, ⟨Wy, W'(w_q⁻¹w_p y')⟩ and
w_p. -/
def Level.formMajorant := ∫⁻ g, F.pivotModulus j (translatePairing W W 1) g (g * x) *
  F.pivotModulus j (translatePairing W W' (weylRatio j p q)) ((weylElem j p)⁻¹ * g)
  ((weylElem j p)⁻¹ * g * x) ∂F.stackMeasure 0 j
```
