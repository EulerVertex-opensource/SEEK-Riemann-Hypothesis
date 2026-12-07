---
type: lemma
title: "Norm relation of the determinant period on adding one place to the modulus"
status: draft
source:
  kind: note
depends_on: [grh_sum_hecke_poly_coeff_smul_pair_weil, grh_q_binomial_submodule, grh_name_union, grh_char_unramified_at, grh_lift_fn_eq_residue_datum, grh_is_schwartz_bruhat_residue_datum, grh_proj_on_integrated, grh_proj_on_name_vac_elem, grh_integrated_name, grh_pair_weil_name_of_mem, grh_pair_weil_eq_smul_of_proj_on_eq, grh_proj_on_vac_elem, grh_pair_weil_integrated_fin, grh_apply_det_eq_char_of_tame_part, grh_det_kernel_emb_fin_mul, lib_class_sum_compact_at_infinity]
uses_definitions: [grh_det_period, grh_has_weight, grh_aut_char, grh_modulus_2, grh_frob_value, grh_trivial_hecke, grh_det_kernel, grh_mod_datum, grh_residue_datum, grh_char_of_tame_part, grh_name, grh_proj_on, grh_integrated, grh_pair_weil, grh_std_class_sum, grh_basic_coset_rep, grh_hecke_poly_coeff, grh_poly_vector, grh_space_hom, grh_std_space_2, grh_vac_elem, grh_modulus_lift_fn]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "detPeriod_insert"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "55-83"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a Weil datum, let $`\Phi`$ be its set of infinite places, let $`n`$ be a finite index set, $`c\colon\Phi\to\mathbb N`$, and $`\psi=(\psi_w)_w`$ a family of complex-valued multiplicative characters of the residue fields. Let $`\mathfrak m,\mathfrak m'`$ be [moduli](../definitions/grh_modulus_2.md) of $`E`$, and write $`\mathrm{places}(\mathfrak m)`$ for the set of finite places dividing $`\mathfrak m`$. Let $`\alpha\in\widehat{[U(1)]}`$ [have weight](../definitions/grh_has_weight.md) $`\tau\mapsto-c(\tau)`$ with tame part $`\psi`$, and assume $`\psi_w=1`$ for every finite place $`w\notin\mathrm{places}(\mathfrak m)`$. Let $`v`$ be a finite place with $`v\notin\mathrm{places}(\mathfrak m)`$ and $`\mathrm{places}(\mathfrak m')=\mathrm{places}(\mathfrak m)\cup\{v\}`$. Let $`X=q_v^{|n|/2}\chi_{\alpha,|n|}(\varpi_v)`$ be the [Frobenius value](../definitions/grh_frob_value.md) of $`\alpha`$ for $`n`$ at $`v`$. Then the [determinant periods](../definitions/grh_det_period.md) satisfy

```math
\Lambda_n(\alpha,c,\mathfrak m',\psi)=\Bigl(\prod_{l=0}^{|n|-1}\bigl(1-q_v^{\,l}X^{-1}\bigr)\Bigr)\,\Lambda_n(\alpha,c,\mathfrak m,\psi),
```

where the product is the [trivial Hecke polynomial](../definitions/grh_trivial_hecke.md) at $`(q_v,|n|,X^{-1})`$, $`q_v`$ is the absolute norm of $`v`$, and $`X^{-1}`$ is the complex inverse.

## Proof

We use [the split-place Hecke-polynomial identity](grh_sum_hecke_poly_coeff_smul_pair_weil.md). Put $`N=|n|`$, $`S=\mathrm{places}(\mathfrak m)`$ and $`S'=S\cup\{v\}`$. Both $`S`$ and $`S'`$ are disjoint from their conjugates by the [modulus condition](../definitions/grh_modulus_2.md). Since $`v\in S'`$, this implies $`\bar v\notin S'`$, in particular $`v\ne\bar v`$ and $`\bar v\notin S`$. Thus $`v`$ is split, $`v`$ lies outside $`S\cup\bar S`$, and the tame-part assumption gives

