---
type: lemma
title: "Summing the cut-off Bessel function over the class unipotent group"
status: draft
source:
  kind: note
depends_on: [grh_tsum_class_cutoff_eq_one, grh_bessel_fn_mul_of_mem_class_unip, grh_mem_std_principal_level_iff]
uses_definitions: [grh_cm_type_2, grh_bessel_index, grh_frame_2, grh_filling_2, grh_filling_is_admissible, grh_stably_unram, grh_space_2, grh_grading_2, grh_type_kernel, grh_lat_basis, lib_unitary_group_hermitian_adelic, grh_space_gamma, grh_filling_g_2, grh_rat_embed, grh_basis_scale_gl, grh_filling_g_fin, grh_rat_to_fin, grh_incl_h_fin, grh_filling_h, grh_filling_classes, grh_g_res, grh_level_of_2, grh_bessel_coord, grh_class_cutoff, grh_bessel_fn, grh_class_unip, grh_rat_to_inf, grh_adelic_to_inf, grh_adelic_to_fin, grh_to_lat_basis, grh_to_adele_2, grh_int_gl_2, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.Fits.tsum_cutBessel_classUnip"
  module: "New.Filling.PoincareSeries"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/PoincareSeries.lean"
  lines: "116-122"
---

## Statement

**Setting.** Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) that is [stably unramified](../definitions/grh_stably_unram.md), let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$, let $`\varepsilon\colon I_{\mathrm{Bessel}}\to\mathbb Z^\times`$ be a sign function with a [unitary sign frame](../definitions/grh_frame_2.md) $`p`$, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak s`$ that is [admissible](../definitions/grh_filling_is_admissible.md). Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I_{\mathrm{Bessel}},\varepsilon)`$, let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$, let $`l,k_w`$ be families indexed by the infinite places, and let $`\eta\in G_f(E,\kappa)`$. Assume that $`V`$ fits $`S`$ with these data: the Bessel system of $`S`$ at each infinite place $`v`$ has type $`(l_v,k_{w,v})`$, the [type kernel](../definitions/grh_type_kernel.md) $`e_{l,\varepsilon}`$ is an idempotent kernel, $`Y`$ is standardly indexed, $`\eta`$ is central in $`G_f(E,\kappa)`$, and the finite part of $`x`$ is $`x_f=u\,\eta^{\sharp}\,B^{\mathrm{lat}}\,k_1`$, where $`u`$ is a finite idele, $`\eta^\sharp`$ is the image of $`\eta`$ in the finite adelic [unitary group of the filling form](../definitions/grh_filling_g_2.md) (standard basis), $`B^{\mathrm{lat}}`$ is the [lattice basis](../definitions/grh_lat_basis.md) of $`S`$, and $`k_1`$ belongs to the [integral general linear group](../definitions/grh_int_gl_2.md) $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$, so both $`k_1`$ and $`k_1^{-1}`$ have integral entries at every finite place. The reduction of $`k_1`$ is the identity at every chosen place of $`S`$.

