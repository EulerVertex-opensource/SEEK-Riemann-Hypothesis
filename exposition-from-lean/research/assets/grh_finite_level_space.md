---
type: lemma
title: "Finite-dimensionality of fixed-level forms of cusp-kernel type"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_mul_height_pow_le, grh_mahler_criterion, grh_space_height_pos, grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u, lib_left_translation_continuous_lp]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_g_inf_2, grh_space_2, grh_is_cusp_kernel, grh_space_height, grh_is_bounded_measurable, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.finite_levelSpace"
  module: "Lib.Adelic.CuspForms.ReproducingKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ReproducingKernel.lean"
  lines: "54-64"
  statement_hash: "b83396f9fc31"
  proof_hash: "d00dca39848e"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$ be a choice of signs. Write $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}(s))(\mathbb C)`$ for the [archimedean unitary group](../definitions/grh_g_inf_2.md) and $`G_f=U(I_n)(\mathbb A_{E,f})`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`U(H)`$ consists of the invertible matrices $`u`$ satisfying $`u^*Hu=H`$. Set $`G=G_\infty\times G_f`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md), consisting of an $`n\times n`$ matrix $`J`$ over $`E`$ and an element $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*Jx`$, with $`J`$ embedded in the adeles, is $`\mathrm{diag}(s)`$ at every infinite place and $`I_n`$ at the finite adeles. Write $`\Gamma=x^{-1}U(J)(E)x\subseteq G`$, using the same adelic embedding.

Let $`B\in\mathbb N`$ and suppose $`e\colon G_\infty\to\mathbb C`$ is a [cusp kernel of order](../definitions/grh_is_cusp_kernel.md) $`B`$. Explicitly, write $`N(u)=\prod_{w\mid\infty}\|u_w\|_{\mathrm{op}}`$ for the product of the operator norms of the underlying matrices, and use the fixed measure $`\mu`$ on $`G_\infty`$ from the definition of a cusp kernel. The function $`e`$ is continuous and integrable, satisfies $`e(u^{-1})=\overline{e(u)}`$ for every $`u`$, and has $`e(1)\ne0`$. For every $`p,q\in G_\infty`$ it satisfies

```math
\int_{G_\infty} e(z)e((zp)^{-1}q)\,d\mu(z)=\frac{e(p^{-1})}{e(1)}e(q).
```

The function $`u\mapsto |e(u)|N(u)^{B+1}`$ is integrable, and there exists a real $`C`$ such that $`|e(u)|N(u)^B\le C`$ for every $`u\in G_\infty`$. There also exists a continuous compactly supported $`\alpha\colon G_\infty\to\mathbb C`$ such that for every $`y\in G_\infty`$,

```math
\int_{G_\infty}\alpha(u)e(u^{-1}y)\,d\mu(u)=e(y).
```

Then for every open subgroup $`K\le G_f`$, the space of forms of type $`e`$ fixed by $`K`$ is finite-dimensional over $`\mathbb C`$. Concretely, this is the vector space of bounded continuous functions $`F\colon G\to\mathbb C`$ satisfying $`F(\gamma g)=F(g)`$ for every $`\gamma\in\Gamma`$ and $`g\in G`$, and $`F(g(1,k))=F(g)`$ for every $`k\in K`$ and $`g\in G`$, together with the reproduction identity for the right convolution $`R_\infty(e)`$

```math
(R_\infty(e)F)(g):=\int_{G_\infty} e(u)F(g(u,1))\,d\mu(u)=F(g)\qquad(g\in G).
```

## Proof

Let $`W`$ denote the fixed-level space and let $`h(g)=\mathrm{ht}_V(g)`$ be the [height](../definitions/grh_space_height.md). Since the level subspace of forms consists of the right-invariant forms, each member of $`W`$ has level $`K`$ in the pointwise sense of the statement. Each member is also left $`\Gamma`$-invariant and bounded. Since $`e`$ is an idempotent kernel, it is integrable, so the definition of a form of type $`e`$ gives $`R_\infty(e)F=F`$ for every $`F\in W`$.

Apply the [uniform decay in height for forms of fixed cusp-kernel type and level](grh_exists_norm_mul_height_pow_le.md) with exponent $`1`$. It gives one real constant $`R`$, independent of $`F`$ and its bound, such that for every $`F\in W`$ and every global bound $`M`$ on $`|F|`$,

```math
|F(g)|h(g)\le MR\qquad(g\in G).
```

By [Mahler’s compactness criterion for the adelic unitary group](grh_mahler_criterion.md) at $`2R`$, there is a compact set $`D\subseteq G`$ such that, whenever $`h(g)\le 2R`$, some $`\gamma\in\Gamma`$ satisfies $`\gamma g\in D`$.

