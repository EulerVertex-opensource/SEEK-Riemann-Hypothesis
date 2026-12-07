---
type: lemma
title: "Uniform decay in height for forms of fixed cusp-kernel type and level"
status: draft
source:
  kind: note
depends_on: [grh_exists_height_le_mul, grh_space_height_pos, grh_norm_le_of_first_minimum_lt, grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_is_cusp_kernel, grh_space_is_form, grh_space_height, grh_space_2, grh_g_inf_2, grh_is_bounded_measurable, grh_cusp_const, grh_first_minimum, grh_haar_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_norm_mul_height_pow_le"
  module: "Lib.Adelic.CuspForms.ReproducingKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ReproducingKernel.lean"
  lines: "23-39"
  statement_hash: "1efde4563b5b"
  proof_hash: "4325e584d08d"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding at each infinite place. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign vector, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ for which the Gram matrix $`x^*Jx`$, with $`J`$ embedded adelically, is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Write $`G=G_\infty\times G_f(E,n)`$, where $`G_\infty`$ is the [product of the complex unitary groups](../definitions/grh_g_inf_2.md) of $`\mathrm{diag}(s)`$ over the infinite places and $`G_f(E,n)`$ is the [unitary group of the identity form over the finite adeles](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Write $`h(g)=\mathrm{ht}_V(g)`$ for the [height](../definitions/grh_space_height.md), the reciprocal of the first minimum of $`V`$ moved by $`g`$, with that minimum capped at $`1`$.

Let $`B\in\mathbb N`$ and let $`e\colon G_\infty\to\mathbb C`$ be a [cusp kernel of order](../definitions/grh_is_cusp_kernel.md) $`B`$. For every open subgroup $`K\le G_f(E,n)`$ and every $`A\in\mathbb N`$, there exists $`R\in\mathbb R`$ with the following property. For every $`F\colon G\to\mathbb C`$ and every $`c\in\mathbb R`$, if $`F`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e`$ on $`V`$, if $`F(g(1,k))=F(g)`$ for every $`k\in K`$ and $`g\in G`$, and if $`|F(g)|\le c`$ for every $`g\in G`$, then for every $`g\in G`$,

```math
|F(g)|\,h(g)^A\le cR.
```

Here a form of type $`e`$ is automorphic for $`V`$, bounded, and fixed by right convolution with $`e`$ whenever $`e`$ is integrable.

## Proof

By the definition of a cusp kernel, there is a continuous compactly supported function $`\alpha\colon G_\infty\to\mathbb C`$ with $`\alpha*e=e`$. Here $`(\alpha*e)(y)=\int_{G_\infty}\alpha(x)e(x^{-1}y)\,dx`$ uses the product measure $`\mu_\infty`$ on $`G_\infty`$. Since $`s`$ takes values in $`\{\pm 1\}`$, $`\mathrm{diag}(s)`$ is a Hermitian involution; by [part 1 of the Cayley-chart facts for the compact-dual Haar measure](grh_compact_dual_haar_measure.md), each factor $`U(\mathrm{diag}(s))`$ carries its [Cayley-chart measure](../definitions/grh_haar_u.md), which is a left Haar measure by [The Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution](grh_is_haar_measure_haar_u.md) and $`\sigma`$-finite by part 6 of the former. Hence the finite product $`\mu_\infty`$ is a $`\sigma`$-finite left Haar measure on $`G_\infty`$, in particular left-invariant and finite on compact sets. Let $`S=\mathrm{supp}\alpha`$ be the closed support. Write $`R_\infty(\beta)`$ for right convolution over $`G_\infty`$, so that $`(R_\infty(\beta)F)(g)=\int_{G_\infty}\beta(x)F(g(x,1))\,dx`$. Any form $`F`$ of type $`e`$ is [boundedly strongly measurable](../definitions/grh_is_bounded_measurable.md), the cusp-kernel hypothesis gives integrability of $`e`$, and the definition of a form of type $`e`$ then gives $`R_\infty(e)F=F`$. Since $`\alpha`$ is continuous and compactly supported and $`\mu_\infty`$ is finite on compact sets, $`\alpha`$ is integrable. For each $`g\in G`$, the product $`(x,y)\mapsto \alpha(x)e(y)`$ is integrable on $`G_\infty\times G_\infty`$ and $`(x,y)\mapsto F(g(xy,1))`$ is bounded and strongly measurable, so $`(x,y)\mapsto \alpha(x)e(y)F(g(xy,1))`$ is integrable on $`G_\infty\times G_\infty`$. By left invariance of $`\mu_\infty`$, the homeomorphism $`(x,y)\mapsto (x,xy)`$ preserves $`\mu_\infty\otimes\mu_\infty`$; substituting $`z=xy`$ in the inner integral and applying Fubini's theorem therefore gives

```math
\bigl(R_\infty(\alpha)(R_\infty(e)F)\bigr)(g)
=\int_{G_\infty}\alpha(x)\left(\int_{G_\infty}e(y)F\bigl(g(xy,1)\bigr)\,dy\right)dx
=\int_{G_\infty}\left(\int_{G_\infty}\alpha(x)e(x^{-1}z)\,dx\right)F\bigl(g(z,1)\bigr)\,dz
=\bigl(R_\infty(\alpha*e)F\bigr)(g),
```

and hence

```math
R_\infty(\alpha)F=R_\infty(\alpha)\bigl(R_\infty(e)F\bigr)=R_\infty(\alpha*e)F=R_\infty(e)F=F.
```

Since $`K`$ is open and contains the identity, every identity neighbourhood in $`G_f`$ contains a principal level subgroup, which provides a nonzero $`M\in\mathbb N`$ with principal level $`K(M)\subseteq K`$. Every function of level $`K`$ therefore has level $`K(M)`$. Put $`N=\mathrm N(\mathfrak d)`$, the absolute norm of the different ideal $`\mathfrak d`$ of $`\mathcal O_E`$ over $`\mathbb Z`$. Since $`\mathfrak d\ne0`$, we have $`N>0`$. The integer $`N`$, viewed in $`\mathcal O_E`$, belongs to $`\mathfrak d`$, since the additive quotient $`\mathcal O_E/\mathfrak d`$ has order $`N`$ and is annihilated by $`N`$.

Let $`U=\overline B(1,1)`$ for the metric on $`G_\infty`$ used in the first-minimum estimate. The complex unitary factors are proper metric spaces and there are finitely many infinite places, so $`U`$ is compact. Let $`K_0`$ denote the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of $`G_f`$, which is compact. Continuity of multiplication and inversion shows that $`(US)^{-1}\times K_0`$ is compact. Apply the [uniform height comparison on a compact subset](grh_exists_height_le_mul.md) to this set to obtain $`D\ge 1`$. In particular, for every $`g\in G`$ and every $`x\in US`$,

```math
h(g)\le D\,h(g(x,1)).
```

Indeed, take the rational element to be the identity and the two height arguments in the comparison lemma to be $`g(x,1)`$ and $`g`$, respectively. The required group element is then $`(g(x,1))^{-1}g=(x^{-1},1)`$, which belongs to the compact set.

Set $`\varepsilon=D^{-A}/2>0`$. For every $`u\in U`$ and $`x\in G_\infty`$, if $`\alpha(u^{-1}x)\ne\alpha(x)`$, then at least one of $`\alpha(u^{-1}x)`$ and $`\alpha(x)`$ is nonzero: if $`\alpha(u^{-1}x)\ne 0`$, then $`x\in uS\subseteq US`$, and if $`\alpha(x)\ne 0`$, then $`x\in S\subseteq US`$ because $`1\in U`$. Thus $`x\mapsto\alpha(u^{-1}x)-\alpha(x)`$ vanishes outside the compact set $`US`$. Since $`\alpha`$ is continuous and compactly supported, $`M_\alpha=\sup_{y\in G_\infty}|\alpha(y)|`$ is finite, and for every $`u\in U`$ and $`x\in G_\infty`$ we have

```math
|\alpha(u^{-1}x)-\alpha(x)|\le 2M_\alpha\mathbf{1}_{US}(x).
```

Because $`US`$ is compact, it is Borel measurable and has finite $`\mu_\infty`$-measure, so $`2M_\alpha\mathbf{1}_{US}`$ is integrable on $`G_\infty`$. For each fixed $`x\in G_\infty`$, continuity of inversion, multiplication, and $`\alpha`$ yields $`|\alpha(u^{-1}x)-\alpha(x)|\to 0`$ as $`u\to 1`$. Since $`G_\infty`$ is a metric space, the dominated convergence theorem applied along any sequence $`u_k\to 1`$ in $`U`$ gives

```math
\lim_{u\to 1}\int_{G_\infty}|\alpha(u^{-1}x)-\alpha(x)|\,dx=0.
```

Hence there exists $`0<\delta\le 1`$, depending only on $`\alpha`$ and $`\varepsilon`$ (and therefore uniform in $`F`$ and $`g`$), such that $`\int_{G_\infty}|\alpha(u^{-1}x)-\alpha(x)|\,dx\le\varepsilon`$ for every $`u\in G_\infty`$ with $`d(u,1)\le\delta`$.

Now let $`F`$ be bounded and strongly measurable on $`G`$, let $`g\in G`$, let $`u\in G_\infty`$ satisfy $`d(u,1)\le\delta`$ (so $`u\in U`$), and let $`C\in\mathbb R`$ satisfy $`|F(g(x,1))|\le C`$ for every $`x\in G_\infty`$ with $`\alpha(u^{-1}x)\ne\alpha(x)`$. Substituting $`x\mapsto u^{-1}x`$ by left invariance of $`\mu_\infty`$ gives

```math
(R_\infty(\alpha)F)\bigl(g(u,1)\bigr)
=\int_{G_\infty}\alpha(x)F\bigl(g(ux,1)\bigr)\,dx
=\int_{G_\infty}\alpha(u^{-1}x)F\bigl(g(x,1)\bigr)\,dx.
```

Both $`x\mapsto\alpha(u^{-1}x)F(g(x,1))`$ and $`x\mapsto\alpha(x)F(g(x,1))`$ are integrable on $`G_\infty`$, since $`\alpha`$ and its left translate are integrable and $`x\mapsto F(g(x,1))`$ is bounded and strongly measurable. Subtracting yields

```math
(R_\infty(\alpha)F)\bigl(g(u,1)\bigr)-(R_\infty(\alpha)F)(g)
=\int_{G_\infty}\bigl(\alpha(u^{-1}x)-\alpha(x)\bigr)F\bigl(g(x,1)\bigr)\,dx.
```

For every $`x\in G_\infty`$, we have $`\bigl|\bigl(\alpha(u^{-1}x)-\alpha(x)\bigr)F(g(x,1))\bigr|\le|\alpha(u^{-1}x)-\alpha(x)|\,|C|`$: when $`\alpha(u^{-1}x)=\alpha(x)`$ both sides vanish, and otherwise $`|F(g(x,1))|\le C\le |C|`$. Since $`|\alpha(u^{-1}\cdot)-\alpha|\,|C|`$ is integrable, taking norms gives

```math
|(R_\infty(\alpha)F)(g(u,1))-(R_\infty(\alpha)F)(g)|\le |C|\int_{G_\infty}|\alpha(u^{-1}x)-\alpha(x)|\,dx\le \varepsilon |C|,
```

where as noted above every $`x`$ with $`\alpha(u^{-1}x)\ne\alpha(x)`$ belongs to $`US`$.

Let $`r=|n|`$, let $`C_0=C_{\mathrm{cusp}}(E,n,N)`$ be the [cusp constant](../definitions/grh_cusp_const.md), and set

```math
q=\left(\frac{\delta}{M C_0^2}\right)^r,\qquad H=q^{-1},\qquad R=H^A.
```

The defining expression for $`C_0`$ is at least $`1`$, since the root discriminant is positive and the remaining terms before the final $`1`$ are nonnegative. Hence $`q>0`$, including when $`r=0`$. Write $`\lambda_{V\cdot g}`$ for the [capped first minimum](../definitions/grh_first_minimum.md) of $`V`$ moved by $`g`$. By the definition of the height and [its positivity](grh_space_height_pos.md), $`h(g)=\lambda_{V\cdot g}^{-1}>0`$, so $`\lambda_{V\cdot g}>0`$. In particular, $`\lambda_{V\cdot g}\ge q`$ implies $`h(g)\le H`$.

Now fix a form $`F`$ of level $`K`$ with $`|F(g)|\le c`$ for all $`g`$. Evaluating this bound at the identity gives $`c\ge 0`$. Fix $`t\in G`$ and define $`m(g)=\min\{h(g),h(t)\}`$ and $`f(g)=|F(g)|m(g)^A`$. The function $`f`$ is bounded above by $`c h(t)^A`$. Suppose $`L\ge 0`$ is any upper bound for $`f`$. If $`\lambda_{V\cdot g}\ge q`$, then $`m(g)\le h(g)\le H`$ and $`f(g)\le cR`$.

Suppose instead that $`\lambda_{V\cdot g}< q`$. For $`x\in US`$, the compact-set height comparison and $`D\ge 1`$ give

```math
m(g)\le \min\{D h(g(x,1)),D h(t)\}=D\,m(g(x,1)).
```

Thus $`m(g(x,1))\ge m(g)/D>0`$. Dividing the bound $`f(g(x,1))\le L`$ by $`m(g(x,1))^A`$ yields

```math
|F(g(x,1))|\le \frac{D^A L}{m(g)^A}.
```

For every $`u`$ with $`d(u,1)\le\delta`$, this bounds all values needed in the convolution estimate. Using $`R_\infty(\alpha)F=F`$ and the nonnegativity of the chosen bound, we obtain

```math
|F(g(u,1))-F(g)|\le \frac{L}{2m(g)^A}.
```

The hypotheses of the [bound for a form at a point with small first minimum](grh_norm_le_of_first_minimum_lt.md) now hold with $`N,M,\delta`$ and threshold $`q`$. The difference bound therefore gives $`|F(g)|\le L/(2m(g)^A)`$, and hence $`f(g)\le L/2`$.

Every nonnegative upper bound $`L`$ for $`f`$ thus yields the pointwise alternative $`f(g)\le L/2`$ or $`f(g)\le cR`$. By the maximum principle by halving upper bounds, $`f(g)\le cR`$ everywhere. Indeed, the supremum $`L_*`$ of the values of $`f`$ exists and is nonnegative. If $`L_*>cR`$, the alternative with $`L=L_*`$ gives the strictly smaller upper bound $`\max\{L_*/2,cR\}`$, a contradiction. Evaluating at $`t`$, where $`m(t)=h(t)`$, gives $`|F(t)|h(t)^A\le cR`$. The point $`t`$ was arbitrary, and the choice of $`R`$ preceded the choice of $`F,c,t`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ReproducingKernel.lean#L23-L39)

```lean
/-- Uniform decay: for a cusp kernel e, an open subgroup K of G_f and natural A there is R such
that every form F of type e and level K with |F| ≤ c satisfies |F(g)|·ht(g)^A ≤ cR for all
g. -/
lemma Space.exists_norm_mul_height_pow_le {B : ℕ} (he : IsCuspKernel B e) (K :
  OpenSubgroup (Gf E n)) A : ∃ R, ∀ {F c}, V.IsForm e F → HasLevel F K → (∀ g, ‖F g‖ ≤ c) →
  ∀ g, ‖F g‖ * V.height g ^ A ≤ c * R := by
  obtain ⟨⟨α, H⟩, M, hM, _⟩ := he.3, exists_principalLevel_subset K.mem_nhds_one
  have ⟨D, d, hD⟩ :=
    V.exists_height_le_mul (.prod ((isCompact_closedBall 1 1).mul α.2).inv isCompact_Kf)
  have ⟨δ, _, W⟩ := Metric.nhds_basis_closedBall_inv_nat_succ.mem_iff.1
    (eventually_norm_realConv_sub_le K α.integrable (ε := |D|⁻¹ ^ A / 2) (by positivity)).curry_nhds
  refine ⟨_, @fun F c y k l t ↦ .trans ?_ (le_of_halving (f :=
    fun g ↦ ‖F g‖ * (V.height g ⊓ V.height t) ^ A) (by grw [inf_le_right, l ·] <;> simp) ?_
    (fun C _ b g ↦ (lt_or_ge ..).imp ((le_div_iff₀ ?P).1 <| y.norm_le_of_firstMinimum_lt he
    (absNorm_mem _) hM (by tauto) (by bound) ?_ · fun u hu ↦ (by simpa [H, y.3 he.1.2]
    using (realConv_realConv y.isBoundedMeasurable α.integrable he.1.2 1)) ▸ ((W hu).self_of_nhds _
    y.isBoundedMeasurable k g fun x i ↦ (le_div_iff₀ ?P).2 (by grw [← one_mul (V.height t), ← d,
    hD 1 _ g ⟨(i.ne_or_ne 0).elim (⟨u, _, _, subset_closure ·, _⟩) (⟨1, _, _, subset_closure ·, _⟩),
    _⟩, ← mul_inf₀, mul_pow, mul_left_comm, b] <;> simp [d.trans', hu.trans, field])).trans ?_) (by
    grw [inf_le_left, height, ← ·, l] <;> simp [field])) t)⟩ <;> simp [field, *, (l 1).trans']
```
