---
type: lemma
title: "Invariance of the diagonal period under simultaneous finite right translation"
status: draft
source:
  kind: note
depends_on: [grh_grid_space_diag, grh_mem_gamma_iff_range, grh_grid_diag_equiv_spec, lib_adele_fundamental_domain_volume, grh_adelic_cutoff_finite_volume_level, grh_exists_is_compact_finite_part, lib_cocompact_discrete_subgroup_lattice, grh_measure_preserving_haar_u, lib_quotient_integral_formula]
uses_definitions: [grh_diagonal_period_form, grh_grid_diag_equiv, grh_grid_space, grh_space_reindex, grh_space_sum, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_grid_kernel, grh_reindex, grh_flip_scalar, grh_grid_modulus, grh_period_pairing, grh_space_quot_measure, grh_g_mat, grh_form_rep, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.diagonalPeriodForm_formRep"
  module: "New.Exchange.GridFirstColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridFirstColumns.lean"
  lines: "35-42"
  statement_hash: "ab1aed4bcc4c"
  proof_hash: "f68a5c892707"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$ with number of lifts $`m`$ and CM field $`E`$, and $`\vartheta`$ an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) for $`D`$. Let $`j\in\mathbb N`$ satisfy $`j\le m`$. Write $`V`$ and $`Z`$ for the offset-zero spaces at $`(j,j)`$ in the false and true grids, respectively, and $`I_V`$ and $`I_Z`$ for their index sets. Write $`G(S)=G_\infty(S)\times G_f(S)`$ for the adelic group in the chosen frame of $`S=V,Z`$. Here $`G_\infty(S)`$ is the product, over the infinite places of $`E`$, of the complex unitary group for the diagonal matrix of the offset-zero grid signs of $`S`$. The finite adelic factor $`G_f(S)`$ is the unitary group of the identity matrix indexed by $`I_S`$ over $`\mathbb A_{E,f}`$, with the involution induced by CM conjugation.

Fix $`g\in G_\infty(Z)`$. Let $`u\in G_f(V)`$, let $`y`$ be a form on $`V`$ of type $`e^-_{\mathrm{false}}(j,j)`$, and let $`\varphi`$ be a form on $`Z`$ of type $`e^-_{\mathrm{true}}(j,j)`$, the [archimedean kernels](../definitions/grh_grid_kernel.md) at these nodes. These are the kernel types for the negatives of the respective doubled grid parameters. For $`a\in G_f(S)`$ write $`(R_aF)(x)=F(x(1,a))`$. Let $`e=\sigma^{\mathrm{diag}}_j\colon I_V\sqcup\{*\}\to I_Z`$ be the [diagonal reindexing](../definitions/grh_grid_diag_equiv.md), and let $`b(u)=\mathrm{diag}_e(u,1)\in G_f(Z)`$ be the block diagonal element $`\mathrm{diag}(u,1)`$ with rows and columns relabelled by $`e`$. Then the [diagonal period pairing](../definitions/grh_diagonal_period_form.md) $`\langle\cdot,\cdot\rangle^{\mathrm{diag}}_{j,g}`$ for $`\vartheta`$ satisfies

```math
\langle R_u y,R_{b(u)}\varphi\rangle^{\mathrm{diag}}_{j,g}
=\langle y,\varphi\rangle^{\mathrm{diag}}_{j,g}.
```

## Proof

Give the singleton index set the sign $`(-1)^j`$. By [the sign compatibility of the diagonal reindexing](grh_grid_diag_equiv_spec.md), $`e`$ carries the concatenated signs of $`V`$ and this line to those of $`Z`$. Let $`\iota\colon G(V)\to G(Z)`$ send $`x`$ to the block sum of $`x`$ with the identity on the line, relabelled by $`e`$. This is a homomorphism by the definitions of the block sum $`\mathrm{diag}(g,h)`$ and of [relabelling](../definitions/grh_reindex.md) $`e_*`$, and $`\iota(1,u)=(1,b(u))`$ by the definition of $`\mathrm{diag}_e`$. Let $`c\in G(Z)`$ be the relabelled block sum of the identity on $`V`$ with the line element whose infinite component is the identity and whose finite component is $`\mathsf f_{\mathfrak m_\vartheta}^j`$, the $`j`$th power of the [flip scalar](../definitions/grh_flip_scalar.md) of the [grid modulus](../definitions/grh_grid_modulus.md) $`\mathfrak m_\vartheta`$. Set $`\widehat g=(g,1)`$. The definitions of the diagonal period pairing and of the [period pairing](../definitions/grh_period_pairing.md) $`\mathscr P_{w,r}`$ give

