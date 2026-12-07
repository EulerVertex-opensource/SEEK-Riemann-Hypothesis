---
type: lemma
title: "One unfolding step preserves genericity"
status: draft
source:
  kind: note
depends_on: [grh_exists_splitting_const_term, grh_grade_of_string_reversal, grh_continuous_pair_weil, grh_const_term_at_t_rat_mul, grh_is_cocompact_rat_bessel, grh_is_embedding_rat_coord_matrix, grh_const_term_mul, grh_const_term_eq_hom_bicharacter_mul, grh_has_degree_ge_neg_one_string_map, grh_hom_bicharacter_eq, grh_form_adjoint_string_map_mul_string_map, grh_mat_rat_embed, grh_weil_model_complete_schwartz_bruhat, grh_mem_bessel_group_iff]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_grading_2, grh_string_reversal, grh_aut_char, grh_grading_is_generic, grh_unfold_step, grh_g, grh_g_mat, grh_const_term_at_t, grh_grading_const_term, grh_bessel_measure, grh_bessel_group, grh_rat_bessel, grh_space_gamma, grh_subgroup_qms, grh_is_cutoff, grh_twisted_pair_weil, grh_pair_weil, grh_string_map, grh_grade_of, grh_splitting, grh_space_theta, grh_splitting_zero_term, grh_hom_heis_op, grh_hom_bicharacter, grh_grading_shift, grh_rat_coord_matrix, grh_unipotent, grh_std_add_char, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Grading.isGeneric_unfoldStep"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "277-290"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md). Let $`V`$ and $`V'`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,\iota,\varepsilon)`$ and $`(E,\iota',\varepsilon')`$, with $`\iota,\iota'`$ finite. Let $`s\in\mathbb N`$, $`N\in E`$, and let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$ and $`Y'`$ a grading of $`V'`$ with parameters $`(N,X',s-1)`$, where $`X,X'`$ are finite and $`s-1`$ uses natural-number subtraction as in item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Let $`\alpha`$ assign to each finite set $`n`$ a [character](../definitions/grh_aut_char.md) $`\alpha(n)\in\widehat{[U(1)]}`$, and let $`f\in\mathcal S(\mathrm{Hom}(V,V'))`$. Let $`P\colon G(E,\varepsilon)\to\mathbb C`$ be [generic](../definitions/grh_grading_is_generic.md) for $`Y`$, let $`x\in G(E,\varepsilon)`$ (the [adelic unitary group](../definitions/grh_g.md)), and assume that the scalars of the two gradings agree, $`c_{Y'}=c_Y`$. Then the [unfolded function](../definitions/grh_unfold_step.md) $`P'_x\colon G(E,\varepsilon')\to\mathbb C`$, formed with $`Y`$, $`Y'`$, $`\alpha`$ and $`f`$, is generic for $`Y'`$.

## Proof

Write $`G_1=G(E,\varepsilon)`$, $`G_2=G(E,\varepsilon')`$, $`\mathcal S=\mathcal S(\mathrm{Hom}(V,V'))`$ and $`\omega=\omega_{\mathbf a}`$ for the [twisted pair Weil representation](../definitions/grh_twisted_pair_weil.md) with $`\mathbf a=\alpha`$. Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md), and put $`d_0=\mathrm{gr}_{Y'}`$, the [grade](../definitions/grh_grade_of.md) of $`Y'`$. By the definitions of the [unfolded function](../definitions/grh_unfold_step.md) and the [constant term at the string map](../definitions/grh_const_term_at_t.md),

```math
P'_x(h)=\int_{B_Y}P(rx)\,C^{\mathsf T}(rx,h)\,d\mu_Y(r),\qquad C^{\mathsf T}(g,h)=C_{Y,d_0}\bigl(\omega(g,h)f;\mathsf T\bigr),
```

