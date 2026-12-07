---
type: definition
title: "Complex vector space of adelic automorphic forms of type $e$"
status: draft
depends_on: [grh_space_is_form, grh_space_2, grh_to_adele_2, grh_space_gamma]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Form"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "214-218"
  statement_hash: "ae0e6f4c0fa9"
  proof_hash: "044484e22d9d"
uses_definitions: [grh_space_petersson, grh_space_quot_measure]
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place $`w`$, of a complex embedding $`E\hookrightarrow\mathbb C`$ inducing $`w`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$ be a family of signs. Let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$, so $`V`$ consists of a matrix $`J`$ over $`E`$ indexed by $`n\times n`$ and a matrix $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles. Here $`J_{\mathbb A_E}=\iota(J)`$ is obtained by applying the [diagonal embedding](grh_to_adele_2.md) $`\iota`$ entrywise, and $`*`$ denotes conjugate transpose.

Write $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}(s))`$ and $`G=G_\infty\times G_f`$, where $`G_f`$ consists of $`a\in\mathrm{GL}_n(\mathbb A_{E,f})`$ satisfying $`a^*a=I`$. For any function $`e\colon G_\infty\to\mathbb C`$, we write $`\mathcal A(V,e)`$ for the complex vector subspace of $`\mathbb C^G`$ consisting of the functions $`F\colon G\to\mathbb C`$ that are [bounded automorphic forms of type](grh_space_is_form.md) $`e`$ on $`V`$, that is, have the following properties.

- $`F`$ is continuous and satisfies $`F(\gamma g)=F(g)`$ for all $`\gamma\in\Gamma_V`$ and $`g\in G`$, where $`\Gamma_V`$ is the [image of the rational unitary group](grh_space_gamma.md) in $`G`$.
- There exists an open subgroup $`K\le G_f`$ such that $`F(g(1,k))=F(g)`$ for all $`g\in G`$ and $`k\in K`$.
- There exists $`C\in\mathbb R`$ such that $`|F(g)|\le C`$ for all $`g\in G`$.
- If $`e`$ is integrable with respect to the volume measure $`dh`$ on $`G_\infty`$ used in the right convolution $`R_\infty`$, then for every $`g\in G`$,

```math
(R_\infty(e)F)(g):=\int_{G_\infty}e(h)F(g(h,1))\,dh=F(g).
```

The integral is the Bochner integral, with the convention that it is zero for a nonintegrable integrand. For nonintegrable $`e`$, the last condition is vacuous. The zero element is the zero function, and addition and complex scalar multiplication are pointwise.

We equip $`\mathcal A(V,e)`$ with the restriction of the [Petersson product](grh_space_petersson.md) associated with the [cutoff-weighted measure](grh_space_quot_measure.md) $`\mu_V`$ on $`G`$: for $`F,F'\in\mathcal A(V,e)`$,

```math
\langle F,F'\rangle_{\mathbb C}:=\langle F,F'\rangle=\int_G\overline{F(g)}\,F'(g)\,d\mu_V(g),
```

together with the induced norm $`\|F\|=\sqrt{\mathrm{Re}\langle F,F\rangle}=\bigl(\int_G|F(g)|^2\,d\mu_V(g)\bigr)^{1/2}`$. This makes $`\mathcal A(V,e)`$ a complex inner product space (conjugate-linear in the first argument and complex-linear in the second) and a normed space, for the following reasons.

