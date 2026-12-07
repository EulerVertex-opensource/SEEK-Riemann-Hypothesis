---
type: lemma
title: "A deformed trace at one auxiliary level bounds the denominator of a diagonal operator"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_tie, grh_gap_exists_higman_operator, grh_gap_charpoly_mem_hecke_algebra, grh_gap_forms_of_level_le_of_eigensystem, grh_gap_finite_form_translation_level_space]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_cm_type_2, grh_weil_data, grh_space_is_std, grh_base_level, grh_taylor_wiles_places, grh_frobenius_datum, grh_isotypic_2, grh_isotypic_gal_rep, grh_tame_generator, grh_has_root_string, grh_hecke_poly_at, grh_is_trace_ideal, grh_is_ribet_element, grh_ell_val, grh_forms_of_level, grh_ell_integral_forms, grh_space_2, grh_level_of_2, grh_rep_off, grh_supported_on, grh_hecke_split, grh_eigenforms_at, grh_hecke_eigenvalues, grh_ell_adic_integers]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "BaseLevel.exists_diagOp_mem_ellIntegralForms"
  module: "New.Patching.OnePrimeTie"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Patching/OnePrimeTie.lean"
  lines: "190-304"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) with a [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$, let $`\mathcal O_{\overline{\mathbb Q}_\ell}`$ be the valuation ring of $`\overline{\mathbb Q}_\ell`$, and let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), embedded in $`\Omega=\overline{\mathbb Q}`$, with a [Weil datum](../definitions/grh_weil_data.md). Let $`n`$ be a nonempty finite index set, $`V`$ a [standard](../definitions/grh_space_is_std.md) space on $`n`$, $`\kappa`$ a weight, $`J`$ a finite set, $`\nu\in\mathbb N`$, $`c\in\mathbb N`$, and $`D`$ a [base-level datum](../definitions/grh_base_level.md) for $`(V,\kappa,c)`$. Let $`\mathsf Q`$ be a set of [Taylor–Wiles auxiliary places](../definitions/grh_taylor_wiles_places.md) for $`(E,J,\ell^\nu)`$, with [Frobenius data](../definitions/grh_frobenius_datum.md) $`(w_j,A_j,s_j)`$ and norms $`q_j`$, such that each $`w_j`$ is off the level of $`D`$ at level $`\varnothing`$ (neither $`w_j`$ nor $`\overline{w_j}`$ is a place of $`D`$, $`\ell\notin w_j`$, and when $`w_j`$ splits, every $`f\in x\cap\mathrm{Forms}(\varnothing)`$ for every $`x\in\mathcal X(\varnothing)`$ is spherical at $`w_j`$ and satisfies $`T_{w_j,r}f=t_{x,w_j}(r)f`$ for all $`r\in\mathbb N`$, where $`t_{x,w_j}`$ is the [chosen sequence of Hecke eigenvalues](../definitions/grh_hecke_eigenvalues.md) of $`x`$ at $`w_j`$). Let $`N`$ assign to each [isotypic space](../definitions/grh_isotypic_2.md) $`x`$ an $`\ell`$-adic Galois representation with $`N_x(g)=a(g)\,\rho_x(g)`$ for a homomorphism $`a\colon\mathrm{Gal}(\Omega/E)\to\mathcal O_{\overline{\mathbb Q}_\ell}`$, where $`\rho_x`$ is the [chosen Galois representation](../definitions/grh_isotypic_gal_rep.md) of $`x`$, and assume $`a(\tau_{A_j})=1`$ for the [tame generators](../definitions/grh_tame_generator.md) $`\tau_{A_j}`$.

Write $`\mathcal X(L)`$ for the systems of eigenvalues of level $`L`$ (the isotypic spaces containing a nonzero form of the [forms of level](../definitions/grh_forms_of_level.md) $`L`$), $`\mathbb T`$ for the Hecke algebra at level $`(w_j)_j`$ (functions on $`\mathcal X((w_j)_j)`$ whose diagonal operators preserve integrality), and, for a function $`s`$ on systems, $`\mathrm{diag}(s)`$ for the endomorphism of forms acting on the isotypic space of each system $`x`$ by $`\iota_\ell^{-1}(s(x))`$. Let $`b\colon\mathcal X((w_j)_j)\to\overline{\mathbb Q}_\ell`$, $`p\in\mathcal O_{\overline{\mathbb Q}_\ell}[X]`$, $`\mathcal X\subseteq\mathcal X((w_j)_j)`$, $`\pi\in\mathcal X`$, polynomials $`e_j`$ over $`\mathcal O_{\overline{\mathbb Q}_\ell}`$ and $`t\in\mathbb N`$ with $`t\ne0`$. Assume:

1. for every $`j`$ and every $`x\in\mathcal X((w_j)_j)`$ of level $`\varnothing`$ with $`p(b(x))\ne0`$ and such that every $`u\in\mathbb T`$ with $`u(x)=0`$ has $`|u(\pi)|<1`$, the [Hecke polynomial](../definitions/grh_hecke_poly_at.md) $`H_{x,w_j}`$ [has the root string](../definitions/grh_has_root_string.md) $`(q_j,\,a(s_j)^{-1},\,t)`$ with cofactor dividing $`e_j`$ (coefficients mapped to $`\mathbb C`$);
2. $`2\,|n|!\,(p(0)c^2)^{|J|+1}`$ divides $`\ell^\nu`$ in $`\mathcal O_{\overline{\mathbb Q}_\ell}`$, with $`c`$ viewed in that ring;
3. $`m\in\overline{\mathbb Q}_\ell`$ and $`\gamma`$ are such that for every $`(S,\mathcal J)`$ that is a [trace ideal](../definitions/grh_is_trace_ideal.md) for the family $`(x,g)\mapsto N_x(g)`$, the modulus $`\ell^\nu`$, the tame generators $`\tau_{A_j}`$, the Frobenius elements $`s_j`$ and the polynomials $`e_j`$, there is a scalar $`d\in\overline{\mathbb Q}_\ell`$ such that $`b`$ is a [Ribet element](../definitions/grh_is_ribet_element.md) for $`(S,\mathcal J)`$ at $`(\mathcal X,\pi,d)`$ and $`v_\ell^+(md)\le\gamma`$, where $`v_\ell^+`$ is the [truncated](../definitions/grh_ell_val.md) $`\ell`$-adic valuation.

Then there is a function $`s`$ on $`\mathcal X((w_j)_j)`$ with $`v_\ell^+(m\,s(\pi))\le\gamma`$ such that for every form $`l`$ of level $`\varnothing`$ and every $`d\in\mathbb N`$ with $`d\,l`$ in the module $`\mathrm{Forms}(V,\kappa)`$ of $`\ell`$-adically [integral forms](../definitions/grh_ell_integral_forms.md), and every form $`y`$ of level $`\varnothing`$ such that $`\mathrm{diag}(s')y=0`$ for every $`s'`$ vanishing on $`\mathcal X`$ and $`\mathrm{diag}(s')l=\mathrm{diag}(s')y`$ for every $`s'`$ vanishing on $`\{x:p(b(x))=0\}`$, one has

```math
d\,c\,\mathrm{diag}(s)\,y\in\mathrm{Forms}(V,\kappa).
```

## Proof

Throughout, $`\mathcal O=\mathcal O_{\overline{\mathbb Q}_\ell}`$, $`N_0=|n|\ge1`$, $`\kappa_0=2\,N_0!`$ and $`k=|J|+1`$. As in the [base-level datum](../definitions/grh_base_level.md), $`c`$ is a natural number, viewed in $`\mathcal O`$. Elements of $`\mathcal O`$ act on forms through $`\iota_\ell^{-1}`$. Write $`L_{\mathsf Q}=(w_j)_j`$, $`Y=\mathcal X(L_{\mathsf Q})`$, $`\mathrm{Forms}(L)`$ for the [forms of level](../definitions/grh_forms_of_level.md) $`L`$, and $`\mathrm{Forms}(V,\kappa)`$ for the [integral forms](../definitions/grh_ell_integral_forms.md). Let $`\mathcal R`$ be the $`\mathcal O`$-algebra of $`\mathbb C`$-linear endomorphisms of $`\mathrm{Forms}(L_{\mathsf Q})`$ that map $`\mathrm{Forms}(L_{\mathsf Q})\cap\mathrm{Forms}(V,\kappa)`$ into itself. We use $`K_0`$, $`K(L)`$, $`R`$ (right translation) and $`R^{\mathrm{off}}_D`$ as in the definitions of [forms of level](../definitions/grh_forms_of_level.md) and [translation off the base places](../definitions/grh_rep_off.md). Let $`\Delta=\prod_j\mathrm{GL}_{N_0}(k_{w_j})`$, let $`\rho\colon\Delta\to\mathcal R^\times`$ be the residue action and $`\mathrm{Loc}_j\subseteq\mathcal R`$ the local operators at $`w_j`$, both as in [the tie lemma](grh_gap_exists_tie.md). For $`g\in\mathrm{GL}_{N_0}(k_{w_j})`$ write $`\rho_j(g)`$ for $`\rho`$ of the element equal to $`g`$ at $`j`$ and $`1`$ elsewhere. Put $`\mathsf N_j=\sum_{g}\rho_j(g)`$ and $`\mathsf N_\Delta=\sum_{g\in\Delta}\rho(g)`$.