where $`C_{Y,d_0}`$ is the [constant term along maps of positive degree](../definitions/grh_grading_const_term.md) and $`\mu_Y`$ is the [Bessel measure](../definitions/grh_bessel_measure.md) on the [Bessel subgroup](../definitions/grh_bessel_group.md) $`B_Y`$. We must check the three conditions of [genericity](../definitions/grh_grading_is_generic.md) for $`Y'`$.

**Step 0 (the splitting and the functionals $`\Lambda_r`$).** By [the grade of a string reversal](grh_grade_of_string_reversal.md), $`d_0(\mathrm{rev}_{Y'}(b))=-d_0(b)`$ for every $`b\in\iota'`$, where $`\mathrm{rev}_{Y'}`$ is the [reversal of the string indices](../definitions/grh_string_reversal.md) of $`Y'`$. Since $`\iota,\iota',X`$ are finite, [the splitting of the constant term](grh_exists_splitting_const_term.md), applied with the weight $`d_0`$, gives a framed space $`U`$ and a [splitting](../definitions/grh_splitting.md) $`D`$ with the following property for every $`F\in\mathcal S`$ and every adelic matrix $`w`$:

```math
C_{Y,d_0}(F;w)=\theta_U\bigl(Z_D(\varrho_{V\to V'}(w)F)\bigr).
```

Here the [theta functional](../definitions/grh_space_theta.md) $`\theta_U`$, the [zero term](../definitions/grh_splitting_zero_term.md) $`Z_D`$ and the [Heisenberg operator](../definitions/grh_hom_heis_op.md) $`\varrho_{V\to V'}(\mathsf T)`$ are continuous and complex linear. For $`r\in B_Y`$ define the continuous linear functional

```math
\Lambda_r=\theta_U\circ Z_D\circ\varrho_{V\to V'}(\mathsf T)\circ\omega(rx,1)\colon\mathcal S\to\mathbb C,
```

so that $`\Lambda_r(F)=C_{Y,d_0}(\omega(rx,1)F;\mathsf T)`$. The map $`\omega`$ is a monoid homomorphism and $`(rx,h)=(rx,1)(1,h)`$, so $`\omega(rx,h)f=\omega(rx,1)\,\omega(1,h)f`$. Hence

```math
C^{\mathsf T}(rx,h)=\Lambda_r\bigl(\omega(1,h)f\bigr)\qquad(r\in B_Y,\ h\in G_2).\qquad\text{(0)}
```

*Topological facts.* Write $`V=(J_V,x_V)`$, where $`x_V`$ is its chosen adelic frame. By [the embedding lemma](grh_is_embedding_rat_coord_matrix.md), $`M_V\colon G_1\to\mathrm{Mat}_\iota(\mathbb A_E)`$, $`g\mapsto x_V\widetilde g x_V^{-1}`$, is a topological embedding, and $`M_V`$ is multiplicative. The [adelic matrix](../definitions/grh_g_mat.md) of $`g^{-1}`$ is $`J_{\varepsilon,\mathbb A}\widetilde g^{\,*}J_{\varepsilon,\mathbb A}`$, because $`\widetilde g^{\,*}J_{\varepsilon,\mathbb A}\widetilde g=J_{\varepsilon,\mathbb A}`$ and $`J_{\varepsilon,\mathbb A}^2=1`$. So multiplication and inversion on $`G_1`$ are continuous: $`G_1`$, and with it its subgroup $`B_Y`$, is a topological group. Since $`\mathbb A_E`$ is second countable, so are $`G_1`$ and $`B_Y`$. The same holds for $`G_2`$.

