---
type: lemma
title: "Tie of tame inertia to Frobenius at one auxiliary place, modulo the level"
status: draft
source:
  kind: note
depends_on: [grh_gap_charpoly_mem_hecke_algebra, grh_gap_exists_higman_operator, grh_exists_is_unitary_form_translation, grh_is_unitary_local_form_rep, grh_gap_forms_of_level_le_of_eigensystem, grh_has_hecke_poly_at_iff_local_form_rep, grh_has_hecke_poly_at_of_mem_eigenforms_at, grh_chain_lemma, grh_exists_local_artin_eq, grh_local_artin_tame_symbol, grh_exists_sorted_of_type, grh_local_global_of_eigencharacter, grh_attached_gal_rep, grh_isotypic_is_eigenform, grh_of_mem_cyclic_span, grh_gap_finite_form_translation_level_space, grh_rep_off_eq_of_mem_trivial_on]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_cm_type_2, grh_weil_data, grh_space_is_std, grh_base_level, grh_taylor_wiles_places, grh_frobenius_datum, grh_isotypic_2, grh_isotypic_gal_rep, grh_tame_generator, grh_has_root_string, grh_hecke_poly_at, grh_forms_of_level, grh_ell_integral_forms, grh_level_of_2, grh_rep_off, grh_supported_on, grh_space_forms, grh_is_conj_apart, grh_reindex_gl, grh_compact_mean, grh_local_artin, grh_eigenforms_at, grh_hecke_split, grh_is_exponent, grh_torus_char_2, grh_is_iwahori_eigen, lib_pro_p_iwahori_gln, grh_ell_adic_integers]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "BaseLevel.exists_tie"
  module: "New.Patching.OnePrimeTie"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Patching/OnePrimeTie.lean"
  lines: "96-186"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) with a [chosen isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$, let $`\mathcal O=\mathcal O_{\overline{\mathbb Q}_\ell}`$, and let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), embedded in $`\Omega=\overline{\mathbb Q}`$, with a [Weil datum](../definitions/grh_weil_data.md). Let $`n`$ be a nonempty finite index set with $`N=|n|`$, $`V`$ a [standard](../definitions/grh_space_is_std.md) space on $`n`$, $`\kappa`$ a weight, $`J`$ a finite set, $`\nu\in\mathbb N`$, $`c\in\mathbb N`$, and $`D`$ a [base-level datum](../definitions/grh_base_level.md) for $`(V,\kappa,c)`$ with place set $`S`$. Let $`\mathsf Q`$ be a set of [Taylor–Wiles auxiliary places](../definitions/grh_taylor_wiles_places.md) for $`(E,J,\ell^\nu)`$ with [Frobenius data](../definitions/grh_frobenius_datum.md) $`(w_j,A_j,s_j)`$ and norms $`q_j`$, each $`w_j`$ off the level of $`D`$ at level $`\varnothing`$ (neither $`w_j`$ nor $`\overline{w_j}`$ in $`S`$, $`\ell\notin w_j`$, and the isotypic forms of level $`\varnothing`$ spherical at $`w_j`$ with the chosen eigenvalues when $`w_j`$ splits). Let $`\mathcal N`$ assign to each [isotypic space](../definitions/grh_isotypic_2.md) $`x`$ an $`\ell`$-adic Galois representation with $`\mathcal N_x(g)=a(g)\,\rho_x(g)`$ for a homomorphism $`a\colon\mathrm{Gal}(\Omega/E)\to\mathcal O`$, $`\rho_x`$ the [chosen Galois representation](../definitions/grh_isotypic_gal_rep.md) of $`x`$, and assume $`a(\tau_{A_j})=1`$ for the [tame generators](../definitions/grh_tame_generator.md) $`\tau_{A_j}`$.

Notation. Write $`\mathrm{Forms}(L)`$ for the [forms of level](../definitions/grh_forms_of_level.md) $`L`$, $`\mathcal X(L)`$ for the isotypic spaces meeting it nontrivially, and $`\mathcal R`$ for the $`\mathcal O`$-algebra of $`\mathbb C`$-linear endomorphisms of $`\mathrm{Forms}((w_j)_j)`$ preserving its $`\ell`$-adically [integral forms](../definitions/grh_ell_integral_forms.md). Let $`\mathbb T`$ be the Hecke algebra at level $`(w_j)_j`$ (functions $`t\colon\mathcal X((w_j)_j)\to\overline{\mathbb Q}_\ell`$ whose diagonal operator $`h(t)`$, acting on $`x\cap\mathrm{Forms}((w_j)_j)`$ by $`\iota_\ell^{-1}(t(x))`$, lies in $`\mathcal R`$); since $`\mathcal R`$ is an $`\mathcal O`$-algebra, $`\mathbb T`$ is an $`\mathcal O`$-subalgebra of $`\overline{\mathbb Q}_\ell^{\mathcal X((w_j)_j)}`$ and $`h\colon\mathbb T\to\mathcal R`$ is an $`\mathcal O`$-algebra homomorphism. For $`P=\sum_{b=0}^{d}p_b X^b\in\mathcal O[X]`$ and $`h_0,g\in\mathrm{Gal}(\Omega/E)`$ let $`\mathrm{tr}_{P,h_0,g}\in\mathbb T`$ be the function $`x\mapsto\mathrm{tr}\bigl(P(\mathcal N_x(h_0))\,\mathcal N_x(g)\bigr)`$. Indeed, by multiplicativity of $`\mathcal N_x`$ and linearity of the trace, $`\mathrm{tr}\bigl(P(\mathcal N_x(h_0))\,\mathcal N_x(g)\bigr)=\sum_{b=0}^{d}p_b\,\mathrm{tr}\bigl(\mathcal N_x(h_0^b g)\bigr)=-\sum_{b=0}^{d}p_b\,[X^{N-1}]\det\bigl(X-\mathcal N_x(h_0^b g)\bigr)`$ (as $`N=|n|\ge 1`$ and the $`X^{N-1}`$ coefficient of the characteristic polynomial of an $`N\times N`$ matrix is minus its trace); each function $`x\mapsto [X^{N-1}]\det\bigl(X-\mathcal N_x(h_0^b g)\bigr)`$ belongs to $`\mathbb T`$ by [the characteristic polynomial lemma](grh_gap_charpoly_mem_hecke_algebra.md), so $`\mathrm{tr}_{P,h_0,g}\in\mathbb T`$ by closure of $`\mathbb T`$ under negation and $`\mathcal O`$-linear combinations. Put $`\Delta_{\mathsf Q}=\prod_j\mathrm{GL}_N(k_{w_j})`$ and let $`\rho\colon\Delta_{\mathsf Q}\to\mathcal R^\times`$ be the residue action, $`\rho(g)f=R^{\mathrm{off}}_D(k)f`$ for any $`k\in K_0`$ reducing to $`g_j`$ at every $`w_j`$ ([right translation away from the base-level places](../definitions/grh_rep_off.md)). Let $`\mathrm{Loc}_j\subseteq\mathcal R`$ be the $`\mathcal O`$-subalgebra of those $`F\in\mathcal R`$ for which some element $`b`$ of the $`\mathcal O`$-algebra generated by the right translations by elements of $`G_{f,\{w_j\}}`$ (the [elements supported at](../definitions/grh_supported_on.md) $`w_j,\overline{w_j}`$) satisfies $`F(y)=b(y)`$ for all $`y\in\mathrm{Forms}((w_j)_j)`$.

Fix $`j\in J`$, $`e\in\mathcal O[X]`$, $`t\in\mathbb N`$ with $`t\ne0`$, and $`T\in\mathbb T`$ such that for every $`x\in\mathcal X((w_j)_j)`$ that lies in $`\mathcal X(\varnothing)`$ and has $`T(x)\ne0`$, the [Hecke polynomial](../definitions/grh_hecke_poly_at.md) $`H_{x,w_j}`$ [has the root string](../definitions/grh_has_root_string.md) $`(q_j,\,a(s_j)^{-1},\,t)`$ with cofactor dividing $`e`$ (coefficients mapped to $`\mathbb C`$). Let $`R`$ be a ring and $`\sigma\colon\mathcal R\to R`$ a ring homomorphism with $`\sigma(\ell^\nu)=0`$. Write $`\rho_j(g)=\rho(g\text{ at }j,\ 1\text{ elsewhere})`$ for $`g\in\mathrm{GL}_N(k_{w_j})`$ and $`N_j=\sum_{g\in\mathrm{GL}_N(k_{w_j})}\rho_j(g)`$. Then there is $`F\in\mathrm{Loc}_j`$ such that

1. for every $`g\in\mathrm{GL}_N(k_{w_j})`$ there is $`Z\in\mathcal R`$ with

   $`\displaystyle \sigma\bigl(c\,F(\rho_j(g)-1)\bigr)=\sigma(N_jZ),\qquad h(T)\Bigl(\sum_{g'\in\Delta_{\mathsf Q}}\rho(g')\Bigr)Z=0;`$

2. for every $`g\in\mathrm{Gal}(\Omega/E)`$, with $`r=\sigma\bigl(h(\mathrm{tr}_{X-1,\tau_{A_j},g})\bigr)`$,

   $`\displaystyle \sigma(N_j)\,r=0,\qquad 2\,N!\;\sigma(F)\,r=2\,N!\;\sigma(N_j)\,\sigma\bigl(h(\mathrm{tr}_{(X-1)e,\,s_j,\,g})\bigr).`$

## Proof

Ten claims (Claims 1-10) prepare the local and algebraic ingredients; Steps 1-7 then assemble them.

**Setting and notation.** Fix $`j,e,t,T,R,\sigma`$ as in the statement. Write $`w=w_j`$, $`A=A_j`$, $`s=s_j`$, $`\tau=\tau_{A}`$ and $`q=q_j`$. Let $`E_w`$ be the completion, $`\mathcal O_w`$ its valuation ring, $`\mathfrak p_w`$ its maximal ideal, $`v_w`$ its normalised multiplicative valuation, $`k_w=\mathcal O_w/\mathfrak p_w`$ (of order $`q`$), and $`z\mapsto\bar z`$ the reduction. Put $`m=\ell^\nu\ge1`$ and $`\Gamma=\mathrm{GL}_N(k_w)`$. Write $`W=\mathcal A_\kappa(V)`$ for the [space of forms](../definitions/grh_space_forms.md) with right translation $`R_{V,\kappa}`$, and abbreviate $`\mathrm{Forms}=\mathrm{Forms}((w_i)_i)`$ and $`\mathrm{Forms}_0=\mathrm{Forms}(\varnothing)`$. Recall that $`\mathrm{Forms}(L)`$ consists of the $`f\in Y`$ with $`R^{\mathrm{off}}_D(k)f=f`$ for all $`k`$ in the [congruence subgroup](../definitions/grh_level_of_2.md) $`K(L)`$, and that $`K(\varnothing)=K_0`$. Since $`K((w_i))\le K_0`$, we have $`\mathrm{Forms}_0\subseteq\mathrm{Forms}`$, hence $`\mathcal X(\varnothing)\subseteq\mathcal X((w_i))`$. Since $`\mathsf Q`$ is [conjugate-apart](../definitions/grh_is_conj_apart.md), $`\overline w\ne w`$ and $`w_i\notin\{w,\overline w\}`$ for $`i\ne j`$. By the off-level hypothesis, $`w,\overline w\notin S`$ (so neither lies in $`S\cup\overline S`$) and $`\ell\notin w`$ (hence also $`\ell\notin\overline w`$). All of this holds for every index $`i\in J`$. We write $`\mathbb Z/m`$ additively. Let $`v\colon\mathbb Z/m\to\mathbb Z`$ be the least-absolute-residue section. Then $`v(y)\equiv y`$, and hence $`v(y-y')\equiv v(y)-v(y')\pmod m`$.