**Notation.**
- $`G=G_\infty\times G_f`$ with $`G_\infty=\prod_{v\mid\infty}U(\mathrm{diag}\varepsilon)(\mathbb C)`$ and $`G_f=G_f(E,I_{\mathrm{Bessel}})`$ the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), with integral subgroup $`K_0`$.
- $`G_S(E)`$ is the [rational unitary group of the filling form](../definitions/grh_filling_g_2.md). The fit makes $`J`$ the Gram matrix of $`S`$, and $`\gamma\mapsto x^{-1}\gamma x`$ ([the rational embedding](../definitions/grh_rat_embed.md)) is a group isomorphism $`\rho\colon G_S(E)\to\Gamma_V`$ onto the [image of the rational unitary group](../definitions/grh_space_gamma.md).
- $`G^S_\infty=\prod_{v\mid\infty}G_1`$. The frame coordinates are the homeomorphism $`\Phi_\infty\colon G_\infty\to G^S_\infty`$, $`\Phi_\infty(h)_v=d_v^{-1}x_vh_vp^{-1}`$, with $`x_v`$ the component of $`x`$ at $`v`$ and $`d_v`$ the [basis scale matrix](../definitions/grh_basis_scale_gl.md).
- $`G^{\mathrm{lat}}_f`$ is the [finite adelic unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md), $`\gamma\mapsto\gamma_f`$ the [finite image](../definitions/grh_rat_to_fin.md), $`\iota\colon G_f(E,\kappa)\to G^{\mathrm{lat}}_f`$ the [inclusion in lattice coordinates](../definitions/grh_incl_h_fin.md), and $`h_c`$ the [image of the representative](../definitions/grh_filling_h.md) of a class $`c\in\mathcal C_S`$ ([double cosets](../definitions/grh_filling_classes.md)). The finite frame change is the group isomorphism $`\mathfrak f\colon G_f\to G^{\mathrm{lat}}_f`$, $`\mathfrak f(k)=\iota(\eta)^{-1}\,(B^{\mathrm{lat}})^{-1}x_f\,k\,x_f^{-1}B^{\mathrm{lat}}\,\iota(\eta)`$.
- $`K(g)\le G^{\mathrm{lat}}_f`$ is the principal level of $`S`$ (the kernel of reduction at the chosen places on the lattice stabilizer), and $`K^{\mathrm{std}}\le G_f`$ is the [level](../definitions/grh_level_of_2.md) at the chosen places with trivial residual group ([residue group](../definitions/grh_g_res.md)).
- For a class $`c`$, $`\mathsf U_c(g)\le G_S(E)`$ is the [class unipotent group](../definitions/grh_class_unip.md): the rational Bessel unipotent elements $`u`$ with $`h_c^{-1}u_fh_c\in K(g)`$.
- For $`a=(c,i)\in\mathcal C_S\times I_S`$ ($`I_S`$ the [Bessel coordinate tuples](../definitions/grh_bessel_coord.md)) and $`g'\in G`$, put $`y=\Phi_\infty(g'_\infty)`$ and

  $`\displaystyle W^{\mathrm{cut}}_a(g')=\begin{cases}\tau(\beta_c(y))\,W_S(y)_i,&\mathfrak f^{-1}\bigl(h_c^{-1}\iota(\eta)\bigr)\,g'_f\in K^{\mathrm{std}},\\ 0,&\text{otherwise,}\end{cases}`$

  where $`\beta_c`$ is the [class cutoff](../definitions/grh_class_cutoff.md), $`\tau\colon[0,\infty]\to\mathbb R`$ is the conversion in item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), and $`W_S`$ are the [Bessel functions](../definitions/grh_bessel_fn.md) of $`S`$ on the full side.

**Claim.** For every $`a=(c,i)\in\mathcal C_S\times I_S`$ and every $`g'\in G`$, the unordered sum, taken as in item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md), satisfies
```math
\sum_{u\in\mathsf U_c(g)}W^{\mathrm{cut}}_a\bigl(\rho(u)\,g'\bigr)=\begin{cases}W_S\bigl(\Phi_\infty(g'_\infty)\bigr)_i,&h_c^{-1}\,\iota(\eta)\,\mathfrak f(g'_f)\in K(g),\\ 0,&\text{otherwise.}\end{cases}
```

## Proof

Fix $`a=(c,i)`$ and $`g'=(g'_\infty,g'_f)\in G`$, and put $`y=\Phi_\infty(g'_\infty)`$. Multiplication in $`G=G_\infty\times G_f`$ is componentwise.

**Conventions.** For $`\gamma\in G_S(E)`$, write $`\gamma_{(v)}`$ for the matrix obtained by applying the embedding at the infinite place $`v`$ to every entry, and $`\gamma_{(f)}`$ for its image under the [diagonal map](../definitions/grh_to_adele_2.md) into the finite adeles, again entrywise. Projecting an adelic matrix to a component is a ring homomorphism applied entrywise, so it commutes with matrix products and inverses. By the definition of the [rational embedding](../definitions/grh_rat_embed.md), the components of $`\rho(\gamma)`$ are therefore

```math
\rho(\gamma)_v=x_v^{-1}\gamma_{(v)}x_v\quad(v\mid\infty),\qquad \rho(\gamma)_f=x_f^{-1}\gamma_{(f)}x_f .
```