```math
\langle y,\varphi\rangle^{\mathrm{diag}}_{j,g}
=\int_{G(V)} H(x)\,d\mu_V(x),
\qquad H(x)=y(x)\,\varphi\bigl(\iota(x)c\widehat g\bigr),
```

where $`\mu_V`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md), the measure on $`G(V)`$ used to compute integrals over $`\Gamma_V\backslash G(V)`$.

Put $`v=(1,u)`$ and $`B=\iota(v)`$. Then $`B`$ commutes with $`c`$ because their nonidentity blocks lie on the $`V`$ block and the line block, respectively. It commutes with $`\widehat g`$ because $`B`$ is finite and $`\widehat g`$ is archimedean in the direct product. Thus the integrand for the translated forms is pointwise

```math
y(xv)\,\varphi\bigl(\iota(x)c\widehat g B\bigr)
=y(xv)\,\varphi\bigl(\iota(xv)c\widehat g\bigr)=H(xv).
```

To check left invariance of $`H`$, let $`\gamma\in\Gamma_V`$. Write $`A_V`$ for the chosen adelic frame of $`V`$ and $`A_L`$ for that of the signed line. By [the description of the diagonal grid spaces](grh_grid_space_diag.md) and the definitions of the [orthogonal sum](../definitions/grh_space_sum.md) $`V\oplus W`$ and of [relabelling](../definitions/grh_space_reindex.md), the frame of $`Z`$ is the relabelling by $`e`$ of $`\mathrm{diag}(A_V,A_L)`$. Conjugating the adelic matrix of $`\iota(\gamma)`$ by this frame therefore gives the relabelling of

```math
\mathrm{diag}\bigl(A_V\,\gamma\,A_V^{-1},1\bigr),
```

where $`\gamma`$ also denotes its [adelic matrix](../definitions/grh_g_mat.md). The entries in the first block lie in the diagonal image of $`E`$ in its adeles by [the description of the rational subgroup](grh_mem_gamma_iff_range.md) for $`V`$. The remaining entries are zeros and ones and also lie in that image. Relabelling preserves the entrywise condition, so the same description for $`Z`$ gives $`\iota(\gamma)\in\Gamma_Z`$. The two forms are left invariant under their respective rational subgroups because they are automorphic. Using $`\iota(\gamma x)=\iota(\gamma)\iota(x)`$ now gives $`H(\gamma x)=H(x)`$.

Both forms are continuous by automorphy. The map $`x\mapsto\iota(x)c`$ is continuous by block sum, relabelling and translation. Right multiplication by $`\widehat g`$ and complex multiplication are continuous as well, so $`H`$ is measurable.

Since $`E`$ is a number field, its [diagonal image in the adeles is discrete](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md). The matrices with entries in this image form a discrete set because $`I_V`$ is finite. By the rational subgroup criterion above, $`\gamma\mapsto A_V\gamma A_V^{-1}`$ is a continuous injection of $`\Gamma_V`$ into this set. Hence $`\Gamma_V`$ is discrete, and it is closed as a discrete subgroup of a Hausdorff topological group. Its left action on $`G(V)`$ is therefore proper. Since $`G(V)`$ is locally compact, second countable and Hausdorff with its Borel structure, [the counting cutoff theorem, part 3](grh_adelic_cutoff_finite_volume_level.md) applies. Thus the weight $`\beta`$ chosen for $`\mu_V`$ satisfies the cutoff predicate by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). In particular, $`\beta`$ is measurable and $`\sum_{\gamma\in\Gamma_V}\beta(\gamma x)=1`$ for every $`x`$.

