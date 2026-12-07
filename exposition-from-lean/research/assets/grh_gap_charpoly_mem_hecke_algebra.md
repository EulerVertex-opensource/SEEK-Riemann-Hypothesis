---
type: lemma
title: "Characteristic polynomial coefficients of twisted Galois representations lie in the Hecke algebra"
status: draft
source:
  kind: note
depends_on: [grh_gap_forms_of_level_le_of_eigensystem, grh_attached_gal_rep, grh_tendsto_charpoly_coeff, grh_eventually_most_frobenii, grh_dense_of_most_frobenii, grh_is_split_of_q_prime]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_cm_type_2, grh_weil_data, grh_space_is_std, grh_base_level, grh_isotypic_2, grh_isotypic_gal_rep, grh_forms_of_level, grh_ell_integral_forms, grh_hecke_poly_at, grh_hecke_eigenvalues, grh_eigenforms_at, grh_hecke_split, grh_hecke_gl, grh_attached, grh_most_frobenii, grh_most_frobenii_at, grh_frobenius_datum, grh_space_forms]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "BaseLevel.charpoly_mem_heckeAlgebra"
  module: "New.Patching.OnePrimeTie"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Patching/OnePrimeTie.lean"
  lines: "66-76"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) with a [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$, let $`\mathcal O=\mathcal O_{\overline{\mathbb Q}_\ell}`$, and let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), embedded in $`\Omega=\overline{\mathbb Q}`$, with a [Weil datum](../definitions/grh_weil_data.md). Let $`n`$ be a nonempty finite index set, $`V`$ a [standard](../definitions/grh_space_is_std.md) space on $`n`$, $`\kappa`$ a weight, $`c\in\mathbb N`$, $`D`$ a [base-level datum](../definitions/grh_base_level.md) for $`(V,\kappa,c)`$, $`J`$ a finite set and $`L\colon J\to\Sigma_f`$ a family of finite places. Let $`N`$ assign to each [isotypic space](../definitions/grh_isotypic_2.md) $`x`$ an $`\ell`$-adic Galois representation of $`\mathrm{Gal}(\Omega/E)`$ of dimension $`|n|`$ with $`N_x(g)=a(g)\,\rho_x(g)`$, where $`a\colon\mathrm{Gal}(\Omega/E)\to\mathcal O`$ is a monoid homomorphism and $`\rho_x`$ is the [chosen Galois representation](../definitions/grh_isotypic_gal_rep.md) of $`x`$.

Write $`\mathcal X(L)`$ for the isotypic spaces meeting the [forms of level](../definitions/grh_forms_of_level.md) $`L`$ nontrivially, and $`\mathbb T(L)`$ for the Hecke algebra at level $`L`$: the functions $`t\colon\mathcal X(L)\to\overline{\mathbb Q}_\ell`$ such that the operator on $`\mathrm{Forms}(L)`$ acting on $`x\cap\mathrm{Forms}(L)`$ by $`\iota_\ell^{-1}(t(x))`$ maps the $`\ell`$-adically [integral forms](../definitions/grh_ell_integral_forms.md) of $`\mathrm{Forms}(L)`$ into themselves. Then for every $`g\in\mathrm{Gal}(\Omega/E)`$ and every $`i\in\mathbb N`$, the function

```math
x\longmapsto [X^i]\det\bigl(X-N_x(g)\bigr)
```

on $`\mathcal X(L)`$ lies in $`\mathbb T(L)`$.

## Proof

**Notation.** Put $`d=|n|`$ and $`G=\mathrm{Gal}(\Omega/E)`$. The norm on $`\overline{\mathbb Q}_\ell`$ is the $`\ell`$-adic norm, so $`\mathcal O=\{z:\|z\|\le1\}`$. Write $`\mathcal A_\kappa(V)`$ for the [algebraic modular forms](../definitions/grh_space_forms.md), functions $`G_f\to\mathbb C^I`$ on which $`G_f`$ acts by right translation $`\pi`$. They form an $`\mathcal O`$-module through $`\iota_\ell^{-1}`$. Let $`K_\ell\subseteq G_f`$ be the subgroup of elements whose components at all places above $`\ell`$ are integral. By definition, a form $`f`$ is $`\ell`$-adically [integral](../definitions/grh_ell_integral_forms.md) when $`\iota_\ell(f(h)(k))\in\mathcal O`$ for all $`h\in K_\ell`$ and $`k\in I`$. These forms make up an $`\mathcal O`$-submodule. For $`x\in\mathcal X(L)`$ let $`t_{x,w}`$ be its [chosen Hecke eigenvalues](../definitions/grh_hecke_eigenvalues.md) and $`H_{x,w}`$ its [Hecke polynomial](../definitions/grh_hecke_poly_at.md), and put