```math
\psi_v=\psi_{\bar v}=1.
```

By [unramifiedness from the tame part](grh_char_unramified_at.md), the base change of $`\alpha`$ is unramified at $`v`$, as required in both character slots of the Hecke-polynomial identity. Write $`q=q_v`$ and retain $`X`$ for the Frobenius value in the statement. This number is nonzero: its character value is in the unit circle, and $`q>1`$, so $`q^{N/2}>0`$.

**The finite data.** On finite adelic $`n\times n`$ matrices define

```math
H_S(M)=
\begin{cases}
\displaystyle\prod_{w\in S}\psi_w\bigl(\det(\mathrm{red}_w M)\bigr),
 &\text{every entry of }{M_w}\text{ is integral for every }{w\in S},\\
0,&\text{otherwise}.
\end{cases}
```

Here $`\mathrm{red}_w M`$ is the entrywise residue matrix over $`k_w`$. Define $`H_{S'}`$ in the same way with $`S'`$ replacing $`S`$. These functions are the inflations of the residue-matrix functions $`M\mapsto\chi_\psi(\det M)`$ for $`\mathfrak m`$ and $`\mathfrak m'`$, respectively. Indeed, determinant commutes with every residue ring homomorphism, and the [tame-part character](../definitions/grh_char_of_tame_part.md) is the product of the indicated residue-field characters. This identification follows exactly from [the equality of modulus lifts and residue data](grh_lift_fn_eq_residue_datum.md); it also shows why the functions here depend on the sets of dividing places, even if the powers of primes in the two moduli differ. By [the Schwartz--Bruhat property of residue data](grh_is_schwartz_bruhat_residue_datum.md), $`H_S`$ and $`H_{S'}`$ are Schwartz--Bruhat above their respective sets.

Let $`B_v`$ be the function on finite adelic matrices equal to $`1`$ when all entries at $`v`$ are integral and $`\mathrm{red}_v M`$ is invertible, and equal to $`0`$ otherwise. Since the trivial multiplicative character of a field is $`1`$ on nonzero elements and $`0`$ at zero, $`\psi_v=1`$ gives the pointwise identity

```math
H_{S'}=H_S B_v.\qquad\text{(1)}
```

The same residue-data result shows that $`B_v`$ is Schwartz--Bruhat above $`\{v\}`$.

Put $`V=\mathrm{Hom}(I_n,I_n)`$ and let $`\varphi^\circ`$ be its [vacuum element](../definitions/grh_vac_elem.md). Let $`P_c=\prod_\tau\det(X_\tau)^{c(\tau)}`$, let $`v_{P_c}`$ be its [polynomial vector](../definitions/grh_poly_vector.md), and set

```math
f_S=I_V(v_{P_c})\mathcal N_S(H_S)\varphi^\circ,
\qquad
f_{S'}=I_V(v_{P_c})\mathcal N_{S'}(H_{S'})\varphi^\circ.
```

