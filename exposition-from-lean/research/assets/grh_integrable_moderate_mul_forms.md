---
type: lemma
title: "Integrability of a moderately weighted product of adelic forms"
status: draft
source:
  kind: note
depends_on: [grh_form_mem_rapid_functions, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_is_conj_kernel_pair, grh_moderate_weight, grh_space_form, grh_space_quot_measure, grh_is_cusp_kernel, grh_rapid_functions, grh_space_height, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.integrable_moderate_mul_forms"
  module: "Lib.Weil.CompactLift.RallisFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/RallisFormula.lean"
  lines: "129-132"
  statement_hash: "2cd5fb68c648"
  proof_hash: "2df5388d54ce"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ and $`m`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$ be sign vectors, and let $`S\in\mathrm{Space}(E,n,s)`$ and $`T\in\mathrm{Space}(E,m,t)`$ be Hermitian spaces with chosen adelic points. Such a space consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ for which the Gram matrix $`x^*Jx`$, with $`J`$ embedded in the adeles, is the prescribed sign matrix at every infinite place and the identity at the finite places.

Write $`G_s=G_{\infty,s}\times G_f(E,n)`$, where $`G_{\infty,s}`$ is the product of the complex unitary groups of $`\mathrm{diag}(s)`$ over the infinite places of $`E`$ and $`G_f(E,n)`$ is the finite adelic unitary group of the identity matrix. Define $`G_t`$ and $`G_{\infty,t}`$ using $`m,t`$. Let $`\mu_S`$ be the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G_s`$ obtained by weighting Haar measure by the chosen cutoff for counting measure on $`\Gamma_S`$, the image of the rational unitary group conjugated by the chosen adelic point.

Fix $`k:\{\mathrm{false},\mathrm{true}\}\to(G_{\infty,s}\to\mathbb C)`$, $`d\in\{\mathrm{false},\mathrm{true}\}`$, $`e:G_{\infty,t}\to\mathbb C`$, and $`r\in G_t`$. Assume that for each Boolean $`b`$, $`k(b)`$ is a [cusp kernel](../definitions/grh_is_cusp_kernel.md) of order $`0`$ and $`k(\neg b)=\overline{k(b)}`$ pointwise.

For every moderate weight $`w`$ from $`S`$ to $`T`$, every $`f\in\mathcal A(S,k(d))`$, and every $`y\in\mathcal A(T,e)`$, the function

```math
z\longmapsto M_w(z)\,f(z)\,y\bigl(j_w(z)r\bigr),\qquad z\in G_s,
```

is integrable with respect to $`\mu_S`$. Here a moderate weight consists of continuous maps $`M_w:G_s\to\mathbb C`$, its weight function, and $`j_w:G_s\to G_t`$, its group map, satisfying $`\lvert M_w(z)\rvert\le C\,\mathrm{ht}_S(z)^B`$ for some $`C\in\mathbb R`$, $`B\in\mathbb N`$ and all $`z`$, and $`\mathrm{ht}_T(j_w(z))\le\mathrm{ht}_S(z)C'`$ for some $`C'\in\mathbb R`$ and all $`z`$. The space $`\mathcal A(V,e)`$ consists of the [forms of type](../definitions/grh_space_form.md) $`e`$ on a space $`V`$: a form of a given type on either space is a continuous bounded complex-valued function on its adelic group, invariant under left multiplication by its rational subgroup and right multiplication by some open subgroup of its finite adelic group, and fixed by right archimedean convolution by the type function whenever the latter is integrable.

## Proof

Write $`M=M_w`$ and $`j=j_w`$. By [rapid decay of forms attached to a conjugate pair of cusp kernels](grh_form_mem_rapid_functions.md), the form $`f`$ of type $`k(d)`$ lies in the space $`\mathcal A^{\mathrm{rd}}(S)`$ of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md). Membership gives rapid decay on $`G_s`$, meaning that for every $`B\in\mathbb N`$ there is a constant bounding $`\lvert f(z)\rvert\,\mathrm{ht}_S(z)^B`$ uniformly in $`z`$. Since $`M`$ has moderate growth, there exist $`C\in\mathbb R`$ and $`B_0\in\mathbb N`$ such that $`\lvert M(z)\rvert\le C\,\mathrm{ht}_S(z)^{B_0}`$ for all $`z\in G_s`$. By the definition of the [height](../definitions/grh_space_height.md) as the reciprocal of a nonnegative infimum, $`\mathrm{ht}_S(z)\ge 0`$ for every $`z\in G_s`$ (using item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md) if the infimum were zero). Since $`C\le\lvert C\rvert`$, for every $`B\in\mathbb N`$ a uniform bound $`\lvert f(z)\rvert\,\mathrm{ht}_S(z)^{B_0+B}\le D`$ yields $`\lvert M(z)f(z)\rvert\,\mathrm{ht}_S(z)^B\le\lvert C\rvert\,\lvert f(z)\rvert\,\mathrm{ht}_S(z)^{B_0+B}\le\lvert C\rvert D`$, so the pointwise product $`c=Mf`$ has rapid decay. Taking $`B=0`$ (where $`\mathrm{ht}_S(z)^0=1`$) gives a constant $`D_0`$ such that $`\lvert c(z)\rvert\le D_0`$ for all $`z\in G_s`$ (with $`D_0\ge\lvert c(1)\rvert\ge 0`$). The weight function $`M`$ is continuous by its definition, and $`f`$ is continuous because it is a form; hence $`c`$ is continuous, and therefore Borel (and, since $`\mathbb C`$ is second-countable, strongly) measurable on $`G_s`$. Because $`E`$ is a CM number field with a chosen CM type, $`n`$ is a finite index set, and $`S`$ is a Hermitian space with a chosen adelic point of sign vector $`s`$, part 5 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) shows that the cutoff-weighted measure $`\mu_S`$ has finite total mass, $`\mu_S(G_s)<\infty`$. Being strongly measurable and uniformly bounded on the finite measure space $`(G_s,\mu_S)`$, the function $`c`$ lies in $`L^\infty(\mu_S)`$ and satisfies $`\int_{G_s}\lvert c(z)\rvert\,d\mu_S(z)\le D_0\,\mu_S(G_s)<\infty`$, so $`c`$ is integrable with respect to $`\mu_S`$.

The map $`j_r:G_s\to G_t`$ given by $`j_r(z)=j(z)r`$ is continuous because $`j`$ is continuous and right translation by $`r`$ is continuous in the adelic topological group $`G_t`$. Both adelic groups carry their Borel measurable structures, so $`j_r`$ is measurable. Since $`y`$ is a form, it is strongly measurable and has a uniform bound $`\lvert y(u)\rvert\le A`$ for $`u\in G_t`$. Consequently $`y\circ j_r`$ is strongly measurable and has the same bound. The product $`c(y\circ j_r)`$ is therefore almost everywhere strongly measurable, and its norm is bounded pointwise by $`A\lvert c\rvert`$, which has finite integral. This is the bounded-multiplier step of integrability of a product with a bounded strongly measurable composition and proves the asserted integrability.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/RallisFormula.lean#L129-L132)

```lean
lemma Space.integrable_moderate_mul_forms {k d e r} (h : IsConjKernelPair k) (w :
  S.ModerateWeight T) (f : S.Form (k d)) (y : T.Form e) : Integrable (fun z ↦ w.weightFn z * f z * y
  (w.groupMap z * r)) S.quotMeasure := y.2.isBoundedMeasurable.integrable_mul_comp
  (((h.form_mem_rapidFunctions f).2.mul w.3).integrable (w.weightFn.2.mul f.2.continuous)) _
```