**(C1) Local representation.** Let $`\iota_w\colon\mathrm{GL}_N(E_w)\to G_f`$ be the split-place embedding, after relabelling $`n`$ by $`\{0,\dots,N-1\}`$ through the [relabelling isomorphism](../definitions/grh_reindex_gl.md): its component at $`w`$ is the given matrix, its component at $`\overline w`$ is forced by unitarity, and all other components are identities. Let $`\pi(g)=R_{V,\kappa}(\iota_w(g))`$ be the local form representation of $`\mathrm{GL}_N(E_w)`$ on $`W`$. It is smooth, because forms have open right stabilisers. Elements of $`G_f`$ whose non-identity components sit at disjoint sets of places commute. Hence $`R_{V,\kappa}(h)`$ commutes with $`R_{V,\kappa}(h')`$ whenever $`h`$ is [supported at](../definitions/grh_supported_on.md) $`\{w\}`$ (that is, $`h\in G_{f,\{w\}}`$) and $`h'`$ has identity components at $`w`$ and $`\overline w`$. Let $`B_0`$ be a form given by [the unitarity lemma](grh_exists_is_unitary_form_translation.md): conjugate-linear in the first and linear in the second variable, with $`B_0(f,f)>0`$ for $`f\ne0`$, and $`G_f`$-invariant. By [local unitarity](grh_is_unitary_local_form_rep.md) it is $`\pi`$-invariant. Let $`\mathcal A_w`$ be the local group algebra, the $`\mathcal O`$-subalgebra of $`\mathrm{End}_{\mathbb C}(W)`$ generated by the $`R_{V,\kappa}(h)`$ with $`h\in G_{f,\{w\}}`$, where $`\mathcal O`$ acts through $`\iota_\ell^{-1}`$. Thus $`F\in\mathrm{Loc}_j`$ means: $`F\in\mathcal R`$ and $`F`$ agrees on $`\mathrm{Forms}`$ with some element of $`\mathcal A_w`$.

**(C2) Subgroups and means.** Let $`K_w=\mathrm{GL}_N(\mathcal O_w)`$. The reduction $`\mathrm{red}\colon K_w\to\Gamma`$ is surjective, since any lift of an invertible matrix over $`k_w`$ has unit determinant. Let $`I_1\le K_w`$ be the pro-$`p`$ [Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md) (reduction upper unitriangular). For $`f\colon\{0,\dots,N-1\}\to\mathbb N`$ let $`P_f=\{k\in K_w:k_{ab}\in\mathfrak p_w\text{ whenever }f(b)< f(a)\}`$. Then $`P_0=K_w`$ for $`f\equiv0`$. Write $`P`$ for $`P_f`$ with $`f(a)=\min(1,a)`$, that is, $`P=\{k\in K_w:k_{a0}\in\mathfrak p_w\text{ for }a\ge1\}`$. Then $`I_1\le P_f`$ whenever $`f`$ is non-decreasing. Let $`W^{I_1}`$ be the space of vectors fixed by $`\pi(I_1)`$. For a compact open subgroup $`H'\le\mathrm{GL}_N(E_w)`$ let $`\mathrm{av}_{H'}`$ be the [mean](../definitions/grh_compact_mean.md), the normalised average over $`H'`$. Its definition gives three properties:

- (M1) $`\mathrm{av}_{H'}`$ is linear.
- (M2) For $`h\in H'`$, $`\mathrm{av}_{H'}(\pi(h)y)=\mathrm{av}_{H'}y=\pi(h)\mathrm{av}_{H'}y`$, and $`\mathrm{av}_{H'}y=y`$ if $`y`$ is $`H'`$-fixed.
- (M3) If $`H''\le H'`$ is an open subgroup fixing $`y`$, then $`\mathrm{av}_{H'}y=[H':H'']^{-1}\sum_{h\in H'/H''}\pi(h)y`$.

For $`c\colon K_w\to\mathbb C`$ put $`E(f,c)=\{y\in W^{I_1}:\pi(k)y=c(k)y\text{ for all }k\in P_f\}`$. For $`\chi\colon\mathcal O_w\to\mathbb C`$ put $`E_\chi=E(\min(1,\cdot),\,k\mapsto\chi(k_{00}))`$.

**(C3) The operator $`U`$.** Let $`\varpi\in E_w^\times`$ have $`v_w(\varpi)=\exp(-1)`$ (a specific one is fixed in Step 1) and put $`t_0=\mathrm{diag}(\varpi,1,\dots,1)`$. Let $`U`$ be the Hecke operator of $`I_1t_0I_1`$ for $`\pi`$, with $`I_1`$ of volume one: $`Uy=\sum_h\pi(h)y`$, the sum running over chosen representatives $`h`$ of the finitely many cosets $`hI_1\subseteq I_1t_0I_1`$. On $`W^{I_1}`$ it does not depend on the representatives, and it maps $`W^{I_1}`$ into itself, because left multiplication by $`u\in I_1`$ permutes these cosets. By (C1), $`U\in\mathcal A_w`$. For $`G\in\mathcal O[X]`$, $`G(U)`$ uses the coefficients through $`\iota_\ell^{-1}`$; it lies in $`\mathcal A_w`$ and preserves $`W^{I_1}`$. This $`U`$ is the operator of [the chain lemma](grh_chain_lemma.md).

**(C4) Diagonal operators.** For $`t'\in\mathbb T`$, $`h(t')`$ acts on $`x\cap\mathrm{Forms}`$ by $`\iota_\ell^{-1}(t'(x))`$ for each $`x\in\mathcal X((w_i))`$. (Span) If two $`\mathbb C`$-linear maps $`\mathrm{Forms}\to W`$ agree on $`x\cap\mathrm{Forms}`$ for every $`x\in\mathcal X((w_i))`$, they are equal: apply [the spanning lemma](grh_gap_forms_of_level_le_of_eigensystem.md) to the subspace of $`\mathrm{Forms}`$ on which they agree. The same holds for $`\mathrm{Forms}_0`$ and $`\mathcal X(\varnothing)`$.

**(C5) Galois side.** Write $`G_E=\mathrm{Gal}(\Omega/E)`$, let $`D_A`$ and $`I_A`$ be the decomposition and inertia groups of $`A`$, write $`[g]`$ for the class of $`g\in D_A`$ in $`D_A^{\mathrm{ab}}`$, and let $`\mathrm{Art}\colon E_w^\times\to D_A^{\mathrm{ab}}`$ be the [local Artin map](../definitions/grh_local_artin.md). The element $`s^{-1}`$ stabilises $`A`$ and is a $`q`$-Frobenius at $`A`$ (Frobenius datum). The [tame generator](../definitions/grh_tame_generator.md) satisfies $`\tau\in I_A`$. Moreover $`\ell`$ is a unit of $`A`$, because $`\ell\in\mathcal O_E\setminus w`$ and $`A`$ lies over $`w`$. For an isotypic space $`x`$, $`\rho_x`$ is its [chosen Galois representation](../definitions/grh_isotypic_gal_rep.md) and $`N_x(g)=a(g)\rho_x(g)`$; since $`a(\tau)=1`$, $`N_x(\tau)=\rho_x(\tau)`$.

---

**Claim 1 (residue action at one place).** Let $`i\in J`$.

- (a) For $`k\in K_{w_i}`$ and $`y\in\mathrm{Forms}`$, $`\rho_i(\mathrm{red}k)y=\pi_{w_i}(k)y`$.
- (b) $`\rho_i(g)\in\mathrm{Loc}_i`$ for every $`g\in\mathrm{GL}_N(k_{w_i})`$.
- (c) For $`y\in\mathrm{Forms}`$: $`y\in\mathrm{Forms}_0`$ if and only if $`\rho(g)y=y`$ for all $`g\in\Delta_{\mathsf Q}`$.
- (d) $`B_0(\rho(g)y,\rho(g)y')=B_0(y,y')`$ for $`g\in\Delta_{\mathsf Q}`$ and $`y,y'\in\mathrm{Forms}`$.

*Proof.* (a) The element $`\iota_{w_i}(k)`$ lies in $`K_0`$: its components are $`k`$, the integral unitary partner of $`k`$ at $`\overline{w_i}`$, and identities. It reduces to $`\mathrm{red}k`$ at $`w_i`$ and to $`1`$ at each $`w_{i'}`$ with $`i'\ne i`$, since these places differ from $`w_i`$ and $`\overline{w_i}`$. By the definition of $`\rho`$ (any lift may be used), $`\rho_i(\mathrm{red}k)y=R^{\mathrm{off}}_D(\iota_{w_i}(k))y`$. The element $`\iota_{w_i}(k)`$ has identity components at the places of $`S`$, so [the off-level translation lemma](grh_rep_off_eq_of_mem_trivial_on.md) gives $`R^{\mathrm{off}}_D(\iota_{w_i}(k))=R_{V,\kappa}(\iota_{w_i}(k))=\pi_{w_i}(k)`$.

(b) Choose $`k\in K_{w_i}`$ with $`\mathrm{red}k=g`$ (C2). By (a), $`\rho_i(g)\in\mathcal R`$ agrees on $`\mathrm{Forms}`$ with $`R_{V,\kappa}(\iota_{w_i}(k))`$, and $`\iota_{w_i}(k)\in G_{f,\{w_i\}}`$.

(c) If $`y\in\mathrm{Forms}_0`$ and $`k\in K_0`$ lifts $`g`$, then $`\rho(g)y=R^{\mathrm{off}}_D(k)y=y`$. Conversely, suppose $`y`$ is fixed by $`\rho(\Delta_{\mathsf Q})`$ and let $`k\in K_0`$. Then $`k`$ lifts $`g=\mathrm{red}(k)`$, so $`R^{\mathrm{off}}_D(k)y=\rho(g)y=y`$. As $`y\in Y`$, $`y\in\mathrm{Forms}_0`$.

(d) On $`\mathrm{Forms}`$, $`\rho(g)`$ acts as $`R_{V,\kappa}(k_{\mathrm{off}})`$ for a lift $`k`$, and $`B_0`$ is $`G_f`$-invariant. $`\square`$

**Claim 2 (local operators).** Let $`i\in J`$.

- (a) Every $`b\in\mathcal A_{w_i}`$ maps every isotypic space $`x`$ into itself.
- (b) Every $`F\in\mathrm{Loc}_i`$ maps $`x\cap\mathrm{Forms}`$ into itself and commutes with $`h(t')`$ for $`t'\in\mathbb T`$.
- (c) $`h(t')`$ commutes with $`\rho(g)`$ for every $`g\in\Delta_{\mathsf Q}`$.