**Step 0 (standing facts).**

*Claim 0.1. $`\mathrm{Forms}(L)`$ is finite-dimensional, and $`\mathcal X(L)`$ is finite, for every finite family $`L`$.* By axiom 4 of a base-level datum there are an open $`K\le G_f`$ and a monoid homomorphism $`\chi`$ with $`R(k_S)f=\chi(k)f`$ for $`f\in Y_D`$ (the subspace of $`D`$) and $`k\in K`$. Here $`k_S`$ keeps the components at $`S\cup\overline S`$, and $`k=k_Sk_{\mathrm{off}}`$. For $`f\in\mathrm{Forms}(L)\subseteq Y_D`$ and $`k\in K\cap K(L)`$ we have $`R(k_{\mathrm{off}})f=f`$, so $`R(k)f=R(k_S)R(k_{\mathrm{off}})f=\chi(k)f`$. The group $`K\cap K(L)`$ is open, so $`\mathrm{Forms}(L)`$ lies in a level space that is finite-dimensional by [finite-dimensionality of level spaces](grh_gap_finite_form_translation_level_space.md).

Next, distinct isotypic spaces $`x_1,\dots,x_r`$ are linearly independent: a relation $`\sum f_i=0`$ with $`f_i\in x_i`$ forces all $`f_i=0`$. Suppose not, and take a relation with the fewest nonzero terms, all $`f_i\ne0`$, $`r\ge2`$. Let $`t_i`$ be systems of $`x_i`$. If $`t_1(w)=t_2(w)`$ at all but finitely many split $`w`$, the defining membership conditions of $`x_1`$ and $`x_2`$ agree, since nonsplit places impose nothing; then $`x_1=x_2`$. So $`t_1(w)\ne t_2(w)`$ at infinitely many split $`w`$. Choose such a $`w`$ at which also every $`f_i`$ lies in the [eigenspace](../definitions/grh_eigenforms_at.md) for $`t_i(w)`$; only finitely many $`w`$ are excluded. Pick $`m`$ with $`t_1(w)(m)\ne t_2(w)(m)`$ and apply the [Hecke operator](../definitions/grh_hecke_split.md) $`T_{w,m}-t_1(w)(m)`$. This gives $`\sum_{i\ge2}(t_i(w)(m)-t_1(w)(m))f_i=0`$, a relation with fewer nonzero terms in which the $`f_2`$-term is nonzero. That contradicts minimality.

Each $`x\in\mathcal X(L)`$ contains a nonzero $`f_x\in\mathrm{Forms}(L)`$. By independence these are linearly independent in the finite-dimensional space $`\mathrm{Forms}(L)`$, so $`\mathcal X(L)`$ is finite.

*Claim 0.2. Diagonal operators.* Let $`u\colon\mathcal X(L)\to\overline{\mathbb Q}_\ell`$. For $`x\in\mathcal X(L)`$ and $`f\in x\cap\mathrm{Forms}(L)`$ we have $`\mathrm{diag}(u)f=\iota_\ell^{-1}(u(x))f\in\mathrm{Forms}(L)`$. By [spanning by isotypic parts](grh_gap_forms_of_level_le_of_eigensystem.md), applied with $`M=\{f:\mathrm{diag}(u)f\in\mathrm{Forms}(L)\}`$, $`\mathrm{diag}(u)`$ maps $`\mathrm{Forms}(L)`$ into itself. The same lemma shows that an endomorphism of $`\mathrm{Forms}(L)`$ is determined by its values on the subspaces $`x\cap\mathrm{Forms}(L)`$, $`x\in\mathcal X(L)`$, by applying the lemma to the kernel of the difference. Taking $`L=L_{\mathsf Q}`$, we obtain the $`\mathcal O`$-algebra homomorphism $`h\colon\mathbb T\to\mathcal R`$ given by $`h(u)=\mathrm{diag}(u)|_{\mathrm{Forms}(L_{\mathsf Q})}`$ for $`u\in\mathbb T`$. By definition of $`\mathbb T`$, these operators preserve integrality. Since $`\mathbb T`$ consists of functions, it is commutative.

*Claim 0.3. Isotypic spaces are stable under local translations.* Let $`v`$ be a finite place, $`g\in G_{f,\{v\}}`$ ([supported at](../definitions/grh_supported_on.md) $`v,\bar v`$), and $`f\in x`$ with system $`t`$. For split $`w\notin\{v,\bar v\}`$, $`R(g)`$ commutes with $`R(k)`$ for $`k\in K_0`$ supported at $`w,\bar w`$. It also commutes with $`T_{w,m}`$, which is a combination of translations by elements supported at $`w,\bar w`$. Elements of $`G_f`$ with disjoint supports commute. Hence $`R(g)f`$ lies in the eigenspace for $`t(w)`$ wherever $`f`$ does, except possibly at $`w\in\{v,\bar v\}`$, so $`R(g)f\in x`$. Since $`x`$ is a complex subspace, the whole $`\mathcal O`$-algebra generated by such $`R(g)`$ maps $`x`$ into $`x`$.