```math
c_0(x)=[X^i]\det\bigl(X-\rho_x(g)\bigr).
```

**Claim 1 (scalar twist of a characteristic polynomial).** Let $`K`$ be a field, $`\alpha\in K`$ and $`M`$ an $`d\times d`$ matrix over $`K`$. Then for every $`i\in\mathbb N`$, with truncated subtraction $`d\dot-i=\max(d-i,0)`$,

```math
[X^i]\det(X-\alpha M)=\alpha^{d\dot-i}\,[X^i]\det(X-M).
```

*Proof.* Write $`\det(X-M)=\sum_{k=0}^dc_kX^k`$ with $`c_d=1`$. Suppose first that $`\alpha=0`$. The left side is $`[X^i]X^d`$. For $`i< d`$ it is $`0`$, as is the right side $`0^{d-i}c_i`$. For $`i=d`$ both sides are $`1`$. For $`i>d`$ both sides are $`0`$, since $`c_i=0`$. Now suppose $`\alpha\ne0`$. In $`K(X)`$ we have $`\det(XI-\alpha M)=\alpha^d\det((X/\alpha)I-M)=\sum_{k=0}^dc_k\alpha^{d-k}X^k`$. Comparing coefficients gives the claim for $`i\le d`$, and for $`i>d`$ both sides vanish. $`\square`$

**Claim 2 (direct-sum decomposition along isotypic parts).** The subspaces $`x\cap\mathrm{Forms}(L)`$ ($`x\in\mathcal X(L)`$) form an internal direct sum equal to $`\mathrm{Forms}(L)`$: every $`f\in\mathrm{Forms}(L)`$ can be written as $`f=\sum_{x\in F}f_x`$ for a finite set $`F\subseteq\mathcal X(L)`$ and forms $`f_x\in x\cap\mathrm{Forms}(L)`$, and any finite relation $`\sum_{x\in F}f_x=0`$ with $`f_x\in x\cap\mathrm{Forms}(L)`$ forces $`f_x=0`$ for every $`x\in F`$. Consequently, for every $`t\colon\mathcal X(L)\to\overline{\mathbb Q}_\ell`$ there is a unique linear endomorphism $`D_t`$ of $`\mathrm{Forms}(L)`$ acting on $`x\cap\mathrm{Forms}(L)`$ by the scalar $`\iota_\ell^{-1}(t(x))`$ for each $`x\in\mathcal X(L)`$, given on any decomposition $`f=\sum_{x\in F}f_x`$ by

```math
D_tf=\sum_{x\in F}\iota_\ell^{-1}(t(x))\,f_x .
```

In particular, $`t\in\mathbb T(L)`$ if and only if $`D_tf`$ is integral for every integral $`f\in\mathrm{Forms}(L)`$.

*Proof.* *Spanning.* Let $`M`$ be the complex subspace $`\sum_{x\in\mathcal X(L)}\bigl(x\cap\mathrm{Forms}(L)\bigr)`$ of the space of forms. It contains $`x\cap\mathrm{Forms}(L)`$ for every $`x\in\mathcal X(L)`$. So by [the spanning lemma](grh_gap_forms_of_level_le_of_eigensystem.md), $`\mathrm{Forms}(L)\subseteq M`$. An element of a sum of subspaces is a finite sum of elements of these subspaces; grouping terms belonging to the same $`x\in\mathcal X(L)`$ gives a finite set $`F\subseteq\mathcal X(L)`$ and $`f_x\in x\cap\mathrm{Forms}(L)`$ with $`f=\sum_{x\in F}f_x`$.

