---
type: definition
title: "Hecke operator at a split place away from the level"
status: draft
depends_on: [grh_data_e, grh_data_hecke_algebra, grh_is_split_off_level, grh_hecke_gl, grh_hecke_split, grh_row_index, grh_data_chosen, grh_space_2, grh_type_kernel, grh_param_w, grh_ds_kernel, grh_principal_forms]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.heckeOperator"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "131-136"
  statement_hash: "4d5cb8ef6896"
  proof_hash: "28713d7aa548"
uses_definitions: [grh_fin_place]
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$. Write $`E`$ for its [CM field](grh_data_e.md) and $`I=I_Y`$ for its [row index set](grh_row_index.md). The input is any pair $`(w,j)\in\Sigma_f(E)\times\mathbb N`$, where $`\Sigma_f(E)`$ is the set of finite places of $`E`$, a finite place is a nonzero prime ideal of $`\mathcal O_E`$, and $`\mathbb N`$ includes zero. Write $`\bar w`$ for the conjugate place. Let $`S`$ be the set of [underlying places](grh_data_chosen.md) of the indexed chosen places. This is the set of places $`u`$ for which, for some $`i\in\{0,1\}`$, both $`g_i`$ and $`\overline{\pi_G}`$ belong to the prime ideal $`u`$ after mapping into $`\mathcal O_E`$.

Let $`G_f`$ be the finite adelic unitary group of the identity matrix on $`I`$, and let $`H\le G_f`$ consist of the elements with identity component at every place in $`S`$. For each sign function $`\varepsilon:I\to\mathbb Z^\times`$ and each [Hermitian space with a chosen adelic point](grh_space_2.md) $`V`$ for $`(E,I,\varepsilon)`$, let $`\rho_{\varepsilon,V}`$ be the finite adelic right-translation representation on forms of type $`e_{l_W,\varepsilon}`$, the [product kernel](grh_type_kernel.md) of the [doubled row parameter](grh_param_w.md) $`l_W`$. Here $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ with $`x^*J_{\mathbb A_E}x`$ equal to $`\mathrm{diag}(\varepsilon)`$ at the infinite places and to the identity at the finite places. The type kernel at an archimedean tuple $`(z_v)_v`$ is $`\prod_{v\mid\infty}e_{\lambda_v}(z_v)`$, where $`l_W(v)=2\lambda_v`$ and $`e_{\lambda_v}`$ is the [discrete-series kernel](grh_ds_kernel.md). The forms are bounded automorphic functions fixed by convolution with this kernel whenever the kernel is integrable. Write $`F_{\varepsilon,V}=\mathcal F_D(V)`$ for the subspace of [forms fixed by the principal level](grh_principal_forms.md), the principal level consisting of the elements of the standard lattice stabilizer $`K_f`$ whose reductions at all places in $`S`$ are the identity.

The output lies in the [Hecke algebra away from the chosen places](grh_data_hecke_algebra.md) $`\mathcal H_D`$. Its elements are families of complex-linear endomorphisms of $`F_{\varepsilon,V}`$, indexed by all $`\varepsilon`$ and $`V`$ as above, whose actions on these subspaces are induced by a single element of the group algebra $`\mathbb C[H]`$ via the linear extensions of the right-translation representations.

If $`\bar w=w`$ or $`\{w,\bar w\}\cap S\ne\varnothing`$, that is, unless $`w`$ [is split and off the level](grh_is_split_off_level.md), we define $`T_{w,j}`$ to be the zero family. Otherwise let $`E_w`$ be the completion, $`\mathcal O_w`$ its valuation ring, $`\varpi_w`$ a uniformizer, and $`K_w=\mathrm{GL}_I(\mathcal O_w)`$. Use the set $`B_{w,j}`$ of matrices $`t\in\mathrm{GL}_I(E_w)`$ for which $`t`$ and $`\varpi_w t^{-1}`$ have integral entries and $`\mathrm{ord}_w(\det t)=j`$, with $`\mathrm{ord}_w(\varpi_w)=1`$. This condition defines $`B_{w,j}`$ for every $`j`$, and it gives the empty set when $`j>|I|`$.

For each coset $`c=tK_w`$ in $`\mathrm{GL}_I(E_w)/K_w`$, let $`t_c`$ be a fixed representative of $`c`$. Write $`\iota_w`$ for the split-place embedding, the homomorphism that sends $`t`$ to $`t^{(w)}\,\bigl((t^{-1})^{(w)}\bigr)^*`$, where $`a^{(w)}`$ is the adelic matrix with component $`a`$ at $`w`$ and identity elsewhere. Its image lies in $`H`$ by identity components away from a split place and its conjugate and membership in the subgroup trivial on a set of places. The common group-algebra element certifying membership is

```math
a_{w,j}=\sum_{c:\,t_c\in B_{w,j}}[\iota_w(t_c)]\in\mathbb C[H],
```

where $`[h]`$ is the basis element at $`h`$. This is the [local Hecke operator](grh_hecke_gl.md) $`\pi(T_j)`$ for $`\pi`$ the left regular representation pulled back along $`\iota_w`$, evaluated at the group-algebra unit $`[1_H]`$. The sum is finite since the contributing cosets correspond to lattices between $`\varpi_w\mathcal O_w^I`$ and $`\mathcal O_w^I`$. An empty sum is zero.

For every $`\varepsilon`$, every such $`V`$, and every $`y\in F_{\varepsilon,V}`$, the component of the family is the restricted operator

```math
\bigl(T_{w,j}\bigr)_{\varepsilon,V}(y)
=\sum_{c:\,t_c\in B_{w,j}}\rho_{\varepsilon,V}(\iota_w(t_c))y.
```

This is the [Hecke operator at the split place](grh_hecke_split.md) $`T^{\rho_{\varepsilon,V}}_{w,j}`$ restricted to $`F_{\varepsilon,V}`$. The principal level contains the integral adelic unitary subgroup supported at $`w`$ and $`\bar w`$ by [this inclusion away from the level places and their conjugates](../assets/grh_max_compact_at_le_level_of.md), so $`y`$ is spherical there because fixed-vector submodules reverse subgroup inclusion. The principal level lies in $`K_f`$ by [the inclusion of level subgroups](../assets/grh_level_of_le_kf.md) in $`K_f`$, and split Hecke operators preserve the level of spherical vectors, so the result lies in $`F_{\varepsilon,V}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L131-L136)

```lean
/-- For x = (w, j), the element of `Data.heckeAlgebra` acting on level g forms of every V by
T_{w,j}, if w ≠ w̄ and neither is a chosen place; otherwise 0. -/
noncomputable def Data.heckeOperator (x : FinPlace D.E × ℕ) : D.heckeAlgebra := if h :
  D.IsSplitOffLevel x.1 then ⟨fun _ ↦ .restrict _ fun _ m ↦ heckeSplit_mem_levelSpace h.1 x.2
  (levelSpace_anti (maxCompactAt_le_levelOf h.2) m) levelOf_le_Kf m, heckeGL ((leftRegular ℂ
  _).comp ((atSplit h.1).codRestrict _ (by grind [mem_trivialOn, atPlace_atSplit_of_ne, star_star,
  IsSplitOffLevel])))
  x.2 1, by simp [heckeSplit, heckeGL, heckeFun_sum, MonoidAlgebra.one_def]⟩ else 0
```