*Claim 0.4. Commutations.* (a) Every $`F\in\mathrm{Loc}_j`$ commutes with every $`h(u)`$, $`u\in\mathbb T`$. Let $`b`$ be as in the definition of $`\mathrm{Loc}_j`$. For $`y\in x\cap\mathrm{Forms}(L_{\mathsf Q})`$, $`F(y)=b(y)`$ lies in $`x`$ by Claim 0.3, and in $`\mathrm{Forms}(L_{\mathsf Q})`$. So $`h(u)F(y)=\iota_\ell^{-1}(u(x))F(y)=F(h(u)y)`$, and Claim 0.2 gives $`h(u)F=Fh(u)`$. (b) For $`i\ne j`$, $`F\in\mathrm{Loc}_i`$ and $`F'\in\mathrm{Loc}_j`$ commute. With $`b,b'`$ as in the definition, $`FF'(y)=b(b'(y))`$ and $`F'F(y)=b'(b(y))`$. The places are conjugate-apart, so $`\{w_i,\overline{w_i}\}\cap\{w_j,\overline{w_j}\}=\varnothing`$; translations with these disjoint supports commute, hence so do $`b`$ and $`b'`$.

*Claim 0.5. Residue action.* (a) $`K(\varnothing)=K_0\supseteq K(L_{\mathsf Q})`$, so $`\mathrm{Forms}(\varnothing)\subseteq\mathrm{Forms}(L_{\mathsf Q})`$. Every $`y\in\mathrm{Forms}(\varnothing)`$ is fixed by $`R^{\mathrm{off}}_D(k)`$ for all $`k\in K_0`$, hence $`\rho(g)y=y`$ for $`g\in\Delta`$. (b) $`\rho_j(g)\in\mathrm{Loc}_j`$. The place $`w_j`$ is split ($`\overline{w_j}\ne w_j`$), so the component of $`K_0`$ at $`w_j,\overline{w_j}`$ is $`\mathrm{GL}_{N_0}(\mathcal O_{w_j})`$, which maps onto $`\mathrm{GL}_{N_0}(k_{w_j})`$. So some $`k\in K_0`$ supported at $`w_j,\overline{w_j}`$ reduces to $`g`$ at $`w_j`$ and to $`1`$ at every $`w_i`$, $`i\ne j`$. Since $`w_j,\overline{w_j}\notin S`$ (off level), $`k_{\mathrm{off}}=k`$, and $`\rho_j(g)=R(k)|_{\mathrm{Forms}(L_{\mathsf Q})}`$ is a local translation at $`w_j`$. (c) Every $`g\in\Delta`$ is the product of its commuting components, so $`\mathsf N_\Delta=\prod_j\mathsf N_j`$. By (b) and Claim 0.4(a), $`\mathsf N_\Delta`$ commutes with $`h(\mathbb T)`$.

*Claim 0.6. Trace elements.* For $`P\in\mathcal O[X]`$ and $`h_0,g\in\mathrm{Gal}(\Omega/E)`$, the function $`\mathrm{tr}_{P,h_0,g}\colon x\mapsto\mathrm{tr}(P(N_x(h_0))N_x(g))`$ lies in $`\mathbb T`$. Since $`N_x`$ is multiplicative, $`\mathrm{tr}(P(N_x(h_0))N_x(g))=\sum_iP_i\mathrm{tr}N_x(h_0^ig)=-\sum_iP_i[X^{N_0-1}]\det(X-N_x(h_0^ig))`$. Each summand lies in $`\mathbb T`$ by [the characteristic polynomial lemma](grh_gap_charpoly_mem_hecke_algebra.md), and $`\mathbb T`$ is an $`\mathcal O`$-algebra.

**Step 1 (the element $`A`$).** Let $`\mathcal X'\subseteq Y`$ be the set of $`x`$ for which some $`u\in\mathbb T`$ has $`u(x)=0`$ and $`|u(\pi)|\ge1`$. For each $`x\in\mathcal X'`$ choose such a $`u_x`$. Then $`\mathcal X'`$ is finite by Claim 0.1. Put $`A=\prod_{x\in\mathcal X'}u_x\in\mathbb T`$. Then $`A(x)=0`$ for $`x\in\mathcal X'`$ and $`|A(\pi)|=\prod|u_x(\pi)|\ge1`$.

