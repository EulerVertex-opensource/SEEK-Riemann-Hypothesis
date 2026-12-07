---
type: lemma
title: "Local clauses pass to a semisimple representation whose trace is a uniform limit of combinations of traces"
status: draft
source:
  kind: note
depends_on: [grh_exists_finite_group_ring_quotient, grh_is_crystalline_of_trace_limit, grh_uniform_period_bound, grh_exists_uniform_trace_sum_eq_jump, grh_exists_jump_bound, grh_jump_eq_zero_iff, grh_exists_tate_twist_unit, grh_nonempty_adic_basis, grh_linear_frob_apply, grh_base_change_linear_frob, lib_amax_bmax_inclusions, lib_continuity_galois_action_cp_cyclotomic, lib_infinite_galois_theory]
uses_definitions: [grh_the_prime, grh_padic_iso, grh_embedded_number_field, grh_is_trace_nondeg, grh_is_good_at, grh_jumps_rel_at, grh_has_jumps_at, grh_poly_kills_at, grh_induces_place, grh_over_gp, grh_jump, grh_hodge_tate_maps, grh_is_crystalline, grh_is_pot_crys, grh_dpcris, grh_fixed_periods, grh_linear_frob, grh_is_killed_by, grh_frob_gal, lib_amax_bmax]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "local_clauses_of_trace_limit"
  module: "Lib.PadicHodge.Limit.LocalLimit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Limit/LocalLimit.lean"
  lines: "25-117"
---

## Statement

Let $`\ell`$ be a prime, put $`K=\overline{\mathbb Q}_\ell`$ with its $`\ell`$-adic norm, and fix a [ring isomorphism](../definitions/grh_padic_iso.md) from $`\mathbb C`$ to $`K`$. Let $`E`$ be a [number field with a chosen embedding](../definitions/grh_embedded_number_field.md) into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, write $`G=\mathrm{Gal}(\Omega/E)`$, and let $`A`$ be a valuation subring of $`\Omega`$. Let $`m`$ be a finite index set and $`r\colon G\to\mathrm{GL}_m(K)`$ a group homomorphism which is continuous and whose trace form is [nondegenerate](../definitions/grh_is_trace_nondeg.md) on the span of $`r(G)`$.

Let $`R,R'`$ be binary relations on $`\mathbb N`$, and let $`J`$ assign a multiset of integers to each ring homomorphism $`E\to\mathbb C`$. Let $`I`$ be a set, $`\mathcal F`$ a filter on $`I`$ different from the zero filter (every member is nonempty), and for each $`\eta\in I`$ let $`\iota_\eta`$ be a finite set. For $`\eta\in I`$ and $`i\in\iota_\eta`$ let $`a_{\eta,i}\in K`$, let $`J'_{\eta,i}`$ assign a multiset of integers to each ring homomorphism $`E\to\mathbb C`$, and let $`\rho_{\eta,i}\colon G\to\mathrm{GL}_{m_{\eta,i}}(K)`$ be a group homomorphism, for some finite index set $`m_{\eta,i}`$. Assume:

1. each $`\rho_{\eta,i}`$ is continuous;
2. each $`\rho_{\eta,i}`$ is [good](../definitions/grh_is_good_at.md) at $`A`$;
3. for each $`\eta,i`$, the multiplicities $`J'_{\eta,i}`$ are $`R'`$-related [to the Hodge–Tate jumps](../definitions/grh_jumps_rel_at.md) of $`\rho_{\eta,i}`$ at $`A`$;
4. either $`I`$ is finite, or every $`\rho_{\eta,i}`$ [has Hodge–Tate jumps](../definitions/grh_has_jumps_at.md) $`J`$ at $`A`$;
5. the functions $`g\mapsto\sum_{i\in\iota_\eta}a_{\eta,i}\mathrm{tr}\rho_{\eta,i}(g)`$ converge to $`g\mapsto\mathrm{tr}r(g)`$ uniformly on $`G`$ along $`\mathcal F`$;
6. for every ring homomorphism $`\tau\colon E\to\mathbb C`$, every $`u\in\mathbb Z`$, every family $`(x_{\eta,i})`$ of natural numbers and every $`N\in\mathbb N`$: if $`R'\bigl(\mathrm{mult}_{J'_{\eta,i}(\tau)}(u),x_{\eta,i}\bigr)`$ for all $`\eta,i`$, and $`\sum_{i\in\iota_\eta}a_{\eta,i}x_{\eta,i}`$ tends to $`N`$ in $`K`$ along $`\mathcal F`$, then $`R\bigl(\mathrm{mult}_{J(\tau)}(u),N\bigr)`$.

Then:

1. $`r`$ is good at $`A`$;
2. the multiplicities $`J`$ are $`R`$-related to the Hodge–Tate jumps of $`r`$ at $`A`$;
3. for every $`s\in G`$, every $`N\in\mathbb N`$, every $`P\in K[X]`$ and every family $`Q_{\eta,i}\in K[X]`$: if $`\deg P< N`$, if $`\deg Q_{\eta,i}< N`$ and $`Q_{\eta,i}`$ [annihilates](../definitions/grh_poly_kills_at.md) $`\rho_{\eta,i}`$ at $`(A,s)`$ for all $`\eta,i`$, and if for every $`l\in\mathbb N`$ the functions $`g\mapsto\sum_{i\in\iota_\eta}a_{\eta,i}[X^l]Q_{\eta,i}\mathrm{tr}\rho_{\eta,i}(g)`$ converge to $`g\mapsto[X^l]P\cdot\mathrm{tr}r(g)`$ uniformly on $`G`$ along $`\mathcal F`$, then $`P`$ annihilates $`r`$ at $`(A,s)`$.

Here the degree of the zero polynomial is $`0`$.

## Proof

The proof has a global part (Steps 1 and 2: the clauses that only involve $`v_A(\ell)=1`$) and a local part (Steps 3 to 8: crystallinity, jumps and Frobenius polynomials at each $`\ell`$-adic embedding inducing $`A`$).

**Notation.** Write $`|\cdot|`$ for the $`\ell`$-adic norm on $`K`$ and on $`\mathbb C_\ell`$, and $`\kappa\colon K\to\mathbb C_\ell`$ for the canonical (isometric) inclusion. Let $`\mathbb Z_\ell[G]`$ be the group ring, with basis elements $`[g]`$ ($`g\in G`$). For a group homomorphism $`\sigma\colon G\to\mathrm{GL}_J(K)`$ on a finite index set $`J`$, let $`\sigma^\#\colon\mathbb Z_\ell[G]\to\mathrm{Mat}_J(K)`$ be the $`\mathbb Z_\ell`$-algebra homomorphism with $`\sigma^\#([g])=\sigma(g)`$; thus $`\sigma^\#\bigl(\sum_gy_g[g]\bigr)=\sum_gy_g\sigma(g)`$, and $`\sigma^\#(yy')=\sigma^\#(y)\sigma^\#(y')`$. Write $`m_{\eta i}`$ for the index set of $`\rho_{\eta i}`$. Since $`\mathcal F`$ is not the zero filter, $`I\in\mathcal F`$ is nonempty; fix $`\eta_0\in I`$.

