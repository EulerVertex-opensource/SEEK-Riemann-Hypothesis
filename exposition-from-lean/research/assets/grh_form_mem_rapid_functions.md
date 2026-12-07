---
type: lemma
title: "Rapid decay of forms attached to a conjugate pair of cusp kernels"
status: draft
source:
  kind: note
depends_on: [grh_gap_mem_rapid_functions, grh_exists_norm_mul_height_pow_le]
uses_definitions: [grh_is_conj_kernel_pair, grh_space_form, grh_rapid_functions, grh_space_2, grh_is_cusp_kernel, grh_space_height, grh_space_is_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsConjKernelPair.form_mem_rapidFunctions"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "410-411"
  statement_hash: "36972b3a4d28"
  proof_hash: "16bafc183087"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign assignment, and let $`S`$ be a [Hermitian space with an adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`S`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that the adelic Gram matrix $`x^*Jx`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Write $`G_\infty`$ for the product of one copy of $`U(\mathrm{diag}(s))`$ over each infinite place of $`E`$, write $`G_f`$ for the unitary group of the identity matrix over the finite adeles of $`E`$, and put $`G=G_\infty\times G_f`$.

Fix $`k:\{\mathrm{false},\mathrm{true}\}\to(G_\infty\to\mathbb C)`$ and $`d\in\{\mathrm{false},\mathrm{true}\}`$. Suppose that $`k`$ is a [conjugate kernel pair](../definitions/grh_is_conj_kernel_pair.md): for every Boolean $`b`$, the function $`k(b)`$ is a [cusp kernel](../definitions/grh_is_cusp_kernel.md) of order $`0`$ and $`k(\neg b)=\overline{k(b)}`$ pointwise. Then for every $`y\in\mathcal A(S,k(d))`$, its underlying function $`F:G\to\mathbb C`$ belongs to $`\mathcal A^{\mathrm{rd}}(S)`$, the [subrepresentation](../definitions/grh_rapid_functions.md) of $`S`$-automorphic functions of rapid decay under right translation by $`G_f`$. Here $`\mathcal A(S,e)`$ is the [space of forms of type](../definitions/grh_space_form.md) $`e`$, and a form of type $`e`$ is an $`S`$-automorphic bounded function $`F`$ satisfying $`R(e)F=F`$ whenever $`e`$ is integrable, where $`R(e)`$ is right convolution over $`G_\infty`$. Rapid decay means that for every $`B\in\mathbb N`$ there is a real constant $`C`$ such that

```math
|F(g)|\,\mathrm{ht}_S(g)^B\le C\qquad\text{for every }g\in G,
```

where $`\mathrm{ht}_S`$ is the [height](../definitions/grh_space_height.md) attached to $`S`$.

## Proof

By the definition of a [conjugate kernel pair](../definitions/grh_is_conj_kernel_pair.md), the function $`e=k(d)`$ is a [cusp kernel](../definitions/grh_is_cusp_kernel.md) of order $`0`$ on $`G_\infty`$; in particular, $`e`$ is integrable with respect to the product Cayley-chart Haar measure on $`G_\infty`$. Since $`y\in\mathcal A(S,k(d))`$, the definition of the [space of forms of type](../definitions/grh_space_form.md) $`e`$ implies that its underlying function $`F`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e`$ on $`S`$: $`F`$ is continuous on $`G`$, left $`\Gamma_S`$-invariant, right invariant under some open subgroup $`K\le G_f`$, bounded globally by some $`c\in\mathbb R`$ with $`|F(g)|\le c`$ for all $`g\in G`$, and satisfies $`R(e)F=F`$ (as $`e`$ is integrable). Applying [the rapid-decay theorem for forms of cusp-kernel type](grh_gap_mem_rapid_functions.md) to $`S`$ and the order-$`0`$ cusp kernel $`e=k(d)`$ therefore yields $`F\in\mathcal A^{\mathrm{rd}}(S)`$. More explicitly, by [uniform decay in height for forms of fixed cusp-kernel type and level](grh_exists_norm_mul_height_pow_le.md) applied to $`e=k(d)`$, the open level $`K\le G_f`$, and any height exponent $`B\in\mathbb N`$, there exists $`R\in\mathbb R`$ (independent of $`F`$ and $`c`$) such that $`|F(g)|\,\mathrm{ht}_S(g)^B\le cR`$ for all $`g\in G`$, where $`\mathrm{ht}_S`$ is the capped first-minimum [height](../definitions/grh_space_height.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L410-L411)

```lean
lemma IsConjKernelPair.form_mem_rapidFunctions (h : IsConjKernelPair k) (y : S.Form (k d)) :
  ↑y ∈ S.rapidFunctions := y.2.mem_rapidFunctions (h _).1
```