1. *Square-integrability and pre-inner-product axioms.* By part 5 of [Cutoffs, finite quotient volume, and adelic level subgroups](../assets/grh_adelic_cutoff_finite_volume_level.md), $`\mu_V`$ has finite total mass on $`G`$. Every $`F\in\mathcal A(V,e)`$ is continuous (hence Borel measurable on the second-countable group $`G`$) and bounded, so $`F\in L^\infty(G,\mu_V)\subseteq L^2(G,\mu_V)`$. For any $`F,F'\in\mathcal A(V,e)`$, the integrand $`g\mapsto\overline{F(g)}F'(g)`$ is therefore $`\mu_V`$-integrable and $`\langle F,F'\rangle`$ coincides with the $`L^2(G,\mu_V)`$ inner product of the classes of $`F`$ and $`F'`$. In particular, it is conjugate-symmetric ($`\overline{\langle F',F\rangle}=\langle F,F'\rangle`$), additive and conjugate-linear in the first argument (hence linear in the second), and nonnegative ($`\mathrm{Re}\langle F,F\rangle=\int_G|F(g)|^2\,d\mu_V(g)\ge0`$).
2. *Positive definiteness.* Suppose $`F\in\mathcal A(V,e)`$ satisfies $`\langle F,F\rangle=0`$. Since $`F\in L^2(G,\mu_V)`$, the nonnegative function $`g\mapsto|F(g)|^2=\overline{F(g)}F(g)`$ is $`\mu_V`$-integrable with integral $`0`$, so $`F(g)=0`$ for $`\mu_V`$-almost every $`g\in G`$. Set $`Z=\{g\in G:F(g)=0\}`$ and $`U=G\setminus Z`$; by continuity and left $`\Gamma_V`$-invariance of $`F`$, $`U`$ is open (hence Borel) and left $`\Gamma_V`$-invariant, with $`\mu_V(U)=0`$. The group $`G=G_\infty\times G_f`$ is locally compact, second-countable, and Hausdorff with its Borel $`\sigma`$-algebra, and $`\Gamma_V=x^{-1}\iota(U(J)(E))x`$ is discrete in $`G`$ (since $`E`$ is discrete in $`\mathbb A_E`$, so $`M_n(E)`$ is discrete in $`M_n(\mathbb A_E)`$ and conjugation by $`x`$ is a homeomorphism), hence countable. By part 3 of [Cutoffs, finite quotient volume, and adelic level subgroups](../assets/grh_adelic_cutoff_finite_volume_level.md), a cutoff exists for counting measure $`\#_{\Gamma_V}`$ on $`\Gamma_V`$, so the chosen density $`\beta\colon G\to[0,\infty]`$ in $`\mu_V=\beta\mu_G`$ is measurable and satisfies $`\sum_{\gamma\in\Gamma_V}\beta(\gamma g)=1`$ for every $`g\in G`$. Here $`\mu_G`$ is the product left Haar measure on $`G`$, formed from the [Cayley-chart left Haar measure](../assets/grh_is_haar_measure_haar_u.md) on each archimedean factor $`U(\mathrm{diag}(s))`$ (as $`\mathrm{diag}(s)`$ is a Hermitian involution) and the left Haar measure on $`G_f`$ assigning mass $`1`$ to the stabilizer $`K_f`$ of the standard integral lattice. For the continuous action map $`\alpha\colon G\times\Gamma_V\to G`$, $`\alpha(g,\gamma)=\gamma g`$, Tonelli's theorem, left $`\Gamma_V`$-invariance of $`\mu_G`$, reindexing $`\gamma\mapsto\gamma^{-1}`$, and the cutoff identity show that for every Borel set $`A\subseteq G`$,

```math
(\mu_V\times\#_{\Gamma_V})\bigl(\alpha^{-1}(A)\bigr)
=\sum_{\gamma\in\Gamma_V}\int_{\gamma^{-1}A}\beta(g)\,d\mu_G(g)
=\int_A\sum_{\gamma\in\Gamma_V}\beta(\gamma^{-1}y)\,d\mu_G(y)
=\mu_G(A).
```

Since $`U`$ is left $`\Gamma_V`$-invariant, $`\alpha^{-1}(U)=U\times\Gamma_V`$, whence $`\mu_G(U)=\sum_{\gamma\in\Gamma_V}\mu_V(U)=0`$. Because the left Haar measure $`\mu_G`$ is strictly positive on every nonempty open subset of $`G`$ and $`U`$ is open, we obtain $`U=\emptyset`$, so $`F=0`$ on $`G`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L214-L218)

```lean
/-- The complex vector space of forms of type e for the space V, as a type; it carries the
Petersson inner product. -/
def Form := ↥(ofLinearComb {F | V'.IsForm e F} ⟨0, isAutomorphic_const .., by aesop, by simp⟩ fun _
  h _ k x y ↦ ⟨h.map₂ k.1 (x * · + y * ·), ⟨_, (by simp; grw [norm_add_le, norm_mul, norm_mul,
  h.2.choose_spec ·, k.2.choose_spec])⟩, have j F (h : V'.IsForm e F) i :=
    (And.intro (h.3 i) fun g ↦ (h.isBoundedMeasurable.integrable_mul_comp i (g * ⟨·, 1⟩)).const_mul)
  by simp_all [mul_add, integral_add, mul_left_comm]⟩) deriving AddCommGroup, Module ℂ
```
