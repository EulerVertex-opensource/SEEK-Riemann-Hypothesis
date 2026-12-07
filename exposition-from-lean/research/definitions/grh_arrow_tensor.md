---
type: definition
title: "Tensor map for two composable arrows"
status: draft
depends_on: [grh_arrow_product, grh_space_hom, grh_weil_data, grh_std_form_2, grh_norm_neg_one, grh_is_vacuum_model, grh_adelic_heis, grh_fin_heis_op, grh_flip_coords, grh_box_prod]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "arrowTensor"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "99-100"
  statement_hash: "b503218dbd00"
  proof_hash: "12e7a7471c37"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. This consists of the hypothesis that $`E`$ contains a primitive $`5040`$th root of unity and the following data and conditions.

- A continuous unitary Hecke character $`\upsilon`$ of the ideles of $`E`$, trivial on $`E^\times`$, with $`\upsilon(\bar x)=\upsilon(x)^{-1}`$. When the finite component of $`x`$ is an integral unit, $`\upsilon(x)=\prod_{w\mid\infty}x_w/|x_w|`$. At each finite place fixed by conjugation, the value at the local idele given by the chosen uniformizer is $`-1`$.
- An element $`j\in E`$ with $`\bar j=-j`$, with $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place, and with $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$.
- A finite idele $`\alpha`$ satisfying the self-duality condition: at every finite place $`w`$, the valuation of $`(j\alpha\bar\alpha)_w`$ is the value-group exponential of the multiplicity of the prime of $`w`$ in the different ideal.

Let $`\iota,\iota',\iota''`$ be finite index sets with sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ taking values in $`\mathbb Z^\times=\{1,-1\}`$. Let $`V,V',V''`$ be pointed Hermitian spaces with those indices and signs. Such a space on an index set $`I`$ with signs $`s`$ has a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$. The [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

For pointed spaces $`S,T`$, write $`\mathrm{Hom}(S,T)`$ for the pointed [Hom space](grh_space_hom.md) indexed by target–source pairs $`(r,i)`$, with signs $`s_T(r)s_S(i)`$, matrix $`J_T\otimes J_S^{-\mathsf T}`$, and adelic frame $`x_T\otimes x_S^{-\mathsf T}`$. Here the tensor products of matrices are Kronecker products. Let $`c`$ be the project’s fixed [integral finite idele of norm](grh_norm_neg_one.md) $`-1`$, with $`\bar c c=-1`$. The space $`V^-`$ has signs $`-\varepsilon`$, matrix $`-J_V`$, and frame $`(1,\bar c\bar\alpha/\alpha)x_V`$. The sum $`V^-\oplus V''`$ uses the concatenated signs and block diagonal matrices and frames.

Put $`X=\mathrm{Hom}(V,V')`$, $`Y=\mathrm{Hom}(V',V'')`$, and $`Z=\mathrm{Hom}(V',V^-\oplus V'')`$. For a pointed space $`U`$ on $`I`$, let $`\mathcal S(U)`$ be its complex Banach space, the [vacuum model](grh_is_vacuum_model.md) of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ with the $`L^1`$ norm. Its finite part is the complex linear span

```math
\mathcal W_f(U)=\mathrm{span}_{\mathbb C}\{\varrho_f(a)\varphi^\circ_U:a\in(\mathbb A_{E,f})^I\},
```

where $`\varrho_f`$ is the [finite Heisenberg operator](grh_fin_heis_op.md) of $`U`$ and $`\varphi^\circ_U`$ is the vacuum vector.

The bounded bilinear [arrow product](grh_arrow_product.md) sends $`(f,g)\in\mathcal S(X)\times\mathcal S(Y)`$ to $`f\star g=(f\circ\phi)\boxtimes g`$. Here $`\phi`$ is the [coordinate flip](grh_flip_coords.md) for $`c`$. It sends an adelic matrix $`z`$ in the coordinates of $`\mathrm{Hom}(V',V^-)`$ to the matrix $`(1,c\alpha/\bar\alpha)J_{\varepsilon',\mathbb A}z^*J_{\varepsilon,\mathbb A}`$ in the coordinates of $`X`$. Both standard forms have finite component equal to the identity, so for $`r\in\iota'`$ and $`i\in\iota`$, the finite $`(r,i)`$ entry is $`(c\alpha/\bar\alpha)\overline{z_{ir,f}}`$. The product $`\boxtimes`$ is the [box product](grh_box_prod.md) for the sign-compatible splitting of the target coordinates into the $`V^-`$ and $`V''`$ blocks. For coefficient functions $`h,g`$ on those two blocks, its formula is

```math
h\boxtimes g=\iint h(y_1)g(y_2)\,\rho_Z(y_1,0)\rho_Z(0,y_2)e_Z\,dy_1\,dy_2,
```

where $`e_Z`$ is the vacuum, $`\rho_Z(y)d(x)=\beta_Z(y,x)d(x-y)`$, and the measures are those of the respective adelic vacuum models.

We write $`\star_\otimes`$ for the arrow tensor map, the complex-linear map

```math
\star_\otimes:\mathcal W_f(X)\otimes_{\mathbb C}\mathcal W_f(Y)\longrightarrow\mathcal S(Z)
```

obtained by applying the tensor product of the subspace inclusions $`i_X`$ and $`i_Y`$, then applying the linear map induced by $`\star`$ on the algebraic tensor product. Equivalently, for every finite sum of pure tensors with $`u_k\in\mathcal W_f(X)`$ and $`v_k\in\mathcal W_f(Y)`$,

```math
\star_\otimes\!\left(\sum_k u_k\otimes v_k\right)
=\sum_k\bigl((i_Xu_k)\circ\phi\bigr)\boxtimes(i_Yv_k).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L99-L100)

```lean
/-- The linear map induced by `arrowProduct` from the tensor product of the finite parts 𝒲_f of
Hom(V,V') and Hom(V',V'') to the data on Hom(V', V⁻ ⊕ V''). -/
noncomputable def arrowTensor :=
  lift arrowProduct.toLinearMap₁₂ ∘ₗ mapIncl (V.hom V').finitePart (V'.hom V'').finitePart
```