*Linear independence.* Suppose $`F\subseteq\mathcal X(L)`$ is finite and $`f_x\in x\cap\mathrm{Forms}(L)`$ ($`x\in F`$) satisfy $`\sum_{x\in F}f_x=0`$. Let $`W`$ be the set of finite places $`w`$ such that $`f_z\in\mathcal A_\kappa(V)_{w,t_{z,w}}`$ for every $`z\in F`$. Since $`f_z\in z`$, the defining property of the chosen eigenvalues of the [isotypic space](../definitions/grh_isotypic_2.md) $`z`$ shows that $`f_z\in\mathcal A_\kappa(V)_{w,t_{z,w}}`$ for all but finitely many $`w`$; because $`F`$ is finite, $`W`$ is cofinite.

Fix $`x\in F`$. For each $`y\in F\setminus\{x\}`$, we claim there exist a split place $`w_y\in W`$ ($`w_y\ne\bar w_y`$) and an index $`j_y\in\mathbb N`$ such that $`t_{x,w_y}(j_y)\ne t_{y,w_y}(j_y)`$. Indeed, if $`t_{x,w}(j)=t_{y,w}(j)`$ held for every split place $`w\in W`$ and every $`j\in\mathbb N`$, then $`\mathcal A_\kappa(V)_{w,t_{x,w}}=\mathcal A_\kappa(V)_{w,t_{y,w}}`$ for every $`w\in W`$ (at a split place $`w\in W`$ because $`t_{x,w}=t_{y,w}`$, and at a nonsplit place because both [Hecke eigenspaces](../definitions/grh_eigenforms_at.md) equal $`\mathcal A_\kappa(V)`$). Since $`W`$ is cofinite, a form $`u\in\mathcal A_\kappa(V)`$ would then lie in $`\mathcal A_\kappa(V)_{w,t_{x,w}}`$ for all but finitely many $`w`$ if and only if it lay in $`\mathcal A_\kappa(V)_{w,t_{y,w}}`$ for all but finitely many $`w`$, forcing $`x=y`$ by the definition of an [isotypic space](../definitions/grh_isotypic_2.md), contrary to $`y\ne x`$.

For each $`y\in F\setminus\{x\}`$, set $`S_y=T_{w_y,j_y}-t_{y,w_y}(j_y)\,\mathrm{Id}`$ on $`\mathcal A_\kappa(V)`$. Because $`w_y\in W`$ is split, every $`f_z`$ ($`z\in F`$) lies in $`\mathcal A_\kappa(V)_{w_y,t_{z,w_y}}`$, so $`T_{w_y,j_y}f_z=t_{z,w_y}(j_y)f_z`$ and hence

```math
S_yf_z=\bigl(t_{z,w_y}(j_y)-t_{y,w_y}(j_y)\bigr)\,f_z.
```

Let $`P`$ be the composition of the linear operators $`S_y`$ over $`y\in F\setminus\{x\}`$ in any chosen order (taking $`P=\mathrm{Id}`$ if $`F=\{x\}`$). Applying $`P`$ to $`\sum_{z\in F}f_z=0`$ yields

```math
0=P\Bigl(\sum_{z\in F}f_z\Bigr)=\sum_{z\in F}\Bigl(\prod_{y\in F\setminus\{x\}}\bigl(t_{z,w_y}(j_y)-t_{y,w_y}(j_y)\bigr)\Bigr)f_z.
```

For every $`z\in F\setminus\{x\}`$, the factor $`y=z`$ in the product vanishes, so only the $`z=x`$ term remains:

```math
\Bigl(\prod_{y\in F\setminus\{x\}}\bigl(t_{x,w_y}(j_y)-t_{y,w_y}(j_y)\bigr)\Bigr)f_x=0.
```

Each factor $`t_{x,w_y}(j_y)-t_{y,w_y}(j_y)`$ is nonzero by choice of $`(w_y,j_y)`$, so the scalar product is nonzero, and therefore $`f_x=0`$. Since $`x\in F`$ was arbitrary, the subspaces $`x\cap\mathrm{Forms}(L)`$ ($`x\in\mathcal X(L)`$) are linearly independent.