**Claim 1. $`\mu_Y`$ is a finite measure.** Let $`H=B_Y(E)=\Gamma_V\cap B_Y`$ be the [rational Bessel subgroup](../definitions/grh_rat_bessel.md), where, identifying group elements with their assembled adelic matrices, the [rational-points subgroup](../definitions/grh_space_gamma.md) is $`\Gamma_V=\{x_V^{-1}\gamma_{\mathbb A}x_V:\gamma\in U(J_V)(E)\}`$ by the [matrix formula for the rational embedding](grh_mat_rat_embed.md). Here $`\gamma_{\mathbb A}`$ is the entrywise diagonal adelic image of $`\gamma`$. For the corresponding $`g\in\Gamma_V`$, conjugation gives $`M_V(g)=x_V(x_V^{-1}\gamma_{\mathbb A}x_V)x_V^{-1}=\gamma_{\mathbb A}`$.

(a) *$`H`$ is countable and discrete in $`B_Y`$.* $`M_V`$ is injective and maps $`\Gamma_V`$ into the countable set $`\iota_{\mathbb A}(E)^{\iota\times\iota}`$, so $`\Gamma_V`$ is countable. The diagonal image of $`E`$ is discrete in $`\mathbb A_E`$ (Weil, *Basic Number Theory*, Ch. IV, §2, Theorem 2), so $`\iota_{\mathbb A}(E)^{\iota\times\iota}`$ is discrete in $`\mathrm{Mat}_\iota(\mathbb A_E)`$. Since $`M_V`$ is a topological embedding, $`\Gamma_V`$ is discrete in $`G_1`$, and therefore $`H`$ is discrete in $`B_Y`$.

(b) *A cutoff exists.* By (a) there is an open $`W\ni1`$ in $`B_Y`$ with $`W\cap H=\{1\}`$. By continuity of $`(a,b)\mapsto ab^{-1}`$ there is an open $`U_0\ni1`$ with $`U_0U_0^{-1}\subseteq W`$. The open cover $`\{U_0h:h\in B_Y\}`$ of the second countable space $`B_Y`$ has a countable subcover $`F_1,F_2,\dots`$, with $`F_k=U_0h_k`$. Put

```math
A_k=F_k\setminus\bigcup_{\gamma\in H}\gamma(F_1\cup\dots\cup F_{k-1}),\qquad F=\bigcup_kA_k.
```

Each $`A_k`$ is Borel, being an open set minus an open set, so $`F`$ is Borel. Fix $`b\in B_Y`$.

- If $`\gamma b,\gamma'b\in F_k`$, then $`\gamma b=uh_k`$ and $`\gamma'b=u'h_k`$ with $`u,u'\in U_0`$. So $`\gamma'\gamma^{-1}=u'u^{-1}\in U_0U_0^{-1}\cap H=\{1\}`$. Thus at most one $`\gamma\in H`$ has $`\gamma b\in F_k`$.
- Let $`k`$ be minimal with $`Hb\cap F_k\neq\emptyset`$; such a $`k`$ exists because the $`F_i`$ cover $`B_Y`$. For $`i< k`$, $`Hb\cap HF_i=\emptyset`$, so $`Hb\cap A_k=Hb\cap F_k`$, which is a single point. For $`i>k`$, $`Hb\subseteq HF_k`$, so $`Hb\cap A_i=\emptyset`$.

Hence exactly one $`\gamma\in H`$ has $`\gamma b\in F`$. Singletons of $`H`$ are measurable (they are closed), so the integral against counting measure is the sum. Therefore $`\beta_0=\mathbf 1_F`$ satisfies $`\sum_{\gamma\in H}\beta_0(\gamma b)=1`$ for all $`b`$: it is a [cutoff](../definitions/grh_is_cutoff.md). So the function $`\beta`$ chosen in the definition of $`\mu_Y`$ (see [the cutoff-weighted measure](../definitions/grh_subgroup_qms.md)) is a measurable cutoff: $`\sum_{\gamma\in H}\beta(\gamma b)=1`$ for every $`b\in B_Y`$.

