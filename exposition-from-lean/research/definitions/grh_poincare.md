---
type: definition
title: "The Poincaré series map from columns on $X_0$ to principal-level forms on $Y_0$"
status: draft
depends_on: [grh_column, grh_principal_forms, grh_space_y, grh_column_coords, grh_filling, grh_data_kappa, grh_column_level, grh_type_kernel, grh_param_w, grh_signs_y, grh_filling_classes, grh_bessel_coord, grh_lattice_scale, grh_class_cutoff, grh_bessel_fn, grh_filling_h, grh_incl_h_fin, grh_filling_is_admissible, grh_stably_unram, grh_formalization_conventions, grh_parameters_n1, grh_data_n1, grh_data_e, grh_grading_y, grh_haar_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.poincare"
  module: "New.Filling.FillingTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FillingTheorem.lean"
  lines: "13-14"
  statement_hash: "93a0e603e7fa"
  proof_hash: "14d49e19dfc7"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter datum and let $`D`$ be admissible data over $`P`$. Write $`S=\mathrm{filling}(D)`$ for the [filling attached](grh_filling.md) to $`D`$, $`V=Y_0`$ for the [chosen framed Hermitian space](grh_space_y.md) $`Y_0`$, and $`H`$ for the witness supplied by the [stage-zero fitting theorem](../assets/grh_filling_fits.md) for $`D`$. It certifies that $`S`$ fits $`Y_0`$ with the doubled parameter, the column multiplicities, the grading on $`Y_0`$ and the inverse of the scalar matrix attached to the initial lattice scale. We write $`\mathcal P_D`$ for the complex-linear map

```math
\mathcal P_D\colon \mathcal C_D\longrightarrow \mathcal F_D(V)
```

defined below. The domain is the [space of level-invariant columns](grh_column.md) $`\mathcal C_D`$: the space of algebraic forms on the standard definite space $`X_0`$ of weight $`(\kappa,0)`$, with $`\kappa=(\kappa_\tau)_\tau`$ the [column multiplicities](grh_data_kappa.md), fixed by right translation under the stage-zero subgroup $`K^{\mathrm{col}}_0`$ (the [column level](grh_column_level.md)). The codomain $`\mathcal F_D(V)`$ is the space of [forms fixed by the principal level at the chosen places](grh_principal_forms.md). It consists of bounded continuous complex-valued functions on the adelic group $`G=G_\infty\times G_f`$ of $`V`$ that are invariant on the left under $`\Gamma_V`$, the image of the rational unitary group in the chosen frame, and on the right under the principal level at the chosen places above the two level primes $`g_0`$ and $`g_1`$ of $`D`$. This level consists of the integral finite adelic unitary matrices whose reductions at those places are the identity. The functions have archimedean type $`e=e_{l_W,\epsilon_{Y_0}}`$, the [type kernel](grh_type_kernel.md): the product of the local discrete-series kernels with the [doubled row parameter](grh_param_w.md) $`l_W`$ and the [signs](grh_signs_y.md) $`\epsilon_{Y_0}`$. The type condition requires $`R_\infty(e)F=F`$ if $`e`$ is integrable, where $`R_\infty(e)F(g)=\int_{G_\infty}e(x)F(g(x,1))\,d\mu_\infty(x)`$ is the right convolution. Here $`\mu_\infty`$ is the product over the infinite places of the prescribed [Cayley-chart Haar measures](grh_haar_u.md) on the sign unitary groups $`U(\mathrm{diag}\epsilon_{Y_0})`$.

Let $`\mathcal A=\mathcal C_S\times I_S`$. The first factor $`\mathcal C_S`$ is the [set of double cosets](grh_filling_classes.md) of the finite adelic unitary group of $`X_0`$ by the rational group on the left and the column level of $`S`$ on the right. The second factor $`I_S`$ consists of the [Bessel coordinate tuples](grh_bessel_coord.md), choosing one index from the Bessel system at each infinite place. For a column $`f`$, let $`\phi=\mathrm{coord}_D(f)\in\mathbb C^{\mathcal A}`$ be its [Bessel coordinates](grh_column_coords.md). This coordinate isomorphism first right-translates $`f`$ by the scalar matrix attached to the [unitary lattice scale](grh_lattice_scale.md) $`u_0`$, then evaluates at the chosen class representatives and applies the Weyl-to-Bessel change of coordinates $`A_{\mathrm{WB}}`$ at each representative.

The [stage-zero admissibility proof](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/FillingAdmissible.lean#L39-L81) establishes all thirteen [filling-admissibility conditions](grh_filling_is_admissible.md) for $`S=\mathrm{filling}(D)`$ for every admissible $`D`$. Let $`N_0`$ be the base modulus of $`P`$, let $`s`$ be the tower exponent stored in $`D`$, and let $`N_1=N_1(P,s)`$ be the [cyclotomic order](grh_data_n1.md) of $`D`$ obtained from the [order formula](grh_parameters_n1.md) for $`(P,s)`$. The [field](grh_data_e.md) $`E`$ of $`D`$ is the cyclotomic extension of the parameter quadratic field at this order. Since $`N_1=N_0\,3^{\ell_3(s)+5}2^s`$, with $`\ell_3`$ the natural-number logarithm to base $`3`$ by item 10 of the [total-function conventions](../definitions/grh_formalization_conventions.md), the tower factor is divisible by $`3`$. The parameter condition $`18480\mid N_0`$ and $`5040\mid 3\cdot18480`$ give $`5040\mid N_1`$. For this $`P`$ and $`s`$, the [primitive-root lemma](../assets/grh_is_primitive_root_zeta.md) gives a chosen root $`\zeta`$ of order $`N_1`$ in $`E`$. Its power $`\zeta^{N_1/5040}`$ has order exactly $`5040`$, since $`N_1/5040`$ divides $`N_1`$, so $`E`$ is [stably unramified](grh_stably_unram.md).

Use the [level-valued periodization assertion](../assets/grh_gap_petersson_poincare.md) with $`V=Y_0`$, the chosen unitary sign frame for $`Y_0`$, and the matching type $`e=e_{l_W,\epsilon_{Y_0}}`$. The [stage-zero grading](grh_grading_y.md) has the Gram parameter $`N`$ of $`S`$. The fit $`H`$ supplies the Bessel types $`(l_W(v),\kappa_v)`$ at every infinite place $`v`$, the standard indexing, the idempotent kernel and the finite-point factorization with the central inverse scalar twist. The standard principal level $`K^{\mathrm{std}}_S`$ in that assertion is exactly the level defining $`\mathcal F_D(V)`$, since the chosen places of $`S`$ are those of $`D`$ and both levels require identity reduction there in the integral subgroup. The assertion therefore gives a complex-linear map $`Q_H\colon\mathbb C^{\mathcal A}\to\mathcal F_D(V)`$ whose underlying function is the series over $`\Gamma_V`$ with the seed identified below. In particular, it supplies continuity and the archimedean type condition. Define $`\mathcal P_D=Q_H\circ\mathrm{coord}_D`$. Then for every column $`f`$ and every $`g\in G`$,

```math
(\mathcal P_D f)(g)=\sum_{a\in \mathcal A}\phi_a\sum_{\gamma\in\Gamma_V} W^{\mathrm{cut}}_a(\gamma g),
```

where $`W^{\mathrm{cut}}_a`$ is the cut Bessel function attached to $`H`$. Explicitly, for $`a=(C,i)`$ and $`g=(g_\infty,g_f)`$, put $`y=\mathrm{fr}_\infty(g_\infty)`$, the archimedean frame coordinates, and let $`\eta`$ be the inverse of the scalar matrix attached to $`u_0`$ in the fitting witness. The value $`W^{\mathrm{cut}}_a(g)`$ is the real conversion of the [archimedean class cutoff](grh_class_cutoff.md) $`\beta_C(y)`$, by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), times the full-side Bessel factor $`W_{S,\mathrm{full}}(y)_i`$, the [product of local Bessel coordinates](grh_bessel_fn.md), when $`\mathrm{fr}_f^{-1}\big(h(C)^{-1}\iota(\eta)\big)\,g_f`$ belongs to $`K^{\mathrm{std}}_S`$, and is zero otherwise. The maps $`\mathrm{fr}_\infty`$ and $`\mathrm{fr}_f`$ are the archimedean homeomorphism and finite group isomorphism from Step 0 of the [periodization proof](../assets/grh_gap_petersson_poincare.md) for this fit and sign frame. Here $`h(C)`$ is the [finite adelic image of the chosen representative](grh_filling_h.md) of $`C`$, and $`\iota(\eta)`$ is the image of the inverse scalar twist under the [finite adelic inclusion](grh_incl_h_fin.md).

The finite frame change carries $`K^{\mathrm{std}}_S`$ onto the principal level $`K(g_0g_1)`$ of $`S`$ in lattice coordinates by the [principal-level transport lemma](../assets/grh_mem_std_principal_level_iff.md). Its fit hypothesis holds by $`H`$, whose finite point factorization has an integral final factor reducing to the identity at every chosen place. Applying the group isomorphism $`\mathrm{fr}_f`$ to the seed’s membership test gives the equivalent lattice-coordinate test $`h(C)^{-1}\iota(\eta)\mathrm{fr}_f(g_f)\in K(g_0g_1)`$. This identifies the periodization assertion's finite support condition. Its archimedean factor uses the same frame coordinates $`y`$, the same full-side Bessel factor and the same real conversion of $`\beta_C(y)`$.

The outer sum is finite. The inner sum is unconditional by item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md). By Claim 5 in the proof of the [level-valued periodization assertion](../assets/grh_gap_petersson_poincare.md), for each $`a\in\mathcal A`$ there is a finite constant $`M_a`$ such that $`\sum_{\gamma\in T}|W^{\mathrm{cut}}_a(\gamma g)|\le M_a`$ for every finite $`T\subseteq\Gamma_V`$ and every $`g\in G`$. Hence the inner family is absolutely summable for each $`a`$ and $`g`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/FillingTheorem.lean#L13-L14)

```lean
/-- The Poincaré series 𝒫 as a linear map from columns on X₀ to forms of parameter ς and level g
on Y₀, chosen to realise `Filling.Fits.poincare`. -/
noncomputable def Data.poincare : D.Column →ₗ[ℂ] D.principalForms (D.spaceY 0) :=
  D.filling_fits.poincareMap.1 ∘ₗ D.columnCoords
```