*Existence and uniqueness of $`D_t`$.* By spanning and linear independence, $`\mathrm{Forms}(L)=\bigoplus_{x\in\mathcal X(L)}\bigl(x\cap\mathrm{Forms}(L)\bigr)`$. Therefore, for every $`t\colon\mathcal X(L)\to\overline{\mathbb Q}_\ell`$, setting $`D_t\bigl(\sum_{x\in F}f_x\bigr)=\sum_{x\in F}\iota_\ell^{-1}(t(x))\,f_x`$ gives a well-defined linear endomorphism of $`\mathrm{Forms}(L)`$ acting on each $`x\cap\mathrm{Forms}(L)`$ by $`\iota_\ell^{-1}(t(x))`$, and it is the unique such endomorphism because the subspaces $`x\cap\mathrm{Forms}(L)`$ span $`\mathrm{Forms}(L)`$. The characterization of $`t\in\mathbb T(L)`$ then follows immediately from the definition in the statement. $`\square`$

**Claim 3 (constant multiples).** If $`s\in\mathbb T(L)`$ and $`\alpha\in\mathcal O`$, then the function $`\alpha s\colon x\mapsto\alpha\,s(x)`$ lies in $`\mathbb T(L)`$.

*Proof.* Let $`f\in\mathrm{Forms}(L)`$ be integral, decomposed as in Claim 2. Since $`\iota_\ell^{-1}`$ is a ring isomorphism, Claim 2 applied to $`\alpha s`$ and to $`s`$ gives $`D_{\alpha s}f=\sum_x\iota_\ell^{-1}(\alpha)\iota_\ell^{-1}(s(x))f_x=\iota_\ell^{-1}(\alpha)\,D_sf`$. This is the $`\mathcal O`$-module product $`\alpha\cdot D_sf`$. Since $`D_sf`$ is integral and the integral forms form an $`\mathcal O`$-submodule, $`D_{\alpha s}f`$ is integral. $`\square`$

**Claim 4 (Hecke operators at places prime to $`\ell`$ preserve integrality).** Let $`w`$ be a finite place with $`w\ne\bar w`$ and $`\ell\notin w`$, and let $`j\in\mathbb N`$. Then the [Hecke operator](../definitions/grh_hecke_split.md) $`T_{w,j}`$ on $`\mathcal A_\kappa(V)`$ maps integral forms to integral forms.

*Proof.* By definition, $`T_{w,j}=\sum^{\mathrm{fin}}_{q}\mathbf 1_{D_{w,j}}(\tilde q)\,\pi(\iota_w(\tilde q))`$, where $`q`$ runs over $`\mathrm{GL}_n(E_w)/K_w`$. If the support is infinite, $`T_{w,j}=0`$ and the claim is trivial. Otherwise $`T_{w,j}`$ is a finite sum of operators $`\pi(h)`$ with $`h=\iota_w(\tilde q)\in G_f`$. Since the integral forms are closed under addition, it suffices to show that each such $`\pi(h)`$ preserves integrality.

The element $`h=\tilde q^{(w)}\bigl((\tilde q^{-1})^{(w)}\bigr)^*`$ has identity component at every finite place $`v\notin\{w,\bar w\}`$. Indeed, $`\tilde q^{(w)}`$ and $`(\tilde q^{-1})^{(w)}`$ have identity components away from $`w`$. The conjugate transpose of an adelic matrix takes its component at $`v`$ from the component at $`\bar v`$. So $`\bigl((\tilde q^{-1})^{(w)}\bigr)^*`$ has identity components away from $`\bar w`$.

The places above $`\ell`$ are different from $`w`$, because $`\ell\notin w`$. They are also different from $`\bar w`$: complex conjugation fixes $`\ell`$, so $`\ell\in\bar w`$ would give $`\ell\in w`$. Hence, for $`h'\in K_\ell`$, the product $`h'h`$ has the same components as $`h'`$ at the places above $`\ell`$, and so $`h'h\in K_\ell`$. For an integral $`f`$ we get $`(\pi(h)f)(h')(k)=f(h'h)(k)`$, whose image under $`\iota_\ell`$ lies in $`\mathcal O`$. $`\square`$

