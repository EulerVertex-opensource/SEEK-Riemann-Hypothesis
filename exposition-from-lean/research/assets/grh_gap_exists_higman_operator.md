---
type: lemma
title: "Higman operator up to the stabiliser orders at Taylor–Wiles auxiliary places"
status: draft
source:
  kind: note
depends_on: [grh_is_open_level_of, grh_inf_trivial_on_le_level_of, grh_reduce_family_lift_residue]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_cm_type_2, grh_space_2, grh_base_level, grh_taylor_wiles_places, grh_forms_of_level, grh_level_of_2, grh_rep_off, grh_ell_integral_forms, grh_space_forms, grh_space_gamma_f, grh_emb_fin, grh_component_on, grh_is_conj_apart, grh_lift_residue, lib_unitary_group_hermitian_adelic]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "BaseLevel.exists_higman_operator"
  module: "Lib.LocalGL.TaylorWiles.AuxPlaceOperators"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TaylorWiles/AuxPlaceOperators.lean"
  lines: "101-134"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) with a [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$, let $`\mathcal O=\mathcal O_{\overline{\mathbb Q}_\ell}`$, and let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), embedded in $`\Omega=\overline{\mathbb Q}`$. Let $`n`$ be a finite index set with $`N=|n|`$, $`V`$ a [space](../definitions/grh_space_2.md) on $`n`$ with all signs $`1`$, $`\kappa`$ a weight, $`J`$ a finite set, $`\nu\in\mathbb N`$, $`c\in\mathbb N`$, and $`D`$ a [base-level datum](../definitions/grh_base_level.md) for $`(V,\kappa,c)`$ with place set $`S`$. Let $`\mathsf Q`$ be a set of [Taylor–Wiles auxiliary places](../definitions/grh_taylor_wiles_places.md) for $`(E,J,\ell^\nu)`$ with places $`w_j`$, such that each $`w_j`$ is off the level of $`D`$ at level $`\varnothing`$ (neither $`w_j`$ nor $`\overline{w_j}`$ lies in $`S`$, $`\ell\notin w_j`$, and the isotypic forms of level $`\varnothing`$ are spherical at $`w_j`$ with the chosen eigenvalues when $`w_j`$ splits).

Write $`\mathrm{Forms}(L)`$ for the [forms of level](../definitions/grh_forms_of_level.md) $`L`$ and $`\mathcal R`$ for the $`\mathcal O`$-algebra of $`\mathbb C`$-linear endomorphisms of $`\mathrm{Forms}((w_j)_j)`$ that map the $`\ell`$-adically [integral forms](../definitions/grh_ell_integral_forms.md) lying in $`\mathrm{Forms}((w_j)_j)`$ into themselves. Put $`\Delta_{\mathsf Q}=\prod_{j\in J}\mathrm{GL}_N(k_{w_j})`$, $`k_{w}`$ the residue field. For $`g\in\Delta_{\mathsf Q}`$ let $`\rho(g)\in\mathcal R`$ be the residue action: $`\rho(g)f=R^{\mathrm{off}}_D(k)f`$, where $`R^{\mathrm{off}}_D`$ is [right translation away from the base-level places](../definitions/grh_rep_off.md) and $`k\in K_0`$ is any element whose reduction at each $`w_j`$ is $`g_j`$ (after relabelling $`n`$ by $`\{1,\dots,N\}`$); this is independent of $`k`$ and $`\rho\colon\Delta_{\mathsf Q}\to\mathcal R^\times`$ is a group homomorphism.

Let $`\Delta`$ be a finite group and $`\varphi\colon\Delta\to\Delta_{\mathsf Q}`$ an injective homomorphism. Then there is $`\Psi\in\mathcal R`$ with

```math
\sum_{g\in\Delta}\rho(\varphi(g^{-1}))\,\Psi\,\rho(\varphi(g))=c .
```

## Proof