*Proof.* (a) By definition, $`f\in x`$ if and only if $`f`$ lies in the space $`\mathrm{Eig}_u`$ of [eigenforms](../definitions/grh_eigenforms_at.md) at $`u`$ with eigenvalues $`t_{x,u}`$ for all but finitely many finite places $`u`$. Let $`u\notin\{w_i,\overline{w_i}\}`$. If $`u`$ splits, $`\mathrm{Eig}_u`$ is cut out by two kinds of equations. The first are $`R_{V,\kappa}(k)f=f`$ for integral $`k`$ supported at $`u`$. The second are $`T_{u,r}f=t_{x,u}(r)f`$, where the [split Hecke operator](../definitions/grh_hecke_split.md) $`T_{u,r}`$ is a finite combination of operators $`R_{V,\kappa}(g)`$ with $`g`$ supported at $`u`$. If $`u`$ does not split, $`\mathrm{Eig}_u`$ is the whole space. By (C1), each generator of $`\mathcal A_{w_i}`$ commutes with all these operators, hence so does $`b`$, and therefore $`b(\mathrm{Eig}_u)\subseteq\mathrm{Eig}_u`$. So if $`f\in x`$, then $`bf\in\mathrm{Eig}_u`$ for all but finitely many $`u`$, i.e. $`bf\in x`$.

(b) Let $`F`$ agree on $`\mathrm{Forms}`$ with $`b\in\mathcal A_{w_i}`$, and let $`y\in x\cap\mathrm{Forms}`$. Then $`Fy\in\mathrm{Forms}`$ because $`F\in\mathcal R`$, and $`Fy=by\in x`$ by (a). If $`x\in\mathcal X((w_i))`$, then $`F(h(t')y)=\iota_\ell^{-1}(t'(x))Fy=h(t')(Fy)`$. By (Span), $`Fh(t')=h(t')F`$.

(c) Let $`g^{(i)}`$ be the element with component $`g_i`$ at $`i`$ and $`1`$ elsewhere. Then $`g=\prod_ig^{(i)}`$, so $`\rho(g)=\prod_i\rho_i(g_i)`$, and each factor lies in $`\mathrm{Loc}_i`$ by Claim 1(b). Now apply (b). $`\square`$

**Claim 3 (a polynomial in $`U`$ after a local operator).** Let $`a\in\mathrm{Loc}_j`$ satisfy $`a(y)\in W^{I_1}`$ for all $`y\in\mathrm{Forms}`$, and let $`G\in\mathcal O[X]`$. Then there is a unique $`b\in\mathrm{Loc}_j`$ with $`b(y)=G(U)(a(y))`$ for all $`y\in\mathrm{Forms}`$.

*Proof.* Uniqueness is clear. Put $`\Theta=G(U)\in\mathcal A_w`$, let $`y\in\mathrm{Forms}`$, and set $`z=a(y)\in\mathrm{Forms}\cap W^{I_1}`$.

(i) $`\Theta z\in Y`$. For $`k\in K_0`$ the element $`k_S`$ (components at $`S\cup\overline S`$ kept, identities elsewhere) has identity components at $`w`$ and $`\overline w`$. So $`\pi_S(k)=R_{V,\kappa}(k_S)`$ commutes with every generator of $`\mathcal A_w`$ (C1), hence with $`\Theta`$. Axiom 3 of a [base-level datum](../definitions/grh_base_level.md) now gives $`\Theta(Y)\subseteq Y`$.

(ii) $`\Theta z`$ is fixed by $`R^{\mathrm{off}}_D(k)`$ for every $`k\in K((w_i))`$. Let $`k'=k_{\mathrm{off}}`$. Its component at $`w`$ is $`k_w\in K_w`$ with $`\mathrm{red}k_w=1`$, so $`k_w\in I_1`$. Let $`k''`$ be $`k'`$ with its components at $`w,\overline w`$ replaced by identities. Then $`k'=k''\iota_w(k_w)`$ and $`k''\in K_0`$. Moreover $`k''`$ reduces to $`1`$ at every $`w_i`$, so $`k''\in K((w_i))`$, and $`k''_{\mathrm{off}}=k''`$. Hence

```math
R^{\mathrm{off}}_D(k)\Theta z=R_{V,\kappa}(k'')\pi(k_w)\Theta z=R_{V,\kappa}(k'')\Theta z=\Theta R^{\mathrm{off}}_D(k'')z=\Theta z,
```

using $`\Theta z\in W^{I_1}`$, then (C1), then $`z\in\mathrm{Forms}`$. With (i), $`\Theta z\in\mathrm{Forms}`$.

(iii) Integrality. Let $`h\in G_{f,\{w\}}`$ and let $`g\in G_f`$ have integral components at all places above $`\ell`$. Then $`gh`$ has the same property, since $`h`$ has identity components above $`\ell`$. Hence $`R_{V,\kappa}(h)`$ preserves the [integral forms](../definitions/grh_ell_integral_forms.md), and so does the $`\mathcal O`$-algebra $`\mathcal A_w`$, in particular $`\Theta`$. Since $`a`$ preserves the integral forms in $`\mathrm{Forms}`$, $`b:=\Theta\circ a`$ is an element of $`\mathcal R`$.

(iv) If $`a`$ agrees on $`\mathrm{Forms}`$ with $`b_a\in\mathcal A_w`$, then $`b`$ agrees with $`\Theta b_a\in\mathcal A_w`$. So $`b\in\mathrm{Loc}_j`$. $`\square`$

**Claim 4 (the operator $`U`$).**

- (a) For $`y\in W^{I_1}`$, $`Uy=q^{N-1}\mathrm{av}_{I_1}(\pi(t_0)y)`$.
- (b) For every $`\chi\colon\mathcal O_w\to\mathbb C`$ and $`G\in\mathcal O[X]`$: $`U(E_\chi)\subseteq E_\chi`$ and $`G(U)(E_\chi)\subseteq E_\chi`$.

*Proof.* (a) Let $`I'=I_1\cap t_0I_1t_0^{-1}`$. The entries of $`t_0^{-1}gt_0`$ are $`\varpi^{-1}g_{0b}`$ for $`b\ge1`$, $`\varpi g_{a0}`$ for $`a\ge1`$, and $`g_{ab}`$ otherwise. So for $`g\in I_1`$ we have $`t_0^{-1}gt_0\in I_1`$ if and only if $`g_{0b}\in\mathfrak p_w`$ for all $`b\ge1`$; that is, $`I'=\{g\in I_1:g_{0b}\in\mathfrak p_w\ (b\ge1)\}`$. Consider the map $`gI'\mapsto gt_0I_1`$ from $`I_1/I'`$ to the cosets of $`I_1`$ in $`I_1t_0I_1`$. It is well defined, since $`I't_0=t_0(t_0^{-1}I't_0)\subseteq t_0I_1`$. It is surjective, since $`ut_0u'I_1=ut_0I_1`$. It is injective, since $`gt_0I_1=g't_0I_1`$ implies $`g^{-1}g'\in I_1\cap t_0I_1t_0^{-1}`$.

The index $`[I_1:I']`$ equals $`q^{N-1}`$. Indeed, $`I_1`$ acts on row vectors in $`k_w^N`$ by $`r\mapsto r\bar g`$. The orbit of $`(1,0,\dots,0)`$ is the set of first rows of the matrices $`\bar g`$ for $`g\in I_1`$, which is $`\{1\}\times k_w^{N-1}`$: every $`g\in I_1`$ has upper unitriangular reduction so its first row lies in $`\{1\}\times k_w^{N-1}`$, and conversely, given $`(1,a_1,\dots,a_{N-1})\in\{1\}\times k_w^{N-1}`$, lifting each $`a_b`$ ($`b\ge1`$) to $`\tilde a_b\in\mathcal O_w`$ in row $`0`$ of the identity matrix while keeping all other entries fixed gives an integral upper unitriangular matrix in $`I_1`$ whose reduction has that first row. The stabiliser of $`(1,0,\dots,0)`$ is $`I'`$.

Since $`y`$ is $`I_1`$-fixed, $`\pi(t_0)y`$ is fixed by $`I'`$, because $`\pi(g)\pi(t_0)y=\pi(t_0)\pi(t_0^{-1}gt_0)y`$. By (M3),

```math
\mathrm{av}_{I_1}(\pi(t_0)y)=q^{-(N-1)}\sum_{g\in I_1/I'}\pi(gt_0)y=q^{-(N-1)}Uy.
```

(b) Two preliminary facts.

(\*) For $`g\in P`$ there is $`u\in I_1`$ with $`(ug)_{0b}=0`$ for all $`b\ne0`$. Indeed, $`P`$ is the preimage under $`\mathrm{red}`$ of the group of matrices with column $`0`$ of the form $`(\ast,0,\dots,0)^{\mathsf T}`$, so $`P`$ is a group and $`\overline{(g^{-1})_{00}}\ne0`$. Let $`u`$ be the identity matrix with row $`0`$ replaced by $`((g^{-1})_{00})^{-1}`$ times row $`0`$ of $`g^{-1}`$. Then $`u`$ is integral and upper unitriangular, so $`u\in I_1`$, and row $`0`$ of $`ug`$ is $`((g^{-1})_{00})^{-1}(1,0,\dots,0)`$.

(\*\*) Let $`m'\in P`$ with $`m'_{0b}=0`$ for $`b\ne0`$. Then $`m'':=t_0^{-1}m't_0`$ lies in $`P`$, $`m''_{00}=m'_{00}`$, and $`m't_0=t_0m''`$. Indeed, the entries of $`m''`$ are $`0`$ in row $`0`$ off the diagonal, $`\varpi m'_{a0}\in\mathfrak p_w`$ in column $`0`$ below the diagonal, and $`m'_{ab}`$ otherwise, and $`\det m''=\det m'`$.

Now let $`y\in E_\chi`$; if $`y=0`$ there is nothing to show. Let $`S'=\{g\in P:\pi(g)y=y\}`$. It is a compact open subgroup of $`P`$ (as $`\pi`$ is smooth) and contains $`I_1`$. Put $`z_0=\mathrm{av}_{S'}(\pi(t_0)y)`$.

(i) For $`k\in P`$ and $`h\in I_1`$, the element $`k^{-1}hk`$ lies in $`S'`$. It lies in $`P`$, and $`\pi(hk)y=\chi(k_{00})\pi(h)y=\chi(k_{00})y=\pi(k)y`$. Hence, by (M2), $`\pi(h)\pi(k)z_0=\pi(k)\pi(k^{-1}hk)z_0=\pi(k)z_0`$. So $`\pi(k)z_0\in W^{I_1}`$.

(ii) For $`k\in P`$ and $`g\in S'`$, $`\mathrm{av}_{I_1}(\pi(kgt_0)y)=\chi(k_{00})\mathrm{av}_{I_1}(\pi(t_0)y)`$. Take $`u\in I_1`$ as in (\*) for $`kg\in P`$ and put $`m'=ukg`$. By (M2) and (\*\*),

```math
\mathrm{av}_{I_1}(\pi(kgt_0)y)=\mathrm{av}_{I_1}(\pi(m't_0)y)=\mathrm{av}_{I_1}(\pi(t_0)\pi(m'')y)=\chi(m'_{00})\mathrm{av}_{I_1}(\pi(t_0)y).
```

Also $`\chi(m'_{00})y=\pi(m')y=\pi(u)\pi(k)\pi(g)y=\pi(u)\chi(k_{00})y=\chi(k_{00})y`$. Since $`y\ne0`$, $`\chi(m'_{00})=\chi(k_{00})`$.

(iii) Let $`k\in P`$. Take an open subgroup $`S''\le S'`$ fixing $`\pi(t_0)y`$. By (i) and (M2), then (M3) and (M1), then (ii),

```math
\pi(k)z_0=\mathrm{av}_{I_1}(\pi(k)z_0)=[S':S'']^{-1}\sum_{g\in S'/S''}\mathrm{av}_{I_1}(\pi(kgt_0)y)=\chi(k_{00})\mathrm{av}_{I_1}(\pi(t_0)y).
```