(c) *Finiteness.* By [the matrix-entry criterion for Bessel membership](grh_mem_bessel_group_iff.md), an element $`g\in G_1`$ lies in $`B_Y`$ if and only if $`M_V(g)_{ik}=\delta_{ik}`$ whenever $`\mathrm{gr}_Y(i)\le\mathrm{gr}_Y(k)`$ and at least one of $`i,k`$ is a string index. Intersecting this characterization with $`\Gamma_V`$ identifies $`H=B_Y(E)`$ with the rational subgroup in [cocompactness](grh_is_cocompact_rat_bessel.md). Thus [cocompactness](grh_is_cocompact_rat_bessel.md) gives a compact $`C\subseteq B_Y`$ with $`B_Y=\bigcup_{\gamma\in H}\gamma^{-1}C`$. Using countable subadditivity, Tonelli for the countable sum, and left invariance of the Haar measure $`\mu_{B_Y}`$ under the substitution $`b'=\gamma b`$, we get

```math
\mu_Y(B_Y)\le\sum_{\gamma\in H}\int\mathbf 1_C(\gamma b)\beta(b)\,d\mu_{B_Y}(b)=\int\mathbf 1_C(b')\sum_{\gamma\in H}\beta(\gamma^{-1}b')\,d\mu_{B_Y}(b')=\mu_{B_Y}(C)<\infty,
```

since $`\gamma\mapsto\gamma^{-1}`$ permutes $`H`$ and Haar measure is finite on compact sets.

**Claim 2. For every $`F\in\mathcal S`$, the function $`\varphi_F(r)=P(rx)\Lambda_r(F)`$ is continuous, left $`H`$-invariant, bounded and $`\mu_Y`$-integrable on $`B_Y`$.**

- *Continuity.* $`r\mapsto rx`$ is continuous and $`P`$ is continuous (condition 1 for $`P`$). By [continuity of the pair Weil representation](grh_continuous_pair_weil.md), applied with the characters $`\alpha(\iota),\alpha(\iota')`$ of the [determinant-twisted representation](../definitions/grh_pair_weil.md), the map $`r\mapsto\omega(rx,1)F`$ is continuous into $`\mathcal S`$. Composing with the continuous functional $`\theta_U Z_D\varrho_{V\to V'}(\mathsf T)`$ shows that $`\varphi_F`$ is continuous.
- *Invariance.* Let $`\gamma\in H`$. Condition 2 for $`P`$ gives $`P(\gamma rx)=P(rx)`$. [Rational invariance of the constant term](grh_const_term_at_t_rat_mul.md) at $`\mathsf T`$, applied with the datum $`F`$ in place of $`f`$, $`g=rx`$, $`h=1`$ and $`\delta=1\in B_{Y'}(E)`$, gives

  $`\displaystyle \Lambda_{\gamma r}(F)=C_{Y,d_0}(\omega(\gamma rx,1\cdot1)F;\mathsf T)=C_{Y,d_0}(\omega(rx,1)F;\mathsf T)=\Lambda_r(F).`$

- *Boundedness and integrability.* Let $`C`$ be as in Claim 1(c). The function $`|\varphi_F|`$ is continuous, so it is bounded on the compact set $`C`$ by some $`K_F<\infty`$. For each $`r\in B_Y`$ there is $`\gamma\in H`$ with $`\gamma r\in C`$, so $`|\varphi_F(r)|=|\varphi_F(\gamma r)|\le K_F`$. A bounded continuous, hence Borel, function is integrable for the finite measure $`\mu_Y`$ of Claim 1.