**Step 2 (trace ideal and Ribet).** Let $`\psi\colon\mathbb T[X_j:j\in J]\to\bigl(Y\to\overline{\mathbb Q}_\ell[X_j:j\in J]\bigr)`$ send $`G=\sum_eG_eX^e`$ to $`x\mapsto\sum_eG_e(x)X^e`$. It is an injective $`\mathcal O`$-algebra homomorphism: if $`\psi(G)=\psi(G')`$ then $`G_e(x)=G'_e(x)`$ for all $`x`$ and $`e`$, so $`G_e=G'_e`$. Let $`S=\psi(\mathbb T[X])`$. Let $`\mathsf I\subseteq\mathbb T[X]`$ be the ideal generated by $`\ell^\nu C(\mathrm{tr}_{1,1,g})`$ and by $`C(\mathrm{tr}_{X-1,\tau_{A_j},g})-X_jC(\mathrm{tr}_{(X-1)e_j,s_j,g})`$ for $`g\in\mathrm{Gal}(\Omega/E)`$ and $`j\in J`$. Then $`\mathcal J=\psi(\mathsf I)`$ is an $`S`$-submodule, because $`\psi(G)\psi(G')=\psi(GG')`$.

$`(S,\mathcal J)`$ is a [trace ideal](../definitions/grh_is_trace_ideal.md) for $`u(x,g)=N_x(g)`$, the modulus $`\ell^\nu`$, $`\tau=(\tau_{A_j})`$, $`\varphi=(s_j)`$, the identity index map and $`\varepsilon=(e_j)`$:
- $`x\mapsto X_j`$ is $`\psi(X_j)`$;
- $`x\mapsto C([X^r]\det(X-N_x(g)))`$ is $`\psi`$ of a constant lying in $`\mathbb T`$ (the characteristic polynomial lemma);
- $`x\mapsto C(\ell^\nu\mathrm{tr}N_x(g))=\psi(\ell^\nu C(\mathrm{tr}_{1,1,g}))`$;
- $`x\mapsto C(\mathrm{tr}((N_x(\tau_{A_j})-1)N_x(g)))-X_jC(\mathrm{tr}(((X-1)e_j)(N_x(s_j))N_x(g)))`$ is $`\psi`$ of the second kind of generator.

Hypothesis 3 gives a scalar $`\delta`$ such that $`b`$ is a [Ribet element](../definitions/grh_is_ribet_element.md) for $`(S,\mathcal J)`$ at $`(\mathcal X,\pi,\delta)`$ and $`v_\ell^+(m\delta)\le\gamma`$. Unwinding the definition:
- $`(x\mapsto C(b(x)))=\psi(\beta)`$ for some $`\beta`$. Comparing constant coefficients gives $`b=\beta_0\in\mathbb T`$.
- There is $`f\in\mathbb T[X]`$ with $`\psi(f)\psi(C(b))\in\psi(\mathsf I)`$. By injectivity of $`\psi`$, $`C(b)f\in\mathsf I`$.
- For $`x\in\mathcal X`$: $`b(x)=0`$, and $`f_e(x)=0`$ for every $`e< o`$, where $`o=\sum_j\mathbf u_j`$ and $`\mathbf u_j\in\mathbb N^{(J)}`$ has value $`1`$ at $`j`$ and $`0`$ elsewhere.
- $`f_o(\pi)=\delta`$.

**Step 3 (choice of $`s`$).** Put $`T=A\,p(b)\in\mathbb T`$, $`P=c^2T`$ and $`s=A^kf_o\in\mathbb T`$. Then $`s(\pi)=A(\pi)^k\delta`$ with $`|A(\pi)^k|\ge1`$. The function $`v_\ell^+`$ is antitone in $`|\cdot|`$ by [its definition](../definitions/grh_ell_val.md), so $`v_\ell^+(ms(\pi))\le v_\ell^+(m\delta)\le\gamma`$.

Now fix $`l,d,y`$ as in the statement. By hypothesis 2 there is $`w\in\mathcal O`$ with $`\ell^\nu=\kappa_0(p(0)c^2)^kw`$. By [the Higman lemma](grh_gap_exists_higman_operator.md), with $`\Delta`$ itself, $`\varphi=\mathrm{id}`$ and the stated off-level hypothesis (including the chosen Hecke eigenvalues at each split $`w_j`$), there is $`\Psi\in\mathcal R`$ with $`\sum_g\rho(g^{-1})\Psi\rho(g)=c`$. Since $`p(b)\equiv p(0)\pmod b`$ in $`\mathbb T`$, we get $`P^k=c^{2k}A^kp(b)^k\equiv(p(0)c^2)^kA^k\pmod b`$. So there is $`v\in\mathbb T`$ with