For $`k=1`$: $`\chi(1)y=\pi(1)y=y`$ gives $`\chi(1)=1`$, so $`z_0=\mathrm{av}_{I_1}(\pi(t_0)y)`$. Hence $`\pi(k)z_0=\chi(k_{00})z_0`$ for every $`k\in P`$.

By (a), $`Uy=q^{N-1}z_0`$, and $`Uy\in W^{I_1}`$ by (C3). So $`Uy\in E_\chi`$. As $`E_\chi`$ is a $`U`$-stable subspace, it is also $`G(U)`$-stable. $`\square`$

**Claim 5 (line stabiliser and transfer).** Let $`\varepsilon\in\mathcal O_w^\times`$ be such that $`\bar\varepsilon`$ generates $`k_w^\times`$; recall that $`m\mid q-1`$ (Taylor–Wiles places). Let $`H\le\Gamma`$ be the stabiliser of the line $`k_we_0`$, i.e. the group of matrices whose column $`0`$ is $`(\ast,0,\dots,0)^{\mathsf T}`$. Fix representatives $`r_\eta`$ of the left cosets $`\eta\in\Gamma/H`$. Then there are homomorphisms $`l\colon k_w^\times\to\mathbb Z/m`$, $`\beta\colon H\to\mathbb Z/m`$ and $`\mathrm{Ver}\colon\Gamma\to\mathbb Z/m`$, functions $`\lambda,d\colon\mathcal O_w\to\mathbb Z/m`$, and an element $`\gamma\in\Gamma`$, with the following properties. First, $`\mathrm{Ver}`$ is the transfer of $`\beta`$:

```math
\mathrm{Ver}(g)=\sum_{\eta\in\Gamma/H}\beta\bigl(r_{g\eta}^{-1}\,g\,r_\eta\bigr).
```

Second, for every $`k\in K_w`$:

- (a) $`\mathrm{red}k\in H`$ if and only if $`k\in P`$;
- (b) $`\beta(\mathrm{red}k)=\lambda(k_{00})`$ if $`k\in P`$;
- (c) $`\mathrm{Ver}(\mathrm{red}k)=d(\det k)`$;
- (d) if $`k\in I_1`$, then $`\mathrm{Ver}(\mathrm{red}k)=0`$ and $`\beta(\mathrm{red}k)=0`$.

Finally:

- (e) $`\lambda(\varepsilon)=1`$;
- (f) $`\mathrm{Ver}(\gamma)=d(\varepsilon)`$;
- (g) $`N!\cdot\mathrm{Ver}(\gamma)=N!`$ in $`\mathbb Z/m`$.

*Proof.* The group $`k_w^\times`$ is cyclic of order $`q-1`$, generated by $`\bar\varepsilon`$, and $`m\mid q-1`$. So $`l(\bar\varepsilon^i)=i\bmod m`$ is a well-defined homomorphism. For $`h,h'\in H`$, $`(hh')_{00}=h_{00}h'_{00}`$ (as $`h'_{a0}=0`$ for $`a\ge1`$), and $`h_{00}\ne0`$. So $`\beta(h)=l(h_{00})`$ is a homomorphism.

$`\mathrm{Ver}`$ is well defined, because $`r_{g\eta}^{-1}gr_\eta\in H`$ (as $`gr_\eta\in g\eta`$). It is a homomorphism: writing $`\eta'=g'\eta`$, we have $`r_{gg'\eta}^{-1}gg'r_\eta=(r_{g\eta'}^{-1}gr_{\eta'})(r_{\eta'}^{-1}g'r_\eta)`$, and $`\eta\mapsto g'\eta`$ is a bijection of $`\Gamma/H`$; so $`\mathrm{Ver}(gg')=\mathrm{Ver}(g)+\mathrm{Ver}(g')`$.

*$`\mathrm{Ver}`$ factors through $`\det`$.* Let $`d_0(y)=\mathrm{Ver}(\mathrm{diag}(y,1,\dots,1))`$; this is a homomorphism $`k_w^\times\to\mathbb Z/m`$. Consider a transvection $`e_{ab}(c)=1+cE_{ab}`$ with $`a\ne b`$. The map $`c\mapsto\mathrm{Ver}(e_{ab}(c))`$ is a homomorphism from $`(k_w,+)`$, which is killed by $`p=\mathrm{char}k_w`$. Since $`p\mid q`$ and $`m\mid q-1`$, $`p`$ is invertible modulo $`m`$, so $`\mathrm{Ver}(e_{ab}(c))=0`$. The group $`\mathrm{SL}_N(k_w)`$ is generated by transvections (Gaussian elimination), and $`g=g'\mathrm{diag}(\det g,1,\dots,1)`$ with $`g'\in\mathrm{SL}_N(k_w)`$. Hence $`\mathrm{Ver}(g)=d_0(\det g)`$ for all $`g\in\Gamma`$.

Put $`\lambda(z)=l(\bar z)`$ and $`d(z)=d_0(\bar z)`$ if $`\bar z\ne0`$, and $`\lambda(z)=d(z)=0`$ otherwise. Put $`\gamma=\mathrm{diag}(\bar\varepsilon,1,\dots,1)`$. Then (a) is the definition of $`P`$. (b) is the definition of $`\beta`$, since $`(\mathrm{red}k)_{00}=\overline{k_{00}}\ne0`$ for $`k\in P`$. (c) holds because $`\overline{\det k}=\det\mathrm{red}k\ne0`$. For (d), $`\mathrm{red}k`$ is upper unitriangular, so its determinant and its $`(0,0)`$ entry are $`1`$. (e) and (f) hold by construction.

(g) Let $`z=\bar\varepsilon\cdot1\in\Gamma`$ be the scalar matrix. It is central and lies in $`H`$, so $`z\eta=\eta`$ and $`r_\eta^{-1}zr_\eta=z`$ for every $`\eta`$. This gives $`\mathrm{Ver}(z)=[\Gamma:H]\,\beta(z)=[\Gamma:H]\,l(\bar\varepsilon)=[\Gamma:H]`$. On the other hand $`\mathrm{Ver}(z)=d_0(\bar\varepsilon^N)=N\,d_0(\bar\varepsilon)=N\mathrm{Ver}(\gamma)`$. The group $`\Gamma`$ acts transitively on the lines of $`k_w^N`$ with stabiliser $`H`$, so $`[\Gamma:H]=(q^N-1)/(q-1)=\sum_{i< N}q^i\equiv N\pmod m`$, as $`q\equiv1\pmod m`$. So $`N\mathrm{Ver}(\gamma)=N`$ in $`\mathbb Z/m`$. Multiplying by $`(N-1)!`$ gives (g). $`\square`$

**Claim 6 (a unit for the tame generator).** There is $`\varepsilon\in\mathcal O_w^\times`$ with $`\mathrm{Art}(\varepsilon)=[\tau]`$ such that $`\bar\varepsilon`$ generates $`k_w^\times`$.

*Proof.* The element $`\tau^{-1}\in I_A`$ stabilises $`A`$ and induces the identity, i.e. the $`q^0`$-power map, on its residue field. So [the Artin-map existence lemma](grh_exists_local_artin_eq.md), with $`g=\tau`$ and $`n=0`$, gives $`\varepsilon\in E_w^\times`$ with $`v_w(\varepsilon)=1`$ (so $`\varepsilon\in\mathcal O_w^\times`$) and $`\mathrm{Art}(\varepsilon)=[\tau]`$.

The integer $`q-1`$ is $`\equiv-1`$ modulo $`w`$, so $`v_A(q-1)=1`$. By the defining property of the tame generator, there are a uniformiser $`\pi_0\in E`$ for $`A`$ and $`y\in\Omega`$ with $`y^{q-1}=\pi_0`$ and $`\zeta=\tau(y)/y`$ a primitive $`(q-1)`$-th root of unity. Distinct $`(q-1)`$-th roots of unity in $`\Omega`$ have distinct residues at $`A`$, because $`X^{q-1}-1`$ is separable over the residue field of $`A`$ ($`q-1`$ is a unit there). Since $`\tau\in I_A`$, $`\tau(\zeta)\equiv\zeta`$; and $`\tau(\zeta)`$ is again a $`(q-1)`$-th root of unity, so $`\tau(\zeta)=\zeta`$. Hence $`\tau^r(y)=\zeta^ry`$ for every $`r\in\mathbb N`$.

Let $`r\ge1`$ be the order of $`\bar\varepsilon`$. Then $`v_w(\varepsilon^r-1)<1`$, $`v_w(\varepsilon^r)=1`$ and $`\mathrm{Art}(\varepsilon^r)=[\tau^r]`$. So [the tame symbol lemma](grh_local_artin_tame_symbol.md), with $`s=\tau^r`$, $`u=\varepsilon^r`$ and $`x=1`$, gives $`v_A(\zeta^r-1)<1`$. Hence $`\zeta^r=1`$, so $`q-1\mid r`$, and $`\bar\varepsilon`$ has order $`q-1=|k_w^\times|`$. $`\square`$

**Claim 7 (Galois action on parahoric eigenvectors).** Let $`\varepsilon\in\mathcal O_w^\times`$ with $`\mathrm{Art}(\varepsilon)=[\tau]`$, and $`\varpi\in E_w^\times`$ with $`v_w(\varpi)=\exp(-1)`$ and $`\mathrm{Art}(\varpi)=[s]`$. Let $`x`$ be an isotypic space and $`0\ne z\in x`$. Let $`f\colon\{0,\dots,N-1\}\to\mathbb N`$ and $`c\colon K_w\to\mathbb C`$ with $`z\in E(f,c)`$. Put $`d_i=c(\mathrm{diag}(1,\dots,\varepsilon,\dots,1))`$, with $`\varepsilon`$ in place $`i`$, and assume that $`d_i=d_{i'}`$ implies $`f(i)=f(i')`$. Then:

1. every $`p_0\in\overline{\mathbb Q}_\ell[X]`$ with $`p_0(\iota_\ell d_i)=0`$ for all $`i`$ satisfies $`p_0(\rho_x(\tau))=0`$;
2. $`\rho_x(s)`$ and $`\rho_x(\tau)`$ commute;
3. there are characters $`\theta_0,\dots,\theta_{N-1}\colon E_w^\times\to\mathbb C^\times`$ and an [exponent](../definitions/grh_is_exponent.md) $`l_0`$ for the [torus character](../definitions/grh_torus_char_2.md) $`\chi_\theta`$ with $`l_0(z)\ne0`$, such that for every $`b\in\mathbb N`$ the polynomial $`\prod_i\bigl(X-\iota_\ell(\theta_i(\varpi)d_i^b)\bigr)`$ kills $`\rho_x(s)\rho_x(\tau)^b`$.

*Proof.* We apply [the sorted-exponent lemma](grh_exists_sorted_of_type.md) to $`\pi`$ (on $`W`$, after relabelling; $`\mathcal O_w`$ is compact; the uniformiser is the chosen uniformiser $`\varpi_w`$ of $`E_w`$), to the vector $`z`$, the function $`\tau_0\colon(E_w^\times)^N\to\mathbb C`$ defined by $`\tau_0(t)=c(\mathrm{diag}t)`$ when $`\mathrm{diag}(t)\in K_w`$ and $`\tau_0(t)=0`$ otherwise, and the form $`B_0`$. We check its hypotheses.