**Claim 3. $`\Lambda(F)=\int_{B_Y}\varphi_F\,d\mu_Y`$ is a continuous linear functional on $`\mathcal S`$.** Each $`\Lambda_r`$ is linear, so $`\mathcal R\colon F\mapsto[\varphi_F]\in L^1(\mu_Y)`$ is linear, and it is well defined by Claim 2. Its graph is closed. Indeed, let $`F_n\to F`$ in $`\mathcal S`$ and $`\mathcal R F_n\to\phi`$ in $`L^1(\mu_Y)`$. A subsequence of $`\varphi_{F_n}`$ converges to $`\phi`$ $`\mu_Y`$-almost everywhere (Rudin, *Real and Complex Analysis*, Theorem 3.12). For every $`r`$, $`\varphi_{F_n}(r)=P(rx)\Lambda_r(F_n)\to\varphi_F(r)`$, because $`\Lambda_r`$ is continuous. Hence $`\phi=\varphi_F`$ almost everywhere. Both $`\mathcal S`$ (the adelic vacuum model for $`\mathrm{Hom}(V,V')`$, complete by [part 1 of the vacuum model lemma](grh_weil_model_complete_schwartz_bruhat.md)) and $`L^1(\mu_Y)`$ are Banach spaces, so by the closed graph theorem (Rudin, *Functional Analysis*, Theorem 2.15) $`\mathcal R`$ is bounded. Integration is a bounded functional on $`L^1(\mu_Y)`$, so $`\Lambda`$ is continuous.

**Step 1 (condition 1: continuity).** By (0) and the definition of $`\Lambda`$, $`P'_x(h)=\int P(rx)\Lambda_r(\omega(1,h)f)\,d\mu_Y(r)=\Lambda(\omega(1,h)f)`$ for all $`h\in G_2`$. The map $`h\mapsto\omega(1,h)f`$ is continuous from $`G_2`$ to $`\mathcal S`$ by [continuity of the pair Weil representation](grh_continuous_pair_weil.md), and $`\Lambda`$ is continuous by Claim 3. Hence $`P'_x`$ is continuous.

**Step 2 (condition 2: rational invariance).** Let $`\delta\in B_{Y'}(E)`$ and $`h\in G_2`$. For every $`r\in B_Y`$, [rational invariance of the constant term](grh_const_term_at_t_rat_mul.md) at $`\mathsf T`$, with $`\gamma=1\in B_Y(E)`$, $`g=rx`$ and the datum $`f`$, gives $`C^{\mathsf T}(rx,\delta h)=C^{\mathsf T}(1\cdot rx,\delta h)=C^{\mathsf T}(rx,h)`$. The integrands defining $`P'_x(\delta h)`$ and $`P'_x(h)`$ therefore agree pointwise, so $`P'_x(\delta h)=P'_x(h)`$.

**Step 3 (a degree estimate).** Let $`u\in N_{Y'}`$, the [unipotent subgroup](../definitions/grh_unipotent.md), and suppose that $`M=M_{V'}(u)`$, the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md), satisfies $`(M-I)_{ab}=0`$ whenever $`d_0(a)< d_0(b)+2`$. We claim that

```math
\bigl((M-I)\mathsf T\bigr)_{ba}=0\quad\text{whenever }d_0(b)<\mathrm{gr}_Y(a)+1.
```

Indeed, $`((M-I)\mathsf T)_{ba}=\sum_{c\in\iota'}(M-I)_{bc}\mathsf T_{ca}`$. A term can be nonzero only if $`d_0(b)\ge d_0(c)+2`$. By [the degree bound for the string map](grh_has_degree_ge_neg_one_string_map.md), it also needs $`\mathsf T_{ca}\ne0`$, which forces $`d_0(c)\ge\mathrm{gr}_Y(a)-1`$. Then $`d_0(b)\ge\mathrm{gr}_Y(a)+1`$. In particular $`M-I`$ itself vanishes wherever $`d_0(a)< d_0(b)+1`$.

**Step 4 (the pointwise identity).** Keep $`u,M`$ as in Step 3, and let $`r\in B_Y`$, $`h\in G_2`$ and $`F=\omega(rx,uh)f`$. By Step 3, $`w=M\mathsf T`$ and $`w'=\mathsf T`$ satisfy $`(w-w')_{ba}=0`$ whenever $`d_0(b)<\mathrm{gr}_Y(a)+1`$. So [the bicharacter rule for the constant term](grh_const_term_eq_hom_bicharacter_mul.md) (with weight $`d_0`$, which is odd under $`\mathrm{rev}_{Y'}`$ by Step 0) gives