```math
P^k-(p(0)c^2)^kA^k=vb .
```

Two facts about $`y`$ are used repeatedly. Every $`u\in\mathbb T`$ vanishing on $`\mathcal X`$ has $`h(u)y=0`$. Every $`u`$ vanishing on $`\{x:p(b(x))=0\}`$ has $`h(u)l=h(u)y`$; in particular this holds for every $`u`$ divisible by $`T`$ in $`\mathbb T`$. Both hold by the hypotheses on $`y`$ and Claim 0.5(a).

**Step 4 (the module $`B`$).** Let $`\Lambda=\{r\in\mathcal R:r(l)=\ell^\nu r'(l)\text{ for some }r'\in\mathcal R\}`$, a left ideal of $`\mathcal R`$. Put $`B=\mathcal R/\Lambda`$, let $`\sigma\colon\mathcal R\to\mathrm{End}_{\mathcal O}(B)`$ be left multiplication (an $`\mathcal O`$-algebra homomorphism), and let $`z=[\Psi]\in B`$. Then $`\sigma(\ell^\nu)=0`$, since $`\ell^\nu r\in\Lambda`$.

(K) *If $`T\mid u`$ in $`\mathbb T`$, then $`\sigma(h(u))\sigma(\mathsf N_\Delta)z=0`$ if and only if there is $`U\in\mathcal R`$ with $`\ell^\nu U(l)=c\,h(u)y`$.* Indeed $`\sigma(h(u))\sigma(\mathsf N_\Delta)z=[h(u)\mathsf N_\Delta\Psi]`$, which is zero exactly when $`h(u)\mathsf N_\Delta\Psi(l)=\ell^\nu U(l)`$ for some $`U`$. By Claim 0.5(a), reindexing $`g\mapsto g^{-1}`$ gives $`\mathsf N_\Delta\Psi(l)=\sum_g\rho(g^{-1})\Psi\rho(g)l=cl`$. So $`h(u)\mathsf N_\Delta\Psi(l)=c\,h(u)l=c\,h(u)y`$.

**Step 5 (ties and the products $`\Theta`$).** Apply [the tie lemma](grh_gap_exists_tie.md) for each $`j`$ with $`e=e_j`$, $`t`$, the element $`T`$, the ring $`\mathrm{End}_{\mathcal O}(B)`$ and the map $`\sigma`$. The off-level hypothesis supplies the chosen Hecke eigenvalues on each $`x\cap\mathrm{Forms}(\varnothing)`$ at split $`w_j`$. Its root-string hypothesis holds: if $`x\in\mathcal X(\varnothing)`$ and $`T(x)\ne0`$, then $`p(b(x))\ne0`$ and $`A(x)\ne0`$. So $`x\notin\mathcal X'`$, that is, every $`u\in\mathbb T`$ with $`u(x)=0`$ has $`|u(\pi)|<1`$, and hypothesis 1 gives the root string. We obtain $`F_j\in\mathrm{Loc}_j`$ with:
- (T1) for each $`g\in\mathrm{GL}_{N_0}(k_{w_j})`$ some $`Z\in\mathcal R`$ satisfies $`\sigma(cF_j(\rho_j(g)-1))=\sigma(\mathsf N_jZ)`$ and $`h(T)\mathsf N_\Delta Z=0`$;
- (T2) for each $`g`$, with $`r_j(g)=\mathrm{tr}_{X-1,\tau_{A_j},g}`$ and $`r'_j(g)=\mathrm{tr}_{(X-1)e_j,s_j,g}`$, we have $`\sigma(\mathsf N_j)\sigma(h(r_j(g)))=0`$ and $`\kappa_0\sigma(F_j)\sigma(h(r_j(g)))=\kappa_0\sigma(\mathsf N_j)\sigma(h(r'_j(g)))`$.

For $`d\in\mathbb N^{(J)}`$ let $`S_j(d)=F_j`$, $`\mathsf N_j`$ or $`0`$ according as $`d_j=0`$, $`d_j=1`$ or $`d_j\ge2`$. Put $`\Theta(d)=\prod_j\sigma(S_j(d))`$; by Claim 0.4(b) the order of the factors does not matter. Then:
- (cm) $`\Theta(d)`$ commutes with every $`\sigma(h(u))`$, by Claim 0.4(a) and Claim 0.5(b).
- (top) $`\Theta(o)=\prod_j\sigma(\mathsf N_j)=\sigma(\mathsf N_\Delta)`$, by Claim 0.5(c).
- (zero) $`\Theta(d)=0`$ unless $`d\le o`$.
- (step) If $`\sigma(F_j)t=\sigma(\mathsf N_j)r`$ and $`\sigma(\mathsf N_j)t=0`$, then $`\Theta(d)t=\Theta(d+\mathbf u_j)r`$. To see this, let $`\Theta'`$ be the product of the factors at $`i\ne j`$. If $`d_j=0`$, then $`\Theta(d)t=\Theta'\sigma(F_j)t=\Theta'\sigma(\mathsf N_j)r=\Theta(d+\mathbf u_j)r`$. If $`d_j=1`$, then $`\Theta(d)t=\Theta'\sigma(\mathsf N_j)t=0=\Theta(d+\mathbf u_j)r`$. If $`d_j\ge2`$, both sides vanish.

