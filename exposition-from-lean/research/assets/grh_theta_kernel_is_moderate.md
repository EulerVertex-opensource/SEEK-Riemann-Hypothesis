---
type: lemma
title: "Moderate growth of a theta kernel with its second argument fixed"
status: draft
source:
  kind: note
depends_on: [grh_theta_kernel_moderate_growth]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g, grh_theta_kernel, grh_space_is_moderate, grh_space_height, grh_theta_kernel_swap]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "ThetaKernel.isModerate"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "64-65"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md). Let $`n,n'`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$, with [adelic unitary groups](../definitions/grh_g.md) $`G(E,s)`$ and $`G(E,t)`$. Let $`X`$ be a complex Banach space and let $`K\in\mathcal K^{S,T}(X)`$ be a [theta kernel](../definitions/grh_theta_kernel.md) with representation $`\omega_K`$ and functional $`\theta`$. Then for every $`\varphi\in X`$ and every $`h\in G(E,t)`$, the function $`g\mapsto\theta(\omega_K(g,h)\varphi)`$ on $`G(E,s)`$ has [moderate growth relative](../definitions/grh_space_is_moderate.md) to $`S`$: there exist $`C\in\mathbb R`$ and $`B\in\mathbb N`$ such that for every $`g\in G(E,s)`$,

```math
\bigl|\theta\bigl(\omega_K(g,h)\varphi\bigr)\bigr|\le C\,\mathrm{ht}_S(g)^B,
```

where $`\mathrm{ht}_S`$ is the [height](../definitions/grh_space_height.md) on $`G(E,s)`$ attached to $`S`$.

## Proof

Fix $`\varphi\in X`$ and $`h\in G(E,t)`$, and put $`F(g)=\theta(\omega_K(g,h)\varphi)`$ for $`g\in G(E,s)`$.

**Step 1 (joint bound via the swapped kernel).** Let $`K^{\mathrm{swap}}\in\mathcal K^{T,S}(X)`$ be the [swapped theta kernel](../definitions/grh_theta_kernel_swap.md), with representation $`\omega_{K^{\mathrm{swap}}}(h',g')=\omega_K(g',h')`$ for $`h'\in G(E,t)`$, $`g'\in G(E,s)`$, and functional $`\theta`$. Apply [joint moderate growth of a theta kernel](grh_theta_kernel_moderate_growth.md) to $`K^{\mathrm{swap}}`$, with the roles of $`(S,s)`$ and $`(T,t)`$ exchanged. It gives $`C_0\in\mathbb R`$ and $`A\in\mathbb N`$ such that for all $`h'\in G(E,t)`$, $`g'\in G(E,s)`$ and $`\phi\in X`$,

```math
\bigl|\theta\bigl(\omega_{K^{\mathrm{swap}}}(h',g')\phi\bigr)\bigr|\le C_0\,\|\phi\|\,\bigl(\mathrm{ht}_T(h')\,\mathrm{ht}_S(g')\bigr)^A .
```

**Step 2 (specialization).** Take $`h'=h`$, $`\phi=\varphi`$ and $`g'=g\in G(E,s)`$ arbitrary. Since $`\omega_{K^{\mathrm{swap}}}(h,g)=\omega_K(g,h)`$, and since $`(ab)^A=a^Ab^A`$ for real numbers $`a,b`$, we get for every $`g\in G(E,s)`$

```math
|F(g)|\le C_0\,\|\varphi\|\,\mathrm{ht}_T(h)^A\,\mathrm{ht}_S(g)^A .
```

**Step 3 (conclusion).** Put $`C=C_0\,\|\varphi\|\,\mathrm{ht}_T(h)^A\in\mathbb R`$ and $`B=A\in\mathbb N`$. These depend only on $`\varphi`$ and $`h`$, not on $`g`$. Step 2 reads $`|F(g)|\le C\,\mathrm{ht}_S(g)^B`$ for all $`g\in G(E,s)`$, which is the definition of moderate growth relative to $`S`$. $`\square`$

## Formalization

```lean
lemma isModerate φ h : S.IsModerate (K.θ <| K.ω ⟨·, h⟩ φ)
```
