---
type: lemma
title: "Crystalline lattices have period matrices over a chart"
status: draft
source:
  kind: note
depends_on: [grh_is_admissible_exists_basis, grh_is_pot_crys_exists_hodge_basis, grh_pow_smul_mem_range_bplus, grh_gap_exists_mem_bicommutant_of_fixed, grh_gap_dvd_extend_to_bplus, grh_tau_dvd_of_theta_frob_end, grh_b_plus_is_domain, lib_bdr_galois_invariants, lib_infinite_galois_theory, lib_frobenius_xi_p_unit_amax, lib_ker_theta_generated_by_xi, lib_bdr_plus_complete_dvr, lib_tilt_cp_valuation_ring_alg_closed, grh_period_ring_actions, grh_is_unit_smul_of_dvd_mu]
uses_definitions: [lib_ainf, lib_amax_bmax, lib_ainf_cyclotomic_elements, grh_the_prime, grh_lift_chart, grh_chart_e, grh_bicommutant, grh_fixes_theta_z, grh_extend_to_b_plus, grh_over_gp, grh_is_chart_of, grh_is_crystalline, grh_jump, grh_chart_s, grh_chart_phi, grh_is_admissible_2, grh_fixed_periods, grh_is_pot_crys, grh_has_jumps, grh_frob_gal, grh_bd_r_plus_2, grh_hodge_fil, grh_t_unit_2, lib_fontaine_theta, lib_bdr, lib_bdr_plus]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.Chart.IsChartOf.exists_isPeriodMatrix"
  module: "Lib.PadicHodge.WachKisin.CrystallinePeriodMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/CrystallinePeriodMatrix.lean"
  lines: "34-84"
---

## Statement

