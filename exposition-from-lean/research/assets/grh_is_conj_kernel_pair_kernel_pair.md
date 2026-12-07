---
type: lemma
title: "Large-gap parameters give a conjugate pair of archimedean cusp kernels"
status: draft
source:
  kind: note
depends_on: [grh_is_cusp_kernel_type_kernel, grh_conj_ds_kernel_neg]
uses_definitions: [grh_to_hc_param, grh_is_conj_kernel_pair, grh_kernel_pair, grh_type_kernel, grh_ds_kernel, grh_is_cusp_kernel, grh_has_large_gap, grh_gap_threshold]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isConjKernelPair_kernelPair"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "394-398"
  statement_hash: "014a97956e67"
  proof_hash: "407b4f5ca3c7"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a nonempty finite index set, let $`N=|n|`$, and let $`s\colon n\to\{\pm1\}`$ be a sign vector. Write $`J=\mathrm{diag}(s)`$ and $`U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$. Let $`l`$ assign an integer vector $`l_w\in\mathbb Z^n`$ to each infinite place $`w`$ of $`E`$. For a Boolean $`a`$, set $`l_w^{(\mathrm{false})}=l_w`$ and $`l_w^{(\mathrm{true})}=-l_w`$. On $`G_\infty=\prod_{w\mid\infty}U(J)`$ define the [kernel pair](../definitions/grh_kernel_pair.md)

```math
k_a(x)=e^{(a)}_{l,s}(x)=\prod_{w\mid\infty} e_{l_w^{(a)}}(x_w),
```

where $`e_p`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md) for signs $`s`$ and doubled Harish–Chandra parameter $`p`$. Fix a Boolean $`d`$. Suppose that at every infinite place $`w`$, the vector $`p=l_w^{(d)}`$ has pairwise distinct entries, each $`p_i+N-1`$ is even, and

```math
|p_i-p_j|\ge 1000N^3\qquad\text{whenever }s_i\ne s_j.
```

Then for every Boolean $`a`$, the function $`k_a`$ is a [cusp kernel](../definitions/grh_is_cusp_kernel.md) of order $`0`$ on $`G_\infty`$, and $`k_{\neg a}(x)=\overline{k_a(x)}`$ for every $`x\in G_\infty`$.

## Proof

The hypothesis says that $`p`$ has a [large gap](../definitions/grh_has_large_gap.md) relative to $`0`$ at each place, since [regarding an integer vector as a Harish-Chandra parameter](../definitions/grh_to_hc_param.md) leaves it unchanged and the [gap threshold](../definitions/grh_gap_threshold.md) is $`500N^3+0=500N^3`$. Negation preserves distinctness and absolute coordinate differences. It also preserves the parity condition because $`(-p_i+N-1)-(p_i+N-1)=-2p_i`$. Thus having a gap at the stated threshold is preserved by negation. Since $`l_w^{(\neg d)}=-l_w^{(d)}`$, the hypothesis therefore holds at every place for both Boolean choices. For an arbitrary Boolean $`a`$, apply the fact that [the product kernel is a cusp kernel of order](grh_is_cusp_kernel_type_kernel.md) $`B`$ with order $`0`$ to the family $`(l_w^{(a)})_w`$. Its [product kernel](../definitions/grh_type_kernel.md) is exactly $`k_a`$, so $`k_a`$ is a cusp kernel of order $`0`$.

For each infinite place $`w`$ and each $`x_w\in U(J)`$, the [conjugation of the discrete-series kernel at the negated parameter](grh_conj_ds_kernel_neg.md) applied to $`p=l_w^{(a)}`$ gives $`\overline{e_{-p}(x_w)}=e_p(x_w)`$. Taking complex conjugates and using $`-p=l_w^{(\neg a)}`$ gives $`e_{l_w^{(\neg a)}}(x_w)=\overline{e_{l_w^{(a)}}(x_w)}`$. Multiplying over the infinite places and using multiplicativity of complex conjugation yields

```math
k_{\neg a}(x)=\prod_{w\mid\infty}\overline{e_{l_w^{(a)}}(x_w)}=\overline{k_a(x)}.
```

Both properties hold for every $`a`$, as required for $`k`$ to be a [conjugate kernel pair](../definitions/grh_is_conj_kernel_pair.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L394-L398)

```lean
lemma isConjKernelPair_kernelPair {d} [Nonempty n] (h : ∀ w,
  (toHCParam s (negIf d l w)).HasLargeGap 0) : IsConjKernelPair (kernelPair l s) := by
  have := (h · |>.neg)
  cases d <;> simp_all [IsConjKernelPair, kernelPair, typeKernel, isCuspKernel_typeKernel,
    funext_iff] <;> simp [← conj_dsKernel_neg (h _)]
```
