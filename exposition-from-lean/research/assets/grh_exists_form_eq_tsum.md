---
type: lemma
title: "Poincaré Series at Fixed Level via Archimedean Convolution"
status: draft
source:
  kind: note
depends_on: [grh_exists_form_eq_real_conv]
uses_definitions: [grh_space_2, grh_space_gamma, grh_std_form_2, grh_is_bounded_measurable, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_form_eq_tsum"
  module: "Lib.Adelic.CuspForms.ReproducingKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ReproducingKernel.lean"
  lines: "83-93"
  statement_hash: "8b2301bd7ef2"
  proof_hash: "fbda3fc3e67c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{\pm1\}`$, and fix a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V=(J,a)`$ for $`(E,n,s)`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$ and $`a\in\mathrm{GL}_n(\mathbb A_E)`$ satisfies $`a^*J_{\mathbb A}a=J_{s,\mathbb A}`$, where the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Write $`G=G_\infty\times G_f`$, where $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}(s))(\mathbb C)`$ and $`G_f=\{b\in\mathrm{GL}_n(\mathbb A_{E,f}):b^*b=1\}`$. Let $`\Gamma=\Gamma_V`$ be the [image](../definitions/grh_space_gamma.md) of the rational unitary group $`U(J)(E)`$ under adelic embedding and conjugation by $`a^{-1}`$. Use the fixed volume measure $`\mu`$ on $`G_\infty`$ and write the right convolution as

```math
(R_\infty(e)F)(g)=\int_{G_\infty} e(x)F(g(x,1))\,d\mu(x).
```

Let $`e:G_\infty\to\mathbb C`$ be an idempotent kernel on $`G_\infty`$: continuous and integrable, with $`e(u^{-1})=\overline{e(u)}`$ for every $`u\in G_\infty`$, $`e(1)\ne0`$, and, for all $`x,y\in G_\infty`$,

```math
\int_{G_\infty} e(z)e((zx)^{-1}y)\,d\mu(z)=\frac{e(x^{-1})}{e(1)}e(y).
```

Let $`K\le G_f`$ be open. Let $`\iota`$ be countable and let $`W_i:G\to\mathbb C`$ be measurable for every $`i\in\iota`$. Suppose that $`c:G\to\mathbb C`$ has level $`K`$, that is, $`c`$ is right $`K`$-invariant, meaning that $`c(g(1,k))=c(g)`$ for every $`k\in K`$ and $`g\in G`$. Assume that for every $`g\in G`$,

```math
\sum_{\gamma\in\Gamma}c(\gamma g)=\sum_{i\in\iota}W_i(g).
```

Let $`M\in[0,\infty]`$ satisfy $`M\ne\infty`$, and suppose that for every $`g\in G`$,

```math
\sum_{i\in\iota}\|W_i(g)\|_e\le M,
```

where $`\|z\|_e`$ is the complex norm regarded as an extended nonnegative real. All sums are unordered sums and take value zero for nonsummable families. Integrals are Bochner integrals and take value zero for nonintegrable functions.

Then there exists a form $`y`$ of type $`e`$ for $`V`$ at level $`K`$, whose underlying function satisfies, for every $`g\in G`$,

```math
y(g)=\sum_{i\in\iota}(R_\infty(e)W_i)(g).
```

Here a form of type $`e`$ is a bounded, continuous, left $`\Gamma`$-invariant function on $`G`$ that has level some open subgroup of $`G_f`$ and is fixed by $`R_\infty(e)`$ whenever $`e`$ is integrable. Level $`K`$ means that the form is fixed by right translation by every $`(1,k)`$ with $`k\in K`$, that is, it lies in the level subspace $`\mathcal A(V,e)^{K,1}`$ of the finite-adelic right translation $`R_{V,e}`$ with the trivial character.

## Proof

Put $`P(g)=\sum_{i\in\iota}W_i(g)`$. The finite bound on the extended sum of norms implies absolute summability at every $`g`$. Choose an increasing sequence of finite subsets exhausting $`\iota`$. The associated finite sums are measurable and converge pointwise to $`P`$. Thus $`P`$ is measurable and, because the target $`\mathbb C`$ is separable, strongly measurable. The triangle inequality on finite sums, followed by the pointwise limit, gives $`\|P(g)\|\le M_{\mathbb R}`$ for all $`g`$, where $`M_{\mathbb R}`$ is the real value of the finite extended nonnegative number $`M`$. This shows that $`P`$ is [boundedly strongly measurable](../definitions/grh_is_bounded_measurable.md).

For $`\delta\in\Gamma`$, the assumed identity and associativity give

```math
P(\delta g)=\sum_{\gamma\in\Gamma}c((\gamma\delta)g)=\sum_{\gamma\in\Gamma}c(\gamma g)=P(g).
```

The middle equality uses reindexing by the bijection $`\gamma\mapsto\gamma\delta`$ of the subgroup $`\Gamma`$. Reindexing by a bijection preserves the sum, also under the convention for nonsummable families. For $`k\in K`$, associativity and the level condition on $`c`$ give

```math
P(g(1,k))=\sum_{\gamma\in\Gamma}c((\gamma g)(1,k))=\sum_{\gamma\in\Gamma}c(\gamma g)=P(g).
```

The second equality holds term by term. Applying [the result that archimedean convolution by an idempotent kernel produces a level-fixed automorphic form](grh_exists_form_eq_real_conv.md) to the bounded strongly measurable function $`P`$, its left $`\Gamma`$-invariance, its level $`K`$, and the idempotent kernel $`e`$ gives a form $`y`$ of type $`e`$ at level $`K`$ whose underlying function is $`R_\infty(e)P`$.

Fix $`g\in G`$ and set $`f_i(x)=e(x)W_i(g(x,1))`$ on $`G_\infty`$. The map $`x\mapsto g(x,1)`$ is continuous and Borel measurable, and $`e`$ is continuous. Hence every $`f_i`$ is measurable and therefore strongly measurable, in particular almost everywhere strongly measurable for $`\mu`$. Multiplicativity of the complex norm and the uniform bound give

```math
\sum_i\|f_i(x)\|_e=\|e(x)\|_e\sum_i\|W_i(g(x,1))\|_e\le \|e(x)\|_e M.
```

The equality follows by pulling the nonnegative constant $`\|e(x)\|_e`$ out of the sum. Taking the nonnegative integral gives

```math
\int_{G_\infty}\sum_i\|f_i(x)\|_e\,d\mu(x)\le M\int_{G_\infty}\|e(x)\|_e\,d\mu(x)<\infty,
```

where finiteness follows from integrability of $`e`$ and finiteness of $`M`$. Thus summing integrals of a countable family with integrable absolute sum gives that the family of integrals $`\int f_i\,d\mu`$ sums to $`\int\sum_i f_i\,d\mu`$. For each $`x`$, multiplication by the fixed scalar $`e(x)`$ commutes with the absolutely convergent sum defining $`P(g(x,1))`$, so $`\sum_i f_i(x)=e(x)P(g(x,1))`$. Consequently

```math
y(g)=(R_\infty(e)P)(g)=\int_{G_\infty}\sum_i f_i(x)\,d\mu(x)=\sum_i\int_{G_\infty}f_i(x)\,d\mu(x)=\sum_i (R_\infty(e)W_i)(g).
```

Since $`g`$ was arbitrary, this is the required equality of underlying functions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ReproducingKernel.lean#L83-L93)

```lean
/-- Poincaré series: let e be a kernel on G_∞, c right invariant under an open K ⊆ G_f, and ∑_Γ
c(γg) = ∑_i W_i(g) with countably many measurable W_i and ∑|W_i| bounded. Then ∑ R(e)W_i is
a form of type e. -/
lemma Space.exists_form_eq_tsum {s} {V : Space E n s} {e} (he : IsIdempotentKernel e) (K :
  OpenSubgroup _) {ι} [Countable ι] {W : ι → _} (hc : ∀ i, Measurable (W i)) {c} (hK : HasLevel c K)
  (hP : ∀ g, ∑' γ : V.Γ, c (↑γ * g) = ∑' i, W i g) {M} (hM : M ≠ ⊤) (h : ∀ g, ∑' i, ‖W i g‖ₑ ≤ M) :
  ∃ y : levelSpace (V.formRep e) K, y.1.1 = fun g ↦ ∑' i, realConv e (W i) g := by
  convert exists_form_eq_realConv K ⟨by fun_prop, _,
    (toReal_mono hM <| enorm_tsum_le_tsum_enorm.trans <|
    h ·)⟩ (fun γ m g ↦ by rw [← hP, ← (Equiv.mulRight ⟨γ, m⟩⁻¹).tsum_eq]; simp [hP])
    (by simp +contextual [← hP, ← mul_assoc, hK]) he
  simp [realConv, ← tsum_mul_left]; have := he.1.measurable
  rw [(hasSum_integral_of_lintegral _).tsum_eq]
  simp; grw [h, lintegral_mul_const'] <;> finiteness [he.2.2]
```