To see that the ambient Haar measure $`\mu_G`$ on $`G(V)`$ is right invariant, first take the standard definite space $`V_0`$ on $`I_V`$ (with Gram matrix and adelic frame both equal to the identity), which has the same finite adelic group $`G_f(V)`$ as $`V`$. Its archimedean group $`G_\infty(V_0)`$ is a finite product of compact unitary groups and is therefore compact. By the preceding discreteness argument applied to $`V_0`$, its rational subgroup $`\Gamma_{V_0}\le G_\infty(V_0)\times G_f(V)`$ is discrete and closed. Let $`\Gamma_{V_0,f}\le G_f(V)`$ be the projection of $`\Gamma_{V_0}`$ to $`G_f(V)`$. For every compact set $`K\subseteq G_f(V)`$, the preimage $`G_\infty(V_0)\times K`$ is compact, so $`\Gamma_{V_0}\cap\bigl(G_\infty(V_0)\times K\bigr)`$ is compact and discrete, hence finite, and thus $`\Gamma_{V_0,f}\cap K`$ is finite. Taking $`K`$ to be a compact neighborhood of the identity in the locally compact, Hausdorff group $`G_f(V)`$ and deleting the finitely many nonidentity points of $`\Gamma_{V_0,f}\cap K`$ from its interior yields an open neighborhood of the identity meeting $`\Gamma_{V_0,f}`$ only at the identity; hence $`\Gamma_{V_0,f}`$ is a discrete subgroup of $`G_f(V)`$. By [cocompactness of the finite adelic image](grh_exists_is_compact_finite_part.md), there is a compact set $`C_f\subseteq G_f(V)`$ meeting every coset $`\Gamma_{V_0,f}g_f`$ ($`g_f\in G_f(V)`$), so the continuous quotient map $`G_f(V)\to\Gamma_{V_0,f}\backslash G_f(V)`$ carries $`C_f`$ onto $`\Gamma_{V_0,f}\backslash G_f(V)`$; hence $`\Gamma_{V_0,f}\backslash G_f(V)`$ is compact. Since $`G_f(V)`$ is locally compact, second countable, and Hausdorff, the lattice theorem for cocompact discrete subgroups shows that $`\Gamma_{V_0,f}`$ has [finite covolume](../library/raghunathan_discrete_subgroups/assets/lib_cocompact_discrete_subgroup_lattice.md) and that $`G_f(V)`$ is unimodular. In particular, the designated left Haar measure on $`G_f(V)`$ is right invariant. At each infinite place the sign matrix $`J`$ is a Hermitian involution. For $`b\in U(J)`$, the bijection $`x\mapsto xb`$ satisfies $`b^*Jb=J`$, so [two-sided matrix multiplication preserves the designated measure](grh_measure_preserving_haar_u.md) with left multiplier and scalar both equal to one. Since $`\mu_G`$ is the finite product of these $`\sigma`$-finite Haar measures—each left invariant and, as just shown, right invariant—$`\mu_G`$ is both left and right invariant.

The [quotient integral formula](../library/deitmar_harmonic_analysis/assets/lib_quotient_integral_formula.md), in its left-coset form by inversion, now applies with counting measure on the discrete group $`\Gamma_V`$ and Haar measure on the unimodular group $`G(V)`$. Directly in terms of the cutoff-weighted measure $`\mu_V=\beta\,\mu_G`$, we verify that $`x\mapsto H(xv)`$ and $`H`$ have the same distribution under $`\mu_V`$. Since $`G(V)`$ is second countable and $`\Gamma_V`$ is discrete, $`\Gamma_V`$ is countable. Let $`\Omega\subseteq\mathbb C`$ be any Borel set and write $`f(x)=\mathbf{1}_\Omega(H(x))`$. Then $`f\colon G(V)\to[0,\infty]`$ is Borel measurable and left $`\Gamma_V`$-invariant, and $`x\mapsto f(xv)`$ is Borel measurable. Using $`\mu_V=\beta\,\mu_G`$, the cutoff identity $`\sum_{\gamma\in\Gamma_V}\beta(\gamma xv)=1`$, and the monotone convergence theorem for the countable sum of nonnegative measurable functions, we obtain