```math
C_{Y,d_0}(F;\mathsf T)=\beta_{V,V'}(M\mathsf T,\mathsf T)\,C_{Y,d_0}(F;M\mathsf T).
```

Now apply [the translation rule for the constant term](grh_const_term_mul.md) in its second alternative, with $`\gamma=1`$ and $`\delta=u`$. Here $`1\in N_Y`$, and $`M_{V'}(u)-I`$ has degree at least $`1`$ for $`(d_0,d_0)`$ by Step 3; $`X`$ is finite. The rule gives

```math
C_{Y,d_0}\bigl(\omega(1\cdot rx,uh)f;M\mathsf T\bigr)=C_{Y,d_0}\bigl(\omega(rx,h)f;M_{V'}(u^{-1})\,M\mathsf T\,M_V(1)\bigr)=C_{Y,d_0}\bigl(\omega(rx,h)f;\mathsf T\bigr),
```

since $`M_{V'}(u^{-1})=M^{-1}`$ and $`M_V(1)=I`$. Together:

```math
C^{\mathsf T}(rx,uh)=\beta_{V,V'}(M\mathsf T,\mathsf T)\,C^{\mathsf T}(rx,h).\qquad\text{(1)}
```

By [the formula for the Hom bicharacter](grh_hom_bicharacter_eq.md), $`\beta_{V,V'}(M\mathsf T,\mathsf T)=\psi_E\bigl(\iota_E(j/2)\mathrm{tr}(\mathsf T^{\#}M\mathsf T)\bigr)`$, where $`\mathsf T^{\#}`$ is the form adjoint and $`\psi_E`$ is the [standard additive character](../definitions/grh_std_add_char.md). The trace over a commutative ring satisfies $`\mathrm{tr}(AB)=\mathrm{tr}(BA)`$ for rectangular $`A,B`$. Moreover $`\mathsf T\mathsf T^{\#}=\mathsf L_{Y'}`$, the [shift matrix](../definitions/grh_grading_shift.md) of $`Y'`$, by [the product of the string map with its adjoint](grh_form_adjoint_string_map_mul_string_map.md), which applies because $`c_{Y'}=c_Y`$. Hence

```math
\mathrm{tr}(\mathsf T^{\#}M\mathsf T)=\mathrm{tr}(M\mathsf T\mathsf T^{\#})=\mathrm{tr}(M\mathsf L_{Y'})=\mathrm{tr}(\mathsf L_{Y'}M),
```

so the factor in (1) is $`\chi(u)=\psi_E\bigl(\iota_E(j/2)\mathrm{tr}(\mathsf L_{Y'}M_{V'}(u))\bigr)`$, independent of $`r`$.

**Step 5 (condition 3: the character rule).** With $`u`$ as in Step 3 and any $`h\in G_2`$, (1) gives $`P(rx)C^{\mathsf T}(rx,uh)=\chi(u)\,P(rx)C^{\mathsf T}(rx,h)`$ for every $`r\in B_Y`$. A constant factor passes through the Bochner integral, with the nonintegrable case covered by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md), so

```math
P'_x(uh)=\chi(u)\,P'_x(h)=\psi_E\bigl(\iota_E(j/2)\mathrm{tr}(\mathsf L_{Y'}M_{V'}(u))\bigr)\,P'_x(h).
```

Steps 1, 2 and 5 are conditions 1, 2 and 3 of genericity for $`Y'`$, so $`P'_x`$ is generic for $`Y'`$. $`\blacksquare`$

## Formalization

```lean
lemma isGeneric_unfoldStep (hP : Y.IsGeneric P) (hc : Y'.c = Y.c) :
  Y'.IsGeneric (Y.unfoldStep Y' α f P x) :=
```