By the definitions of the [archimedean image](../definitions/grh_rat_to_inf.md) and the [archimedean projection](../definitions/grh_adelic_to_inf.md), $`(\gamma_\infty)_v=d_v^{-1}\gamma_{(v)}d_v`$, where $`d_v`$ is the [basis scale matrix](../definitions/grh_basis_scale_gl.md). By the definitions of the [finite image](../definitions/grh_rat_to_fin.md), the [finite projection in the lattice basis](../definitions/grh_adelic_to_fin.md) and the [change to lattice coordinates](../definitions/grh_to_lat_basis.md), $`\gamma_f=(B^{\mathrm{lat}})^{-1}\gamma_{(f)}B^{\mathrm{lat}}`$.

**Claim 1.** For every $`\gamma\in G_S(E)`$, $`\Phi_\infty\bigl((\rho(\gamma)g')_\infty\bigr)=\gamma_\infty\,y`$.

*Proof.* At each infinite place $`v`$,

```math
\Phi_\infty\bigl((\rho(\gamma)g')_\infty\bigr)_v=d_v^{-1}x_v\bigl(x_v^{-1}\gamma_{(v)}x_v\bigr)g'_vp^{-1}=\bigl(d_v^{-1}\gamma_{(v)}d_v\bigr)\bigl(d_v^{-1}x_vg'_vp^{-1}\bigr)=(\gamma_\infty)_v\,y_v .
```

Multiplication in $`G^S_\infty`$ is componentwise, so this proves the claim. $`\square`$

**Claim 2.** For every $`\gamma\in G_S(E)`$, $`\mathfrak f\bigl((\rho(\gamma)g')_f\bigr)=\iota(\eta)^{-1}\,\gamma_f\,\iota(\eta)\,\mathfrak f(g'_f)`$.

*Proof.* Put $`\beta=B^{\mathrm{lat}}\iota(\eta)`$. Then $`\mathfrak f(k)=\beta^{-1}x_fkx_f^{-1}\beta`$, and

```math
\mathfrak f\bigl(x_f^{-1}\gamma_{(f)}x_fg'_f\bigr)=\beta^{-1}\gamma_{(f)}x_fg'_fx_f^{-1}\beta=\bigl(\beta^{-1}\gamma_{(f)}\beta\bigr)\bigl(\beta^{-1}x_fg'_fx_f^{-1}\beta\bigr)=\iota(\eta)^{-1}\bigl((B^{\mathrm{lat}})^{-1}\gamma_{(f)}B^{\mathrm{lat}}\bigr)\iota(\eta)\,\mathfrak f(g'_f).
```

The middle factor is $`\gamma_f`$. $`\square`$

**Claim 3.** For every $`\gamma\in G_S(E)`$,

```math
W^{\mathrm{cut}}_a\bigl(\rho(\gamma)g'\bigr)=\begin{cases}\tau\bigl(\beta_c(\gamma_\infty y)\bigr)\,W_S(\gamma_\infty y)_i,&h_c^{-1}\gamma_f\,\iota(\eta)\,\mathfrak f(g'_f)\in K(g),\\0,&\text{otherwise.}\end{cases}
```

*Proof.* By Claim 1, the archimedean argument of $`W^{\mathrm{cut}}_a`$ at $`\rho(\gamma)g'`$ is $`\gamma_\infty y`$. Its finite condition asks whether $`k:=\mathfrak f^{-1}(h_c^{-1}\iota(\eta))\,(\rho(\gamma)g')_f`$ lies in $`K^{\mathrm{std}}`$. By [the finite frame change carries the standard principal level onto the principal level](grh_mem_std_principal_level_iff.md), applied to the given fit, in which both $`k_1`$ and $`k_1^{-1}`$ are integral everywhere and $`k_1`$ reduces to the identity at each chosen place, $`k\in K^{\mathrm{std}}`$ if and only if $`\mathfrak f(k)\in K(g)`$. Since $`\mathfrak f`$ is a group homomorphism, Claim 2 gives

```math
\mathfrak f(k)=h_c^{-1}\iota(\eta)\cdot\iota(\eta)^{-1}\gamma_f\,\iota(\eta)\,\mathfrak f(g'_f)=h_c^{-1}\gamma_f\,\iota(\eta)\,\mathfrak f(g'_f).
```

Substituting into the definition of $`W^{\mathrm{cut}}_a`$ gives the claim. $`\square`$

Let $`P`$ denote the condition $`h_c^{-1}\iota(\eta)\mathfrak f(g'_f)\in K(g)`$ on the right-hand side of the statement.