```math
\int_{G(V)} f(xv)\,d\mu_V(x)
=\int_{G(V)} f(xv)\,\beta(x)\,d\mu_G(x)
=\sum_{\gamma\in\Gamma_V}\int_{G(V)} f(xv)\,\beta(\gamma xv)\,\beta(x)\,d\mu_G(x).
```

In each summand, substituting $`z=xv`$ by right invariance of $`\mu_G`$, then substituting $`w=\gamma z`$ by left invariance of $`\mu_G`$, and using $`f(\gamma^{-1}w)=f(w)`$ gives

```math
\int_{G(V)} f(xv)\,\beta(\gamma xv)\,\beta(x)\,d\mu_G(x)
=\int_{G(V)} f(z)\,\beta(\gamma z)\,\beta(zv^{-1})\,d\mu_G(z)
=\int_{G(V)} f(w)\,\beta(w)\,\beta(\gamma^{-1}wv^{-1})\,d\mu_G(w).
```

Summing over $`\gamma\in\Gamma_V`$, reindexing by the bijection $`\gamma\mapsto\gamma^{-1}`$ of $`\Gamma_V`$, and applying monotone convergence and the cutoff identity $`\sum_{\gamma\in\Gamma_V}\beta(\gamma wv^{-1})=1`$ yields

```math
\int_{G(V)} f(xv)\,d\mu_V(x)
=\int_{G(V)} f(w)\,\beta(w)\left(\sum_{\gamma\in\Gamma_V}\beta(\gamma wv^{-1})\right)d\mu_G(w)
=\int_{G(V)} f(w)\,\beta(w)\,d\mu_G(w)
=\int_{G(V)} f(w)\,d\mu_V(w).
```

Thus $`\mu_V\bigl(\{x\in G(V):H(xv)\in\Omega\}\bigr)=\mu_V\bigl(\{x\in G(V):H(x)\in\Omega\}\bigr)`$ for every Borel set $`\Omega\subseteq\mathbb C`$, so $`x\mapsto H(xv)`$ and $`H`$ have the same distribution under $`\mu_V`$. By the change-of-variables formula for pushforward measures, $`x\mapsto H(xv)`$ and $`H`$ have the same integrability and the same Bochner integral with respect to $`\mu_V`$ (agreeing also when nonintegrable under item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md)). Hence

```math
\langle R_u y,R_{b(u)}\varphi\rangle^{\mathrm{diag}}_{j,g}
=\int_{G(V)} H(xv)\,d\mu_V(x)
=\int_{G(V)} H(x)\,d\mu_V(x)
=\langle y,\varphi\rangle^{\mathrm{diag}}_{j,g}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridFirstColumns.lean#L35-L42)

```lean
/-- For j ≤ m, the period `Data.diagonalPeriodForm` of forms y on V_{j,j} and φ on Z_{j,j} = V_{j,j}
⊕ ⟨(−1)^j⟩, at a real point g, is unchanged when y is translated by a finite point u and φ by
u ⊕ 1. -/
lemma diagonalPeriodForm_formRep {j h g} u y φ : diagonalPeriodForm ϑ h g (formRep _ _ u y)
  (formRep _ _ (U.block (D.gridDiagEquiv j) (u, 1)) φ) = diagonalPeriodForm ϑ h g y φ := by
  refine (congrArg _ (funext fun x ↦ ?_)).trans ((gridSpace ..).integral_comp_mul_right u
    (fun a b x ↦ ?_) (y.2.1.rec (φ.2.1.rec (by fun_prop)))).1
  simp [Prod.mul_def]; erw [← (U.block _).map_mul]; aesop
  simp; rw [y.2.rat_mul _ b, ← one_mul (1, _), ← Prod.mk_mul_mk, map_mul, map_mul,
    mul_assoc, φ.2.rat_mul] <;> simp_all [gridSpace_diag h, mem_Γ_iff_range, Space.reindex,
    sum, ← map_inv, reindex_equiv (D.gridDiagEquiv j), -coe_units_inv, -RingHom.mem_range]
```