- $`z\in W^{I_1}`$ and $`z\ne0`$.
- For $`t`$ with $`\mathrm{diag}(t)\in K_w`$, we have $`\mathrm{diag}(t)\in P_f`$, so $`\pi(\mathrm{diag}t)z=\tau_0(t)z`$.
- Let $`\varsigma`$ be a permutation with $`\tau_0(m_i(\varepsilon'))=\tau_0(m_{\varsigma(i)}(\varepsilon'))`$ for all $`i`$ and all units $`\varepsilon'`$. Taking $`\varepsilon'=\varepsilon`$ gives $`d_i=d_{\varsigma(i)}`$, hence $`f(\varsigma(i))=f(i)`$. So the permutation matrix $`P_\varsigma`$, whose non-zero entries sit at the positions $`(\varsigma(b),b)`$, lies in $`P_f`$, and $`\pi(P_\varsigma)z=c(P_\varsigma)z`$.
- $`B_0`$ is a $`\pi`$-invariant inner product (C1).
- $`V_z\cap W^{I_1}`$ is finite-dimensional, where $`V_z`$ is the span of $`\pi(\mathrm{GL}_N(E_w))z`$. Indeed, $`z`$ is fixed by an open subgroup of $`G_f`$, hence by a principal congruence subgroup. This subgroup contains a product $`K^w\iota_w(K')`$, where $`K^w`$ is open in the group of elements with identity components at $`w,\overline w`$ and $`K'\le K_w`$ is open. Each $`\pi(g)z`$ is fixed by $`R_{V,\kappa}(K^w)`$ (C1). So $`V_z\cap W^{I_1}`$ lies in the space of forms fixed by the open subgroup $`K^w\iota_w(I_1)`$, which is finite-dimensional by [the finiteness lemma](grh_gap_finite_form_translation_level_space.md).

The lemma gives characters $`\theta_i`$ with the following properties. There is an exponent $`l_0`$ for $`\chi_\theta`$ with $`l_0(z)\ne0`$. For units $`\varepsilon'`$, $`\theta_i(\varepsilon')=\tau_0(m_i(\varepsilon'))`$; in particular $`\theta_i(\varepsilon)=d_i`$. There is a permutation $`\varsigma`$ with $`i\mapsto|\theta_{\varsigma(i)}(\varpi_w)|`$ non-increasing, together with a nonzero [Iwahori eigenvector](../definitions/grh_is_iwahori_eigen.md) $`z'\in V_z\cap W^{I_1}`$ for $`\chi_{\theta\circ\varsigma}`$.

Next, $`z`$ is an eigenform for $`(H_{x,u})_u`$ by [the isotypic eigenform lemma](grh_isotypic_is_eigenform.md) ($`E`$ is stably unramified, as part of its Weil datum). By [the cyclic-span lemma](grh_of_mem_cyclic_span.md), so is $`z'`$. By [the attachment lemma](grh_attached_gal_rep.md), $`\rho_x`$ is attached to $`(H_{x,u})_u`$, and $`V`$ is the standard space. So [local–global compatibility](grh_local_global_of_eigencharacter.md) applies to $`z'`$, $`\xi_i=\theta_{\varsigma(i)}`$, $`r=\rho_x`$ and $`A`$. Since $`\ell`$ is a unit in $`A`$, it yields:

- (LG1) $`\rho_x`$ is trivial on the elements of $`I_A`$ in some neighbourhood of $`1`$;
- (LG3) let $`s'\in D_A`$, $`x'\in E_w^\times`$ and $`k'\in\mathbb N`$ be such that $`s'^{-1}`$ induces $`a\mapsto a^{q^{k'}}`$ on the residue field of $`A`$, $`\mathrm{Art}(x')=[s']`$ and $`\mathrm{ord}_w(x')=k'`$; then $`Q_{x'}(\rho_x(s'))=0`$, where $`Q_{x'}=\prod_i(X-\iota_\ell\theta_{\varsigma(i)}(x'))=\prod_i(X-\iota_\ell\theta_i(x'))`$.

(Inertia) Let $`s'\in I_A`$ and $`x'\in\mathcal O_w^\times`$ with $`\mathrm{Art}(x')=[s']`$. Then every $`p_0`$ vanishing at all $`\iota_\ell\theta_i(x')`$ kills $`\rho_x(s')`$. Indeed, the elements of $`I_A`$ in the kernel of $`\rho_x`$ form a subgroup containing a neighbourhood of $`1`$ in $`I_A`$ (LG1). It is therefore open in the compact group $`I_A`$, hence of finite index. So $`\rho_x(s')^M=1`$ for some $`M\ge1`$, and $`\rho_x(s')`$ is diagonalisable (characteristic $`0`$). By (LG3) with $`k'=0`$, its eigenvalues are roots of $`Q_{x'}`$, where $`p_0`$ vanishes. So $`p_0(\rho_x(s'))=0`$.

Now (1) is (Inertia) with $`s'=\tau`$ and $`x'=\varepsilon`$, since $`\theta_i(\varepsilon)=d_i`$. For (2), let $`c_0=s\tau s^{-1}\tau^{-1}`$. It lies in $`I_A`$, which is normal in $`D_A`$, and $`[c_0]=1=\mathrm{Art}(1)`$. (Inertia) with $`x'=1`$ and $`p_0=X-1`$ gives $`\rho_x(c_0)=1`$. For (3), let $`b\in\mathbb N`$, $`s'=s\tau^b\in D_A`$ and $`x'=\varpi\varepsilon^b`$. Then $`s'^{-1}=\tau^{-b}s^{-1}`$ stabilises $`A`$ and induces the $`q`$-power map on its residue field, $`\mathrm{Art}(x')=[s][\tau]^b=[s']`$, and $`\mathrm{ord}_w(x')=1`$. By (LG3), $`\prod_i(X-\iota_\ell\theta_i(\varpi)\theta_i(\varepsilon)^b)=\prod_i(X-\iota_\ell(\theta_i(\varpi)d_i^b))`$ kills $`\rho_x(s\tau^b)=\rho_x(s)\rho_x(\tau)^b`$. $`\square`$

**Claim 8 ($`U`$ against Frobenius).** Let $`\varepsilon,\varpi`$ be as in Claim 7, with $`t_0`$ and $`U`$ defined through this $`\varpi`$. Let $`\chi\colon\mathcal O_w\to\mathbb C`$ with $`\chi(\varepsilon)\ne0`$ and $`\chi(\varepsilon)^{N!}\ne1`$, let $`x`$ be an isotypic space, and put $`\Phi=\rho_x(s)`$ and $`\Lambda=\rho_x(\tau)-1`$. Then for every $`y\in x\cap E_\chi`$, every $`N\times N`$ matrix $`M`$ over $`\overline{\mathbb Q}_\ell`$ and every $`G\in\mathbb C[X]`$,

```math
\iota_\ell^{-1}\mathrm{tr}(\Lambda M)\;G(U)y=\iota_\ell^{-1}\mathrm{tr}\bigl(G^{\iota}(\Phi)\Lambda M\bigr)\;y,
```

where $`G^\iota`$ is $`G`$ with $`\iota_\ell`$ applied to its coefficients.

*Proof.* The space $`x\cap E_\chi`$ is $`U`$-stable, by Claim 2(a) ($`U\in\mathcal A_w`$) and Claim 4(b).

*Degree one.* We show that $`\iota_\ell^{-1}\mathrm{tr}(\Lambda M)Uy=\iota_\ell^{-1}\mathrm{tr}(\Phi\Lambda M)y`$ for all $`y\in x\cap E_\chi`$ and all $`M`$. Suppose not, and let $`z=\iota_\ell^{-1}\mathrm{tr}(\Lambda M)Uy-\iota_\ell^{-1}\mathrm{tr}(\Phi\Lambda M)y`$; it is a nonzero element of $`x\cap E_\chi`$. From $`\pi(1)z=\chi(1)z`$ we get $`\chi(1)=1`$. Apply Claim 7 to $`z`$ with $`f=\min(1,\cdot)`$ and $`c(k)=\chi(k_{00})`$. Then $`d_0=\chi(\varepsilon)`$ and $`d_i=\chi(1)=1`$ for $`i\ge1`$. Also $`\chi(\varepsilon)\ne1`$, as otherwise $`\chi(\varepsilon)^{N!}=1`$; so $`d_i=d_{i'}`$ implies $`f(i)=f(i')`$.

Write $`\mu=\iota_\ell\chi(\varepsilon)\ne0`$. By Claim 7(1), $`(X-1)(X-\mu)`$ kills $`\rho_x(\tau)`$, so $`\rho_x(\tau)\Lambda=\mu\Lambda`$ and $`\rho_x(\tau)^b\Lambda=\mu^b\Lambda`$. By Claim 7(2), $`\Phi`$ commutes with $`\rho_x(\tau)`$ and with $`\Lambda`$. Take $`\theta`$ and $`l_0`$ as in Claim 7(3), and put $`c_i=\iota_\ell\theta_i(\varpi)\ne0`$. Write $`\prod_{i\ge1}(X-c_i)=\sum_{r< N}\alpha_rX^r`$; then $`\alpha_0=\prod_{i\ge1}(-c_i)\ne0`$. Let $`b\in\mathbb N`$. Multiply the relation of Claim 7(3), $`\prod_i(\Phi\rho_x(\tau)^b-c_i(\iota_\ell d_i)^b)=0`$, on the right by $`\Lambda`$, and use $`\Phi\rho_x(\tau)^b\Lambda=\mu^b\Phi\Lambda`$ (all factors commute):

```math
0=(\mu^b\Phi-c_0\mu^b)\prod_{i\ge1}(\mu^b\Phi-c_i)\Lambda=\mu^b\sum_{r=0}^{N-1}(\mu^r)^b\,\alpha_r\Phi^r(\Phi-c_0)\Lambda .
```

Since $`\mu\ne0`$, this gives $`\sum_{r< N}(\mu^r)^bY_r=0`$ for every $`b`$, where $`Y_r=\alpha_r\Phi^r(\Phi-c_0)\Lambda`$. The numbers $`\mu^r`$ for $`0\le r< N`$ are pairwise distinct. Indeed, $`\mu^r=\mu^{r'}`$ with $`0\le r< r'< N`$ would give $`\mu^{r'-r}=1`$ with $`r'-r\mid N!`$, hence $`\mu^{N!}=1`$, contradicting $`\chi(\varepsilon)^{N!}\ne1`$. So the Vandermonde matrix $`((\mu^r)^b)_{b,r< N}`$ is invertible, and every $`Y_r=0`$. For $`r=0`$, since $`\alpha_0\ne0`$, this gives $`\Phi\Lambda=c_0\Lambda`$. Hence $`\mathrm{tr}(\Phi\Lambda M)=c_0\mathrm{tr}(\Lambda M)`$ and $`z=\iota_\ell^{-1}\mathrm{tr}(\Lambda M)\,(Uy-\theta_0(\varpi)y)`$.

Now evaluate $`l_0`$. Let $`t=(\varpi,1,\dots,1)`$; it is dominant, as $`v_w(\varpi)\le v_w(1)`$. Since $`y\in W^{I_1}`$, $`y=\mathrm{av}_{I_1}y`$. The exponent property with the trivial torus element gives $`l_0\circ\mathrm{av}_{I_1}=l_0`$. With Claim 4(a),

```math
l_0(Uy)=q^{N-1}l_0(\mathrm{av}_{I_1}\pi(t_0)y)=q^{N-1}l_0(\pi(t_0)\mathrm{av}_{I_1}y)=q^{N-1}\chi_\theta(t)\,l_0(y),
```