**Claim 5 (the filter $`\mathcal F_{E,g}`$ is nontrivial).** Every member of the [filter of most Frobenii tending](../definitions/grh_most_frobenii_at.md) to $`g`$, $`\mathcal F_{E,g}=\mathcal F_E\wedge\pi^*\mathcal N(g)`$ with $`\pi(y)=s_y`$, is nonempty.

*Proof.* Every member of an infimum of filters contains a set $`X\cap\pi^{-1}(U)`$ with $`X`$ in the [filter of most Frobenii](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$ and $`U`$ a neighbourhood of $`g`$. It is enough to show that this set is nonempty. Let $`p(s)`$ be the predicate on $`G`$ "there is $`y\in X`$ with $`s_y=s`$". By the definition of $`\mathcal F_E\ni X`$, every nonempty open $`V\subseteq G`$ contains a nonempty open $`O`$ with the following property. Outside a finite set $`S`$ of finite places, every [Frobenius datum](../definitions/grh_frobenius_datum.md) $`(w,A,s)`$ with $`s\in O`$ lies in $`X`$, and hence $`p(s)`$ holds. That is exactly the hypothesis of [density from most Frobenii](grh_dense_of_most_frobenii.md). So $`\{s:p(s)\}`$ is dense in $`G`$ and meets the interior of $`U`$, which is a nonempty open set containing $`g`$. A point $`s`$ of this intersection comes from some $`y\in X`$ with $`s_y=s\in U`$, so $`y\in X\cap\pi^{-1}(U)`$. $`\square`$

**Step 6 ($`c_0\in\mathbb T(L)`$).** Let $`f\in\mathrm{Forms}(L)`$ be integral, and decompose it as $`f=\sum_{x\in F}f_x`$ as in Claim 2. Fix $`h\in K_\ell`$ and $`k\in I`$, and put $`b_x=\iota_\ell(f_x(h)(k))\in\overline{\mathbb Q}_\ell`$. By Claim 2 and since $`\iota_\ell`$ is a ring isomorphism, for every $`t`$

```math
\iota_\ell\bigl((D_tf)(h)(k)\bigr)=\sum_{x\in F}t(x)\,b_x. \qquad\text{(1)}
```

We show that $`\sum_{x\in F}c_0(x)b_x\in\mathcal O`$. For a Frobenius datum $`y=(w_y,A_y,s_y)`$ put

```math
z_y=\sum_{x\in F}\iota_\ell\bigl([X^i]H_{x,w_y}\bigr)\,b_x .
```

(a) *Convergence.* Let $`x\in F`$. Since $`x\in\mathcal X(L)`$, the space $`x\cap\mathrm{Forms}(L)`$ contains a nonzero form. The space $`V`$ is standard, $`n`$ is nonempty and $`E`$ carries a Weil datum. So by [the attached Galois representation](grh_attached_gal_rep.md), $`\rho_x`$ is [attached](../definitions/grh_attached.md) to $`(H_{x,w})_w`$ via the identity of $`G`$. By [convergence of attached coefficients](grh_tendsto_charpoly_coeff.md) (with $`H=G`$, $`j=\mathrm{id}`$, evaluated at $`g`$), $`y\mapsto\iota_\ell([X^i]H_{x,w_y})`$ tends to $`c_0(x)`$ along $`\mathcal F_{E,g}`$. Addition and multiplication are continuous on $`\overline{\mathbb Q}_\ell`$ and $`F`$ is finite, so $`z_y\to\sum_{x\in F}c_0(x)b_x`$ along $`\mathcal F_{E,g}`$.

(b) *Eventual integrality.* Let $`P`$ be the set of finite places $`w`$ such that $`\ell\notin w`$ and $`f_x`$ lies in the [Hecke eigenspace](../definitions/grh_eigenforms_at.md) $`\mathcal A_\kappa(V)_{w,t_{x,w}}`$ for every $`x\in F`$. Only finitely many places contain $`\ell`$, the prime factors of $`\ell\mathcal O_E`$. For each $`x\in F`$ we have $`f_x\in x`$. So by the defining property of the chosen eigenvalues of the [isotypic space](../definitions/grh_isotypic_2.md) $`x`$, $`f_x\in\mathcal A_\kappa(V)_{w,t_{x,w}}`$ for all but finitely many $`w`$. Since $`F`$ is finite, $`P`$ is cofinite. By [cofinite conditions along the Frobenius filter](grh_eventually_most_frobenii.md), $`w_y\in P`$ for $`\mathcal F_E`$-almost all $`y`$. Since $`\mathcal F_{E,g}\le\mathcal F_E`$, the same holds for $`\mathcal F_{E,g}`$-almost all $`y`$.

Take such a $`y`$ and put $`w=w_y`$. Then $`q_w`$ is prime and $`E`$ contains a primitive $`5040`$-th root of unity (part of the [Weil datum](../definitions/grh_weil_data.md)). So by [prime norm implies split](grh_is_split_of_q_prime.md), $`w\ne\bar w`$. The eigenspace condition at a split place then gives $`T_{w,j}f_x=t_{x,w}(j)f_x`$ for all $`j`$ and all $`x\in F`$.

- If $`i>d`$, then $`[X^i]H_{x,w}=0`$ and $`z_y=0\in\mathcal O`$.
- If $`i\le d`$, put $`j=d-i`$. By the definition of $`H_{x,w}`$, $`[X^i]H_{x,w}=m\,t_{x,w}(j)`$ with $`m=(-1)^jq_w^{\binom j2}\in\mathbb Z`$, the same for every $`x`$. Hence

  $`\displaystyle z_y=m\sum_{x\in F}\iota_\ell\bigl(t_{x,w}(j)f_x(h)(k)\bigr)=m\,\iota_\ell\Bigl(\Bigl(\sum_{x\in F}T_{w,j}f_x\Bigr)(h)(k)\Bigr)=m\,\iota_\ell\bigl((T_{w,j}f)(h)(k)\bigr),`$

  using the linearity of $`T_{w,j}`$. By Claim 4 ($`w`$ split, $`\ell\notin w`$), $`T_{w,j}f`$ is integral. So $`\iota_\ell((T_{w,j}f)(h)(k))\in\mathcal O`$, and $`z_y\in\mathcal O`$ because $`m\in\mathbb Z\subseteq\mathcal O`$.

(c) *Passage to the limit.* The set $`\mathcal O`$ is the closed unit ball of $`\overline{\mathbb Q}_\ell`$, so it is closed. By (b), $`\{y:z_y\in\mathcal O\}\in\mathcal F_{E,g}`$. By (a), $`z_y`$ converges along $`\mathcal F_{E,g}`$, and this filter is nontrivial by Claim 5. A limit along a nontrivial filter of points that eventually lie in a closed set lies in that set. Hence $`\sum_{x\in F}c_0(x)b_x\in\mathcal O`$.

By (1) with $`t=c_0`$, $`\iota_\ell((D_{c_0}f)(h)(k))\in\mathcal O`$ for every $`h\in K_\ell`$ and $`k\in I`$, so $`D_{c_0}f`$ is integral. As $`f`$ was an arbitrary integral form of $`\mathrm{Forms}(L)`$, $`c_0\in\mathbb T(L)`$.

**Step 7 (conclusion).** For $`x\in\mathcal X(L)`$ we have $`N_x(g)=a(g)\rho_x(g)`$ with $`a(g)\in\mathcal O\subseteq\overline{\mathbb Q}_\ell`$. By Claim 1 over $`K=\overline{\mathbb Q}_\ell`$,

```math
[X^i]\det\bigl(X-N_x(g)\bigr)=a(g)^{d\dot-i}\,c_0(x).
```

Since $`a(g)^{d\dot-i}\in\mathcal O`$ and $`c_0\in\mathbb T(L)`$ by Step 6, Claim 3 shows that $`x\mapsto[X^i]\det(X-N_x(g))`$ lies in $`\mathbb T(L)`$. This holds for every $`g\in G`$ and $`i\in\mathbb N`$. $`\blacksquare`$

## Formalization

```lean
lemma BaseLevel.charpoly_mem_heckeAlgebra g i :
  (N ·.1 g |>.1.charpoly.coeff i) ∈ D.heckeAlgebra L := by
```