**Notation.** $`G_f`$ is the finite adelic unitary group and $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ its [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Write $`V=(J_V,x_V)`$, with Gram matrix $`J_V`$ and adelic point $`x_V`$. Then $`\Gamma_f\le G_f`$ is the [finite adelic image of the rational unitary group](../definitions/grh_space_gamma_f.md), the set of elements $`(x_V^{-1}\gamma x_V)_f`$ with $`\gamma\in U(J_V)(E)`$. $`F=\mathcal A_\kappa(V)`$ is the space of [algebraic modular forms](../definitions/grh_space_forms.md): functions $`f\colon G_f\to\mathbb C^I`$ with open right stabiliser and $`f((x_V^{-1}\gamma x_V)_fh)=\rho_\kappa(\gamma)f(h)`$, where $`I`$ indexes the coordinates of the weight representation $`\rho_\kappa`$. Write $`Y\subseteq F`$ for the subspace specified by $`D`$. $`R`$ is right translation, $`(R(g)f)(h)=f(hg)`$.

For $`k\in G_f`$, $`k_S`$ is the [component cutoff](../definitions/grh_component_on.md) keeping the components at $`S\cup\overline S`$ (identity elsewhere), and $`k^{\mathrm{off}}`$ keeps the components outside $`S\cup\overline S`$ (identity on $`S\cup\overline S`$). So $`\pi_S(k)=R(k_S)`$ as in the [base-level datum](../definitions/grh_base_level.md), and $`R^{\mathrm{off}}_D(k)=R(k^{\mathrm{off}})`$ by the definition of $`R^{\mathrm{off}}_D`$ [↗](../definitions/grh_rep_off.md), a monoid homomorphism.

Write $`\mathbf w=(w_j)_{j\in J}`$, and let $`\mathrm{red}\colon K_0\to P:=\prod_{j}\mathrm{GL}_n(k_{w_j})`$ be the simultaneous reduction, a group homomorphism. Let $`\psi\colon\Delta\to P`$ be $`\varphi`$ followed by the relabelling isomorphism $`\Delta_{\mathsf Q}\cong P`$ of the statement. Then $`\psi`$ is an injective group homomorphism, and by the statement $`\rho(\varphi(d))f=R^{\mathrm{off}}_D(k)f`$ for every $`k\in K_0`$ with $`\mathrm{red}(k)=\psi(d)`$.

Let $`K(\mathbf w)=\ker(\mathrm{red})`$ be the [congruence level](../definitions/grh_level_of_2.md) $`K(\mathbf w,\{1\})`$. Thus

```math
\mathrm{Forms}(\mathbf w)=\{f\in Y:\ R^{\mathrm{off}}_D(z)f=f\ \text{for all }z\in K(\mathbf w)\}
```

([forms of level](../definitions/grh_forms_of_level.md)). The places $`w_j`$ are [conjugate-apart](../definitions/grh_is_conj_apart.md), by the definition of [Taylor–Wiles places](../definitions/grh_taylor_wiles_places.md), and $`J`$ is finite. So by [the reduction of the chosen residue lift](grh_reduce_family_lift_residue.md), every $`s\in P`$ is $`\mathrm{red}(\tilde s)`$ for the [chosen lift](../definitions/grh_lift_residue.md) $`\tilde s\in K_0`$; in particular $`\mathrm{red}`$ is surjective.

Let $`X=G_f/\Gamma_f`$ be the set of left cosets $`g\Gamma_f`$. The group $`K_0`$ acts on it by $`k\cdot g\Gamma_f=kg\Gamma_f`$. Put $`H=\mathrm{red}^{-1}(\psi(\Delta))`$, a subgroup of $`K_0`$ containing $`K(\mathbf w)`$.

**Claim 1 (cutoffs).** (a) For $`y\in K_0`$: $`y^{\mathrm{off}}\in K_0`$ and $`\mathrm{red}(y^{\mathrm{off}})=\mathrm{red}(y)`$. (b) For $`k\in K_0`$: $`k_S\in K(\mathbf w)`$.

*Proof.* At each place, $`y^{\mathrm{off}}`$ and $`k_S`$ have either the component of an element of $`K_0`$ or the identity matrix. Both are integral and unitary, so $`y^{\mathrm{off}},k_S\in K_0`$. By hypothesis $`w_j\notin S`$ and $`\overline{w_j}\notin S`$, that is, $`w_j\notin S\cup\overline S`$. (a) The reduction at $`w_j`$ depends only on the component at $`w_j`$, and $`(y^{\mathrm{off}})_{w_j}=y_{w_j}`$. (b) $`(k_S)_{w_j}=1`$ for every $`j`$, so $`k_S`$ lies in $`K_0`$ and is trivial at all places $`w_j`$. By [the lemma on integral elements trivial at the specified places](grh_inf_trivial_on_le_level_of.md) with $`H=\{1\}`$, $`k_S\in K(\mathbf w,\{1\})=K(\mathbf w)`$. $`\square`$

**Claim 2 (stabilisers and weights).** For $`g\in G_f`$ put $`B_g=K_0\cap g\Gamma_fg^{-1}`$ and $`W_g=\psi^{-1}(\mathrm{red}(B_g))\le\Delta`$. Then:

- $`B_g`$ is the stabiliser of $`g\Gamma_f`$ in $`K_0`$;
- $`1\in W_g`$;
- $`|W_g|`$ divides $`c`$.

Hence $`\omega(g):=c/|W_g|`$ is a natural number with $`|W_g|\,\omega(g)=c`$.

*Proof.* For $`k\in K_0`$: $`kg\Gamma_f=g\Gamma_f`$ iff $`g^{-1}kg\in\Gamma_f`$ iff $`k\in g\Gamma_fg^{-1}`$. So $`B_g`$ is the stabiliser, a subgroup. Since $`\mathrm{red}`$ is a homomorphism, $`\mathrm{red}(B_g)`$ is a subgroup of $`P`$, and $`W_g`$ is a subgroup of $`\Delta`$; in particular $`1\in W_g`$.

Conjugation $`\gamma\mapsto g\gamma g^{-1}`$ is a bijection from $`A_g=\{\gamma\in\Gamma_f:g\gamma g^{-1}\in K_0\}=\Gamma_f\cap g^{-1}K_0g`$ onto $`B_g`$. Axiom 5 of the base-level datum, applied to the element $`g^{-1}`$, gives $`\#A_g\mid c`$, where $`\#`$ is the order of a finite group and $`0`$ for an infinite one.

If $`B_g`$ is infinite, so is $`A_g`$; then $`0\mid c`$, so $`c=0`$ and $`|W_g|\mid c`$ trivially. If $`B_g`$ is finite, the first isomorphism theorem gives $`\mathrm{red}(B_g)\cong B_g/(B_g\cap K(\mathbf w))`$. So $`|\mathrm{red}(B_g)|`$ divides $`|B_g|=\#A_g`$, by Lagrange's theorem. Moreover $`\psi`$ restricts to an injective homomorphism $`W_g\to\mathrm{red}(B_g)`$, so $`|W_g|=|\psi(W_g)|`$ divides $`|\mathrm{red}(B_g)|`$, again by Lagrange. Hence $`|W_g|\mid c`$. Here injectivity of $`\varphi`$ is used. $`\square`$

**Claim 3 (the function $`u`$ and its shift property).** For each $`H`$-orbit $`\mathfrak o\subseteq X`$, choose a point $`r(\mathfrak o)\in\mathfrak o`$ and an element $`o(\mathfrak o)\in G_f`$ with $`o(\mathfrak o)\Gamma_f=r(\mathfrak o)`$. For $`q\in X`$ and $`d\in\Delta`$ set

```math
u(q,d)=\begin{cases}\omega\bigl(o(Hq)\bigr)&\text{if there is }k\in K_0\text{ with }kq=r(Hq)\text{ and }\mathrm{red}(k)=\psi(d),\\ 0&\text{otherwise.}\end{cases}
```

Then $`u(y^{-1}q,1)=u(q,d)`$ for every $`q\in X`$, $`d\in\Delta`$, and $`y\in K_0`$ with $`\mathrm{red}(y)=\psi(d^{-1})`$.

*Proof.* Since $`\mathrm{red}(y)\in\psi(\Delta)`$, we have $`y\in H`$. Hence $`H(y^{-1}q)=Hq`$, so $`r`$ and $`o`$ take the same values for $`y^{-1}q`$ and for $`q`$; call them $`r_0`$ and $`o_0`$. Both sides of the claimed identity are $`\omega(o_0)`$ or $`0`$, so it suffices to show that the two existence conditions are equivalent. The condition for $`u(y^{-1}q,1)`$ asks for $`k\in K_0`$ with $`ky^{-1}q=r_0`$ and $`\mathrm{red}(k)=1`$. Substitute $`k=k'y`$, a bijection of $`K_0`$. The condition becomes: $`k'q=r_0`$ and $`\mathrm{red}(k')\psi(d^{-1})=1`$, that is, $`\mathrm{red}(k')=\psi(d)`$. This is exactly the condition for $`u(q,d)`$. $`\square`$

**Claim 4 (the weights add up to $`c`$).** For every $`q\in X`$, $`\sum_{d\in\Delta}u(q,d)=c`$.

*Proof.* Let $`r_0=r(Hq)`$ and $`g=o(Hq)`$, so $`r_0=g\Gamma_f`$. Since $`r_0\in Hq`$, there is $`x\in H`$ with $`xq=r_0`$; write $`\mathrm{red}(x)=\psi(d_0)`$ with $`d_0\in\Delta`$. For $`k\in K_0`$ we have $`kq=r_0`$ iff $`kx^{-1}r_0=r_0`$ iff $`kx^{-1}\in B_g`$, by Claim 2. Hence $`\{k\in K_0:kq=r_0\}=B_gx`$.

Let $`D_q`$ be the set of $`d\in\Delta`$ for which some $`k\in K_0`$ satisfies $`kq=r_0`$ and $`\mathrm{red}(k)=\psi(d)`$. Since the transporter is $`B_gx`$, this is equivalent to $`\psi(d)\psi(d_0)^{-1}=\psi(dd_0^{-1})\in\mathrm{red}(B_g)`$, or $`dd_0^{-1}\in W_g`$. Thus $`D_q=W_gd_0`$ has $`|W_g|`$ elements. By Claim 3, $`u(q,d)=\omega(g)\mathbf{1}_{D_q}(d)`$, including when $`\omega(g)=0`$. Summing gives $`\sum_{d\in\Delta}u(q,d)=|W_g|\,\omega(g)=c`$ by Claim 2. $`\square`$

**Claim 5 (the multiplier).** Put $`m(g)=u(g^{-1}\Gamma_f,1)\in\mathbb N`$ for $`g\in G_f`$. Then $`m(\gamma g)=m(g)`$ for $`\gamma\in\Gamma_f`$, and $`m(gz)=m(g)`$ for $`z\in K(\mathbf w)`$. More generally $`m(gy)=u(g^{-1}\Gamma_f,d)`$ whenever $`y\in K_0`$ and $`\mathrm{red}(y)=\psi(d^{-1})`$.

*Proof.* $`(\gamma g)^{-1}\Gamma_f=g^{-1}\gamma^{-1}\Gamma_f=g^{-1}\Gamma_f`$. Also $`(gy)^{-1}\Gamma_f=y^{-1}\cdot(g^{-1}\Gamma_f)`$, so Claim 3 with $`q=g^{-1}\Gamma_f`$ gives $`m(gy)=u(y^{-1}q,1)=u(q,d)`$. For $`z\in K(\mathbf w)`$, $`\mathrm{red}(z)=1=\psi(1^{-1})`$, so $`m(gz)=u(q,1)=m(g)`$. $`\square`$

**Claim 6 (the operator).** For $`f\in F`$ define $`(Mf)(h)=m(h)f(h)`$. Then:

1. $`M`$ is a $`\mathbb C`$-linear endomorphism of $`F`$.
2. $`M`$ commutes with $`R(z)`$ for every $`z\in K(\mathbf w)`$.
3. $`M(Y)\subseteq Y`$ and $`M(\mathrm{Forms}(\mathbf w))\subseteq\mathrm{Forms}(\mathbf w)`$.
4. $`M`$ maps $`\ell`$-adically integral forms to $`\ell`$-adically integral forms.

Consequently $`\Psi:=M|_{\mathrm{Forms}(\mathbf w)}`$ lies in $`\mathcal R`$.

*Proof.* (1) Linearity is clear. Let $`f\in F`$. For $`\gamma\in U(J_V)(E)`$, Claim 5 gives $`(Mf)((x_V^{-1}\gamma x_V)_fh)=m(h)\rho_\kappa(\gamma)f(h)=\rho_\kappa(\gamma)(Mf)(h)`$. Let $`\mathrm{Stab}(f)`$ be the right stabiliser of $`f`$, an open subgroup. For $`k\in\mathrm{Stab}(f)\cap K(\mathbf w)`$, Claim 5 gives $`(Mf)(hk)=m(hk)f(hk)=m(h)f(h)`$. So the right stabiliser of $`Mf`$ contains $`\mathrm{Stab}(f)\cap K(\mathbf w)`$. This is open, since $`K(\mathbf w)`$ is open by [openness of level subgroups](grh_is_open_level_of.md) ($`J`$ finite, $`H=\{1\}`$), and a subgroup containing an open subgroup is open. Thus $`Mf\in F`$.

(2) For $`z\in K(\mathbf w)`$: $`(R(z)Mf)(h)=m(hz)f(hz)=m(h)f(hz)=(MR(z)f)(h)`$, by Claim 5.

(3) For every $`k\in K_0`$, $`\pi_S(k)=R(k_S)`$ with $`k_S\in K(\mathbf w)`$ (Claim 1(b)), so $`\pi_S(k)`$ commutes with $`M`$ by (2). Axiom 3 of the base-level datum gives $`M(Y)\subseteq Y`$. Now let $`f\in\mathrm{Forms}(\mathbf w)`$ and $`z\in K(\mathbf w)`$. By Claim 1(a), $`z^{\mathrm{off}}\in K_0`$ with $`\mathrm{red}(z^{\mathrm{off}})=\mathrm{red}(z)=1`$, so $`z^{\mathrm{off}}\in K(\mathbf w)`$. By (2),

```math
R^{\mathrm{off}}_D(z)Mf=R(z^{\mathrm{off}})Mf=MR(z^{\mathrm{off}})f=MR^{\mathrm{off}}_D(z)f=Mf.
```

Together with $`Mf\in Y`$, this gives $`Mf\in\mathrm{Forms}(\mathbf w)`$.

(4) Let $`f`$ be $`\ell`$-adically [integral](../definitions/grh_ell_integral_forms.md). For $`g`$ in the integral-above-$`\ell`$ subgroup and every coordinate $`i`$, $`\iota_\ell((Mf)(g)(i))=m(g)\,\iota_\ell(f(g)(i))\in\mathcal O`$, because $`\iota_\ell`$ is a ring isomorphism, $`m(g)\in\mathbb N`$, and $`\mathcal O`$ is a ring. $`\square`$

**Claim 7 (the Higman identity).** $`\sum_{d\in\Delta}\rho(\varphi(d^{-1}))\,\Psi\,\rho(\varphi(d))=c`$ in $`\mathcal R`$.

*Proof.* For each $`d\in\Delta`$ fix $`y_d\in K_0`$ with $`\mathrm{red}(y_d)=\psi(d)`$; it exists because $`\mathrm{red}`$ is surjective. Put $`z_d=y_d^{\mathrm{off}}`$. By Claim 1(a), $`z_d\in K_0`$ and $`\mathrm{red}(z_d)=\psi(d)`$. Moreover $`\rho(\varphi(d))f=R^{\mathrm{off}}_D(y_d)f=R(z_d)f`$ for $`f\in\mathrm{Forms}(\mathbf w)`$.

Fix $`f\in\mathrm{Forms}(\mathbf w)`$ and $`d\in\Delta`$, and put $`f_1=\rho(\varphi(d))f\in\mathrm{Forms}(\mathbf w)`$. Products in $`\mathcal R`$ are compositions, so for $`h\in G_f`$

```math
\bigl(\rho(\varphi(d^{-1}))\Psi\rho(\varphi(d))f\bigr)(h)=(Mf_1)(hz_{d^{-1}})=m(hz_{d^{-1}})\,f_1(hz_{d^{-1}})=m(hz_{d^{-1}})\,\bigl(R^{\mathrm{off}}_D(y_{d^{-1}})R^{\mathrm{off}}_D(y_d)f\bigr)(h).
```

$`R^{\mathrm{off}}_D`$ is multiplicative, so $`R^{\mathrm{off}}_D(y_{d^{-1}})R^{\mathrm{off}}_D(y_d)f=R^{\mathrm{off}}_D(y_{d^{-1}}y_d)f`$. Here $`\mathrm{red}(y_{d^{-1}}y_d)=\psi(d^{-1})\psi(d)=1`$, so $`y_{d^{-1}}y_d\in K(\mathbf w)`$, and this equals $`f`$ because $`f\in\mathrm{Forms}(\mathbf w)`$. Next, $`\mathrm{red}(z_{d^{-1}})=\psi(d^{-1})`$, so Claim 5 gives $`m(hz_{d^{-1}})=u(h^{-1}\Gamma_f,d)`$. Hence

```math
\Bigl(\sum_{d\in\Delta}\rho(\varphi(d^{-1}))\Psi\rho(\varphi(d))f\Bigr)(h)=\Bigl(\sum_{d\in\Delta}u(h^{-1}\Gamma_f,d)\Bigr)f(h)=c\,f(h)
```

by Claim 4 with $`q=h^{-1}\Gamma_f`$. Since $`f`$ and $`h`$ are arbitrary, the operator sum is $`c`$ times the identity, which is the element $`c`$ of the $`\mathcal O`$-algebra $`\mathcal R`$. $`\square`$

Claims 6 and 7 show that $`\Psi\in\mathcal R`$ has the required property. $`\blacksquare`$

## Formalization

```lean
lemma exists_higman_operator {Δ} [Group Δ] [Fintype Δ] (φ : Δ →* _) (hφ : (⇑φ).Injective) :
    ∃ Ψ, ∑ g, D.residueRep Q (φ g⁻¹) * Ψ * D.residueRep Q (φ g) = c := by
```
