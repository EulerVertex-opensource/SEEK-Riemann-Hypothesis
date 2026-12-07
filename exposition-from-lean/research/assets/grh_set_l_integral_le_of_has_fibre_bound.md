---
type: lemma
title: "Bound for the lower integral from a fibre mass bound"
status: draft
source:
  kind: note
depends_on: [grh_mem_vecs_of_size_of_floor_basis_mul_vec, grh_measurable_set_vecs_of_size]
uses_definitions: [grh_has_fibre_bound, grh_place_2, grh_level_2, grh_gauge, grh_floor_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.setLIntegral_le_of_hasFibreBound"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "108-118"
  statement_hash: "7f24f66f030e"
  proof_hash: "5262d51201a7"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set and let $`\mathfrak{s}`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Use $`\sqcup`$ for tagged disjoint union. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$, and assume its split Gram matrix is Hermitian and invertible. Let $`m,j\in\mathbb N`$, let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$, and let $`b\in\{0,\ldots,\varrho\}`$.

Let $`I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup((\kappa\sqcup\{\ast\})\sqcup\{0,\ldots,\varrho-1\})`$ be the Bessel index set. Put $`L=\{0,\ldots,m-1\}\sqcup\{a\in\{0,\ldots,\varrho-1\}: b\le a\}`$ and $`D=\{0,1\}\sqcup(L\sqcup(\iota\sqcup L))`$. Write $`U=A^{I_{\mathrm{Bessel}}}`$, $`X=A^D`$, $`P=A\times A^L`$, and $`W=A^\iota`$. For $`x\in X`$, let $`p(x)=(x_1,x_L)`$, where $`x_1`$ is the coordinate indexed by $`1`$ in the first summand of $`D`$ and $`x_L`$ is the restriction to the first copy of $`L`$. Let $`w(x)`$ be the restriction to the $`\iota`$ summand. Write $`H(x)=B_{F,b}x`$ for multiplication by the [floor-basis matrix](../definitions/grh_floor_basis.md). For each finite index set $`I`$, let $`B_r^I\subseteq A^I`$ be the set of vectors whose entries all belong to the size set $`B_r`$ of $`\Gamma`$.

Let $`q`$ be a measure on $`U`$, let $`M,K\in[0,\infty]`$, and let $`\Phi:U\to[0,\infty]`$ and $`G:P\to(W\to[0,\infty])`$. Denote the default volume measures on $`P`$ and $`W`$ by $`\lambda_P`$ and $`\lambda_W`$. Assume that $`q`$ has a [fibre bound](../definitions/grh_has_fibre_bound.md) $`M`$ at floor $`b`$ and size $`j`$ for $`\Gamma`$. Explicitly, there exist a measurable space $`Z`$, an s-finite measure $`\zeta`$ on $`Z`$, a measure $`\rho`$ on $`X`$, a measure-preserving map $`k:((P\times W)\times Z,(\lambda_P\otimes\lambda_W)\otimes\zeta)\to(X,\rho)`$, and a measurable $`\mu:P\to[0,\infty]`$ with $`H_*\rho=q`$. For every $`p\in P`$, $`w\in W`$, and $`z\in Z`$, the two designated coordinates of $`k((p,w),z)`$ are $`p`$ and $`w`$. Moreover, for every $`p\in P`$ and $`w\in W`$,

```math
\zeta\{z\in Z:k((p,w),z)\in B_{j+4}^D\}\le\mu(p),
\qquad \int_P\mu(p)\,d\lambda_P(p)\le M.
```

Suppose that for every $`p\in P`$, the function $`G(p)`$ is measurable on $`W`$ and $`\int_W G(p)(w)\,d\lambda_W(w)\le K`$. Suppose also that for every $`x\in B_{j+4}^D`$, $`\Phi(H(x))\le G(p(x))(w(x))`$. Then

```math
\int_{B_j^{I_{\mathrm{Bessel}}}}\Phi(u)\,dq(u)\le MK.
```

All integrals are extended nonnegative lower integrals, with $`0\cdot\infty=0`$.

## Proof

Choose the witnesses in the fibre-bound hypothesis, and write $`\eta=(\lambda_P\otimes\lambda_W)\otimes\zeta`$. The map $`H`$ is continuous because each output coordinate is a finite sum of products by fixed scalars in a topological ring. The coordinate spaces carry their product Borel measurable structures, so $`H`$ is measurable. The map $`k`$ is measurable by measure preservation. By [the measurability of vectors of a given gauge size](grh_measurable_set_vecs_of_size.md), both $`B_j^{I_{\mathrm{Bessel}}}`$ and $`B_{j+4}^D`$ are measurable.

Let $`f`$ be the function equal to $`\Phi`$ on $`B_j^{I_{\mathrm{Bessel}}}`$ and zero elsewhere. Then $`\int_{B_j^{I_{\mathrm{Bessel}}}}\Phi\,dq=\int_U f\,dq`$. For a measurable map $`h`$, a measure $`\nu`$ on its domain, and a nonnegative extended-valued function $`a`$, the lower-integral pushforward inequality gives $`\int a\,d(h_*\nu)\le\int a\circ h\,d\nu`$. Indeed, every measurable simple minorant of $`a`$ pulls back to a simple minorant with the same integral, and the lower integral is the supremum of these integrals. Apply the inequality first to $`H`$ using $`H_*\rho=q`$, and then to $`k`$ using $`k_*\eta=\rho`$. With $`J((p,w),z)=f(H(k((p,w),z)))`$, this gives

```math
\int_{B_j^{I_{\mathrm{Bessel}}}}\Phi\,dq\le\int_X f(H(x))\,d\rho(x)\le\int J\,d\eta.
```

The finite-coordinate volumes are s-finite. The additive Haar volume on the locally compact Polish space $`A`$ is finite on compact sets, and second countability gives a countable cover by relatively compact open sets. The coordinate volumes are finite products of this volume, including the unit mass on the empty product. The fibre measure $`\zeta`$ is s-finite by hypothesis. Thus the product lower-integral bound applies first to the product with $`\zeta`$, and then to $`\lambda_P\otimes\lambda_W`$. For each such application, the inequality follows by applying Tonelli to measurable simple minorants of the integrand and using monotonicity in each integral before taking the supremum. In particular, the iterated lower integrals give an upper bound even for arbitrary $`J`$:

```math
\int J\,d\eta\le\int_P\int_W\int_Z J((p,w),z)\,d\zeta(z)\,d\lambda_W(w)\,d\lambda_P(p).
```

Fix $`p,w`$ and let $`E_{p,w}=\{z:k((p,w),z)\in B_{j+4}^D\}`$. This set is measurable as the preimage of a measurable size set under the measurable section $`z\mapsto k((p,w),z)`$. If $`H(k((p,w),z))\in B_j^{I_{\mathrm{Bessel}}}`$, then [the size bound for floor-basis coordinates](grh_mem_vecs_of_size_of_floor_basis_mul_vec.md) gives $`z\in E_{p,w}`$. The pointwise hypothesis on $`\Phi`$, together with the coordinate identities for $`k`$, then bounds $`J((p,w),z)`$ by $`G(p)(w)`$. If $`H(k((p,w),z))`$ lies outside $`B_j^{I_{\mathrm{Bessel}}}`$, the value of $`J`$ is zero. Hence $`J((p,w),\cdot)`$ is bounded by the function equal to $`G(p)(w)`$ on $`E_{p,w}`$ and zero elsewhere. Integrating this constant times an indicator and applying the fibre mass bound gives

```math
\int_Z J((p,w),z)\,d\zeta(z)
\le G(p)(w)\,\zeta(E_{p,w})
\le \mu(p)G(p)(w).
```

For each fixed $`p`$, measurability of $`G(p)`$ allows the constant $`\mu(p)`$ to be pulled out of its lower integral. The hypothesis on $`G(p)`$ gives

```math
\int_W \mu(p)G(p)(w)\,d\lambda_W(w)
=\mu(p)\int_W G(p)(w)\,d\lambda_W(w)
\le\mu(p)K.
```

Apply monotonicity to the iterated lower integrals and pull the constant $`K`$ out using measurability of $`\mu`$. The resulting bound is

```math
\int_{B_j^{I_{\mathrm{Bessel}}}}\Phi\,dq
\le\int_P\mu(p)K\,d\lambda_P(p)
=\left(\int_P\mu(p)\,d\lambda_P(p)\right)K
\le MK.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L108-L118)

```lean
lemma setLIntegral_le_of_hasFibreBound {Φ G : _ → _} : Γ.HasFibreBound b q j M →
  (∀ p, Measurable (G p) ∧ ∫⁻ w, G p w ≤ K) → (∀ x ∈ Γ.vecsOfSize (j + 4), Φ (F.floorBasis b *ᵥ x) ≤
  G (x (inl 1), x ∘ inr ∘ inl) (x ∘ inr ∘ inr ∘ inl)) → ∫⁻ x in Γ.vecsOfSize j, Φ x ∂q ≤ M * K := by
  rintro ⟨Z, _, ζ, _, k, μ, _, ⟨_, rfl⟩, rfl, _, _, hμ, hM⟩ hG _
  grw [← lintegral_indicator, lintegral_map_le _ (by fun_prop),
    lintegral_map_le _ (by fun_prop), ← hM, lintegral_prod_le,
    lintegral_prod_le, ← lintegral_mul_const]
  gcongr
  grw [mul_comm, ← (hG ‹_›).2, ← lintegral_mul_const, ← hμ _ ‹_›, ← lintegral_indicator_const_le]
  gcongr; repeat grind [indicator, mem_vecsOfSize_of_floorBasis_mulVec, zero_le,
    measurableSet_vecsOfSize]
```
