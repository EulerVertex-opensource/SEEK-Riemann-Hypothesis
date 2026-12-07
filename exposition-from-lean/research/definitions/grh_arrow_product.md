---
type: definition
title: "Bounded bilinear product of Weil data on two consecutive arrows"
status: draft
depends_on: [grh_space_hom, grh_flip_sum, grh_flip_coords, grh_flip_space, grh_weil_data, grh_norm_neg_one, grh_std_map, grh_box_prod]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "arrowProduct"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "87-88"
  statement_hash: "fe8a7eef87fa"
  proof_hash: "6a72d6a0e51a"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota''`$ be finite index sets with sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ valued in $`\mathbb Z^\times=\{\pm1\}`$. Let $`V,V',V''`$ be spaces with these respective indices and signs. A space $`U`$ with index set $`I`$ and signs $`s`$ has a Gram matrix $`J_U`$ over $`E`$ and an adelic frame $`x_U\in\mathrm{GL}_I(\mathbb A_E)`$. Its defining condition is that $`x_U^*J_Ux_U`$, with $`J_U`$ embedded entrywise into the adeles, equals $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place. Here $`*`$ denotes conjugate transpose.

For spaces $`S,T`$, the [Hom space](grh_space_hom.md) $`\mathrm{Hom}(S,T)`$ uses target indices first and source indices second, with sign $`s_T(i)s_S(j)`$ at $`(i,j)`$. Its Gram matrix is $`J_T\otimes(J_S^{-1})^{\mathsf T}`$ and its frame is $`x_T\otimes(x_S^{-1})^{\mathsf T}`$. Write $`\mathcal S(U)`$ for the complex $`L^1`$-normed Banach space of integrable coefficient functions on the adelic coordinates of $`U`$ satisfying the vacuum reproducing identity
```math
h(z)=\int h(y)\,\beta_U(y,z)\,e_U(z-y)\,d\mu_U(y),
```
where $`\beta_U`$, $`e_U`$ and $`\mu_U`$ are the standard adelic Heisenberg bicharacter, vacuum function and vacuum Haar measure of the model.

Let $`c`$ be the [chosen unit of norm](grh_norm_neg_one.md) $`-1`$ of the everywhere-integral finite adeles, with $`\bar c c=-1`$, and let $`\alpha`$ be the finite idele in the Weil datum. The [opposite space](grh_flip_space.md) $`V^-`$ has signs $`-\varepsilon`$, Gram matrix $`-J_V`$ and frame $`(1,\bar c\bar\alpha/\alpha)x_V`$. The [flipped orthogonal sum](grh_flip_sum.md) $`V^-\oplus V''`$ has the block diagonal Gram matrix and frame of its two summands, with signs $`-\varepsilon`$ on the first and $`\varepsilon''`$ on the second.

We write $`f\star f'`$ for the arrow product, the bounded complex-bilinear map, in curried form,
```math
\star\colon
\mathcal S(\mathrm{Hom}(V,V'))\longrightarrow_{L,\mathbb C}
\bigl(\mathcal S(\mathrm{Hom}(V',V''))\longrightarrow_{L,\mathbb C}
\mathcal S(\mathrm{Hom}(V',V^-\oplus V''))\bigr).
```
To define its first-input transport, let $`X`$ be an adelic matrix in the coordinates of $`\mathrm{Hom}(V',V^-)`$, with rows $`i\in\iota`$ and columns $`j\in\iota'`$. The [coordinate flip](grh_flip_coords.md) $`P`$ sends $`X`$ to a matrix in the coordinates of $`\mathrm{Hom}(V,V')`$ by
```math
(PX)_{ji,w}=\varepsilon'(j)\varepsilon(i)\,\overline{X_{ij,w}}\quad(w\mid\infty),
\qquad
(PX)_{ji,f}=\frac{c\alpha}{\bar\alpha}\,\overline{X_{ij,f}}.
```
The finite bar is the CM involution on the finite adeles. The [semilinear transport](grh_std_map.md) sends $`f`$ to $`f\circ P`$, with the identity twist on complex coefficients.

Split the target coordinates by the canonical bijection $`(\iota\times\iota')\sqcup(\iota''\times\iota')\simeq(\iota\sqcup\iota'')\times\iota'`$. The signs on the two blocks are $`-\varepsilon(i)\varepsilon'(j)`$ and $`\varepsilon''(k)\varepsilon'(j)`$, as in [the Hom signs under a disjoint-union decomposition of the target](../assets/grh_hom_signs_sum_target.md). With $`\boxtimes`$ denoting the [box product](grh_box_prod.md) for this splitting, the defining formula is
```math
f\star f'=(f\circ P)\boxtimes f'.
```
Equivalently, at the block coordinate $`(X,Y)`$ the value is $`f(PX)f'(Y)`$. Indeed, the box product integrates the two coefficient functions against the two block Heisenberg translates of the target vacuum. Under the sign-compatible splitting, the bicharacter and vacuum factor by block, so the two integrals give the two coefficient values by their reproducing identities.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L87-L88)

```lean
/-- The bounded bilinear map combining data on Hom(V,V') and Hom(V',V'') into one datum on
Hom(V', V⁻ ⊕ V''), the first being carried to Hom(V', V⁻) by a scaled adjoint. -/
noncomputable def arrowProduct := (V'.hom (flipSum V V'')).boxProd homSigns_sum_target (V₂ := V'.hom
  V'') ∘L (flipCoords star_normNegOne_mul_self rfl).map (V₁ := V.hom V') (V := V'.hom (flipSpace V))
```