We now construct an open neighborhood $`U`$ of $`1`$ in $`G`$, depending only on $`e`$ and $`K`$, on which right translation varies uniformly by at most $`M/2`$ for every $`F\in W`$ with global bound $`M\ge0`$ and every base point $`b\in G`$. At each infinite place, $`\mathrm{diag}(s)`$ is a Hermitian involution because its entries on the diagonal are $`\pm1`$. By [the compact-dual Haar measure construction, part 1](grh_compact_dual_haar_measure.md), the designated volume on this factor is its Cayley-chart measure. By [the left Haar property for Hermitian involutions](grh_is_haar_measure_haar_u.md), each such volume is left Haar. Their finite product $`\mu`$ is therefore a left Haar measure on $`G_\infty`$. Let $`z=(v,k)\in G_\infty\times K`$. By right $`K`$-invariance of $`F`$, for every $`u\in G_\infty`$ we have $`F(bz(u,1))=F(b(vu,1)(1,k))=F(b(vu,1))`$. Every $`F\in W`$ is [boundedly strongly measurable](../definitions/grh_is_bounded_measurable.md), and both $`e`$ and its left translate $`u\mapsto e(v^{-1}u)`$ are integrable on $`G_\infty`$, so the products $`u\mapsto e(u)F(b(u,1))`$ and $`u\mapsto e(v^{-1}u)F(b(u,1))`$ are integrable. Using $`R_\infty(e)F=F`$ at $`bz`$ and $`b`$, substituting $`u\mapsto v^{-1}u`$ in the first integral by left Haar invariance of $`\mu`$, and subtracting gives

```math
F(bz)-F(b)=\int_{G_\infty}\bigl(e(v^{-1}u)-e(u)\bigr)F(b(u,1))\,d\mu(u).
```

Since $`|F(b(u,1))|\le M`$ for every $`u\in G_\infty`$, taking absolute values yields $`|F(bz)-F(b)|\le M\int_{G_\infty}|e(v^{-1}u)-e(u)|\,d\mu(u)=M\|e(v^{-1}\cdot)-e\|_{L^1(\mu)}`$. Since $`G_\infty`$ is a finite product of locally compact unitary groups and $`e\in L^1(G_\infty,\mu)`$, [continuity of left translation](../library/folland_abstract_harmonic_analysis/assets/lib_left_translation_continuous_lp.md) with $`p=1`$ gives an open neighborhood $`A`$ of $`1`$ in $`G_\infty`$ such that $`\|e(v^{-1}\cdot)-e\|_{L^1(\mu)}\le 1/2`$ for all $`v\in A`$. Setting $`U=A\times K`$ gives an open neighborhood of $`1`$ in $`G`$ (independent of $`F`$, $`M`$, and $`b`$) on which

```math
|F(bz)-F(b)|\le M/2\qquad(b\in G,\ z\in U)
```

for every $`F\in W`$ with global bound $`M\ge0`$.

The left translates $`bU`$ for $`b\in G`$ form an open cover of $`D`$, since $`1\in U`$ and left translation is a homeomorphism. Choose a finite subcover $`D\subseteq\bigcup_{i=1}^r b_iU`$. Evaluation at $`b_1,\ldots,b_r`$ is a complex-linear map $`W\to\mathbb C^r`$. To show its kernel is zero, suppose $`F(b_i)=0`$ for every $`i`$ and let $`M\ge0`$ be any global bound on $`|F|`$. If $`M=0`$, then $`F=0`$. If $`M>0`$ and $`|F(g)|>M/2`$ at some $`g`$, [positivity of the height](grh_space_height_pos.md) gives

```math
\tfrac{M}{2}h(g)<|F(g)|h(g)\le MR.
```

Thus $`h(g)<2R`$, so there is a $`\gamma\in\Gamma`$ with $`\gamma g\in D`$. Write $`\gamma g=b_i z`$ with $`z\in U`$. Left invariance, the evaluation condition, and the convolution estimate give

```math
|F(g)|=|F(\gamma g)|=|F(b_i z)-F(b_i)|\le M/2,
```

contradicting the choice of $`g`$. Hence $`M/2`$ is a global bound whenever $`M`$ is. Starting with a nonnegative global bound $`M_0`$ and iterating gives $`|F(g)|\le 2^{-j}M_0`$ for every $`j\in\mathbb N`$ and every $`g\in G`$. Letting $`j\to\infty`$ gives $`F=0`$. This is the zero-bound case of the maximum principle by halving upper bounds.

The evaluation map therefore has zero kernel and is injective. Its image is a complex subspace of $`\mathbb C^r`$, so $`W`$ is finite-dimensional.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ReproducingKernel.lean#L54-L64)

```lean
/-- If e is a cusp kernel on G_∞ and K is an open subgroup of G_f, the forms of type e fixed by
K make up a finite-dimensional complex vector space. -/
lemma Space.finite_levelSpace : Module.Finite ℂ (levelSpace (V.formRep e) K) :=
  (exists_norm_mul_height_pow_le he K 1).elim fun R d ↦
  (V.mahler_criterion (2 * R)).elim fun C ⟨c, hC⟩ ↦ (compact_covered_by_mul_left_translates c ⟨1,
  mem_interior_iff_mem_nhds.2 (eventually_norm_realConv_sub_le K
  he.1.2 one_half_pos)⟩).elim fun t ht ↦ .of_injective (.domRestrict (.domRestrict (.funLeft _ _
  (·.1⁻¹ : t → _)) _) _) (.of_ker _ fun ⟨⟨F, y⟩, k⟩ h ↦ have k := mem_levelSpace_formRep_iff.1 k
  by congr; simpa [funext_iff] using le_of_halving y.2.choose_spec le_rfl fun M _ b g ↦
    or_not.imp_right fun _ ↦ have ⟨_, _, m⟩ := hC g (by nlinarith [d y k b g, V.height_pos g])
    have ⟨a, ha, m⟩ := mem_iUnion₂.1 (ht m)
    by simpa [(congr($h ⟨a, ha⟩) : F _ = 0), y.rat_mul, *, y.3 he.1.2, inv_mul_eq_div] using
        m M y.isBoundedMeasurable k a⁻¹)
```