**Step 6 (lifts do not move).** (F2) *For all $`n'\in\mathbb N`$, $`d\in\mathbb N^{(J)}`$ and $`z'\in B`$ with $`k\le\deg d+n'`$ and $`\Theta(o)\sigma(h(T))z'=0`$, we have $`\sigma(h(P^{n'}))\Theta(d)z'=0`$.*

We argue by induction on $`n'`$. For $`n'=0`$: $`\deg d\ge k>|J|=\deg o`$, so $`d\not\le o`$ and $`\Theta(d)=0`$.

For the inductive step, let $`W=\sigma(h(P^{n'}))\Theta(d)c`$. First, $`W\sigma(\rho(g))=W`$ for all $`g\in\Delta`$. Since $`\Delta`$ is generated by the elements $`g`$ at $`j`$, $`1`$ elsewhere, it suffices to show $`W(\sigma(\rho_j(g))-1)=0`$. Take $`Z`$ from (T1) and put $`t=\sigma(c(\rho_j(g)-1))`$ and $`r=\sigma(Z)`$. Then $`\sigma(F_j)t=\sigma(\mathsf N_j)r`$, and $`\sigma(\mathsf N_j)t=c\,\sigma(\mathsf N_j\rho_j(g)-\mathsf N_j)=0`$. By (step), $`W(\sigma(\rho_j(g))-1)=\sigma(h(P^{n'}))\Theta(d+\mathbf u_j)\sigma(Z)`$. For any $`z''\in B`$, the vector $`\sigma(Z)z''`$ satisfies $`\Theta(o)\sigma(h(T))\sigma(Z)z''=\sigma(h(T)\mathsf N_\Delta Z)z''=0`$, by (top), Claim 0.5(c) and (T1). Also $`\deg(d+\mathbf u_j)+n'\ge k`$. So the induction hypothesis kills $`\sigma(h(P^{n'}))\Theta(d+\mathbf u_j)\sigma(Z)z''`$.

Next, $`Wc=W\sigma(\sum_g\rho(g^{-1})\Psi\rho(g))=\sum_gW\sigma(\Psi)\sigma(\rho(g))=W\sigma(\Psi)\Theta(o)`$. Applying this to $`\sigma(h(T))z'`$ and using (cm) and $`P=c^2T`$:

```math
\sigma(h(P^{n'+1}))\Theta(d)z'=Wc\,\sigma(h(T))z'=W\sigma(\Psi)\Theta(o)\sigma(h(T))z'=0 .
```

**Step 7 (the family kills the ideal).** Define the additive map $`L\colon\mathbb T[X]\to\mathrm{End}_{\mathcal O}(B)`$ by $`L(G)=\sum_{d\le o}\Theta(d)\sigma(h(G_d))`$. By (zero), $`L(uX^e)=\Theta(e)\sigma(h(u))`$ for every monomial. We claim $`\kappa_0L(G)=0`$ for every $`G\in\mathsf I`$. Every element of $`\mathsf I`$ is a finite sum of terms $`uX^e\cdot G_0`$ with $`G_0`$ a generator, so it suffices to treat these terms.
- For $`G_0=\ell^\nu C(\mathrm{tr}_{1,1,g})`$: $`L(uX^eG_0)=\ell^\nu\Theta(e)\sigma(h(u\mathrm{tr}_{1,1,g}))=0`$, since $`\sigma(\ell^\nu)=0`$.
- For $`G_0=C(r_j(g))-X_jC(r'_j(g))`$: $`\kappa_0L(uX^eG_0)=\bigl(\Theta(e)\kappa_0\sigma(h(r_j(g)))-\Theta(e+\mathbf u_j)\kappa_0\sigma(h(r'_j(g)))\bigr)\sigma(h(u))`$. Apply (step) with $`t=\kappa_0\sigma(h(r_j(g)))`$ and $`r=\kappa_0\sigma(h(r'_j(g)))`$; its two hypotheses are (T2). So $`\Theta(e)t=\Theta(e+\mathbf u_j)r`$, and the term vanishes.