and $`\chi_\theta(t)=\theta_0(\varpi)|\varpi|^{N-1}=\theta_0(\varpi)q^{-(N-1)}`$. So $`l_0(Uy)=\theta_0(\varpi)l_0(y)`$ and $`l_0(z)=0`$, contradicting Claim 7(3).

*Induction.* We prove the identity for all $`y\in x\cap E_\chi`$ and all $`M`$ simultaneously, by induction on $`G`$, writing a polynomial as $`G=G_1X+c'`$. Constants are clear, and the identity is additive in $`G`$. Let $`G=G_1X`$. Then $`G(U)y=G_1(U)(Uy)`$ with $`Uy\in x\cap E_\chi`$. By induction, $`\iota_\ell^{-1}\mathrm{tr}(\Lambda M)G_1(U)(Uy)=\iota_\ell^{-1}\mathrm{tr}(G_1^\iota(\Phi)\Lambda M)Uy=\iota_\ell^{-1}\mathrm{tr}(\Lambda MG_1^\iota(\Phi))Uy`$. By the degree-one case with $`M'=MG_1^\iota(\Phi)`$, this equals $`\iota_\ell^{-1}\mathrm{tr}(\Phi\Lambda MG_1^\iota(\Phi))y=\iota_\ell^{-1}\mathrm{tr}(G_1^\iota(\Phi)\Phi\Lambda M)y`$, which is the identity for $`G`$. $`\square`$

**Claim 9 (testing on eigenvectors).** Let $`\Delta`$ be a finite group with homomorphisms $`c\colon\Delta\to\mathbb Z/m`$ and $`\rho_\Delta\colon\Delta\to\mathcal R^\times`$, where $`\rho_\Delta(\delta)\in\mathrm{Loc}_j`$ for all $`\delta`$. For $`g_0\colon\mathbb Z/m\to\mathbb Z`$ write $`\Sigma(g_0)=\sum_{\delta}g_0(c(\delta))\rho_\Delta(\delta)`$. Let $`k_0\in\mathbb Z/m`$, $`i_0\in\mathbb Z`$, $`f\colon\mathbb Z/m\to\mathbb Z`$ and $`g_0=f(\cdot-k_0)-i_0f`$. Let $`r_1,s_1\in\mathbb T`$, let $`B\colon\mathrm{Forms}\to W`$ be linear, and let $`b\in\mathcal R`$ with $`b(y)=B(\Sigma(g_0)y)`$ for $`y\in\mathrm{Forms}`$. Suppose the following holds for every $`x\in\mathcal X((w_i))`$, every character $`\psi\colon\mathbb Z/m\to\mathbb C^\times`$ with $`\psi(k_0)\ne i_0`$, and every nonzero $`z\in x\cap\mathrm{Forms}`$ with $`\rho_\Delta(\delta)z=\psi(c(\delta))z`$ for all $`\delta`$: $`\iota_\ell^{-1}(r_1(x))z=\iota_\ell^{-1}(s_1(x))Bz`$. Then $`\Sigma(g_0)h(r_1)=b\,h(s_1)`$.

*Proof.* By (Span) it suffices to test on $`y\in x\cap\mathrm{Forms}`$ with $`x\in\mathcal X((w_i))`$. There the two sides give $`\iota_\ell^{-1}(r_1(x))\Sigma(g_0)y`$ and $`\iota_\ell^{-1}(s_1(x))B(\Sigma(g_0)y)`$. For each character $`\psi`$ put $`z_\psi=\sum_\delta\psi(c(\delta))^{-1}\rho_\Delta(\delta)y`$. By Claim 2(b), $`z_\psi\in x\cap\mathrm{Forms}`$, and substituting $`\delta\mapsto\delta'^{-1}\delta`$ gives $`\rho_\Delta(\delta')z_\psi=\psi(c(\delta'))z_\psi`$. By orthogonality of the $`m`$ characters of $`\mathbb Z/m`$, $`g_0(y')=\sum_\psi\alpha_\psi\psi(y')^{-1}`$ with

```math
\alpha_\psi=m^{-1}\sum_{y'}g_0(y')\psi(y')=(\psi(k_0)-i_0)\,\beta_\psi,\qquad \beta_\psi=m^{-1}\sum_{y'}f(y')\psi(y').
```

Hence $`\Sigma(g_0)y=\sum_\psi(\psi(k_0)-i_0)\beta_\psi z_\psi`$. The terms with $`\psi(k_0)=i_0`$ or $`z_\psi=0`$ vanish. For the others the hypothesis gives $`\iota_\ell^{-1}(r_1(x))z_\psi=\iota_\ell^{-1}(s_1(x))Bz_\psi`$. Summing, and using that $`B`$ is linear, gives the identity. $`\square`$

**Claim 10 (an abstract first-order identity).** Let $`\Gamma'`$ be a finite group, $`H'\le\Gamma'`$, and $`\beta'\colon H'\to\mathbb Z/m`$ a homomorphism. Let $`\mathrm{Ver}'`$ be its transfer with fixed representatives $`r_\eta`$, $`\eta\in\Gamma'/H'`$, defined by the formula of Claim 5; it is a homomorphism by the argument given there. Let $`R_0,S_0`$ be rings, $`\varrho\colon\Gamma'\to R_0^\times`$ a homomorphism, and $`\sigma_0\colon R_0\to S_0`$ a ring homomorphism with $`\sigma_0(m)=0`$. For a subgroup $`\Delta\le\Gamma'`$, a homomorphism $`c\colon\Delta\to\mathbb Z/m`$ and $`f\colon\mathbb Z/m\to\mathbb Z`$, put $`\Sigma_c(f)=\sum_{\delta\in\Delta}f(c(\delta))\varrho(\delta)`$. Let $`B'`$ be an additive map from functions $`\mathbb Z/m\to\mathbb Z`$ to $`R_0`$ with $`B'(f)\varrho(p)=B'(f(\cdot-\beta'(p)))`$ for $`p\in H'`$. Let $`\mathcal B\subseteq R_0`$ be a subring containing $`\varrho(\Gamma')`$ and all $`B'(f)`$. Let $`\mathrm{ac}\colon\mathbb A\to R_0`$ be a map from a set, with each $`\mathrm{ac}(t')`$ commuting with $`\mathcal B`$. Let $`\Psi',L'\in R_0`$, $`\gamma'\in\Gamma'`$ and $`n',k'\in\mathbb N`$ satisfy:

- (H1) $`\sum_{p\in H'}\varrho(p^{-1})\Psi'\varrho(p)=n'`$;
- (H2) $`\varrho(p)B'(1)=B'(1)`$ for $`p\in H'`$;
- (H3) $`L'B'(1)=0`$;
- (H4) $`L'\varrho(g)=L'`$ for $`g\in\Gamma'`$;
- (H5) $`|\Gamma'|X=0`$ implies $`X=0`$ in $`R_0`$;
- (H6) $`k'\mathrm{Ver}'(\gamma')=k'`$.

Put $`N'=\sum_{g\in\Gamma'}\varrho(g)`$. Then there is $`F\in\mathcal B`$ such that:

- (i) for every $`g\in\Gamma'`$ there is $`Z\in R_0`$ with $`\sigma_0(n'F(\varrho(g)-1))=\sigma_0(N'Z)`$ and $`L'Z=0`$;
- (ii) for all $`t_1,t_2\in\mathbb A`$ and $`r_2\in R_0`$, suppose that (h1) $`B'(f(\cdot-k')-f)\,\mathrm{ac}(t_1)=\Sigma_{\beta'}(f(\cdot-k')-f)\,\mathrm{ac}(t_2)`$ for all $`f`$, and (h2) $`\Sigma_{\mathrm{Ver}'}(f)\,\mathrm{ac}(t_2)=(\varrho(\gamma')-1)\Sigma_{\mathrm{Ver}'}(f)\,r_2`$ for all $`f`$. Then $`2k'\sigma_0(F)\sigma_0(\mathrm{ac}(t_1))=2k'\sigma_0(N')\sigma_0(r_2)`$.

*Proof.* (Congruence) If $`f\equiv f'\pmod m`$ pointwise, then $`\sigma_0(B'(f))=\sigma_0(B'(f'))`$, and similarly for any additive map in place of $`B'`$: write $`f-f'=mf''`$; then $`\sigma_0(B'(mf''))=\sigma_0(m)\sigma_0(B'(f''))=0`$. Let $`T_0=\sum_\eta\varrho(r_\eta)`$ and $`U_0=\sum_\eta\varrho(r_\eta^{-1})`$. For $`g,x\in\Gamma'`$ let $`\omega(g,x)=r_{gxH'}^{-1}gx\in H'`$.

(Key) For $`\phi\colon H'\to\mathbb Z`$ and $`x\in\Gamma'`$,

```math
T_0\Bigl(\sum_{p\in H'}\phi(p)\varrho(p)\Bigr)\varrho(x^{-1})=\sum_{g\in\Gamma'}\phi(\omega(g,x))\varrho(g).
```

Indeed, $`(\eta,p)\mapsto r_\eta px^{-1}`$ is a bijection $`\Gamma'/H'\times H'\to\Gamma'`$ with inverse $`g\mapsto(gxH',\omega(g,x))`$.

(e) $`N'\Psi'B'(1)=n'T_0B'(1)`$. By (Key) with $`\phi=1`$ and $`x=1`$, $`N'=T_0\sum_{p}\varrho(p)`$. By (H2), the reindexing $`p\mapsto p^{-1}`$, and (H1), $`\sum_p\varrho(p)\Psi'B'(1)=\sum_p\varrho(p^{-1})\Psi'\varrho(p)B'(1)=n'B'(1)`$.

(f) $`L'\Psi'B'(1)=0`$. By (H4), $`L'N'=|\Gamma'|L'`$, and by (H4) and (H3), $`L'T_0B'(1)=\sum_\eta L'\varrho(r_\eta)B'(1)=[\Gamma':H']L'B'(1)=0`$. With (e), $`|\Gamma'|L'\Psi'B'(1)=L'N'\Psi'B'(1)=n'L'T_0B'(1)=0`$, and (H5) applies.

Put $`F=T_0B'(-v)U_0=-T_0B'(v)U_0\in\mathcal B`$.

(i) Fix $`g`$ and let $`a_\eta=\beta'(\omega(g,r_\eta))`$. Since $`\omega(g,r_\eta)r_\eta^{-1}=r_{g\eta}^{-1}g`$ and $`\eta\mapsto g\eta`$ is bijective, $`U_0\varrho(g)=\sum_\eta\varrho(\omega(g,r_\eta))\varrho(r_\eta^{-1})`$. By the shift rule for $`B'`$, $`F\varrho(g)=T_0\sum_\eta B'(-v(\cdot-a_\eta))\varrho(r_\eta^{-1})`$, so $`F(\varrho(g)-1)=T_0\sum_\eta B'(v-v(\cdot-a_\eta))\varrho(r_\eta^{-1})`$. As $`v(y)-v(y-a_\eta)\equiv v(a_\eta)\pmod m`$, (Congruence) gives $`\sigma_0(B'(v-v(\cdot-a_\eta)))=v(a_\eta)\sigma_0(B'(1))`$. Put $`Z=\Psi'B'(1)\sum_\eta v(a_\eta)\varrho(r_\eta^{-1})`$. By (e),

```math
\sigma_0(n'F(\varrho(g)-1))=\sigma_0\Bigl(n'T_0B'(1)\sum_\eta v(a_\eta)\varrho(r_\eta^{-1})\Bigr)=\sigma_0(N'Z),
```

