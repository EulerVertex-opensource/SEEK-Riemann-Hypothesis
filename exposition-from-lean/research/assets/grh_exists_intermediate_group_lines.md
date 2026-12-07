---
type: lemma
title: "An intermediate group fixing lines with a small floor-zero integral"
status: draft
source:
  kind: note
depends_on: [grh_exists_intermediate_group_one_prime, grh_exists_is_filling_level, grh_map_split_gram_lat_middle, grh_mem_bessel_u, grh_mem_unitri_group_of_mem_bessel_u, grh_simple_root_sum_mul, grh_inv_mul_simple_root_sum_mem, grh_is_mul_right_invariant_group_measure, grh_group_measure_ne_top, grh_stack_measure_ne_zero]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_filling_2, grh_filling_is_admissible, grh_shape_k, grh_integral_place, grh_level_2, grh_is_filling_level, grh_g_idele, grh_fixing_set, grh_floor_zero_form, grh_group_measure, grh_integral_place_phase, grh_char_on_places, grh_self_dual_char, grh_bessel_u, grh_simple_root_sum, grh_split_gram, grh_lat_middle, grh_is_std_level, grh_stack_measure]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.IsFillingLevel.exists_intermediateGroup_lines"
  module: "New.Filling.FixedLines"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FixedLines.lean"
  lines: "86-143"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md), $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with [number of indices](../definitions/grh_shape_k.md) $`k`$, and $`S`$ an [admissible](../definitions/grh_filling_is_admissible.md) [filling datum](../definitions/grh_filling_2.md) with scale $`b`$ and [finite idele](../definitions/grh_g_idele.md) $`g`$. Let $`T`$ be a finite set of finite places stable under complex conjugation, $`R_T=\prod_{w\in T}E_w`$ the product of the completions with an [integral place](../definitions/grh_integral_place.md) structure with integral subring $`R`$, and $`F`$ a [level](../definitions/grh_level_2.md) that is a [filling level](../definitions/grh_is_filling_level.md) for $`S`$ on $`T`$, with unit $`g_F`$, [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$ and unitary group $`G=U(J)`$. For $`a\in R_T^\times`$ let $`\Gamma_J(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$; write $`K_F(g)=\Gamma_J(g_F)`$ and $`K=\Gamma_J(1)`$. Let $`\Sigma\subseteq\mathcal P_0`$ be finite and $`d`$ a family as in the [fixing set](../definitions/grh_fixing_set.md) $`\mathsf G_S^{\Sigma,d}`$. Assume that $`g^{-1}`$ lies in the ring $`\mathbb A_{E,f}^{\mathrm{int},T}`$ of finite adeles integral off $`T`$.

Then there is a subgroup $`Z`$ of $`G`$ with $`K_F(g)\le Z\le K`$ such that:

1. for every $`x`$ in the lattice stabilizer $`K^{\mathrm{lat}}`$ whose reduction lies in $`\mathsf G_S^{\Sigma,d}`$, its restriction $`x_T`$ to the places of $`T`$ lies in $`Z`$;
2. in $`[0,\infty]`$,

```math
\mathcal Q^0_F(Z)\,\mathsf M(K)\,\bigl(b^{6k}\bigr)^{|\Sigma|}\le\mathcal Q^0_F(K)\,\mathsf M(Z),
```

where $`\mathcal Q^0_F`$ is the [floor-zero integral](../definitions/grh_floor_zero_form.md) of $`F`$ and the real number $`b^{6k}`$ is viewed in $`[0,\infty]`$.

## Proof

The idea: split $`T`$ into conjugation-stable pieces, one piece $`T_s=T\cap\{s,s^\ast\}`$ for each $`s\in\Sigma`$ and one remaining piece. Then apply the one-place lemma on each piece and recombine. The recombination works because $`G`$ is the product of the local unitary groups of the pieces, and the phase, the congruence subgroups and the group measure all factor along this product (the measure up to one scalar $`t`$).

**Step 0 (conventions and topology).** The ring $`R_T=\prod_{w\in T}E_w`$ is a semilocal field whose distinguished compact open subring is $`\prod_{w\in T}\mathcal O_w`$. The integral subring of an [integral place](../definitions/grh_integral_place.md) structure is this subring, so $`R=\prod_{w\in T}\mathcal O_w`$. The involution of $`R_T`$ sends the $`w`$-component of $`x`$ to the $`w^\ast`$-component: $`(x^\ast)_w=\overline{x_{w^\ast}}`$. The same holds for every conjugation-stable subset of $`T`$. Write $`I`$ for the index set of $`J`$.

$`R_T`$ is locally compact Polish, hence so is $`\mathrm{Mat}_I(R_T)`$. Since $`J`$ is invertible, $`G=\{x:x^\ast Jx=J\}`$ is closed in $`\mathrm{Mat}_I(R_T)`$, and on $`G`$ the inversion $`x\mapsto J^{-1}x^\ast J`$ is continuous. So $`G`$ is a second countable, locally compact Hausdorff (hence metrizable) topological group. Its Borel $`\sigma`$-algebra makes multiplication and inversion measurable, because the Borel $`\sigma`$-algebra of a product of second countable spaces is the product $`\sigma`$-algebra.

For $`a\in R_T^\times`$, $`\Gamma_J(a)`$ is cut out of $`G`$ by finitely many conditions "an entry of $`x`$, of $`x^{-1}`$ or of $`a^{-1}(x-1)`$ lies in $`R`$". Each entry is a continuous function of $`x`$, and $`R`$ is open and closed. Hence $`\Gamma_J(a)`$ is an open subgroup. Moreover $`\Gamma_J(1)`$ is a closed subset of the compact set $`\mathrm{Mat}_I(R)`$, so it is compact. An open subgroup is closed, and a subgroup containing an open subgroup is open. All of this holds verbatim for every conjugation-stable subset of $`T`$ in place of $`T`$.

**Step 1 (splitting $`T`$).** Let $`\Omega=\{\varnothing\}\sqcup\Sigma`$. For a finite place $`j`$ of $`E`$ there is at most one $`s\in\Sigma`$ with $`j=s`$ or $`j^\ast=s`$. Indeed, $`j=s`$ and $`j=s'`$ force $`s=s'`$, and so do $`j^\ast=s`$ and $`j^\ast=s'`$. If $`j=s`$ and $`j^\ast=s'`$, then $`s^\ast=s'\in\mathcal P_0`$ with $`s\in\mathcal P_0`$, which the [filling datum](../definitions/grh_filling_2.md) forbids: for each $`h\in\{0,1\}`$ and every chosen place $`w`$, one has $`w^\ast\notin\mathcal P_h`$. Define $`f(j)=s`$ if such an $`s`$ exists and $`f(j)=\varnothing`$ otherwise. Then, for every $`s\in\Sigma`$,

```math
f(j)=s\iff\bigl(j=s\ \text{or}\ j^\ast=s\bigr),
```

and $`f(j^\ast)=f(j)`$, since the condition on the right is symmetric under $`j\leftrightarrow j^\ast`$. For $`i\in\Omega`$ put $`T_i=\{w\in T:f(w)=i\}`$. The $`T_i`$ partition $`T`$, and each $`T_i`$ is conjugation stable, since $`T`$ is and $`f(w^\ast)=f(w)`$. Let $`e_i\colon R_T\to R_{T_i}=\prod_{w\in T_i}E_w`$ be the projection. By Step 0 and the conjugation stability of $`T_i`$, $`e_i`$ is a homomorphism of rings with involution. Moreover $`e_i(R)=R_i:=\prod_{w\in T_i}\mathcal O_w`$, and $`e_i(a_T)=a_{T_i}`$ for every finite adele $`a`$.

**Step 2 (local levels).** Each $`T_i`$ is a finite conjugation-stable set of finite places. By [the existence of filling levels](grh_exists_is_filling_level.md) (here the Weil datum is used), there are an [integral place](../definitions/grh_integral_place.md) structure $`P_i`$ on $`R_{T_i}`$ and a level $`F_i`$ that is a [filling level](../definitions/grh_is_filling_level.md) for $`S`$ on $`T_i`$. Its integral subring is $`R_i`$. Write $`J_i`$ for its split Gram matrix, $`G_i=U(J_i)`$, $`\mathsf M_i`$ for its group measure, and $`\mathcal Q^0_i=\mathcal Q^0_{F_i}`$. Put $`K_i=\Gamma_{J_i}(1)`$, and let $`\chi^{(i)}`$ be the [Bessel phases](../definitions/grh_integral_place_phase.md) of $`P_i`$. By the definition of a filling level, $`g_{F_i}=g_{T_i}`$, and the character of $`P_i`$ is $`\psi_{S,T_i}`$ (the [pulled-back self-dual character](../definitions/grh_char_on_places.md)). Likewise $`g_F=g_T`$, and the character of $`P`$ is $`\psi_{S,T}`$. By Step 1, $`e_i(g_F)=e_i(g_T)=g_{T_i}=g_{F_i}`$.

**Step 3 (the one-place lemma on each piece).** Fix $`i\in\Omega`$. Apply [the one-place lemma](grh_exists_intermediate_group_one_prime.md) to $`F_i`$ on $`T_i`$, with $`T_0:=T`$ and $`o:=i`$. Its hypotheses hold: $`g^{-1}\in\mathbb A_{E,f}^{\mathrm{int},T}`$ by assumption, and $`T_i`$ is conjugation stable. If $`i=s\in\Sigma`$, then for every finite place $`j`$, $`j\in T_i`$ iff $`j\in T`$ and $`f(j)=s`$, iff $`j\in T`$ and ($`j=s`$ or $`j^\ast=s`$), by Step 1. We obtain a subgroup $`Z_i`$ with $`K_{F_i}(g)=\Gamma_{J_i}(g_{F_i})\le Z_i\le K_i`$ such that:

- (1$`_i`$) $`x_{T_i}\in Z_i`$ for every $`x\in K^{\mathrm{lat}}`$ whose reduction lies in $`\mathsf G_S^{\Sigma,d}`$;
- (2$`_i`$) $`\mathcal Q^0_i(Z_i)\,\mathsf M_i(K_i)\,c_i\le\mathcal Q^0_i(K_i)\,\mathsf M_i(Z_i)`$, where $`c_\varnothing=1`$ and $`c_s=b^{6k}`$ for $`s\in\Sigma`$.

**Step 4 (the product decomposition of $`G`$).** By [the base change of the lattice split Gram matrix](grh_map_split_gram_lat_middle.md), $`e_i(J)=J_i`$ entrywise. Since $`e_i`$ respects the involution, $`x^\ast Jx=J`$ implies $`e_i(x)^\ast J_ie_i(x)=J_i`$. Thus $`\varphi_i(x)=e_i(x)`$ (entrywise) defines a continuous group homomorphism $`G\to G_i`$. Put $`\varphi=(\varphi_i)_i\colon G\to H:=\prod_{i\in\Omega}G_i`$.

- *Injective:* the $`T_i`$ cover $`T`$, so $`x`$ is determined by the $`e_i(x)`$.
- *Surjective:* given $`y=(y_i)\in H`$, let $`x`$ be the matrix with $`x_w=(y_{f(w)})_w`$ for $`w\in T`$, and $`x'`$ the same with $`y_i^{-1}`$ in place of $`y_i`$. Then $`e_i(x)=y_i`$ and $`e_i(x')=y_i^{-1}`$. The identities $`xx'=x'x=1`$ and $`x^\ast Jx=J`$ hold because they hold after applying every $`e_i`$, and the family $`(e_i)`$ is jointly injective.

The inverse is continuous, since it is given componentwise by the same formula. So $`\varphi`$ is an isomorphism of topological groups, hence a measurable isomorphism. $`H`$ is again a second countable, locally compact metrizable group.

For subgroups $`Y_i\le G_i`$ write $`Q(Y)=\varphi^{-1}\bigl(\prod_iY_i\bigr)`$, a subgroup of $`G`$.

**Step 5 (congruence subgroups factor).** For $`a\in R_T^\times`$,

```math
\Gamma_J(a)=Q\bigl(\Gamma_{J_i}(e_i(a))\bigr).
```

Indeed, an element of $`R_T`$ lies in $`R=\prod_{w\in T}\mathcal O_w`$ iff each of its projections $`e_i(\cdot)`$ lies in $`R_i`$. Moreover $`e_i`$ commutes with forming $`x^{-1}`$ and $`a^{-1}(x-1)`$ entrywise. So the defining conditions of $`\Gamma_J(a)`$ for $`x`$ are equivalent to those of the $`\Gamma_{J_i}(e_i(a))`$ for the $`\varphi_i(x)`$. In particular $`K=Q(K_\cdot)`$, and by Step 2, $`K_F(g)=\Gamma_J(g_F)=Q\bigl(\Gamma_{J_i}(g_{F_i})\bigr)=Q\bigl(K_{F_i}(g)\bigr)`$.

**Step 6 (phases).** *Claim A.* Let $`(A',\psi',R')`$ be any of $`(R_T,\psi_{S,T},R)`$ or $`(R_{T_i},\psi_{S,T_i},R_i)`$, with unitary group $`G'`$, block unitriangular subgroup $`\mathsf U'`$, principal congruence subgroups $`\Gamma'(a)`$ over $`R'`$, and phases $`\chi'_a`$ ($`a\in A'^\times`$). (i) If $`u\in\mathsf U'`$ and $`u^{-1}x\in\Gamma'(a)`$, then $`\chi'_a(x)=\psi'(a^{-1}\sigma(u))`$, where $`\sigma`$ is the [simple-root sum](../definitions/grh_simple_root_sum.md). (ii) $`\chi'_a`$ is constant on each coset $`x\Gamma'(a)`$; in particular it is continuous, and $`|\chi'_a|\le1`$.

*Proof.* (i) The set $`S_{a,x}`$ of witnesses contains $`u`$, so it is nonempty. Hence $`\chi'_a(x)=\psi'(a^{-1}\sigma(u_0))`$ for the chosen witness $`u_0`$. Put $`v=u_0^{-1}u`$. Then $`v\in\mathsf U'`$, and $`v=(u_0^{-1}x)(u^{-1}x)^{-1}\in\Gamma'(a)`$. Elements of $`\mathsf U'`$ lie in $`Q_{\varrho+1}`$ by [unitriangularity of the Bessel unipotent group](grh_mem_unitri_group_of_mem_bessel_u.md), so [additivity of the simple-root sum](grh_simple_root_sum_mul.md) gives $`\sigma(u)=\sigma(u_0)+\sigma(v)`$. [The congruence bound for the simple-root sum](grh_inv_mul_simple_root_sum_mem.md), with its level subring taken to be $`R'`$, gives $`a^{-1}\sigma(v)\in R'`$. By the self-duality axiom of an [integral place](../definitions/grh_integral_place.md) applied to $`a=1\in R'`$, $`\psi'(r)=1`$ for every $`r\in R'`$. Therefore $`\psi'(a^{-1}\sigma(u))=\psi'(a^{-1}\sigma(u_0))\,\psi'(a^{-1}\sigma(v))=\chi'_a(x)`$.

(ii) For $`k\in\Gamma'(a)`$, $`u^{-1}xk\in\Gamma'(a)`$ iff $`u^{-1}x\in\Gamma'(a)`$. So $`S_{a,xk}=S_{a,x}`$. If this set is empty, both phases vanish. Otherwise (i) with a common witness gives equal values. Since $`\Gamma'(a)`$ is open (Step 0), $`\chi'_a`$ is locally constant, hence continuous. Finally $`|\psi'|=1`$. $`\square`$

*Claim B.* For $`a\in R_T^\times`$ and $`x\in G`$, $`\chi_a(x)=\prod_{i\in\Omega}\chi^{(i)}_{e_i(a)}(\varphi_i(x))`$.

*Proof.* First, $`s_T(r)=\sum_is_{T_i}(e_i(r))`$ for $`r\in R_T`$, where $`s_T`$ is extension by zero: both sides have $`w`$-component $`r_w`$ for $`w\in T`$ (each $`w`$ lies in exactly one $`T_i`$) and $`0`$ outside $`T`$. The [self-dual character](../definitions/grh_self_dual_char.md) is additive, so

```math
\psi_{S,T}(r)=\prod_i\psi_{S,T_i}(e_i(r)).
```

Second, by [the entry criterion for the Bessel unipotent group](grh_mem_bessel_u.md), $`u\in\mathsf U`$ iff $`\varphi_i(u)\in\mathsf U_i`$ for all $`i`$: the criterion is a family of entry identities, and these hold iff they hold in every component. Also $`\sigma(\varphi_i(u))=e_i(\sigma(u))`$, since $`\sigma`$ is a sum of entries.

Suppose some $`u\in\mathsf U`$ has $`u^{-1}x\in\Gamma_J(a)`$. Then $`\varphi_i(u)\in\mathsf U_i`$, and by Step 5, $`\varphi_i(u)^{-1}\varphi_i(x)=\varphi_i(u^{-1}x)\in\Gamma_{J_i}(e_i(a))`$. By Claim A(i), applied twice,

```math
\prod_i\chi^{(i)}_{e_i(a)}(\varphi_i(x))=\prod_i\psi_{S,T_i}\bigl(e_i(a^{-1}\sigma(u))\bigr)=\psi_{S,T}(a^{-1}\sigma(u))=\chi_a(x).
```

Otherwise $`\chi_a(x)=0`$, and we show some factor vanishes. If none did, each $`i`$ would have a witness $`u_i\in\mathsf U_i`$ with $`u_i^{-1}\varphi_i(x)\in\Gamma_{J_i}(e_i(a))`$. Then $`u=\varphi^{-1}((u_i)_i)`$ lies in $`\mathsf U`$ by the criterion above, and $`u^{-1}x\in Q(\Gamma_{J_i}(e_i(a)))=\Gamma_J(a)`$ by Step 5. That is a contradiction. $`\square`$

With $`a=g_F`$ and $`e_i(g_F)=g_{F_i}`$ (Step 2), and since each $`\varphi_i`$ is a homomorphism, we get for all $`x,y\in G`$

```math
\chi_{g_F}(yxy^{-1})=\prod_i\chi^{(i)}_{g_{F_i}}\bigl(\varphi_i(y)\varphi_i(x)\varphi_i(y)^{-1}\bigr).\qquad\text{(P)}
```

**Step 7 (the measures).** *Claim C.* Let $`\Lambda`$ be a second countable topological group with its Borel $`\sigma`$-algebra (so multiplication and inversion are measurable). Let $`\mu`$ be an s-finite measure on $`\Lambda`$ that is invariant under all left and right translations, and $`C\le\Lambda`$ a measurable subgroup with $`0<\mu(C)<\infty`$. Then every s-finite right-invariant measure $`\nu`$ on $`\Lambda`$ equals $`d\,\mu`$ with $`d=\nu(C)/\mu(C)\in[0,\infty]`$.

*Proof.* Let $`A`$ be measurable. The set $`\{(x,y):1_A(x)1_C(yx^{-1})=1\}`$ is measurable, so Tonelli applies to $`\nu\otimes\mu`$ and $`\mu\otimes\nu`$. We have $`\{y:yx^{-1}\in C\}=Cx`$ and $`\mu(Cx)=\mu(C)`$. Using $`C^{-1}=C`$, we also have $`\{x:yx^{-1}\in C\}=Cy`$, and right invariance of $`\nu`$ gives $`\nu(A\cap Cy)=\nu(Ay^{-1}\cap C)`$. Hence

```math
\mu(C)\nu(A)=\int\!\!\int1_A(x)1_C(yx^{-1})\,d\mu(y)\,d\nu(x)=\int\nu(Ay^{-1}\cap C)\,d\mu(y)=\int\!\!\int1_C(x)1_A(xy)\,d\nu(x)\,d\mu(y)=\int_C\mu(x^{-1}A)\,d\nu(x)=\nu(C)\mu(A),
```

where the last two equalities use Tonelli and left invariance of $`\mu`$. Divide by $`\mu(C)\in(0,\infty)`$. $`\square`$

*Each $`\mathsf M_i`$ is bi-invariant.* $`F_i`$ is a standard level, so $`G_i`$ carries a Haar measure $`\lambda_i`$ that is also right invariant. It is $`\sigma`$-finite ($`G_i`$ is second countable and locally compact), and $`0<\lambda_i(K_i)<\infty`$ since $`K_i`$ is a nonempty compact open set. The group measure $`\mathsf M_i`$ is s-finite, being built from the s-finite measures of the level by pushforwards, products and convolutions. It is right invariant by [right invariance of the group measure](grh_is_mul_right_invariant_group_measure.md). By Claim C, $`\mathsf M_i=d_i\lambda_i`$ with $`d_i=\mathsf M_i(K_i)/\lambda_i(K_i)`$. Here $`d_i<\infty`$, because $`\mathsf M_i(K_i)<\infty`$ by [finiteness of the group measure on integral subgroups](grh_group_measure_ne_top.md). And $`d_i>0`$, because $`\mathsf M_i=\mathsf m_{0,\varrho+2}\ne0`$ by [nonvanishing of stack measures](grh_stack_measure_ne_zero.md). Hence $`\mathsf M_i`$ is left and right invariant, $`\sigma`$-finite, and satisfies $`0<\mathsf M_i(K_i)<\infty`$.

*The comparison constant.* On $`H`$ let $`\mu=\bigotimes_i\mathsf M_i`$. A left or right translation of $`H`$ is the product of translations of the factors, each preserving $`\mathsf M_i`$. So it preserves the product of these $`\sigma`$-finite measures, and $`\mu`$ is bi-invariant and $`\sigma`$-finite. The subgroup $`C=\prod_iK_i`$ is open and has $`\mu(C)=\prod_i\mathsf M_i(K_i)\in(0,\infty)`$. The measure $`\nu=\varphi_*\mathsf M`$ is s-finite, and it is right invariant because $`\mathsf M`$ is ([right invariance of the group measure](grh_is_mul_right_invariant_group_measure.md)) and $`\varphi`$ is an isomorphism: $`\nu(Bh)=\mathsf M(\varphi^{-1}(B)\varphi^{-1}(h))=\nu(B)`$. By Claim C there is $`t\in[0,\infty]`$ with

```math
\varphi_*\mathsf M=t\,\mu.
```

Moreover $`t\,\mu(C)=\mathsf M(\varphi^{-1}(C))=\mathsf M(K)<\infty`$, by Step 5 and [finiteness of the group measure](grh_group_measure_ne_top.md). Hence $`t<\infty`$.

**Step 8 (the integral and the measure factor).** Let $`Y_i\le G_i`$ be subgroups with $`K_{F_i}(g)\le Y_i\le K_i`$. Each $`Y_i`$ is open (it contains the open subgroup $`\Gamma_{J_i}(g_{F_i})`$), and $`\mathsf M_i(Y_i)\le\mathsf M_i(K_i)<\infty`$. We show

```math
\mathsf M(Q(Y))=t\prod_i\mathsf M_i(Y_i),\qquad \mathcal Q^0_F(Q(Y))=t^3\prod_i\mathcal Q^0_i(Y_i).\qquad\text{(F)}
```

The first identity holds because $`\mathsf M(Q(Y))=(\varphi_*\mathsf M)(\prod_iY_i)=t\prod_i\mathsf M_i(Y_i)`$.

For the second, put, for $`z\in G_i`$,

```math
I_i(z)=\int_{Y_i}\chi^{(i)}_{g_{F_i}}(yzy^{-1})\,d\mathsf M_i(y).
```

The integrand is continuous and bounded by $`1`$ (Claim A), and $`\mathsf M_i|_{Y_i}`$ is finite. By dominated convergence along sequences ($`G_i`$ is metrizable), $`I_i`$ is continuous, hence measurable. Fix $`x\in G`$, and let $`h(\tilde y)=1_{\prod Y_i}(\tilde y)\prod_i\chi^{(i)}_{g_{F_i}}(\tilde y_i\varphi_i(x)\tilde y_i^{-1})`$ on $`H`$. By (P), the function $`y\mapsto1_{Q(Y)}(y)\chi_{g_F}(yxy^{-1})`$ equals $`h\circ\varphi`$. By the change of variables along the measurable isomorphism $`\varphi`$, then $`\varphi_*\mathsf M=t\mu`$ with $`t<\infty`$, then Fubini for the product $`\mu|_{\prod Y_i}=\bigotimes_i\mathsf M_i|_{Y_i}`$ of finite measures and a product of bounded measurable functions of separate variables:

```math
\int_{Q(Y)}\chi_{g_F}(yxy^{-1})\,d\mathsf M(y)=\int_Hh\,d(\varphi_*\mathsf M)=t\int_Hh\,d\mu=t\prod_iI_i(\varphi_i(x)).
```

The outer integrand $`x\mapsto t^2\prod_i|I_i(\varphi_i(x))|^2`$ is measurable, so the lower integral defining $`\mathcal Q^0_F`$ is its Lebesgue integral. Change variables along $`\varphi`$ again and use Tonelli for the $`\sigma`$-finite product $`\mu`$:

```math
\mathcal Q^0_F(Q(Y))=\int_Ht^2\prod_i|I_i(\tilde x_i)|^2\,d(t\mu)(\tilde x)=t^3\prod_i\int_{G_i}|I_i|^2\,d\mathsf M_i=t^3\prod_i\mathcal Q^0_i(Y_i).
```

The last equality is the definition of the [floor-zero integral](../definitions/grh_floor_zero_form.md) of $`F_i`$, again with a measurable integrand. This proves (F).

**Step 9 (conclusion).** Put $`Z=Q(Z_\cdot)=\varphi^{-1}(\prod_iZ_i)`$, a subgroup of $`G`$.

*$`K_F(g)\le Z\le K`$.* By Step 5 and Step 3, $`K_F(g)=Q(K_{F_i}(g))\le Q(Z_\cdot)\le Q(K_\cdot)=K`$.

*Property 1.* Let $`x\in K^{\mathrm{lat}}`$ have reduction in $`\mathsf G_S^{\Sigma,d}`$. For each $`i`$, $`\varphi_i(x_T)=e_i(x_T)=x_{T_i}\in Z_i`$ by (1$`_i`$). Hence $`x_T\in Z`$.

*Property 2.* Apply (F) with $`Y=Z_\cdot`$ and with $`Y=K_\cdot`$ (recall $`K=Q(K_\cdot)`$). Note $`\prod_{i\in\Omega}c_i=c_\varnothing\prod_{s\in\Sigma}b^{6k}=(b^{6k})^{|\Sigma|}`$. Multiplication in $`[0,\infty]`$ is commutative and monotone in each factor, so (2$`_i`$) gives

```math
\mathcal Q^0_F(Z)\,\mathsf M(K)\,(b^{6k})^{|\Sigma|}=t^4\prod_{i\in\Omega}\Bigl(\mathcal Q^0_i(Z_i)\,\mathsf M_i(K_i)\,c_i\Bigr)\le t^4\prod_{i\in\Omega}\Bigl(\mathcal Q^0_i(K_i)\,\mathsf M_i(Z_i)\Bigr)=\mathcal Q^0_F(K)\,\mathsf M(Z).
```

$`\blacksquare`$

## Formalization

```lean
lemma IsFillingLevel.exists_intermediateGroup_lines [WeilData E]
    d [hT : Fact (↑S.gIdele⁻¹ ∈ integralOff T)] :
  ∃ Z : F.IntermediateGroup,
  (∀ k, S.reduction k ∈ S.fixingSet Sg d → S.toPlaces T k ∈ Z.1) ∧ let K := unitaryLevel R 1 _
  F.floorZeroForm Z * F.groupMeasure K * .ofReal (S.b ^ (6 * 𝔰.k)) ^ #Sg ≤
    F.floorZeroForm K * F.groupMeasure Z :=
```