**Step 8 (conclusion).** Apply Step 7 to $`C(v)C(b)f\in\mathsf I`$, multiply by $`w`$ and evaluate at $`z`$. Since $`vb=P^k-(p(0)c^2)^kA^k`$ and $`w\kappa_0(p(0)c^2)^k=\ell^\nu`$ acts as $`0`$, this gives

```math
0=w\kappa_0\sum_{d\le o}\Theta(d)\sigma(h(P^kf_d))z .
```

For $`d< o`$, (cm) gives $`\Theta(d)\sigma(h(P^kf_d))z=\sigma(h(P^k))\Theta(d)\sigma(h(f_d))z`$. This vanishes by (F2) with $`n'=k`$ and $`z'=\sigma(h(f_d))z`$. The hypothesis of (F2) holds: $`\Theta(o)\sigma(h(T))z'=\sigma(h(Tf_d))\sigma(\mathsf N_\Delta)z`$, by (top) and (cm). This is zero by (K) with $`U=0`$, because $`Tf_d`$ vanishes on $`\mathcal X`$ ($`f_d`$ does, as $`d< o`$), so $`h(Tf_d)y=0`$.

Hence $`0=\sigma(h(P^kw\kappa_0f_o))\sigma(\mathsf N_\Delta)z`$. Since $`k\ge1`$, $`T`$ divides $`P^kw\kappa_0f_o`$, so (K) gives $`U\in\mathcal R`$ with $`\ell^\nu U(l)=c\,h(P^kw\kappa_0f_o)y`$. Write $`P^k=(p(0)c^2)^kA^k+vb`$. The function $`vbw\kappa_0f_o`$ vanishes on $`\mathcal X`$ (because $`b`$ does), so it kills $`y`$. Using $`w\kappa_0(p(0)c^2)^k=\ell^\nu`$,

```math
\ell^\nu U(l)=\ell^\nu c\,h(A^kf_o)y=\ell^\nu c\mathrm{diag}(s)y .
```

Since $`\iota_\ell^{-1}(\ell^\nu)=\ell^\nu\ne0`$ in $`\mathbb C`$, we get $`U(l)=c\mathrm{diag}(s)y`$. Finally $`dl\in\mathrm{Forms}(L_{\mathsf Q})\cap\mathrm{Forms}(V,\kappa)`$, by Claim 0.5(a) and the hypothesis, and $`U\in\mathcal R`$. Therefore

```math
d\,c\mathrm{diag}(s)y=U(dl)\in\mathrm{Forms}(V,\kappa).
```

Together with Step 3 this proves the statement. $`\blacksquare`$

## Formalization

```lean
lemma BaseLevel.exists_diagOp_mem_ellIntegralForms (b : D.Eigensystem Q.w → PadicAlgCl ℓ) (p :
  EllAdicIntegers[X]) (𝓧 : Set (D.Eigensystem Q.w)) (π : 𝓧) e {t} (ht : t ≠ 0) (he :
  ∀ j (x : D.Eigensystem Q.w), x.1 ∈ D.Eigensystem ![] → aeval (b x) p ≠ 0 → (∀ u : D.heckeAlgebra
  Q.w, u.1 x = 0 → ‖u.1 π‖ < 1) → HasRootString (x.1.heckePolyAt (Q.w j)) ((e j).map (algebraMap
  EllAdicIntegers ℂ)) (Q.w j).q (algebraMap EllAdicIntegers ℂ (a (Q.frobData j).frob))⁻¹ t) (hν :
  (2 * (card n)! : ℕ) * (p.coeff 0 * c ^ 2) ^ (card J + 1) ∣ ℓ ^ ν) {m γ} (rib : ∀ S 𝒥,
  IsTraceIdeal (S := S) (Y := D.Eigensystem Q.w) 𝒥 (N ·.1 · |>.1) (ℓ ^ ν : EllAdicIntegers)
  (Q.frobData · |>.isPlaceOver.tameGenerator) (Q.frobData · |>.frob) (·) e → ∃ d,
  IsRibetElement 𝒥 b π d ∧ ellVal (m * d) ≤ γ) : ∃ s, ellVal (m * s π.1) ≤
  γ ∧ ∀ l ∈ D.formsOfLevel ![], ∀ d : ℕ, d • l ∈ ellIntegralForms → ∀ y ∈ D.formsOfLevel ![],
  (∀ s, (∀ x ∈ 𝓧, s x = 0) → diagOp s y = 0) → (∀ s, (∀ x, aeval (b x) p = 0 → s x = 0) →
  diagOp s l = diagOp s y) → d • c • diagOp s y ∈ ellIntegralForms :=
```