and $`L'Z=0`$ by (f).

(ii) First, (e$`_2`$) $`\sigma_0(T_0\Sigma_{\beta'}(v)U_0)=\sigma_0(\Sigma_{\mathrm{Ver}'}(v))`$. By (Key) with $`\phi=v\circ\beta'`$ and $`x=r_{\eta'}`$, summed over $`\eta'`$,

```math
T_0\Sigma_{\beta'}(v)U_0=\sum_g\Bigl(\sum_{\eta'}v(\beta'(\omega(g,r_{\eta'})))\Bigr)\varrho(g).
```

Since $`\omega(g,r_{\eta'})=r_{g\eta'}^{-1}gr_{\eta'}`$, the inner sum is $`\equiv\mathrm{Ver}'(g)\equiv v(\mathrm{Ver}'(g))\pmod m`$. Now apply (Congruence) to the additive map $`\phi'\mapsto\sum_g\phi'(g)\varrho(g)`$.

Apply (h1) to $`f_1(y)=-v(y)(v(y)+k')`$. Since $`v(y-k')\equiv v(y)-k'`$,

```math
f_1(y-k')-f_1(y)\equiv-(v(y)-k')v(y)+v(y)(v(y)+k')=2k'v(y)\pmod m .
```

Multiply (h1) by $`T_0`$ on the left and by $`U_0`$ on the right. Since $`U_0\in\mathcal B`$ commutes with $`\mathrm{ac}(t_1)`$ and $`\mathrm{ac}(t_2)`$, applying $`\sigma_0`$ and (Congruence) (for $`B'`$ and for $`\Sigma_{\beta'}`$) gives

```math
\sigma_0(T_0B'(2k'v)U_0)\,\sigma_0(\mathrm{ac}(t_1))=\sigma_0(T_0\Sigma_{\beta'}(2k'v)U_0)\,\sigma_0(\mathrm{ac}(t_2)).
```

By (e$`_2`$) this says $`-2k'\sigma_0(F)\sigma_0(\mathrm{ac}(t_1))=2k'\sigma_0(\Sigma_{\mathrm{Ver}'}(v))\sigma_0(\mathrm{ac}(t_2))=\sigma_0(\Sigma_{\mathrm{Ver}'}(2k'v)\,\mathrm{ac}(t_2))`$.

Apply (h2) to $`f_2=2k'v`$: $`\sigma_0(\Sigma_{\mathrm{Ver}'}(f_2)\mathrm{ac}(t_2))=\sigma_0((\varrho(\gamma')-1)\Sigma_{\mathrm{Ver}'}(f_2))\,\sigma_0(r_2)`$. Substituting $`g\mapsto\gamma'^{-1}g`$ and using that $`\mathrm{Ver}'`$ is a homomorphism, $`\varrho(\gamma')\Sigma_{\mathrm{Ver}'}(f_2)=\Sigma_{\mathrm{Ver}'}(f_2(\cdot-\mathrm{Ver}'\gamma'))`$. So $`(\varrho(\gamma')-1)\Sigma_{\mathrm{Ver}'}(f_2)=\Sigma_{\mathrm{Ver}'}(f_3)`$ with

```math
f_3(y)=2k'\bigl(v(y-\mathrm{Ver}'\gamma')-v(y)\bigr)\equiv-2k'\mathrm{Ver}'(\gamma')\equiv-2k'\pmod m
```

by (H6). By (Congruence), $`\sigma_0((\varrho(\gamma')-1)\Sigma_{\mathrm{Ver}'}(f_2))=-2k'\sigma_0(N')`$. Combining, $`-2k'\sigma_0(F)\sigma_0(\mathrm{ac}(t_1))=-2k'\sigma_0(N')\sigma_0(r_2)`$. $`\square`$

---

**Step 1 (local data).** Fix $`\varepsilon`$ by Claim 6. Since $`s^{-1}`$ stabilises $`A`$ and induces the $`q`$-power map on its residue field, [the Artin-map existence lemma](grh_exists_local_artin_eq.md) with $`g=s`$ and $`n=1`$ gives $`\varpi\in E_w^\times`$ with $`v_w(\varpi)=\exp(-1)`$ and $`\mathrm{Art}(\varpi)=[s]`$. Fix this $`\varpi`$, and define $`t_0`$ and $`U`$ by (C3). Since $`m=\ell^\nu\mid q-1`$, Claim 5 applies; fix $`H,\beta,\mathrm{Ver},\lambda,d,\gamma`$ as there. Put $`p=Xe-q^{t-1}e=(X-q^{t-1})e\in\mathcal O[X]`$ (recall $`t\ge1`$) and $`G(X)=p(a(s)X)\in\mathcal O[X]`$. Two consequences:

- (1a) For $`k\in P`$ and $`y\in\mathrm{Forms}`$, $`\pi(k)y=\rho_j(\mathrm{red}k)y`$ with $`\mathrm{red}k\in H`$ (Claims 1(a) and 5(a)).
- (1b) If $`z\in\mathrm{Forms}`$ and $`\rho_j(h)z=z`$ for every $`h\in H`$ with $`\beta(h)=0=\mathrm{Ver}(h)`$, then $`z\in W^{I_1}`$. Indeed, for $`u\in I_1\subseteq P`$, $`\pi(u)z=\rho_j(\mathrm{red}u)z=z`$ by (1a) and Claim 5(d).

**Step 2 (the operators $`\Sigma_f`$ and $`B_f`$).** For $`f\colon\mathbb Z/m\to\mathbb Z`$ let $`\Sigma_f=\sum_{h\in H}f(\beta(h))\rho_j(h)`$; it lies in $`\mathrm{Loc}_j`$ by Claim 1(b).

- (2a) For $`h\in H`$, $`\rho_j(h)\Sigma_f=\Sigma_{f(\cdot-\beta h)}=\Sigma_f\rho_j(h)`$ (substitute $`h'\mapsto h^{-1}h'`$, resp. $`h'\mapsto h'h^{-1}`$).
- (2b) For $`y\in\mathrm{Forms}`$, $`\Sigma_fy\in W^{I_1}`$, by (1b) and (2a).
- (2c) By Claim 3 there is a unique $`B_f\in\mathrm{Loc}_j`$ with $`B_fy=G(U)(\Sigma_fy)`$ for $`y\in\mathrm{Forms}`$. By uniqueness, $`f\mapsto B_f`$ is additive, and by (2a), $`B_f\rho_j(h)=B_{f(\cdot-\beta h)}`$ for $`h\in H`$.
- (2d) $`\rho_j(h)B_1=B_1`$ for $`h\in H`$. Let $`y\in\mathrm{Forms}`$ and $`z=\Sigma_1y`$; then $`z\in W^{I_1}`$ by (2b). For $`k\in P`$, $`\pi(k)z=\rho_j(\mathrm{red}k)\Sigma_1y=\Sigma_1y=z`$ by (1a) and (2a). So $`z\in E_{\mathbf 1}`$ ($`\chi\equiv1`$), hence $`B_1y=G(U)z\in E_{\mathbf 1}`$ by Claim 4(b). Given $`h\in H`$, choose $`k\in K_w`$ with $`\mathrm{red}k=h`$ (C2). Then $`k\in P`$ by Claim 5(a), and by (1a), $`\rho_j(h)B_1y=\pi(k)B_1y=B_1y`$.