These are precisely the [modulus data](../definitions/grh_mod_datum.md) for the two determinant kernels. Here $`I_V`$ is the [integrated archimedean action](../definitions/grh_integrated.md) and $`\mathcal N`$ is the [naming operator](../definitions/grh_name.md). Since $`v`$ lies outside $`S\cup\bar S`$, [projection away from a named vacuum's support](grh_proj_on_name_vac_elem.md) and [commutation of projection with integration](grh_proj_on_integrated.md) imply

```math
P_V^{\{v\}}f_S=f_S.\qquad\text{(2)}
```

**The local Hecke identity.** For each subspace $`U\le k_v^n`$ let $`d_U=\dim_{k_v}U`$, let $`g_U`$ be the [basic coset representative](../definitions/grh_basic_coset_rep.md), and put

```math
a_U=\iota_v(g_U^{\mathsf T})\in G_f(E,n),\qquad
b_U=(-X^{-1})^{d_U}q^{\binom{d_U}{2}}.
```

The finite split-place embedding $`\iota_v`$ has component $`g_U^{\mathsf T}`$ at $`v`$, the conjugate inverse transpose at $`\bar v`$, and identity elsewhere. Use [the first split-place Hecke identity](grh_sum_hecke_poly_coeff_smul_pair_weil.md) with both spaces $`I_n`$, both characters $`\alpha`$, input $`f_S`$, and the complex parameter there equal to $`X^{-1}`$. Splitness, unramifiedness and its projection hypothesis were checked above. The Frobenius value called $`\nu_a`$ there is exactly $`X`$. Hence the local function on the right of that identity is zero on nonintegral matrices, and on an integral matrix of residue rank $`r`$ is

```math
\prod_{l=0}^{N-r-1}(1-q^lX^{-1}X)
=\prod_{l=0}^{N-r-1}(1-q^l).
```

If $`r< N`$, its factor at $`l=0`$ is zero. If $`r=N`$, the product is empty and is $`1`$. Thus this function is exactly $`B_v`$, and the identity becomes

```math
\sum_{U\le k_v^n}b_U\,
\omega_{\alpha,\alpha}\bigl((1,1),(1,a_U)\bigr)f_S
=\mathcal N_{\{v\}}(B_v)f_S.\qquad\text{(3)}
```

By [commutation of naming and archimedean integration](grh_integrated_name.md), followed by [composition of naming operators](grh_name_union.md) with the disjoint sets $`\{v\}`$ and $`S`$, the right side of (3) is

```math
I_V(v_{P_c})\mathcal N_{\{v\}}(B_v)\mathcal N_S(H_S)\varphi^\circ
=I_V(v_{P_c})\mathcal N_{S'}(B_vH_S)\varphi^\circ
=f_{S'}.
```

All hypotheses of the composition result hold: both functions are Schwartz--Bruhat above their sets, the sets are disjoint, and their union $`S'`$ is disjoint from its conjugate. For $`h\in G_f(E,n)`$ write

```math
K_S(h)=\theta_V\bigl(\omega_{\alpha,\alpha}((1,1),(1,h))f_S\bigr),
```

and similarly define $`K_{S'}`$. These are the [determinant kernels](../definitions/grh_det_kernel.md) defining the two periods. Apply the indicated continuous linear functional to (3) and use the representation law. The subspace set is finite, so linearity gives

```math
K_{S'}(h)=\sum_{U\le k_v^n}b_U K_S(ha_U).\qquad\text{(4)}
```

**Levels and rational invariance.** We check the level needed for passing from kernels to periods. Let $`k\in K_0`$, the integral finite unitary group, and put $`t=\alpha(\det_f k)\in\mathbb C^\times`$. The [tame determinant identity](grh_apply_det_eq_char_of_tame_part.md) gives

```math
t=\chi_\psi(\det(\mathrm{red}_{\mathfrak m}k)).
```

As both $`k`$ and its inverse are integral, multiplication by $`k^{-1}`$ preserves the condition that a matrix be integral at every place of $`S`$. On that set, determinant multiplicativity and multiplicativity of $`\chi_\psi`$ imply

```math
H_S(k^{-1}M)=t^{-1}H_S(M).
```

This equality also holds off that set, where both sides vanish. [Integral equivariance of naming operators](grh_pair_weil_name_of_mem.md) applies to the pair with source identity and target $`k`$ and to the Schwartz--Bruhat function $`H_S`$. The vacuum is fixed by the projection at the set of all finite places by [the vacuum projection identity](grh_proj_on_vac_elem.md). Applying [the scalar-action identity for projected vectors](grh_pair_weil_eq_smul_of_proj_on_eq.md) with that set shows that the finite pair operator sends the vacuum to $`t\varphi^\circ`$; the support condition there is vacuous. Its two scalars therefore cancel:

```math
\omega_{\alpha,\alpha}((1,1),(1,k))\mathcal N_S(H_S)\varphi^\circ
=\mathcal N_S(t^{-1}H_S)(t\varphi^\circ)
=\mathcal N_S(H_S)\varphi^\circ.
```

By [commutation of finite Weil action with integration](grh_pair_weil_integrated_fin.md), this proves that $`f_S`$ is fixed by that operator. It follows that $`K_S(hk)=K_S(h)`$ for every $`h`$ and every $`k\in K_0`$. The same argument applies to $`S'`$, because $`\psi_w=1`$ outside $`S'`$ as well. Finally, [rational invariance of determinant kernels](grh_det_kernel_emb_fin_mul.md) applies to both moduli and gives left invariance under $`\Gamma=U(I_n)(E)`$ in its finite adelic image. Thus $`K_S`$ and $`K_{S'}`$ are functions on $`\Gamma\backslash G_f(E,n)`$ fixed by the open subgroup $`K_0`$.

**Taking class sums.** Apply [the class-sum formula at compact infinity](../library/gross_algebraic_modular_forms/assets/lib_class_sum_compact_at_infinity.md) to the restriction of scalars to $`\mathbb Q`$ of the definite unitary group $`U(I_n)`$ over the maximal real subfield of $`E`$. This is connected reductive and its real points are products of compact groups $`U(N)`$. Its finite adelic group is the group used above and its rational points have image $`\Gamma`$. Normalize Haar measure so that $`K_0`$ has volume $`1`$. The formula gives a finite class set and finite stabilizers; it identifies each [standard class sum](../definitions/grh_std_class_sum.md) at $`K_0`$ with its quotient integral. In particular,

```math
\int_{\Gamma\backslash G_f(E,n)}K_S(h)\,dh
=\Lambda_n(\alpha,c,\mathfrak m,\psi),\qquad
\int_{\Gamma\backslash G_f(E,n)}K_{S'}(h)\,dh
=\Lambda_n(\alpha,c,\mathfrak m',\psi).
```

Right translations preserve this quotient measure. Indeed a reductive group is unimodular: over an algebraic closure, the root spaces of its adjoint action occur in opposite pairs, so their determinant characters cancel and the determinant on the toral part is $`1`$; the local modular character is the absolute value of this adjoint determinant. Thus the adelic Haar measure is also right invariant, and quotienting by counting measure on $`\Gamma`$ preserves right invariance. The quotient is compact, since the class set is finite and $`K_0`$ is compact. Our functions, and their right translates, are locally constant and bounded there, so all the following integrals exist. Integrate the finite sum (4), and change variables $`h\mapsto ha_U`$ in each summand. This gives

```math
\Lambda_n(\alpha,c,\mathfrak m',\psi)
=\left(\sum_{U\le k_v^n}b_U\right)
\Lambda_n(\alpha,c,\mathfrak m,\psi).
```

By the $`q`$-binomial [theorem for subspaces](grh_q_binomial_submodule.md), applied to the whole space $`k_v^n`$ and the parameter $`X^{-1}`$,

```math
\sum_{U\le k_v^n}b_U
=\prod_{l=0}^{N-1}(1-q^lX^{-1}).
```

This is the required [trivial Hecke polynomial](../definitions/grh_trivial_hecke.md). When $`n`$ is empty, the only subspace is zero, every determinant is $`1`$, the rank-dependent products and final product are empty products, and all identities above still hold. $`\square`$

## Formalization

```lean
lemma detPeriod_insert {𝔪' : Modulus E} [h : α.HasWeight (-c ·) ψ] (hψ : ∀ w ∉ 𝔪.places, ψ w = 1) v
  (hv : v ∉ 𝔪.places) (hS : 𝔪'.places = insert v 𝔪.places) : detPeriod n α c 𝔪' ψ = trivialHecke v.q
  (card n) (α.frobValue n v)⁻¹ * detPeriod n α c 𝔪 ψ
```