Let $`p`$ be [the fixed prime](../definitions/grh_the_prime.md), $`\Gamma`$ a [group](../definitions/grh_over_gp.md) over $`G_p`$ via $`j\colon\Gamma\to G_p`$, and $`c`$ a [chart](../definitions/grh_lift_chart.md), with image ring $`S\subseteq A_{\inf}`$ of its power series map, that is a [chart](../definitions/grh_is_chart_of.md) for $`j`$. Here $`A_{\inf}`$ is the [period ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md), $`B^+`$ the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B^+`$ and $`B_{\mathrm{cris}}`$ the [crystalline period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md). Let $`T`$ be a $`\mathbb Z_p`$-module with a [crystalline](../definitions/grh_is_crystalline.md) representation $`\rho`$ of $`\Gamma`$, let $`e`$ be a basis of $`T`$ indexed by a finite set $`\iota`$, with matrices $`[\rho(g)]_e`$, and let $`a,b\in\mathbb N`$ be such that every Hodge–Tate jump $`k`$ of $`\rho`$ (for the canonical map $`\mathbb Z_p\to\mathbb C_p`$) with nonzero [multiplicity](../definitions/grh_jump.md) satisfies $`-a\le k\le b`$. Then there are $`M\in\mathrm{GL}_\iota(B_{\mathrm{cris}})`$, an $`\iota\times\iota`$ matrix $`U`$ over $`B^+`$ and $`v\in A_{\inf}^\times`$ such that:

1. $`[\rho(g)]_e\,(j(g)\cdot M)=M`$ for every $`g\in\Gamma`$, with $`j(g)`$ acting entrywise;
2. $`E\,\tau\,v=\mu`$, where $`\mu`$ is the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) $`[\varepsilon]-1`$;
3. $`U`$ is a period matrix for $`c`$ with exponent $`a+b`$ and unit $`v^a`$;
4. $`U=(E\tau)^aM`$ in $`B_{\mathrm{cris}}`$.

Here, for a finite index set $`d`$, a $`d\times d`$ matrix $`U`$ over $`B^+`$, $`h\in\mathbb N`$ and a unit $`v\in A_{\inf}^\times`$, we say that $`U`$ is a period matrix for $`c`$ with exponent $`h`$ and unit $`v`$ if: (i) $`UU'=(E\tau)^h\cdot1`$ for some matrix $`U'`$ over $`B^+`$; (ii) $`\varphi(U)=v\,UF`$ for some matrix $`F`$ with entries in $`S_B`$ that has a left inverse over $`B^+`$; (iii) for every $`g`$ that [fixes](../definitions/grh_fixes_theta_z.md) $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$ there is a matrix $`r`$ over $`A_{\inf}`$ with $`\iota_{B^+/A_{\inf}}(r)\,(g\cdot U)=U`$; (iv) for every $`S`$-linear endomorphism $`f`$ of $`A_{\inf}`$ and every $`y\in(B^+)^d`$, if $`Uy\in E^h(B^+)^d`$ then $`U\widehat f(y)\in E^h(B^+)^d`$, with $`\widehat f`$ the [chosen extension](../definitions/grh_extend_to_b_plus.md) of $`f`$. Here $`E\in S`$ is the [element of the chart](../definitions/grh_chart_e.md) associated with $`\xi`$, $`\tau=[\varepsilon^{1/p}]-1`$ is the [inverse Frobenius image](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) of $`\mu`$, $`S_B\subseteq B^+`$ is the [chart bicommutant](../definitions/grh_bicommutant.md), $`\varphi`$ is the Frobenius (applied entrywise), and $`\iota_{B^+/A_{\inf}}`$ is the structure map.

## Proof

Matrices are indexed by $`\iota`$ throughout. For $`\gamma\in\Gamma`$ put $`P_\gamma=[\rho(\gamma)]_e\in\mathrm{Mat}_\iota(\mathbb Z_p)`$, so that $`\rho(\gamma)e_i=\sum_m(P_\gamma)_{mi}e_m`$. Since $`\rho`$ is a representation, $`P_{\gamma\gamma'}=P_\gamma P_{\gamma'}`$ and $`P_1=1`$, so $`P_\gamma`$ is invertible with inverse $`P_{\gamma^{-1}}`$. Ring maps and ring actions are applied to matrices entrywise.

**Step 0 (standing facts).**

(a) *Maps.* Let $`\iota_+\colon A_{\inf}\to B^+`$ be the structure map, $`\pi\colon B^+\to B_{\mathrm{cris}}=B^+[1/\mu]`$ the localization map, and $`\delta\colon B^+\to B_{\mathrm{dR}}^+`$ the completion map of the [positive de Rham ring](../definitions/grh_bd_r_plus_2.md), with $`B_{\mathrm{dR}}^+\subseteq B_{\mathrm{dR}}=\mathrm{Frac}B_{\mathrm{dR}}^+`$. The image of $`\mu=\xi\tau`$ in $`B_{\mathrm{dR}}^+`$ is nonzero: $`\xi`$ generates the nonzero maximal ideal $`\ker\theta`$ of the discrete valuation ring $`B_{\mathrm{dR}}^+`$ ([lib_bdr_plus_complete_dvr](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md)), and $`\tau=[\varepsilon^{1/p}]-1`$ is a unit there, because [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) gives $`\theta(\tau)=\zeta_p-1\ne0`$. Since $`B_{\mathrm{dR}}`$ is a field (the fraction ring of the discrete valuation ring $`B_{\mathrm{dR}}^+`$; [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), part 13), the image of $`\mu`$ in $`B_{\mathrm{dR}}`$ is a unit, so the universal property of localization extends $`B^+\xrightarrow{\delta}B_{\mathrm{dR}}^+\subseteq B_{\mathrm{dR}}`$ to a unique ring homomorphism $`\varpi\colon B_{\mathrm{cris}}\to B_{\mathrm{dR}}`$ with $`\varpi\circ\pi=\delta`$.

We now justify the actions of the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md) $`M=\varphi^{\mathbb N}\times G_p`$ (with identity $`1_M=(\varphi^0,1)`$) and of $`G_p`$, and the equivariance of these maps. By [period ring actions](grh_period_ring_actions.md), parts 1–5, $`M`$ acts by unital ring endomorphisms on $`A_{\max}`$ and $`B^+`$ compatibly with $`A_{\inf}`$-scalars on $`B^+`$, meaning $`m\cdot(\iota_+(a)x)=\iota_+(m\cdot a)(m\cdot x)`$ for $`m\in M`$, $`a\in A_{\inf}`$, and $`x\in B^+`$; evaluating at $`x=1`$ gives $`m\cdot\iota_+(a)=\iota_+(m\cdot a)`$, so $`\iota_+`$ is $`M`$-equivariant. Next, applying [the unit lemma for translates of divisors of μ](grh_is_unit_smul_of_dvd_mu.md) to $`a=\mu`$ (since $`\mu\mid\mu`$), for every $`m\in M`$ the image $`\pi(\iota_+(m\cdot\mu))=\pi(m\cdot\iota_+(\mu))`$ is a unit of $`B_{\mathrm{cris}}`$. By the universal property of the localization $`B_{\mathrm{cris}}=B^+[1/\mu]`$, each ring homomorphism $`b\mapsto\pi(m\cdot b)`$ from $`B^+`$ to $`B_{\mathrm{cris}}`$ extends uniquely to a unital ring endomorphism $`f_m\colon B_{\mathrm{cris}}\to B_{\mathrm{cris}}`$ with $`f_m\circ\pi=\pi\circ(m\cdot-)`$. Because two ring endomorphisms of $`B^+[1/\mu]`$ that agree after precomposing with $`\pi`$ coincide, $`f_{1_M}=\mathrm{id}`$ and $`f_{m_1}\circ f_{m_2}=f_{m_1m_2}`$. Hence $`m\cdot x:=f_m(x)`$ defines an action of $`M`$ on $`B_{\mathrm{cris}}`$ by unital ring endomorphisms for which $`\pi`$ is $`M`$-equivariant. By parts 7 and 8 of [period ring actions](grh_period_ring_actions.md), restricting along $`g\mapsto(\varphi^0,g)`$ yields $`G_p`$-actions by unital ring endomorphisms on $`A_{\inf}`$, $`A_{\max}`$, $`B^+`$, and $`B_{\mathrm{cris}}`$ for which $`\iota_+`$ and $`\pi`$ are $`G_p`$-equivariant. Moreover, since $`M=\varphi^{\mathbb N}\times G_p`$ is a product of monoids, $`(\varphi^n,1)`$ and $`(\varphi^0,g)`$ commute in $`M`$, so the actions of $`\varphi^n`$ and of $`g\in G_p`$ commute on each of these rings.

For the de Rham rings, parts 9 and 10 of [period ring actions](grh_period_ring_actions.md) (with $`R=B^+`$, whose $`G_p`$-action by ring endomorphisms is compatible with its own multiplication) give a $`G_p`$-action by unital ring endomorphisms on $`B_{\mathrm{dR}}^+`$ that is compatible with $`B^+`$-scalars through $`\delta`$; evaluating at $`1\in B_{\mathrm{dR}}^+`$ shows that $`\delta`$ is $`G_p`$-equivariant. Since $`G_p`$ is a group, each $`g\in G_p`$ acts on $`B_{\mathrm{dR}}^+`$ by a ring automorphism (with inverse $`g^{-1}`$) and thus preserves non-zero-divisors; by parts 13 and 15 of [period ring actions](grh_period_ring_actions.md), the induced $`G_p`$-action on the fraction ring $`B_{\mathrm{dR}}=\mathrm{Frac}B_{\mathrm{dR}}^+`$ extends $`g`$ on $`B_{\mathrm{dR}}^+`$ via $`g\cdot(a/b)=(g\cdot a)/(g\cdot b)`$, so the canonical inclusion $`B_{\mathrm{dR}}^+\subseteq B_{\mathrm{dR}}`$ ($`a\mapsto a/1`$) is $`G_p`$-equivariant. For any $`g\in G_p`$, the ring homomorphisms $`x\mapsto g\cdot\varpi(x)`$ and $`x\mapsto\varpi(g\cdot x)`$ from $`B_{\mathrm{cris}}`$ to $`B_{\mathrm{dR}}`$ agree after precomposing with $`\pi`$: for every $`b\in B^+`$,

```math
g\cdot\varpi(\pi(b))=g\cdot\delta(b)=\delta(g\cdot b)=\varpi(\pi(g\cdot b))=\varpi(g\cdot\pi(b)).
```

By the uniqueness part of the universal property of the localization $`B_{\mathrm{cris}}=B^+[1/\mu]`$, it follows that $`g\cdot\varpi(x)=\varpi(g\cdot x)`$ for all $`x\in B_{\mathrm{cris}}`$, so $`\varpi`$ is $`G_p`$-equivariant.

Finally, on $`A_{\inf}=W(\mathcal O^\flat)`$ each $`m\in M`$ acts by Witt-vector functoriality from a unital ring endomorphism of $`\mathcal O^\flat`$, which fixes the prime subfield $`\mathbb F_p`$; hence $`m`$ fixes the image of $`\mathbb Z_p=W(\mathbb F_p)`$ in $`A_{\inf}`$. Since the $`\mathbb Z_p`$-algebra structure maps of $`B^+`$, $`B_{\mathrm{cris}}`$, $`B_{\mathrm{dR}}^+`$, and $`B_{\mathrm{dR}}`$ factor through $`A_{\inf}`$ along $`\iota_+`$, $`\pi`$, $`\delta`$, and $`B_{\mathrm{dR}}^+\subseteq B_{\mathrm{dR}}`$ (using parts 11–12 of [period ring actions](grh_period_ring_actions.md) for $`B_{\mathrm{dR}}`$), and $`\varpi\circ\pi=\delta`$, all these maps are $`\mathbb Z_p`$-algebra homomorphisms and all actions are by $`\mathbb Z_p`$-algebra endomorphisms; in particular, they fix the entries of every $`P_\gamma`$.

(b) *$`\pi`$ is injective.* By (a), the image of $`\mu`$ in $`B^+`$ is nonzero, and $`B^+`$ is a domain ([grh_b_plus_is_domain](grh_b_plus_is_domain.md)). A localization of a domain at a nonzero element is injective. In particular $`B_{\mathrm{cris}}\ne0`$, and equal matrices after applying $`\pi`$ are equal over $`B^+`$.

(c) *$`A_{\inf}`$ is a domain.* It is $`p`$-torsion free and $`p`$-adically complete, hence $`p`$-adically separated, and $`A_{\inf}/p=\mathcal O^\flat`$ is a domain ([lib_ainf](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md), [lib_tilt_cp_valuation_ring_alg_closed](../library/fontaine_padic_galois_representations/assets/lib_tilt_cp_valuation_ring_alg_closed.md)). For nonzero $`x,y`$, write $`x=p^ix'`$ and $`y=p^jy'`$ with $`x',y'\notin pA_{\inf}`$. Then $`x'y'\notin pA_{\inf}`$, so $`xy=p^{i+j}x'y'\ne0`$.

(d) *The unit $`v`$ (item 2).* By the [cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md), $`\tau=\varphi^{-1}(\mu)`$, so $`\varphi(\tau)=\mu`$ and $`\xi\tau=\mu`$. By the axioms of the [chart](../definitions/grh_lift_chart.md), the [chart element](../definitions/grh_chart_e.md) $`E=\alpha(X^{e_c}A(X)+p)`$, where $`e_c`$ is the chart exponent and $`A(X)`$ its unit power series, is associated to $`\xi`$: $`E=\xi u_E`$ with $`u_E\in A_{\inf}^\times`$. Put $`v=u_E^{-1}\in A_{\inf}^\times`$. Then $`E\tau v=\xi\tau=\mu`$, which is item 2. In particular $`\mu\mid E\tau`$, since $`E\tau=\mu u_E`$.

(e) *Galois translates.* Let $`g\in G_p`$. By [lib_ker_theta_generated_by_xi](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md), $`\ker\theta=\xi A_{\inf}=EA_{\inf}`$. Since $`\theta`$ is $`G_p`$-equivariant, $`\theta(gE)=g\theta(E)=0`$, so $`E\mid gE`$. Applying this to $`g^{-1}`$ and then $`g`$ gives $`gE\mid E`$. Next, for $`j\in\mathbb N`$ we have $`\varphi^{j+1}(g\tau)=g\varphi^j(\mu)=g([\varepsilon^{p^j}]-1)`$, because $`\varphi`$ commutes with $`G_p`$ on $`A_{\inf}`$. Its image under $`\theta`$ is $`g\bigl((\varepsilon^\sharp)^{p^j}-1\bigr)=0`$, as $`\varepsilon^\sharp=1`$. By [grh_tau_dvd_of_theta_frob_end](grh_tau_dvd_of_theta_frob_end.md), $`\tau\mid g\tau`$; with $`g^{-1}`$ also $`g\tau\mid\tau`$. Now $`\xi\ne0`$ because $`\theta(\varphi(\xi))=p\ne0`$, so $`E\ne0`$; and $`\tau\ne0`$ because $`\theta(\tau)\ne0`$. In the domain $`A_{\inf}`$, mutual divisibility of nonzero elements makes them associates. Hence there is $`r_g\in A_{\inf}^\times`$ with

```math
(gE)(g\tau)\,r_g=E\tau .
```

(f) *The inverse of $`\varphi(E)`$ lies in $`S_B`$.* The element $`\varphi(E)=\varphi|_S(E)`$ lies in $`S`$ ([Frobenius of the chart](../definitions/grh_chart_phi.md)). Also $`\varphi(E)=\varphi(\xi)\varphi(u_E)`$, and $`\varphi(\xi)=pv'`$ with $`v'\in A_{\max}^\times`$ ([lib_frobenius_xi_p_unit_amax](../library/colmez_theorie_iwasawa_representations/assets/lib_frobenius_xi_p_unit_amax.md)). Since $`p`$ is invertible in $`B^+`$, $`\iota_+(\varphi(E))`$ is a unit of $`B^+`$; let $`w`$ be its inverse. If $`G`$ is an $`S`$-linear endomorphism of $`B^+`$, then $`G(\varphi(E)x)=\varphi(E)G(x)`$, so $`G(wx)=w\varphi(E)G(wx)=wG(\varphi(E)wx)=wG(x)`$. Thus $`w\in S_B`$ by the definition of the [bicommutant](../definitions/grh_bicommutant.md). The same computation, with $`s\in S`$ in place of $`\varphi(E)`$, shows that $`\iota_+(S)\subseteq S_B`$. Finally $`S_B`$ is a subring of $`B^+`$.

(g) *Claim: $`\xi`$-divisibility descends.* Let $`x\in B^+`$ and $`h\in\mathbb N`$ with $`\delta(\xi)^h\mid\delta(x)`$ in $`B_{\mathrm{dR}}^+`$. Then $`\xi^h\mid x`$ in $`B^+`$. If $`h=0`$, then $`\xi^h=1`$ divides $`x`$. For $`h\ge 1`$, the inverse limit $`B_{\mathrm{dR}}^+=\varprojlim_{m\ge 1}B^+/\xi^mB^+`$ has an $`h`$-th projection. This projection $`q_h\colon B_{\mathrm{dR}}^+\to B^+/\xi^hB^+`$ is a ring map with $`q_h\circ\delta`$ the quotient map. Writing $`\delta(x)=\delta(\xi)^hz`$ gives $`x+\xi^hB^+=q_h(\delta(\xi))^hq_h(z)=0`$, because $`q_h(\delta(\xi))`$ is the class of $`\xi`$. $`\square`$

(h) *Invariants.* The image $`j(\Gamma)`$ is an open subgroup of the profinite group $`G_p`$ ([group](../definitions/grh_over_gp.md) over $`G_p`$). So it is closed and of finite index, and by [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) it equals $`G_K`$ for the finite extension $`K=\overline{\mathbb Q}_p^{\,j(\Gamma)}`$ of $`\mathbb Q_p`$. By [lib_bdr_galois_invariants](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_galois_invariants.md), an element of $`B_{\mathrm{dR}}`$ fixed by $`j(\Gamma)`$ lies in $`K\subseteq\overline{\mathbb Q}_p\subseteq B_{\mathrm{dR}}^+`$.

**Step 1 (an invariant basis; item 1).** By the [definition](../definitions/grh_is_crystalline.md), $`\rho`$ is [admissible](../definitions/grh_is_admissible_2.md) along the top filter $`\{\Gamma\}`$. Its only member is $`\Gamma=j^{-1}(G_p)`$, so [the basis lemma for admissible representations](grh_is_admissible_exists_basis.md) applies: $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ has a $`B_{\mathrm{cris}}`$-basis consisting of [fixed periods](../definitions/grh_fixed_periods.md), that is, of vectors fixed by $`j(\gamma)\otimes\rho(\gamma)`$ for every $`\gamma`$. Since $`(1\otimes e_i)_{i\in\iota}`$ is also a basis and the commutative ring $`B_{\mathrm{cris}}`$ is nonzero (Step 0(b)), the two index sets are in bijection; reindex the fixed basis as $`(u_l)_{l\in\iota}`$. Define $`M\in\mathrm{Mat}_\iota(B_{\mathrm{cris}})`$ by $`u_l=\sum_iM_{il}(1\otimes e_i)`$. As a change-of-basis matrix between two bases, $`M`$ is invertible; its inverse expresses the $`1\otimes e_i`$ in the basis $`u`$. For $`\gamma\in\Gamma`$,

```math
u_l=(j(\gamma)\otimes\rho(\gamma))(u_l)=\sum_ij(\gamma)(M_{il})\sum_m(P_\gamma)_{mi}(1\otimes e_m),
```

and comparing coefficients gives $`P_\gamma\,(j(\gamma)\cdot M)=M`$. This is item 1.

Let $`\mathcal P`$ be the set of $`N\in\mathrm{GL}_\iota(B_{\mathrm{cris}})`$ with $`P_\gamma\,(j(\gamma)\cdot N)=N`$ for all $`\gamma`$, so $`j(\gamma)\cdot N=P_\gamma^{-1}N`$ for $`N\in\mathcal P`$.

- For $`n\in\mathbb N`$, put $`N_n=\varphi^n(M)`$. It is invertible with inverse $`\varphi^n(M^{-1})`$. By Step 0(a), $`P_\gamma\,j(\gamma)(\varphi^nM)=\varphi^n(P_\gamma\,j(\gamma)M)=\varphi^n(M)`$, so $`N_n\in\mathcal P`$, and $`N_0=M`$.
- For $`N,N'\in\mathcal P`$ and $`\gamma\in\Gamma`$, we have $`j(\gamma)\cdot(N^{-1}N')=(P_\gamma^{-1}N)^{-1}P_\gamma^{-1}N'=N^{-1}N'`$. So every entry of $`N^{-1}N'`$ is fixed by $`j(\Gamma)`$. By [Galois-fixed elements come from the bicommutant](grh_gap_exists_mem_bicommutant_of_fixed.md), applied entrywise, there is a matrix $`R(N,N')`$ with entries in $`S_B`$ and $`\pi(R(N,N'))=N^{-1}N'`$.

**Step 2 (Hodge frame and filtration bounds).** The vectors fixed by all of $`\Gamma`$ are fixed for $`j(\gamma)`$ in the neighbourhood $`G_p`$ of $`1`$, so $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md). Apply [the Hodge basis lemma](grh_is_pot_crys_exists_hodge_basis.md) with $`R=\mathbb Z_p`$ and the basis $`e`$. We use its items 1 and 4. They give $`k\colon\iota\to\mathbb Z`$ and $`W\in\mathrm{GL}_\iota(B_{\mathrm{dR}}^+)`$ such that $`\rho`$ [has Hodge–Tate jumps](../definitions/grh_has_jumps.md) equal to the multiset $`\{k_i:i\in\iota\}`$ at the canonical map $`\mathbb Z_p\to\mathbb C_p`$, and such that, with $`D=\mathrm{diag}(t^{k_i})_{i\in\iota}`$ and $`H=WD`$,

```math
P_\gamma\,(j(\gamma)\cdot H)=H\qquad(\gamma\in\Gamma).
```

(a) *Jumps.* For each $`i`$, the [jump multiplicity](../definitions/grh_jump.md) of $`k_i`$ is the number of $`m`$ with $`k_m=k_i`$, which is at least $`1`$. By hypothesis, $`-a\le k_i\le b`$ for every $`i`$.

(b) *Frames.* Fix $`n`$. Here $`t`$ is a [unit](../definitions/grh_t_unit_2.md) of $`B_{\mathrm{dR}}`$, so $`H`$ is invertible over $`B_{\mathrm{dR}}`$, and so is $`\varpi(N_n)`$. Put $`Y_n=\varpi(N_n)^{-1}H`$. For $`\gamma\in\Gamma`$, the matrix $`j(\gamma)\cdot\varpi(N_n)=\varpi(P_\gamma^{-1}N_n)=P_\gamma^{-1}\varpi(N_n)`$, by equivariance of $`\varpi`$, and $`j(\gamma)\cdot H=P_\gamma^{-1}H`$. Hence $`j(\gamma)\cdot Y_n=\varpi(N_n)^{-1}P_\gamma P_\gamma^{-1}H=Y_n`$, and likewise $`j(\gamma)\cdot Y_n^{-1}=Y_n^{-1}`$. By Step 0(h), $`Y_n`$ and $`A_n:=Y_n^{-1}`$ have entries in $`K\subseteq B_{\mathrm{dR}}^+`$. Thus

```math
\varpi(N_n)=W\,D\,A_n,\qquad \varpi(N_n)^{-1}=Y_n\,D^{-1}\,W^{-1}.
```

(c) *Filtration.* The [filtration](../definitions/grh_hodge_fil.md) $`\mathrm{Fil}^m=t^mB_{\mathrm{dR}}^+`$ consists of $`B_{\mathrm{dR}}^+`$-submodules, decreasing in $`m`$, since $`t\in B_{\mathrm{dR}}^+`$. The $`(i,l)`$ entry of $`\varpi(N_n)`$ is $`\sum_mW_{im}(A_n)_{ml}\,t^{k_m}`$, with $`W_{im}(A_n)_{ml}\in B_{\mathrm{dR}}^+`$ and $`t^{k_m}\in\mathrm{Fil}^{k_m}\subseteq\mathrm{Fil}^{-a}`$ by (a). So $`\varphi^n(M_{il})=(N_n)_{il}`$ has image in $`\mathrm{Fil}^{-a}`$. Likewise the $`(i,l)`$ entry of $`\varpi(N_n)^{-1}=\varpi(\varphi^n(M^{-1}))`$ is $`\sum_m(Y_n)_{im}(W^{-1})_{ml}\,t^{-k_m}\in\mathrm{Fil}^{-b}`$, since $`-k_m\ge-b`$. So $`\varphi^n((M^{-1})_{il})`$ has image in $`\mathrm{Fil}^{-b}`$.

**Step 3 (the matrices $`V`$ and $`Z`$; item 4).** By Step 0(d), $`\mu\mid E\tau`$. By Step 2(c), [the pole bound](grh_pow_smul_mem_range_bplus.md) applies with $`\nu=E\tau`$, exponent $`a`$ and $`y=M_{il}`$. It gives $`V_{il}\in B^+`$ with $`\pi(V_{il})=(E\tau)^aM_{il}`$. Applied with exponent $`b`$ and $`y=(M^{-1})_{il}`$, it gives $`Z_{il}\in B^+`$ with $`\pi(Z_{il})=(E\tau)^b(M^{-1})_{il}`$. So

```math
\pi(V)=(E\tau)^aM,\qquad \pi(Z)=(E\tau)^bM^{-1},
```

and the first identity is item 4. Set $`U=V`$. By equivariance of $`\pi`$ and $`\iota_+`$ (Step 0(a)), for $`g\in G_p`$ we have $`\pi(g\cdot V)=((gE)(g\tau))^a\,(g\cdot M)`$, and $`\pi(\varphi(V))=(\varphi(E)\varphi(\tau))^a\varphi(M)=(\varphi(E)\mu)^aN_1`$.

We now check that $`V`$ is a period matrix for $`c`$ with exponent $`a+b`$ and unit $`v^a`$.

**Step 4 (condition (i)).** $`\pi(VZ)=(E\tau)^aM(E\tau)^bM^{-1}=(E\tau)^{a+b}\cdot1=\pi((E\tau)^{a+b}\cdot1)`$. By Step 0(b), $`VZ=(E\tau)^{a+b}\cdot1`$, so (i) holds with $`U'=Z`$.

**Step 5 (condition (ii)).** Put $`F=\varphi(E)^aR(M,N_1)`$ and $`F'=w^aR(N_1,M)`$, with $`\varphi(E)`$ read in $`B^+`$ through $`\iota_+`$. By Step 0(f), $`\varphi(E)\in\iota_+(S)\subseteq S_B`$ and $`w\in S_B`$, and $`S_B`$ is a subring, so all entries of $`F`$ and $`F'`$ lie in $`S_B`$. Next, $`F'F=(w\varphi(E))^aR(N_1,M)R(M,N_1)=R(N_1,M)R(M,N_1)`$. Its image under $`\pi`$ is $`N_1^{-1}MM^{-1}N_1=1`$, so $`F'F=1`$ by Step 0(b); thus $`F`$ has the left inverse $`F'`$ over $`B^+`$. Finally, by Step 0(d),

```math
\pi(v^a\,VF)=v^a(E\tau)^aM\,\varphi(E)^aM^{-1}N_1=(vE\tau)^a\varphi(E)^aN_1=(\mu\,\varphi(E))^aN_1=\pi(\varphi(V)),
```

so $`\varphi(V)=v^a\,VF`$ by Step 0(b). This is (ii) with the unit $`v^a`$.

**Step 6 (condition (iii)).** Let $`g\in G_p`$ [fix](../definitions/grh_fixes_theta_z.md) $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$. Since $`c`$ is a [chart](../definitions/grh_is_chart_of.md) for $`j`$, $`g=j(\gamma)`$ for some $`\gamma\in\Gamma`$. Let $`r_g`$ be as in Step 0(e), and let $`r=r_g^aP_\gamma`$, a matrix over $`A_{\inf}`$ (the entries of $`P_\gamma`$ mapped through $`\mathbb Z_p\to A_{\inf}`$). Then, by Step 3 and Step 1,

```math
\pi\bigl(\iota_+(r)\,(g\cdot V)\bigr)=r_g^aP_\gamma\,((gE)(g\tau))^a(j(\gamma)\cdot M)=(E\tau)^aP_\gamma\,(j(\gamma)\cdot M)=(E\tau)^aM=\pi(V),
```

so $`\iota_+(r)(g\cdot V)=V`$ by Step 0(b).

**Step 7 (condition (iv)).** Let $`f`$ be an $`S`$-linear endomorphism of $`A_{\inf}`$ and $`y\in(B^+)^\iota`$ with $`Vy=E^{a+b}w_0`$ for some $`w_0\in(B^+)^\iota`$. Write $`\widehat f(y)`$ for $`(\widehat f(y_l))_l`$. Since $`E=\xi u_E`$, every $`\delta((Vy)_j)`$ is divisible by $`\delta(\xi)^{a+b}`$ in $`B_{\mathrm{dR}}^+`$.

Let $`A=A_0`$, so $`\varpi(M)=WDA`$ by Step 2(b), and the entries of $`A`$ lie in $`K`$, that is, they are elements of $`\overline{\mathbb Q}_p`$ fixed by $`j(\Gamma)`$. For each $`i\in\iota`$, apply [the divisibility lemma for chart extensions](grh_gap_dvd_extend_to_bplus.md) to the coefficients $`\lambda_l=A_{il}`$ ($`l\in\iota`$), the map $`f`$ and the family $`y`$. It gives $`s_i\in B_{\mathrm{dR}}^+`$ with $`\sum_lA_{il}\,\delta(\widehat f(y_l))=s_i\sum_lA_{il}\,\delta(y_l)`$. With $`S_\delta=\mathrm{diag}(s_i)_{i\in\iota}`$, this reads $`A\,\delta(\widehat f(y))=S_\delta\,A\,\delta(y)`$. Since $`\varpi(\pi(V))=\delta(V)`$, Step 3 gives $`\delta(V)=(E\tau)^aWDA`$ in $`B_{\mathrm{dR}}`$. The diagonal matrices $`D`$ and $`S_\delta`$ commute, so in $`B_{\mathrm{dR}}^\iota`$

```math
\delta(V)\,\delta(\widehat f(y))=(E\tau)^aWD\,S_\delta A\,\delta(y)=(E\tau)^aW S_\delta D A\,\delta(y)=C\,\bigl(\delta(V)\,\delta(y)\bigr),\qquad C=WS_\delta W^{-1}.
```

Both sides lie in $`(B_{\mathrm{dR}}^+)^\iota`$, and $`C`$ has entries in $`B_{\mathrm{dR}}^+`$ because $`W\in\mathrm{GL}_\iota(B_{\mathrm{dR}}^+)`$. Since $`B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ is injective, the identity $`\delta((V\widehat f(y))_i)=\sum_jC_{ij}\,\delta((Vy)_j)`$ holds in $`B_{\mathrm{dR}}^+`$. Hence $`\delta(\xi)^{a+b}`$ divides $`\delta((V\widehat f(y))_i)`$ for every $`i`$. By the Claim in Step 0(g), $`(V\widehat f(y))_i=\xi^{a+b}x_i`$ with $`x_i\in B^+`$. So $`V\widehat f(y)=E^{a+b}w_1`$ with $`w_1=u_E^{-(a+b)}x\in(B^+)^\iota`$. This is (iv).

**Conclusion.** Steps 1 and 3 give $`M\in\mathrm{GL}_\iota(B_{\mathrm{cris}})`$ and $`U=V`$ satisfying items 1 and 4. Step 0(d) gives $`v\in A_{\inf}^\times`$ with item 2. Steps 4 to 7 show that $`U`$ is a period matrix for $`c`$ with exponent $`a+b`$ and unit $`v^a`$, which is item 3. $`\blacksquare`$

## Formalization

```lean
lemma Lift.Chart.IsChartOf.exists_isPeriodMatrix (h : IsCrystalline ρ) e (hab : ∀ k,
  jump ρ (ofId ..) k ≠ 0 → -a ≤ k ∧ k ≤ b) : ∃ M : GL ι Bcris, ∃ U v,
  (∀ g, (repMatrix ρ e g).map (algebraMap _ _) * M.1.map (toGp g • ·) = M.1) ∧ c.E * tau * v.1 =
  mu ∧ c.IsPeriodMatrix U (a + b) (v ^ a) ∧ U.map (algebraMap ..) = (c.E * tau) ^
  a • M.1 :=
```