**Claim 4.** For every $`u\in\mathsf U_c(g)`$,

```math
W^{\mathrm{cut}}_a\bigl(\rho(u)g'\bigr)=\begin{cases}\tau\bigl(\beta_c(u_\infty y)\bigr)\,W_S(y)_i,&P,\\0,&\text{not }P.\end{cases}
```

*Proof.* Apply Claim 3 with $`\gamma=u`$. By the definition of the [class unipotent group](../definitions/grh_class_unip.md), $`k_u:=h_c^{-1}u_fh_c\in K(g)`$. Moreover,

```math
h_c^{-1}u_f\,\iota(\eta)\,\mathfrak f(g'_f)=k_u\cdot\bigl(h_c^{-1}\iota(\eta)\mathfrak f(g'_f)\bigr).
```

Since $`K(g)`$ is a subgroup containing $`k_u`$, the left side lies in $`K(g)`$ if and only if $`h_c^{-1}\iota(\eta)\mathfrak f(g'_f)`$ does, that is, if and only if $`P`$ holds. Finally, [the invariance of the Bessel function under the class unipotent group](grh_bessel_fn_mul_of_mem_class_unip.md), on the full side, gives $`W_S(u_\infty y)=W_S(y)`$, so $`W_S(u_\infty y)_i=W_S(y)_i`$. $`\square`$

**Claim 5.** Let $`I`$ be a set, let $`f\colon I\to[0,\infty]`$ have sum $`\sum_{x\in I}f(x)=1`$ in $`[0,\infty]`$, and let $`z\in\mathbb C`$. Then the family $`(\tau(f(x))\,z)_{x\in I}`$ is summable in $`\mathbb C`$, and its sum is $`z`$.

*Proof.* A sum in $`[0,\infty]`$ is the supremum of its finite partial sums. So $`f(x)\le1<\infty`$ for every $`x`$, hence $`r_x:=\tau(f(x))=f(x)\in[0,1]`$. For each finite $`F\subseteq I`$, the real number $`\sum_{x\in F}r_x`$ equals $`\sum_{x\in F}f(x)\le1`$. A family of nonnegative reals whose finite partial sums are bounded is summable, and its sum is the supremum of those partial sums. These partial sums are the same as those of $`f`$, so $`\sum_xr_x=\sup_F\sum_{x\in F}f(x)=1`$. The map $`r\mapsto rz`$ from $`\mathbb R`$ to $`\mathbb C`$ is continuous and additive. Hence $`(r_xz)_x`$ is summable with sum $`\bigl(\sum_xr_x\bigr)z=z`$. $`\square`$

**Conclusion.** Suppose first that $`P`$ fails. By Claim 4 every summand $`W^{\mathrm{cut}}_a(\rho(u)g')`$, $`u\in\mathsf U_c(g)`$, is $`0`$, so the family is summable with sum $`0`$. That is the right-hand side.

Suppose now that $`P`$ holds. By Claim 4, the summand at $`u`$ is $`\tau(f(u))\,W_S(y)_i`$ with $`f(u)=\beta_c(u_\infty y)`$. By [the class cutoff sums to one over the rational unipotent subgroup](grh_tsum_class_cutoff_eq_one.md), applied to the admissible filling datum $`S`$ over the stably unramified field $`E`$, the class $`c`$ and the point $`y\in G^S_\infty`$, we have $`\sum_{u\in\mathsf U_c(g)}f(u)=1`$ in $`[0,\infty]`$. Claim 5 with $`z=W_S(y)_i`$ shows that the family is summable, with

```math
\sum_{u\in\mathsf U_c(g)}W^{\mathrm{cut}}_a\bigl(\rho(u)g'\bigr)=W_S(y)_i=W_S\bigl(\Phi_\infty(g'_\infty)\bigr)_i .
```

In both cases the sum equals the right-hand side of the statement. $`\blacksquare`$

## Formalization

```lean
lemma tsum_cutBessel_classUnip [StablyUnram E] : ∑' u : S.classUnip a.1,
  X.cutBessel a (X.ratEquiv u * g) = if (S.h a.1)⁻¹ * (S.inclHFin η * X.finiteEquiv g.2)
  ∈ S.principalLevel then S.besselFn (X.realHomeo g.1) a.2 else 0 :=
```
