---
type: definition
title: "Finite-component homomorphism associated with a grading"
status: draft
depends_on: [grh_space_2, grh_grading_2, grh_g]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Grading.inclXFin"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "156-156"
  statement_hash: "bcaeceb73365"
  proof_hash: "2d9a6887f126"
uses_definitions: []
---

## Statement

Let $`E`$ be a field equipped with a CM type, let $`X`$ and $`\iota`$ be finite sets, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$, $`s\in\mathbb N`$, $`N\in E`$, let $`V`$ be a [space](grh_space_2.md) over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$, and let $`Y`$ be a [grading](grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$. Write $`x_V`$ for the adelic frame of $`V`$ and $`e_Y`$ for the grading bijection. For a matrix $`A`$ on $`X`$, let $`D_Y(A)`$ be the block matrix $`\mathrm{diag}(A,I_s)`$ with both axes relabelled by $`e_Y`$. For a sign vector $`\eta`$ on a finite set $`n`$, the [adelic unitary group](grh_g.md) $`G(E,\eta)`$ is the product of $`G_\infty(E,\eta)`$ and $`G_f(E,n)`$. The first factor is the product over the infinite places of $`E`$ of the complex unitary groups $`U(\mathrm{diag}\eta)`$, and the second is the unitary group of $`I_n`$ over the finite adeles of $`E`$. For $`h\in G(E,\mathbf 1_X)`$ with adelic matrix $`H`$, the [embedding of the definite factor in rational coordinates](../assets/grh_rat_coord_matrix_incl_x.md) has matrix $`D_Y(H)`$, so $`i_Y(h)`$ has matrix $`x_V^{-1}D_Y(H)x_V`$ in the standard coordinates. Adjoining the identity infinite component and taking the finite component gives
```math
\begin{aligned}
i_{Y,f}&\colon G_f(E,X)\longrightarrow G_f(E,\iota),\\
i_{Y,f}(a)&=\pi_f\bigl(i_Y(1,a)\bigr)=x_{V,f}^{-1}D_Y(a)x_{V,f}
\qquad(a\in G_f(E,X)).
\end{aligned}
```
Here $`x_{V,f}`$ and $`J_{V,f}`$ are the finite images of the frame and the Gram matrix of $`V`$. Since $`a`$ preserves $`I_X`$ and $`D_Y(a)`$ fixes the string pointwise, $`D_Y(a)`$ preserves the graded form $`J_{V,f}`$. The [finite frame identity](../assets/grh_gram_x_fin.md) $`x_{V,f}^{*}J_{V,f}x_{V,f}=I_\iota`$ then shows that the conjugate preserves $`I_\iota`$, as required for membership in $`G_f(E,\iota)`$.

Here the source and target of the homomorphism $`i_Y`$ are
```math
G(E,\mathbf 1_X)=G_\infty(E,\mathbf 1_X)\times G_f(E,X),
\qquad
G(E,\varepsilon)=G_\infty(E,\varepsilon)\times G_f(E,\iota),
```
respectively, $`\mathbf 1_X`$ is the constant sign function $`x\mapsto 1\in\mathbb Z^\times`$, $`1`$ in $`(1,a)`$ is the identity of $`G_\infty(E,\mathbf 1_X)`$, and $`\pi_f`$ is projection onto the second factor. The definition is the composite of monoid homomorphisms
```math
i_{Y,f}=\pi_f\circ i_Y\circ(a\mapsto(1,a)),
```
so it preserves the identity and multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L156-L156)

```lean
noncomputable def inclXFin := (MonoidHom.snd ..).comp (Y.inclX.comp (.inr ..))
```