For $`b\in K`$ and a family $`c=(c_{\eta,i})_{\eta\in I,i\in\iota_\eta}`$ in $`K`$, call $`(b,c)`$ an *admissible pair* if the functions $`g\mapsto\sum_{i\in\iota_\eta}a_{\eta,i}c_{\eta,i}\mathrm{tr}\rho_{\eta,i}(g)`$ converge to $`g\mapsto b\mathrm{tr}r(g)`$ uniformly on $`G`$ along $`\mathcal F`$, and put, for $`\eta\in I`$ and $`y\in\mathbb Z_\ell[G]`$,

```math
\mathcal E^{b,c}_\eta(y)=b\mathrm{tr}r^\#(y)-\sum_{i\in\iota_\eta}a_{\eta,i}c_{\eta,i}\mathrm{tr}\rho_{\eta,i}^\#(y)\in K.
```

By hypothesis 5, $`(1,\mathbf 1)`$ is admissible, where $`\mathbf 1`$ is the constant family $`1`$.

**Step 1: transfer of linear relations.**

*Claim 1 (uniform estimate on the group ring).* If $`(b,c)`$ is admissible and $`\varepsilon>0`$, then for $`\mathcal F`$-almost every $`\eta`$ one has $`|\mathcal E^{b,c}_\eta(y)|<\varepsilon`$ for every $`y\in\mathbb Z_\ell[G]`$.

*Proof.* By uniform convergence, for $`\mathcal F`$-almost every $`\eta`$ we have $`|\mathcal E^{b,c}_\eta([g])|<\varepsilon`$ for every $`g\in G`$. Fix such an $`\eta`$ and let $`y=\sum_{g\in S}y_g[g]`$ with $`S`$ finite and $`y_g\in\mathbb Z_\ell`$. Since $`r^\#`$, $`\rho^\#_{\eta,i}`$ and the trace are $`\mathbb Z_\ell`$-linear, $`\mathcal E^{b,c}_\eta(y)=\sum_{g\in S}y_g\,\mathcal E^{b,c}_\eta([g])`$. Each term has norm $`|y_g|\,|\mathcal E^{b,c}_\eta([g])|\le|\mathcal E^{b,c}_\eta([g])|<\varepsilon`$ because $`|y_g|\le1`$. By the ultrametric inequality the sum has norm $`<\varepsilon`$ (an empty sum is $`0`$). $`\square`$

*Claim 2 (transfer).* Let $`D`$ be a finite set and, for each $`l\in D`$, let $`(b_l,c_l)`$ be an admissible pair, $`c_l=(c_{l,\eta,i})`$. Let $`y_{\eta,l}\in\mathbb Z_\ell[G]`$ ($`\eta\in I`$, $`l\in D`$) and $`M\in\mathrm{Mat}_m(K)`$ satisfy

```math
\sum_{l\in D}c_{l,\eta,i}\,\rho_{\eta,i}^\#(y_{\eta,l})=0\quad(\eta\in I,\ i\in\iota_\eta),\qquad M=\sum_{l\in D}b_l\,r^\#(y_{\eta,l})\quad(\eta\in I).
```

Then $`M=0`$.

*Proof.* Taking $`\eta=\eta_0`$, $`M=\sum_lb_l\sum_g(y_{\eta_0,l})_g\,r(g)`$ lies in the $`K`$-span of $`r(G)`$. Fix $`g\in G`$. For every $`\eta`$, since $`r^\#(y[g])=r^\#(y)r(g)`$,

```math
\mathrm{tr}(Mr(g))=\sum_{l\in D}b_l\mathrm{tr}r^\#(y_{\eta,l}[g]),
```

and, multiplying the first relation on the right by $`\rho_{\eta,i}(g)`$, taking traces, multiplying by $`a_{\eta,i}`$ and summing over $`i`$,

```math
\sum_{l\in D}\sum_{i\in\iota_\eta}a_{\eta,i}c_{l,\eta,i}\mathrm{tr}\rho^\#_{\eta,i}(y_{\eta,l}[g])=\sum_{i\in\iota_\eta}a_{\eta,i}\mathrm{tr}\Bigl(\Bigl(\sum_{l\in D}c_{l,\eta,i}\rho^\#_{\eta,i}(y_{\eta,l})\Bigr)\rho_{\eta,i}(g)\Bigr)=0.
```

Subtracting, $`\mathrm{tr}(Mr(g))=\sum_{l\in D}\mathcal E^{b_l,c_l}_\eta(y_{\eta,l}[g])`$ for every $`\eta\in I`$. Let $`\varepsilon>0`$. By Claim 1 and since $`D`$ is finite, the set of $`\eta`$ with $`|\mathcal E^{b_l,c_l}_\eta(y)|<\varepsilon`$ for all $`l\in D`$ and all $`y`$ belongs to $`\mathcal F`$, hence is nonempty. For $`\eta`$ in it the ultrametric inequality gives $`|\mathrm{tr}(Mr(g))|<\varepsilon`$. Hence $`\mathrm{tr}(Mr(g))=0`$ for every $`g\in G`$, and the nondegeneracy of the trace form of $`r`$ gives $`M=0`$. $`\square`$

**Step 2: the clauses at $`v_A(\ell)=1`$.** Assume $`v_A(\ell)=1`$.

(a) Let $`s\in I_A`$. Apply Claim 2 with $`D=\{0\}`$, the admissible pair $`(1,\mathbf 1)`$, $`y_{\eta,0}=[s]-[1]`$ and $`M=r(s)-1=r^\#([s]-[1])`$. The first relation reads $`\rho_{\eta,i}(s)-1=0`$, which holds because each $`\rho_{\eta,i}`$ is good at $`A`$ (clause 1 of goodness). Hence $`r(s)=1`$. This is clause 1 of the goodness of $`r`$.

(b) Let $`s,N,P,(Q_{\eta,i})`$ be as in conclusion 3. Since $`\deg Q_{\eta,i}< N`$ and $`\deg P< N`$ (with the convention $`\deg0=0`$), every coefficient of index $`\ge N`$ of $`P`$ and of each $`Q_{\eta,i}`$ vanishes, so $`Q_{\eta,i}(\rho_{\eta,i}(s))=\sum_{l< N}[X^l]Q_{\eta,i}\,\rho_{\eta,i}(s)^l`$ and $`P(r(s))=\sum_{l< N}[X^l]P\,r(s)^l`$. Apply Claim 2 with $`D=\{0,\dots,N-1\}`$, the pairs $`b_l=[X^l]P`$, $`c_{l,\eta,i}=[X^l]Q_{\eta,i}`$ (admissible by the coefficientwise hypothesis of conclusion 3), $`y_{\eta,l}=[s]^l=[s^l]`$ and $`M=P(r(s))`$. The first relation is $`Q_{\eta,i}(\rho_{\eta,i}(s))=0`$, which is clause 1 of "$`Q_{\eta,i}`$ annihilates $`\rho_{\eta,i}`$ at $`(A,s)`$". Hence $`P(r(s))=0`$, which is clause 1 of "$`P`$ annihilates $`r`$ at $`(A,s)`$".

**Step 3: local set-up.** Fix an $`\ell`$-adic embedding $`L=(e_L,j)`$ inducing $`A`$, as in the [definition](../definitions/grh_induces_place.md); all remaining clauses quantify over such $`L`$, and they hold vacuously if there is none. Put $`\Delta=D_A\subseteq G`$, a [group](../definitions/grh_over_gp.md) over $`G_\ell`$ through $`j`$ (its image is open), and $`\chi=\chi_{\mathrm{cyc}}\circ j\colon\Delta\to\mathbb Z_\ell^\times`$. For a homomorphism $`\sigma\colon G\to\mathrm{GL}_J(K)`$ write $`\sigma|_\Delta`$ for the representation of $`\Delta`$ on $`K^J`$, $`h\cdot v=\sigma(h)v`$; jumps, crystallinity and Frobenius operators of $`\sigma|_\Delta`$ are taken with respect to $`j`$.