**Step 3 (Higman operator and $`L`$).** The map $`\varphi\colon H\to\Delta_{\mathsf Q}`$, $`h\mapsto`$ ($`h`$ at $`j`$, $`1`$ elsewhere), is an injective homomorphism. [Higman's criterion](grh_gap_exists_higman_operator.md) gives $`\Psi\in\mathcal R`$ with $`\sum_{h\in H}\rho_j(h^{-1})\Psi\rho_j(h)=c`$. Let $`L=h(T)\sum_{g'\in\Delta_{\mathsf Q}}\rho(g')`$. Then $`L\rho_j(g)=L`$ for $`g\in\Gamma`$: substitute $`g'\mapsto g'\varphi_\Gamma(g)^{-1}`$, where $`\varphi_\Gamma(g)`$ is $`g`$ at $`j`$ and $`1`$ elsewhere.

**Step 4 ($`LB_1=0`$).** Let $`y\in\mathrm{Forms}`$, put $`u_0=LB_1y`$, and suppose $`u_0\ne0`$. Let $`N_\Delta=\sum_{g'}\rho(g')`$. By Claim 2(b),(c), $`h(T)`$ commutes with every $`\rho(g')`$ and with $`B_1\in\mathrm{Loc}_j`$. Hence

```math
u_0=h(T)w_0=N_\Delta B_1y_1,\qquad w_0=N_\Delta B_1y,\quad y_1=h(T)y\in\mathrm{Forms}.
```

By Claim 1(c), $`w_0\in\mathrm{Forms}_0`$, since $`\rho(g)w_0=w_0`$ by reindexing. Let $`M_0=\{v'\in\mathrm{Forms}:B_0(h(T)v',u_0)=0\}`$, a subspace.

We show that $`x\cap\mathrm{Forms}_0\subseteq M_0`$ for every $`x\in\mathcal X(\varnothing)`$. Let $`v'\in x\cap\mathrm{Forms}_0`$. As $`x\in\mathcal X((w_i))`$, $`h(T)v'=\iota_\ell^{-1}(T(x))v'`$, so $`B_0(h(T)v',u_0)=\overline{\iota_\ell^{-1}(T(x))}\,B_0(v',u_0)`$. Suppose this is nonzero. Then $`T(x)\ne0`$ and $`B_0(v',u_0)\ne0`$; in particular $`v'\ne0`$. By Claim 1(c),(d), $`B_0(v',\rho(g')B_1y_1)=B_0(\rho(g')v',\rho(g')B_1y_1)=B_0(v',B_1y_1)`$. So

```math
B_0(v',u_0)=|\Delta_{\mathsf Q}|\,B_0(v',B_1y_1)=|\Delta_{\mathsf Q}|\,B_0(v',G(U)z_1),\qquad z_1=\Sigma_1y_1\in W^{I_1}\ \text{(2b)}.
```

We now show $`B_0(v',G(U)z_1)=0`$, which is a contradiction.

- Since $`x\in\mathcal X(\varnothing)`$ is an eigensystem of level $`\varnothing`$ and $`v'\in x\cap\mathrm{Forms}_0`$, off-levelness puts $`v'`$ among the eigenforms at $`w`$ with eigenvalues $`t_{x,w}`$.
- By [the Hecke polynomial lemma](grh_has_hecke_poly_at_of_mem_eigenforms_at.md) and [its local form](grh_has_hecke_poly_at_iff_local_form_rep.md), $`v'`$ is fixed by $`\pi(K_w)`$, and there is $`t'\colon\mathbb N\to\mathbb C`$ with $`H_{x,w}=P_{q,N,t'}`$ and $`T^\pi_rv'=t'(r)v'`$ for all $`r`$.
- Let $`\delta=\iota_\ell^{-1}(a(s))`$. It is nonzero, since $`a(s)`$ is a unit of $`\mathcal O`$ ($`a`$ is a homomorphism defined on a group). By hypothesis (as $`x\in\mathcal X((w_i))`$, $`x\in\mathcal X(\varnothing)`$ and $`T(x)\ne0`$), $`H_{x,w}`$ has the root string $`(q,\delta^{-1},t)`$ with cofactor dividing $`e^{\mathbb C}`$, the polynomial $`e`$ with coefficients through $`\iota_\ell^{-1}`$. That is, $`H_{x,w}(\delta^{-1}X)=\prod_{i=0}^{t-1}(X-q^i)\,S_0(X)`$ with $`S_0\mid e^{\mathbb C}`$.
- The second part of [the chain lemma](grh_chain_lemma.md) applies to $`\pi`$, $`B_0`$ (C1), the spherical eigenvector $`v'\ne0`$, $`P=H_{x,w}`$, $`d=\delta`$, $`k=t-1`$, $`R=e^{\mathbb C}`$ and $`z_1\in W^{I_1}`$. It gives $`B_0(v',G_1(U)z_1)=0`$ with $`G_1(X)=(\delta X-q^{t-1})e^{\mathbb C}(\delta X)`$, which is $`G`$ with coefficients through $`\iota_\ell^{-1}`$. So $`B_0(v',G(U)z_1)=0`$.

Hence, by (C4) at level $`\varnothing`$, $`w_0\in M_0`$, and $`B_0(u_0,u_0)=B_0(h(T)w_0,u_0)=0`$, contradicting positivity. So $`LB_1=0`$.

**Step 5 (first conclusion).** Apply Claim 10 with the following data:

- $`\Gamma'=\Gamma`$, $`H'=H`$, $`\beta'=\beta`$, and $`\mathrm{Ver}'=\mathrm{Ver}`$ (same representatives as in Claim 5);
- $`R_0=\mathcal R`$, $`S_0=R`$, $`\varrho=\rho_j`$, and $`\sigma_0=\sigma`$, with $`\sigma(m)=0`$ by hypothesis;
- $`B'(f)=B_f`$, $`\mathcal B=\mathrm{Loc}_j`$, $`\mathbb A=\mathbb T`$, and $`\mathrm{ac}=h`$;
- $`\Psi'=\Psi`$, $`L'=L`$, $`\gamma'=\gamma`$, $`n'=c`$, and $`k'=N!`$.

The hypotheses hold: $`B'`$ is additive with the shift rule (2c); $`\mathrm{Loc}_j`$ is a subring containing $`\rho_j(\Gamma)`$ (Claim 1(b)) and every $`B_f`$ (2c); $`h(t')`$ commutes with $`\mathrm{Loc}_j`$ (Claim 2(b)). Moreover, (H1) and (H4) hold by Step 3, (H2) by (2d), (H3) by Step 4, (H5) because $`\mathcal R\subseteq\mathrm{End}_{\mathbb C}(\mathrm{Forms})`$, and (H6) by Claim 5(g). We get $`F\in\mathrm{Loc}_j`$ satisfying Claim 10(i) and (ii). Claim 10(i) is part 1 of the statement, with $`N'=N_j`$ and $`L=h(T)\sum_{g'}\rho(g')`$.

**Step 6 (tame traces).** Fix $`g\in G_E`$. For $`p_1\in\mathcal O[X]`$ let $`P_g(p_1)=\mathrm{tr}_{p_1,s,g}\in\mathbb T`$ and $`r(p_1)=P_{\tau g}(p_1)-P_g(p_1)\in\mathbb T`$. These are additive in $`p_1`$, with $`P_g(c_1p_1)=c_1P_g(p_1)`$ for $`c_1\in\mathbb Z`$. Since $`N_x(\tau g)=\rho_x(\tau)N_x(g)`$, we have $`r(p_1)(x)=\mathrm{tr}\bigl(p_1(N_x(s))(\rho_x(\tau)-1)N_x(g)\bigr)`$. In particular $`r(1)=\mathrm{tr}_{X-1,\tau,g}`$, so $`r_{\sigma}:=\sigma(h(r(1)))`$ is the element denoted by $`r`$ in the statement. Let $`\Sigma^{\mathrm{Ver}}_f=\sum_{g''\in\Gamma}f(\mathrm{Ver}(g''))\rho_j(g'')`$.

(6a) *For all $`p_1`$ and $`f`$: $`\Sigma^{\mathrm{Ver}}_f\,h(r(p_1))=(\rho_j(\gamma)-1)\Sigma^{\mathrm{Ver}}_f\,h(P_g(p_1))`$.* Apply Claim 9 with $`\Delta=\Gamma`$, $`c=\mathrm{Ver}`$, $`\rho_\Delta=\rho_j`$, $`k_0=0`$ and $`i_0=0`$ (so $`g_0=f`$), $`B=\rho_j(\gamma)-1`$, $`b=(\rho_j(\gamma)-1)\Sigma^{\mathrm{Ver}}_f`$, $`r_1=r(p_1)`$ and $`s_1=P_g(p_1)`$. Let $`x`$, $`\psi`$ and $`0\ne z\in x\cap\mathrm{Forms}`$ satisfy $`\rho_j(g'')z=\psi(\mathrm{Ver}g'')z`$. Then $`(\rho_j(\gamma)-1)z=(\psi(d(\varepsilon))-1)z`$ by Claim 5(f). Let $`c(k)=\psi(\mathrm{Ver}(\mathrm{red}k))=\psi(d(\det k))`$ on $`K_w`$. By (1b) (as $`\psi(0)=1`$), $`z\in W^{I_1}`$, and for $`k\in K_w`$, $`\pi(k)z=\rho_j(\mathrm{red}k)z=c(k)z`$ (Claim 1(a)). So $`z\in E(0,c)`$, and $`d_i=c(\mathrm{diag}(\dots,\varepsilon,\dots))=\psi(d(\varepsilon))`$ for every $`i`$; the condition on $`f\equiv0`$ is empty. Claim 7(1) with $`p_0=X-\iota_\ell\psi(d(\varepsilon))`$ gives $`\rho_x(\tau)=\iota_\ell\psi(d(\varepsilon))`$. Hence $`r(p_1)(x)=(\iota_\ell\psi(d(\varepsilon))-1)P_g(p_1)(x)`$, and

```math
\iota_\ell^{-1}(r(p_1)(x))\,z=\iota_\ell^{-1}(P_g(p_1)(x))\,(\psi(d(\varepsilon))-1)z=\iota_\ell^{-1}(P_g(p_1)(x))\,(\rho_j(\gamma)-1)z .
```

(6b) Take $`p_1=1`$ and $`f=1`$. Then $`\Sigma^{\mathrm{Ver}}_1=N_j`$ and $`(\rho_j(\gamma)-1)N_j=0`$. So $`N_jh(r(1))=0`$, and $`\sigma(N_j)r_{\sigma}=0`$.

**Step 7 (Frobenius traces and conclusion).** (7a) *For all $`f`$: $`B_{f(\cdot-N!)-f}\,h(r(1))=\Sigma_{f(\cdot-N!)-f}\,h(r(p))`$.* Apply Claim 9 with $`\Delta=H`$, $`c=\beta`$, $`\rho_\Delta=\rho_j|_H`$, $`k_0=N!`$, $`i_0=1`$, $`g_0=f(\cdot-N!)-f`$ (so $`\Sigma(g_0)=\Sigma_{g_0}`$), $`B=G(U)|_{\mathrm{Forms}}`$, $`b=B_{g_0}`$ (2c), $`r_1=r(p)`$ and $`s_1=r(1)`$. Let $`x`$, a character $`\psi`$ with $`\psi(N!)\ne1`$, and $`0\ne z\in x\cap\mathrm{Forms}`$ satisfy $`\rho_j(h)z=\psi(\beta h)z`$ for $`h\in H`$. Put $`\chi=\psi\circ\lambda`$. By (1b), $`z\in W^{I_1}`$. For $`k\in P`$, $`\pi(k)z=\rho_j(\mathrm{red}k)z=\psi(\lambda(k_{00}))z`$ by (1a) and Claim 5(b). So $`z\in x\cap E_\chi`$. Also $`\chi(\varepsilon)=\psi(1)\ne0`$ and $`\chi(\varepsilon)^{N!}=\psi(N!)\ne1`$ by Claim 5(e).

Apply Claim 8 with $`M=N_x(g)`$ and $`G^{\mathbb C}`$, the polynomial $`G`$ with coefficients through $`\iota_\ell^{-1}`$, so that $`(G^{\mathbb C})^\iota=G`$ and $`G^{\mathbb C}(U)=G(U)`$:

```math
\iota_\ell^{-1}\mathrm{tr}\bigl((\rho_x(\tau)-1)N_x(g)\bigr)\,G(U)z=\iota_\ell^{-1}\mathrm{tr}\bigl(G(\rho_x(s))(\rho_x(\tau)-1)N_x(g)\bigr)\,z .
```

Here $`\mathrm{tr}((\rho_x(\tau)-1)N_x(g))=r(1)(x)`$. Also $`G(\rho_x(s))=p(a(s)\rho_x(s))=p(N_x(s))`$, so the trace on the right is $`r(p)(x)`$. This is the hypothesis of Claim 9, $`\iota_\ell^{-1}(r(p)(x))z=\iota_\ell^{-1}(r(1)(x))G(U)z`$, which gives $`\Sigma_{g_0}h(r(p))=B_{g_0}h(r(1))`$.

(7b) Apply Claim 10(ii) with $`t_1=r(1)`$, $`t_2=r(p)`$ and $`r_2=h(P_g(p))`$; (h1) is (7a) and (h2) is (6a) with $`p_1=p`$. It gives $`2N!\,\sigma(F)\,r_{\sigma}=2N!\,\sigma(N_j)\,\sigma(h(P_g(p)))`$.

(7c) We have $`P_g(p)=P_g(Xe)-q^{t-1}P_g(e)`$ and $`\mathrm{tr}_{(X-1)e,s,g}=P_g(Xe)-P_g(e)`$, so their difference is $`(1-q^{t-1})P_g(e)`$. Since $`\ell^\nu\mid q-1\mid q^{t-1}-1`$ and $`\sigma(\ell^\nu)=0`$, $`\sigma(h((1-q^{t-1})P_g(e)))=(1-q^{t-1})\,\sigma(h(P_g(e)))=0`$. Hence $`\sigma(h(P_g(p)))=\sigma(h(\mathrm{tr}_{(X-1)e,s_j,g}))`$. Together with (6b) and (7b), this is part 2 of the statement. $`\blacksquare`$

## Formalization

```lean
lemma BaseLevel.exists_tie j {e t} (ht : t ≠ 0) T (H : ∀ x, x.1 ∈ D.Eigensystem ![] → T.1
    x ≠ 0 → HasRootString (x.1.heckePolyAt (Q.w j)) (e.map (algebraMap EllAdicIntegers ℂ)) (Q.w j).q
  (algebraMap EllAdicIntegers ℂ (a (Q.frobData j).frob))⁻¹ t) {R} [Ring R] (σ : _ →+* R) (hm :
  ((ℓ ^ ν : ℕ) : R) = 0) : let ρ := (D.residueRep Q).comp (.mulSingle _ j); let N := ∑ g, ρ g; ∃ F ∈
      D.localOps Q j, (∀ g, ∃ Z, σ (c • (F * (ρ g - 1))) = σ (N * Z) ∧ heckeAction T * (∑ g,
      D.residueRep Q g) * Z = 0) ∧ ∀ g, let r := σ (heckeAction (traceElem hN (X - 1) (Q.frobData
        j).isPlaceOver.tameGenerator g)); σ N * r = 0 ∧ (2 * (card n)!) • (σ F * r) = (2 * (card
        n)!) • (σ N * σ (heckeAction (traceElem hN ((X - 1) * e) (Q.frobData j).frob g))) := by
```