*Period rings.* Let $`A_*=A_{\max}`$ and $`B=B_{\max}`$ be [Colmez's rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), $`B`$ being the period ring in the definitions of [crystalline](../definitions/grh_is_crystalline.md) and [potentially crystalline](../definitions/grh_is_pot_crys.md). By [the inclusion theorem](../library/colmez_theorie_iwasawa_representations/assets/lib_amax_bmax_inclusions.md): (P1) the natural map $`\iota\colon A_*\to B`$ is injective; (P2) $`\varphi`$ and $`G_\ell`$ act on $`A_*`$ and $`B`$ by $`\mathbb Z_\ell`$-algebra endomorphisms and $`\iota(\varphi^n(g(a)))=\varphi^n(g(\iota a))`$; (P3) $`\varphi`$ commutes with $`G_\ell`$. Moreover $`\ell`$ is a unit of $`B`$, since $`B\supseteq A_*[1/\ell]`$. For a $`\mathbb Z_\ell`$-module $`T`$, put $`\iota_T=\iota\otimes1\colon A_*\otimes T\to B\otimes T`$ (tensor products over $`\mathbb Z_\ell`$). On a tensor product, bare $`\iota`$ abbreviates $`\iota_T`$ for the module in the second factor. For $`D\in\{A_*,B\}`$, $`n\in\mathbb N`$, $`g\in\Delta`$ and a $`\mathbb Z_\ell`$-linear $`f\colon T\to T`$, let $`D_{n,g}(f)`$ be the $`\mathbb Z_\ell`$-linear endomorphism $`x\otimes t\mapsto\varphi^n(j(g)(x))\otimes f(t)`$ of $`D\otimes T`$. On simple tensors one checks: $`\iota_T\circ D_{n,g}(f)=D_{n,g}(f)\circ\iota_T`$ (by (P2)); $`D_{n,g}(f)\circ D_{n',g'}(f')=D_{n+n',gg'}(ff')`$ (by (P3) and $`j(g)j(g')=j(gg')`$); and for a $`\mathbb Z_\ell`$-linear $`i\colon T\to T'`$, $`(1\otimes i)\circ\iota_T=\iota_{T'}\circ(1\otimes i)`$, and $`(1\otimes i)\circ D_{n,g}(f)=D_{n,g}(f')\circ(1\otimes i)`$ whenever $`i\circ f=f'\circ i`$. For a representation $`\sigma`$ of $`\Delta`$ on $`T`$ we abbreviate $`D_{n,g}=D_{n,g}(\sigma(g))`$ when $`\sigma`$ is clear; so the [fixed periods](../definitions/grh_fixed_periods.md) (for all $`g\in\Delta`$, or for $`j(g)`$ near $`1`$ in the case of [potentially crystalline periods](../definitions/grh_dpcris.md) $`D_{\mathrm{pcris}}`$) are the $`x`$ with $`D_{0,g}x=x`$, and $`\beta_{s,k}`$ is the [linear Frobenius](../definitions/grh_linear_frob.md), a chosen $`B`$-linear endomorphism of $`B\otimes T`$ agreeing with $`D_{k,s}`$ on $`D_{\mathrm{pcris}}`$ whenever such a $`B`$-linear extension exists (and arbitrary otherwise). When $`\sigma`$ is potentially crystalline and $`(j(s),k)`$ is a Weil pair, [the action of the linear Frobenius on potentially crystalline periods](grh_linear_frob_apply.md) guarantees that $`\beta_{s,k}`$ agrees with $`D_{k,s}`$ on $`D_{\mathrm{pcris}}`$.

*Claim 3 (Galois conjugation).* (a) For every $`\mathbb Z_\ell`$-algebra homomorphism $`\gamma\colon K\to\mathbb C_\ell`$ there is $`g\in G_\ell`$ with $`\gamma=\kappa\circ g`$. (b) If $`\gamma=\kappa\circ g`$ with $`g\in G_\ell`$, then $`|\gamma(x)|=|x|`$ for all $`x\in K`$.

*Proof.* (a) $`\gamma`$ is a field homomorphism fixing $`\mathbb Z_\ell`$, hence $`\mathbb Q_\ell=\mathbb Z_\ell[1/\ell]`$. Each $`x\in K`$ is a root of a monic $`f\in\mathbb Q_\ell[X]`$, which splits in $`K`$ as $`\prod_k(X-x_k)`$; then $`\gamma(x)`$ is a root of $`f=\prod_k(X-\kappa(x_k))`$ in the field $`\mathbb C_\ell`$, so $`\gamma(x)=\kappa(x_k)`$ for some $`k`$. Hence $`\gamma(K)\subseteq\kappa(K)`$, and $`g=\kappa^{-1}\circ\gamma`$ is an injective $`\mathbb Q_\ell`$-algebra endomorphism of $`K`$. It is surjective: for $`y\in K`$ with minimal polynomial $`f`$, $`g`$ maps the finite set of roots of $`f`$ in $`K`$ injectively into itself, hence onto it, so $`y`$ is in the image. Thus $`g\in G_\ell`$. (b) Every $`g\in G_\ell`$ is isometric on $`K`$, since it extends to an isometric automorphism of $`\mathbb C_\ell`$ by [the continuity theorem for the Galois action](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_cp_cyclotomic.md) on $`\mathbb C_\ell`$, and $`\kappa`$ is isometric. $`\square`$

*Claim 4 (cyclotomic twists).* Let $`\Lambda`$ be a commutative $`\mathbb Z_\ell`$-algebra, $`T`$ a $`\Lambda`$-module with compatible $`\mathbb Z_\ell`$-structure, $`c\in\mathbb Z`$, and $`\rho',\sigma'`$ $`\Lambda`$-linear representations of $`\Delta`$ on $`T`$ with $`\sigma'(g)x=\chi(g)^c\rho'(g)x`$ for all $`g\in\Delta`$, $`x\in T`$. Then: (a) $`\mathrm{jump}(\sigma',\gamma,u-c)=\mathrm{jump}(\rho',\gamma,u)`$ for every $`\mathbb Z_\ell`$-algebra homomorphism $`\gamma\colon\Lambda\to\mathbb C_\ell`$ and $`u\in\mathbb Z`$; (b) if $`\rho'`$ is crystalline, so is $`\sigma'`$; (c) if $`\rho'`$ is potentially crystalline, so is $`\sigma'`$; (d) if $`\rho'`$ is potentially crystalline, $`s\in\Delta`$ and $`(j(s),k)`$ is a Weil pair, then $`\beta_{s,k}(\sigma')=\ell^{-kc}\beta_{s,k}(\rho')`$ on $`B\otimes T`$.

*Proof.* (a) Let $`f\colon T\to\mathbb C_\ell`$ be $`\gamma`$-semilinear. For $`\lambda\in\mathbb Z_\ell`$, $`f(\lambda y)=\gamma(\lambda\cdot1_\Lambda)f(y)=\lambda f(y)`$, since $`\gamma`$ is a $`\mathbb Z_\ell`$-algebra map. Hence $`f(\sigma'(g)x)=\chi(g)^cf(\rho'(g)x)`$, and, multiplying by the unit $`\chi(g)^{\pm c}`$, the identity $`f(\rho'(g)x)=\chi(g)^{-u}j(g)(f(x))`$ holds for a given $`g`$ if and only if $`f(\sigma'(g)x)=\chi(g)^{-(u-c)}j(g)(f(x))`$ does. So the [spaces of Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md) $`\mathrm{HT}_u(\rho',\gamma)`$ and $`\mathrm{HT}_{u-c}(\sigma',\gamma)`$ coincide, and so do their dimensions. (b), (c) Let $`t,P\in B^\times`$ be given by [the Tate-twist unit lemma](grh_exists_tate_twist_unit.md). With $`n=0`$ it gives $`D_{0,g}(\sigma'(g))(ty)=t\,D_{0,g}(\rho'(g))(y)`$. So if $`y`$ is fixed by $`D_{0,g}(\rho'(g))`$ for all $`g\in\Delta`$ (respectively, for some neighborhood $`U`$ of $`1`$ in $`G_\ell`$, for every $`g\in\Delta`$ with $`j(g)\in U`$), then $`ty`$ is fixed by $`D_{0,g}(\sigma'(g))`$ for the same $`g`$. Hence the $`B`$-span of the fixed periods of $`\sigma'`$ contains $`t`$ times that of $`\rho'`$, which is $`t(B\otimes T)=B\otimes T`$ because $`t`$ is a unit. (d) By (c) $`\sigma'`$ is potentially crystalline. Let $`y\in D_{\mathrm{pcris}}(\rho')`$; the proof of (c) gives $`ty\in D_{\mathrm{pcris}}(\sigma')`$. By [the action of the linear Frobenius on potentially crystalline periods](grh_linear_frob_apply.md), applied to $`\sigma'`$ and to $`\rho'`$, and the lemma with $`n=k`$, $`g=s`$,

```math
t\,\beta_{s,k}(\sigma')(y)=\beta_{s,k}(\sigma')(ty)=D_{k,s}(\sigma'(s))(ty)=tP^{-kc}D_{k,s}(\rho'(s))(y)=tP^{-kc}\beta_{s,k}(\rho')(y).
```

Cancelling the unit $`t`$ and using $`P=\ell`$ gives $`\beta_{s,k}(\sigma')(y)=\ell^{-kc}\beta_{s,k}(\rho')(y)`$. Both sides are $`B`$-linear in $`y`$ and agree on $`D_{\mathrm{pcris}}(\rho')`$, which spans $`B\otimes T`$ over $`B`$; so they are equal. $`\square`$

Note also that a crystalline representation is potentially crystalline: a period fixed by all of $`\Delta`$ is fixed by those $`g`$ with $`j(g)\in G_\ell`$, and $`G_\ell`$ is a neighborhood of $`1`$.

**Step 4: finite quotients of the group ring.** The group $`G=\mathrm{Gal}(\Omega/E)`$ is compact in the Krull topology by [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md). For $`\eta\in I`$ let $`\iota_\eta^+=\{*\}\sqcup\iota_\eta`$ and put $`\sigma_{\eta,*}=r`$, $`\sigma_{\eta,i}=\rho_{\eta,i}`$, with index sets $`m_{\eta,*}=m`$, $`m_{\eta,i}`$; all are continuous. [The finite group-ring quotient lemma](grh_exists_finite_group_ring_quotient.md), applied to $`G`$, $`\Delta`$ and the finite family $`(\sigma_{\eta,o})_{o\in\iota_\eta^+}`$, gives a $`\mathbb Z_\ell`$-algebra $`T_\eta`$, free of finite rank over $`\mathbb Z_\ell`$, a surjective $`\mathbb Z_\ell`$-algebra homomorphism $`q_\eta\colon\mathbb Z_\ell[G]\to T_\eta`$ and $`\mathbb Z_\ell`$-algebra homomorphisms $`u_{\eta,o}\colon T_\eta\to\mathrm{Mat}_{m_{\eta,o}}(K)`$ with $`u_{\eta,o}\circ q_\eta=\sigma_{\eta,o}^\#`$, and property 5 of that lemma. For a monoid homomorphism $`w\colon\Delta\to\mathbb Z_\ell[G]`$ let $`\lambda^w_\eta`$ be the representation of $`\Delta`$ on $`T_\eta`$ by $`\lambda^w_\eta(h)x=q_\eta(w(h))x`$. For $`v\in K^{m_{\eta,o}}`$ let $`i_{\eta,o,v}\colon T_\eta\to K^{m_{\eta,o}}`$, $`x\mapsto u_{\eta,o}(x)v`$. It is $`\mathbb Z_\ell`$-linear, $`i_{\eta,o,v}(1)=v`$ because $`u_{\eta,o}(1)=1`$, and

```math
i_{\eta,o,v}(\lambda^w_\eta(h)x)=u_{\eta,o}(q_\eta(w(h)))u_{\eta,o}(x)v=\sigma^\#_{\eta,o}(w(h))\,i_{\eta,o,v}(x)\qquad(h\in\Delta,\ x\in T_\eta).\qquad\text{(4.1)}
```

**Step 5: a uniform bound for the jumps.** Let $`w_0(h)=[h]`$ for $`h\in\Delta`$, so that $`\sigma^\#_{\eta,o}(w_0(h))=\sigma_{\eta,o}(h)`$. Throughout Steps 5 and 6, for an integer $`k\in\mathbb Z`$ we write $`|k|\in\mathbb N`$ for its ordinary absolute value.

*Claim 5.* For each $`\eta\in I`$ there is $`a_\eta\in\mathbb N`$ such that $`\mathrm{jump}(\sigma_{\eta,o}|_\Delta,\gamma,k)=0`$ for every $`o\in\iota_\eta^+`$, every $`\mathbb Z_\ell`$-algebra homomorphism $`\gamma\colon K\to\mathbb C_\ell`$ and every $`k\in\mathbb Z`$ with $`|k|>a_\eta`$.

*Proof.* Let $`\gamma_0\colon\mathbb Z_\ell\to\mathbb C_\ell`$ be the structure map (the only $`\mathbb Z_\ell`$-algebra homomorphism). Since $`T_\eta`$ is finitely generated over $`\mathbb Z_\ell`$, [the jump bound](grh_exists_jump_bound.md) gives $`a_\eta`$ with $`\mathrm{jump}(\lambda^{w_0}_\eta,\gamma_0,k)=0`$ for $`|k|>a_\eta`$. Fix such $`k`$, and $`o,\gamma`$. By [the vanishing criterion](grh_jump_eq_zero_iff.md) every element of $`\mathrm{HT}_k(\lambda^{w_0}_\eta,\gamma_0)`$ is zero. Let $`f\in\mathrm{HT}_k(\sigma_{\eta,o}|_\Delta,\gamma)`$ and $`v\in K^{m_{\eta,o}}`$. The map $`f\circ i_{\eta,o,v}\colon T_\eta\to\mathbb C_\ell`$ is additive and $`\gamma_0`$-semilinear, because $`f(\lambda v')=\gamma(\lambda)f(v')=\lambda f(v')`$ for $`\lambda\in\mathbb Z_\ell`$. By (4.1) with $`w=w_0`$, for $`x\in T_\eta`$ and all $`h`$ with $`j(h)`$ in the neighborhood attached to $`f`$ and the vector $`i_{\eta,o,v}(x)`$,

```math
f(i_{\eta,o,v}(\lambda^{w_0}_\eta(h)x))=f(\sigma_{\eta,o}(h)i_{\eta,o,v}(x))=\chi(h)^{-k}j(h)\bigl(f(i_{\eta,o,v}(x))\bigr).
```

So $`f\circ i_{\eta,o,v}\in\mathrm{HT}_k(\lambda^{w_0}_\eta,\gamma_0)`$, hence it is zero, and $`f(v)=f(i_{\eta,o,v}(1))=0`$. As $`v`$ is arbitrary, $`f=0`$. Thus $`\mathrm{HT}_k(\sigma_{\eta,o}|_\Delta,\gamma)=0`$ and its dimension is $`0`$. $`\square`$

Now choose $`d\in\mathbb N`$ such that

```math
\mathrm{jump}(\sigma_{\eta,o}|_\Delta,\gamma,k)\ne0\implies|k|\le d\qquad\bigl(\eta\in I,\ o\in\iota_\eta^+,\ \gamma\in\mathrm{Hom}_{\mathbb Z_\ell\text{-alg}}(K,\mathbb C_\ell),\ k\in\mathbb Z\bigr).\qquad\text{(5.1)}
```

If $`I`$ is finite, take $`d=\max_\eta a_\eta`$ ($`I`$ is nonempty). Otherwise, by hypothesis 4, every $`\rho_{\eta,i}`$ has Hodge–Tate jumps $`J`$ at $`A`$. The set $`\mathrm{Hom}(E,\mathbb C)`$ of ring homomorphisms is finite (each is determined by the image of a primitive element of $`E/\mathbb Q`$, which must be one of the finitely many complex roots of its minimal polynomial), and each $`J(\tau)`$ is a finite multiset; so $`S_J=\bigcup_\tau\mathrm{supp}J(\tau)`$ is a finite set of integers. Take $`d=\max\bigl(\{a_{\eta_0}\}\cup\{|k|:k\in S_J\}\bigr)\in\mathbb N`$; this set is finite and nonempty because it contains $`a_{\eta_0}`$. Then (5.1) holds: for $`o=*`$ the representation is $`r|_\Delta`$ for every $`\eta`$, so Claim 5 at $`\eta_0`$ gives $`|k|\le a_{\eta_0}\le d`$; for $`o=i\in\iota_\eta`$ and any $`\gamma\in\mathrm{Hom}_{\mathbb Z_\ell\text{-alg}}(K,\mathbb C_\ell)`$, Claim 3(a) gives $`g\in G_\ell`$ with $`\gamma=\kappa\circ g`$, and then hypothesis 4 gives $`\mathrm{jump}(\rho_{\eta,i}|_\Delta,\gamma,k)=\mathrm{mult}_{J(\tau)}(k)`$ with $`\tau=\iota_\ell^{-1}\circ g^{-1}\circ e_L|_E`$, which vanishes unless $`k\in S_J`$ (in particular, when $`S_J`$ is empty all these approximating jumps vanish), and for $`k\in S_J`$ we have $`|k|\le d`$.

**Step 6: twisting, and crystallinity of $`r`$.** Define $`\alpha\colon\Delta\to\mathbb Z_\ell[G]`$ by $`\alpha(h)=\chi(h)^{-d}[h]`$; it is a monoid homomorphism because $`\chi`$ is a homomorphism and scalars are central. Put $`\widetilde\sigma_{\eta,o}(h)=\sigma^\#_{\eta,o}(\alpha(h))=\chi(h)^{-d}\sigma_{\eta,o}(h)`$, a $`K`$-linear representation of $`\Delta`$ on $`K^{m_{\eta,o}}`$, and $`\lambda_\eta=\lambda^\alpha_\eta`$. Note $`\widetilde\sigma_{\eta,*}=\widetilde r`$ does not depend on $`\eta`$.

*Claim 6.* If $`\sigma_{\eta,o}|_\Delta`$ is crystalline, then $`\widetilde\sigma_{\eta,o}`$ is crystalline and all its jumps lie in $`[0,2d]`$: $`\mathrm{jump}(\widetilde\sigma_{\eta,o},\gamma,k)\ne0`$ implies $`0\le k\le2d`$, for every $`\gamma`$ and $`k`$.

*Proof.* Claim 4(b) with $`c=-d`$ gives crystallinity. Claim 4(a) with $`c=-d`$, $`u=k-d`$ gives $`\mathrm{jump}(\widetilde\sigma_{\eta,o},\gamma,k)=\mathrm{jump}(\sigma_{\eta,o}|_\Delta,\gamma,k-d)`$; if this is nonzero, (5.1) gives $`|k-d|\le d`$, i.e. $`0\le k\le2d`$. $`\square`$

Each $`\rho_{\eta,i}|_\Delta`$ is crystalline, by clause 2 of the goodness of $`\rho_{\eta,i}`$ at $`A`$ for the embedding $`L`$. By Claim 6, every $`\widetilde\rho_{\eta,i}`$ is crystalline with jumps in $`[0,2d]`$. Apply [the crystallinity theorem for trace limits](grh_is_crystalline_of_trace_limit.md) with the compact group $`G`$, $`\Delta`$, $`w=\alpha`$, $`h=2d`$, $`X=r`$ (continuous, with nondegenerate trace form), and $`X_{\eta,x}=\rho_{\eta,x}`$ (continuous). Its third hypothesis holds: given $`\varepsilon>0`$, Claim 1 for $`(1,\mathbf 1)`$ gives a nonempty set in $`\mathcal F`$; pick $`\eta`$ in it. If $`\rho^\#_{\eta,x}(y)=0`$ for all $`x`$, then $`|\mathrm{tr}r^\#(y)|=|\mathcal E^{1,\mathbf 1}_\eta(y)|<\varepsilon`$. Hence $`\widetilde r`$ is crystalline. Since $`r(h)=\chi(h)^d\widetilde r(h)`$, Claim 4(b) with $`c=d`$ shows that $`r|_\Delta`$ is crystalline. As $`L`$ was arbitrary, together with Step 2(a) this proves **conclusion 1**: $`r`$ is good at $`A`$.

Now every $`\sigma_{\eta,o}|_\Delta`$ is crystalline, so by Claim 6 every $`\widetilde\sigma_{\eta,o}`$ is crystalline with jumps in $`[0,2d]`$, that is, $`\widetilde\sigma_{\eta,o}=(\sigma_{\eta,o})_{\alpha}`$ is crystalline up to $`2d`$ for all $`o\in\iota_\eta^+`$. By property 5 of Step 4, $`\lambda_\eta`$ is crystalline with jumps in $`[0,2d]`$ for every $`\eta`$; in particular it is potentially crystalline. By (4.1), each $`i_{\eta,o,v}`$ intertwines $`\lambda_\eta`$ with $`\widetilde\sigma_{\eta,o}`$ for all $`h\in\Delta`$.

**Step 7: conclusion 2.** Fix $`\gamma\colon K\to\mathbb C_\ell`$ a $`\mathbb Z_\ell`$-algebra homomorphism and $`g\in G_\ell`$ with $`\gamma=\kappa\circ g`$, and $`u\in\mathbb Z`$. Put $`\tau=\iota_\ell^{-1}\circ g^{-1}\circ e_L|_E`$ and

```math
\nu=\mathrm{jump}(r|_\Delta,\gamma,u),\qquad x_{\eta,i}=\mathrm{jump}(\rho_{\eta,i}|_\Delta,\gamma,u).
```

By hypothesis 3, $`R'(\mathrm{mult}_{J'_{\eta,i}(\tau)}(u),x_{\eta,i})`$ for all $`\eta,i`$. By hypothesis 6 it suffices to show that $`\sum_ia_{\eta,i}x_{\eta,i}\to\nu`$ in $`K`$ along $`\mathcal F`$; then $`R(\mathrm{mult}_{J(\tau)}(u),\nu)`$, which is conclusion 2 at $`(L,\gamma,g,u)`$.

Let $`t\in\mathbb C_\ell`$ be given by [the uniform trace formula](grh_exists_uniform_trace_sum_eq_jump.md) for $`\Gamma=\Delta`$, $`n=2d`$ and the weight $`u+d`$. For each $`\eta`$ fix a $`\mathbb Z_\ell`$-basis $`(\epsilon_{\eta,s})_{s\in S_\eta}`$ of $`T_\eta`$. As $`\lambda_\eta`$ is crystalline with jumps in $`[0,2d]`$, the formula, applied with $`x=1\in T_\eta`$, gives $`z_{\eta,s}\in\mathbb C_\ell`$ with $`|z_{\eta,s}|\le1`$. Apply it to $`o\in\iota_\eta^+`$, the homomorphism $`\widetilde\sigma_{\eta,o}`$ (potentially crystalline), and $`u_{\eta,o}`$ viewed as a $`\mathbb Z_\ell`$-linear map $`T_\eta\to\mathrm{Mat}_{m_{\eta,o}}(K)`$. Its hypotheses hold: $`u_{\eta,o}(\lambda_\eta(h)y)=\widetilde\sigma_{\eta,o}(h)u_{\eta,o}(y)`$ by multiplicativity, and $`u_{\eta,o}(1)=1`$. Choose $`y_{\eta,s}\in\mathbb Z_\ell[G]`$ with $`q_\eta(y_{\eta,s})=\epsilon_{\eta,s}`$ ($`q_\eta`$ is surjective), so that $`u_{\eta,o}(\epsilon_{\eta,s})=\sigma^\#_{\eta,o}(y_{\eta,s})`$. By Claim 4(a) with $`c=-d`$, $`\mathrm{jump}(\widetilde\sigma_{\eta,o},\gamma,u+d)=\mathrm{jump}(\sigma_{\eta,o}|_\Delta,\gamma,u)`$. Hence, in $`\mathbb C_\ell`$,

```math
\nu=t\sum_{s\in S_\eta}z_{\eta,s}\gamma\bigl(\mathrm{tr}r^\#(y_{\eta,s})\bigr),\qquad x_{\eta,i}=t\sum_{s\in S_\eta}z_{\eta,s}\gamma\bigl(\mathrm{tr}\rho^\#_{\eta,i}(y_{\eta,s})\bigr).
```

Since $`\gamma`$ is a ring homomorphism, it fixes natural numbers, and so

```math
\gamma\Bigl(\nu-\sum_{i\in\iota_\eta}a_{\eta,i}x_{\eta,i}\Bigr)=t\sum_{s\in S_\eta}z_{\eta,s}\,\gamma\bigl(\mathcal E^{1,\mathbf 1}_\eta(y_{\eta,s})\bigr).
```

Let $`\varepsilon>0`$ and choose $`\delta>0`$ with $`|t|\delta<\varepsilon`$. By Claim 1, for $`\mathcal F`$-almost every $`\eta`$, $`|\mathcal E^{1,\mathbf 1}_\eta(y)|<\delta`$ for all $`y`$. For such $`\eta`$, Claim 3(b), $`|z_{\eta,s}|\le1`$ and the ultrametric inequality give

```math
\Bigl|\nu-\sum_ia_{\eta,i}x_{\eta,i}\Bigr|=\Bigl|\gamma\Bigl(\nu-\sum_ia_{\eta,i}x_{\eta,i}\Bigr)\Bigr|\le|t|\max_{s}\bigl|\mathcal E^{1,\mathbf 1}_\eta(y_{\eta,s})\bigr|\le|t|\delta<\varepsilon
```

(the maximum over an empty set being $`0`$). Hence $`\sum_ia_{\eta,i}x_{\eta,i}\to\nu`$ along $`\mathcal F`$, and **conclusion 2** follows.

**Step 8: the local part of conclusion 3.** Let $`s,N,P,(Q_{\eta,i})`$ be as in conclusion 3, let $`s\in\Delta`$, and let $`k\in\mathbb N`$ with $`(j(s),k)`$ a Weil pair. We must show that $`r|_\Delta`$ is potentially crystalline and $`P(\beta)=0`$, where $`\beta=\beta_{s,k}(r|_\Delta)`$ and $`P(\beta)=\sum_l\mathrm L_{[X^l]P}\circ\beta^l`$, $`\mathrm L_a(b\otimes x)=b\otimes ax`$ (the definition of [annihilation](../definitions/grh_is_killed_by.md)). Potential crystallinity holds by Step 6. Write $`\beta_{\eta,o}=\beta_{s,k}(\sigma_{\eta,o}|_\Delta)`$, $`\widetilde\beta_{\eta,o}=\beta_{s,k}(\widetilde\sigma_{\eta,o})`$ and $`\beta^T_\eta=\beta_{s,k}(\lambda_\eta)`$. By Claim 4(d) with $`c=-d`$,

```math
\widetilde\beta_{\eta,o}=\ell^{kd}\beta_{\eta,o}.\qquad\text{(8.1)}
```

*Integral periods.* By [the uniform period bound](grh_uniform_period_bound.md) for $`\Gamma=\Delta`$ and $`h=2d`$ there is $`\delta_0\in A_*`$ with $`\iota(\delta_0)`$ a unit of $`B`$; since $`\lambda_\eta`$ is crystalline with jumps in $`[0,2d]`$ and $`T_\eta`$ has a finite basis, $`\delta_0\otimes1\in\mathrm{span}_{A_*}\Phi_\eta`$, where $`\Phi_\eta\subseteq A_*\otimes T_\eta`$ is the set of periods fixed by $`D_{0,h}(\lambda_\eta(h))`$ for all $`h\in\Delta`$. Let $`\Psi_\eta=D_{k,s}(\lambda_\eta(s))`$ on $`A_*\otimes T_\eta`$.

*Claim 7.* (a) $`\Psi_\eta(\Phi_\eta)\subseteq\Phi_\eta`$. (b) $`(\beta^T_\eta)^b(\iota_{T_\eta}x)=\iota_{T_\eta}(\Psi_\eta^bx)`$ for $`x\in\Phi_\eta`$ and $`b\in\mathbb N`$. (c) For every $`y\in\mathrm{span}_{A_*}\Phi_\eta`$ and $`b\in\mathbb N`$, $`(\beta^T_\eta)^b(\iota_{T_\eta}y)\in\iota_{T_\eta}(A_*\otimes T_\eta)`$.

*Proof.* (a) For $`x\in\Phi_\eta`$ and $`h\in\Delta`$, by the composition rule of Step 3, $`D_{0,h}\Psi_\eta x=D_{k,hs}x=D_{k,s}D_{0,s^{-1}hs}x=\Psi_\eta x`$, because $`s^{-1}hs\in\Delta`$ fixes $`x`$. (b) For $`x\in\Phi_\eta`$, $`\iota_{T_\eta}x`$ is fixed by every $`D_{0,h}`$ on $`B\otimes T_\eta`$ (equivariance of $`\iota_{T_\eta}`$), so it lies in $`D_{\mathrm{pcris}}(\lambda_\eta)`$. By [the action of the linear Frobenius on potentially crystalline periods](grh_linear_frob_apply.md), $`\beta^T_\eta(\iota_{T_\eta}x)=D_{k,s}(\iota_{T_\eta}x)=\iota_{T_\eta}(\Psi_\eta x)`$. Induction on $`b`$, using (a), gives (b). (c) Write $`y=\sum_rc_rx_r`$ with $`c_r\in A_*`$, $`x_r\in\Phi_\eta`$. Then $`\iota_{T_\eta}y=\sum_r\iota(c_r)\iota_{T_\eta}x_r`$, and by $`B`$-linearity and (b), $`(\beta^T_\eta)^b(\iota_{T_\eta}y)=\sum_r\iota(c_r)\iota_{T_\eta}(\Psi^b_\eta x_r)=\iota_{T_\eta}\bigl(\sum_rc_r\Psi^b_\eta x_r\bigr)`$. $`\square`$

By Claim 7(c), for each $`\eta`$ and $`0\le b< N`$ choose $`Y_{\eta,b}\in A_*\otimes T_\eta`$ with

```math
\iota_{T_\eta}(Y_{\eta,b})=\ell^{kd(N-b)}(\beta^T_\eta)^b\bigl(\iota(\delta_0)\otimes1\bigr)\qquad\text{(8.2)}
```

(multiply an element given by Claim 7(c) by the integer $`\ell^{kd(N-b)}`$).

*Claim 8 (intertwining).* For $`\eta`$, $`o`$, $`v\in K^{m_{\eta,o}}`$ and $`b\in\mathbb N`$: $`(1\otimes i_{\eta,o,v})\circ(\beta^T_\eta)^b=\widetilde\beta_{\eta,o}^{\,b}\circ(1\otimes i_{\eta,o,v})`$ on $`B\otimes T_\eta`$.

*Proof.* $`\lambda_\eta`$ and $`\widetilde\sigma_{\eta,o}`$ are potentially crystalline, $`(j(s),k)`$ is a Weil pair, and $`i_{\eta,o,v}`$ intertwines them for every $`h\in\Delta`$ (Step 6). So [base change of the linear Frobenius](grh_base_change_linear_frob.md) gives the case $`b=1`$, and induction gives all $`b`$. $`\square`$

For $`H\in K[X]`$ with $`\deg H< N`$ and $`v\in K^{m_{\eta,o}}`$ define

```math
\mathcal M_{\eta,o}(H,v)=\sum_{b=0}^{N-1}\bigl(1\otimes([X^b]H\cdot i_{\eta,o,v})\bigr)(Y_{\eta,b})\in A_*\otimes K^{m_{\eta,o}}.
```

*Claim 9.* (a) $`\iota_{K^{m_{\eta,o}}}\bigl(\mathcal M_{\eta,o}(H,v)\bigr)=\iota(\delta_0)\,\ell^{kdN}\,H(\beta_{\eta,o})(1\otimes v)`$. (b) For every $`\mathbb Z_\ell`$-linear $`f\colon A_*\to\mathbb Z_\ell`$, writing $`f_W\colon A_*\otimes W\to W`$, $`a\otimes x\mapsto f(a)x`$, and choosing $`y^f_{\eta,b}\in\mathbb Z_\ell[G]`$ with $`q_\eta(y^f_{\eta,b})=f_{T_\eta}(Y_{\eta,b})`$, one has $`f_{K^{m_{\eta,o}}}\bigl(\mathcal M_{\eta,o}(H,v)\bigr)=\bigl(\sum_{b< N}[X^b]H\,\sigma^\#_{\eta,o}(y^f_{\eta,b})\bigr)v`$.

*Proof.* (a) We have $`1\otimes([X^b]H\cdot i)=\mathrm L_{[X^b]H}\circ(1\otimes i)`$ with $`i=i_{\eta,o,v}`$, and $`(1\otimes i)\circ\iota_{T_\eta}=\iota\circ(1\otimes i)`$. By (8.2), Claim 8, $`(1\otimes i)(\iota(\delta_0)\otimes1)=\iota(\delta_0)\otimes v`$, (8.1) and $`B`$-linearity,

```math
\iota\bigl((1\otimes[X^b]H\,i)(Y_{\eta,b})\bigr)=\ell^{kd(N-b)}\mathrm L_{[X^b]H}\widetilde\beta^{\,b}_{\eta,o}\bigl(\iota(\delta_0)(1\otimes v)\bigr)=\iota(\delta_0)\ell^{kdN}\mathrm L_{[X^b]H}\beta^b_{\eta,o}(1\otimes v).
```

Summing over $`b< N`$ and using $`[X^b]H=0`$ for $`b\ge N`$ gives (a). (b) On simple tensors, $`f_{W'}\circ(1\otimes g)=g\circ f_W`$ for $`\mathbb Z_\ell`$-linear $`g\colon W\to W'`$; hence $`f(\mathcal M_{\eta,o}(H,v))=\sum_b[X^b]H\,u_{\eta,o}(f_{T_\eta}(Y_{\eta,b}))v=\sum_b[X^b]H\,u_{\eta,o}(q_\eta(y^f_{\eta,b}))v`$, and $`u_{\eta,o}\circ q_\eta=\sigma^\#_{\eta,o}`$. $`\square`$

*Claim 10 (injectivity).* For a $`K`$-vector space $`V`$, the map $`\iota_V\colon A_*\otimes V\to B\otimes V`$ is injective.

*Proof.* $`\iota`$ is injective by (P1). $`V`$ is a direct sum of copies of $`\mathbb Q_\ell`$ as a $`\mathbb Z_\ell`$-module (choose a $`\mathbb Q_\ell`$-basis), and $`\mathbb Q_\ell`$, a localization of $`\mathbb Z_\ell`$, is flat; so $`V`$ is flat over $`\mathbb Z_\ell`$ and $`\iota\otimes1_V`$ is injective. $`\square`$

*Claim 11 (coordinates separate).* Let $`V`$ be a torsion-free $`\mathbb Z_\ell`$-module and $`Z\in A_*\otimes V`$. If $`f_V(Z)=0`$ for every $`\mathbb Z_\ell`$-linear $`f\colon A_*\to\mathbb Z_\ell`$, then $`Z=0`$.

*Proof.* First, the $`\mathbb Z_\ell`$-linear forms on $`A_*`$ separate points. The ideal $`\ell\mathbb Z_\ell`$ is maximal and $`\mathbb Z_\ell`$ is $`\ell`$-adically complete, so [the adic basis lemma](grh_nonempty_adic_basis.md) gives $`b_i\in A_*`$ and $`\mathbb Z_\ell`$-linear $`\lambda_i\colon A_*\to\mathbb Z_\ell`$ ($`i\in\mathcal J`$) with properties 1 and 2. Let $`N_0`$ be the $`\mathbb Z_\ell`$-span of the $`b_i`$; property 1 says $`A_*=N_0+\ell A_*`$, and by induction $`A_*=N_0+\ell^nA_*`$ for all $`n`$ (as $`\ell N_0\subseteq N_0`$). Let $`a\in A_*`$ with $`\lambda_i(a)=0`$ for all $`i`$, and let $`n\in\mathbb N`$. Write $`a=\sum_if_ib_i+\ell^nz`$ with $`f`$ finitely supported. Applying $`\lambda_j`$ and property 2 gives $`0=f_j+\ell^n\lambda_j(z)`$, so $`\sum_if_ib_i=\ell^n\bigl(-\sum_{i\in\mathrm{supp}f}\lambda_i(z)b_i\bigr)`$ and $`a\in\ell^nA_*`$. As $`A_*`$ is the inverse limit of the rings $`A'/\ell^nA'`$ with $`A'=A_{\inf}[\xi/\ell]`$ ([definition](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md)), an element of $`\bigcap_n\ell^nA_*`$ has zero image in every $`A'/\ell^nA'`$, hence is $`0`$. So $`a=0`$. Now write $`Z=\sum_{r=1}^Ra_r\otimes x_r`$. The $`\mathbb Z_\ell`$-span $`W`$ of $`x_1,\dots,x_R`$ is finitely generated and torsion-free over the principal ideal domain $`\mathbb Z_\ell`$, hence free with a basis $`w_1,\dots,w_n`$. Writing $`x_r=\sum_lc_{rl}w_l`$ gives $`Z=\sum_la'_l\otimes w_l`$ with $`a'_l=\sum_rc_{rl}a_r`$. For each $`i`$, $`0=(\lambda_i)_V(Z)=\sum_l\lambda_i(a'_l)w_l`$, and the $`w_l`$ are linearly independent in $`V`$, so $`\lambda_i(a'_l)=0`$ for all $`i,l`$. Hence every $`a'_l=0`$ and $`Z=0`$. $`\square`$

*Conclusion.* Fix a $`\mathbb Z_\ell`$-linear $`f\colon A_*\to\mathbb Z_\ell`$ and the lifts $`y^f_{\eta,b}`$ of Claim 9(b).

(i) For $`i\in\iota_\eta`$ and $`v\in K^{m_{\eta,i}}`$: by clause 2 of "$`Q_{\eta,i}`$ annihilates $`\rho_{\eta,i}`$ at $`(A,s)`$" for $`L`$, $`k`$, $`Q_{\eta,i}(\beta_{\eta,i})=0`$. By Claim 9(a), $`\iota(\mathcal M_{\eta,i}(Q_{\eta,i},v))=0`$, so $`\mathcal M_{\eta,i}(Q_{\eta,i},v)=0`$ by Claim 10, and Claim 9(b) gives $`\bigl(\sum_{b< N}[X^b]Q_{\eta,i}\,\rho^\#_{\eta,i}(y^f_{\eta,b})\bigr)v=0`$. As $`v`$ is arbitrary, $`\sum_{b< N}[X^b]Q_{\eta,i}\,\rho^\#_{\eta,i}(y^f_{\eta,b})=0`$.

(ii) For $`v\in K^m`$: the right side of Claim 9(a) for $`o=*`$, $`H=P`$ does not depend on $`\eta`$, since $`\sigma_{\eta,*}|_\Delta=r|_\Delta`$. By Claim 10, $`\mathcal M_{\eta,*}(P,v)=\mathcal M_{\eta_0,*}(P,v)`$ for all $`\eta`$, and Claim 9(b) gives $`\bigl(\sum_{b< N}[X^b]P\,r^\#(y^f_{\eta,b})\bigr)v=\bigl(\sum_{b< N}[X^b]P\,r^\#(y^f_{\eta_0,b})\bigr)v`$. Hence $`\mathsf M:=\sum_{b< N}[X^b]P\,r^\#(y^f_{\eta_0,b})`$ equals $`\sum_{b< N}[X^b]P\,r^\#(y^f_{\eta,b})`$ for every $`\eta`$.

Apply Claim 2 with $`D=\{0,\dots,N-1\}`$, the admissible pairs $`b_l=[X^l]P`$, $`c_{l,\eta,i}=[X^l]Q_{\eta,i}`$, the elements $`y_{\eta,l}=y^f_{\eta,l}`$ and $`M=\mathsf M`$; its hypotheses are (i) and (ii). So $`\mathsf M=0`$, and by Claim 9(b), $`f_{K^m}(\mathcal M_{\eta_0,*}(P,v))=\mathsf Mv=0`$. Since $`f`$ was arbitrary and $`K^m`$ is torsion-free over $`\mathbb Z_\ell`$, Claim 11 gives $`\mathcal M_{\eta_0,*}(P,v)=0`$, and Claim 9(a) gives $`\iota(\delta_0)\ell^{kdN}P(\beta)(1\otimes v)=0`$. As $`\iota(\delta_0)`$ and $`\ell`$ are units of $`B`$, $`P(\beta)(1\otimes v)=0`$ for every $`v\in K^m`$. The elements $`1\otimes v`$ generate $`B\otimes K^m`$ as a $`B`$-module and $`P(\beta)`$ is $`B`$-linear, so $`P(\beta)=0`$. This is clause 2 of "$`P`$ annihilates $`r`$ at $`(A,s)`$" for $`L`$, $`k`$. Together with Step 2(b), **conclusion 3** follows. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Limit/LocalLimit.lean#L25-L117)

```lean
lemma local_clauses_of_trace_limit {ℓ} [ThePrime ℓ] [PadicIso ℓ] {E m I : Type} [Field E]
  [EmbeddedNumberField E] [Fintype m] {r : GalRep ℓ E m} {A} (hr : Continuous r) (hn : IsTraceNondeg
  r) R {R' J} {ι : I → Type} [∀ η, Fintype (ι η)] F [NeBot F] (a J' : ∀ _ _, _) (ρ : ∀ η, ι η →
  PadicRep _ ℓ) (hc : ∀ η i, Continuous (ρ η i).rep) (hU : ∀ η i, IsGoodAt (ρ η i).rep A) (hJ :
  ∀ η i, JumpsRelAt (ρ η i).rep A R' (J' η i)) (hS : Finite I ∨ ∀ η i, HasJumpsAt (ρ η i).rep A J)
  (T : TendstoUniformly (fun η g ↦ ∑ i, a η i * ((ρ η i).rep g).1.trace) (r · |>.1.trace) F) (h' :
  ∀ τ u (x : ∀ _ _, ℕ) (n : ℕ), (∀ η i, R' ((J' η i τ).count u) (x η i)) → F.Tendsto (fun η ↦ ∑ i,
  a η i * x η i) (nhds n) → R ((J τ).count u) n) : IsGoodAt r A ∧ JumpsRelAt r A R J ∧
  ∀ ⦃s N P⦄ ⦃Q : ∀ _ _, _⦄, natDegree P < N → (∀ η i, natDegree (Q η i) < N ∧ PolyKillsAt
  (ρ η i).rep A s (Q η i)) → (∀ l, TendstoUniformly (fun η g ↦ ∑ i, a η i * (Q η i).coeff l *
  ((ρ η i).rep g).1.trace) (fun g ↦ P.coeff l * (r g).1.trace) F) → PolyKillsAt r A s P := by
```
