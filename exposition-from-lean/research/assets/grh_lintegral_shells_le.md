---
type: lemma
title: "Shell bound for functions dominated by the form majorant of a finite Bessel vector"
status: draft
source:
  kind: note
depends_on: [grh_is_cut_bessel_vector, grh_is_std_level_gauge, grh_has_fibre_bound_floor_quadric, grh_floor_mass_le_one, grh_gap_lintegral_positions_le, grh_form_majorant_sq_le, grh_exists_unit_mem_floor_values, grh_gap_has_mat_size_sub_one_of_floor_values, grh_exists_close_of_inner_ne_zero, grh_exists_ne_zero_of_pivot_modulus, grh_mem_unitri_group_of_mem_bessel_u, grh_is_mul_right_invariant_group_measure, grh_group_measure_box_set_le, grh_pairing_norm_mul_le_mass_ratio, grh_stack_measure_ne_zero]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_n, grh_shape_k, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_integral_place_phase, grh_group_measure, grh_gauge, grh_size_2, grh_is_head, grh_head_density, grh_form_majorant, grh_self_norm_product, grh_volume_exponent, grh_floor_modulus, grh_ideal_zeta, grh_bessel_u, grh_is_bessel, grh_is_near, grh_floor_values, grh_has_mat_size, grh_pairing_norm, grh_pivot_modulus, grh_floor_measure, grh_stack_measure, grh_weyl_elem, grh_is_valuation_pair, grh_place_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.lintegral_shells_le"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "275-333"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution $`a\mapsto\bar a`$ and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$ and modulus $`\mathrm{mod}_A`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ ([frame length](../definitions/grh_shape_n.md)) and $`k=|\kappa|`$ ([number of indices](../definitions/grh_shape_k.md)), and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$, positions $`C_{\mathrm{pos}}`$ and [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$. For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. Write $`K_F(g)=\Gamma_{J_T}(g)`$, and let $`Z`$ be a subgroup of $`G`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$.

Let $`\chi_g`$ be the [Bessel phase](../definitions/grh_integral_place_phase.md), and let $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ be the finite Bessel vector of $`Z`$: $`\mathcal C_Z`$ is the finite set of right cosets $`K_F(g)a`$ with $`a\in Z`$, each coset $`c`$ has a fixed representative $`a_c\in Z`$, $`W_Z(y)_c=\chi_g(ya_c^{-1})`$, and $`\mathbb C^{\mathcal C_Z}`$ carries the standard Hermitian inner product. Put

```math
v=\prod_{l=0}^{\varrho-1}\mathrm{mod}^{(l)}(g)\in[0,\infty],
```

the product of the [floor moduli](../definitions/grh_floor_modulus.md) at $`g`$.

Let $`j\le\varrho`$ and $`t\in\mathbb N`$ with $`t+10^8n^4\le k`$. Let $`\alpha\in A^\times`$ with $`\alpha\in R`$ and $`\bar\alpha=\alpha`$, and let $`\Gamma`$ be the [gauge](../definitions/grh_gauge.md) for $`F`$ of depth $`\alpha`$: its [size](../definitions/grh_size_2.md) sets are $`B_i=\{x\in A:\alpha^ix\in R\}`$ and its constant is $`\Lambda=2/\mathrm{mod}_A(\alpha)`$. Let $`p,q\colon\mathbb N\to A^\times`$ be [heads of length](../definitions/grh_is_head.md) $`j`$ for $`\Gamma`$, and if $`j\ne0`$ assume $`g^{-1}\in B_1`$. Let $`f\colon G\to[0,\infty]`$ be a function and $`e\in[0,\infty]`$, and assume:

1. $`f(x)\le\mathcal Q^+_j(x)`$ for every $`x\in G`$, where $`\mathcal Q^+_j`$ is the [form majorant](../definitions/grh_form_majorant.md) of $`p,q`$ and $`W=W'=W_Z`$;
2. if $`e<1`$, then for every $`x\in C_{\mathrm{pos}}`$,

   $`\displaystyle f(x)^2\le\bigl(e^{s_F}\bigr)^2\,\mathsf D_j(p,q,W_Z,W_Z;x),`$

   where $`s_F`$ is the [volume exponent](../definitions/grh_volume_exponent.md) and $`\mathsf D_j`$ the [self-norm product](../definitions/grh_self_norm_product.md) for the gauge $`\Gamma`$.

Then, with $`\kappa_j(p,q)`$ the [head density](../definitions/grh_head_density.md),

```math
\kappa_j(p,q)\int_G^{-}f\,d\mathsf M\le\min(1,e)^t\cdot\frac{\mathsf M(Z)\,\mathsf M\bigl(K_F(g)\bigr)}{v^2}\cdot\Lambda^{10^9n^4}
```

in $`[0,\infty]`$, where the integral is the lower Lebesgue integral and $`a/b=a\cdot b^{-1}`$.

## Proof

Arithmetic is in $`[0,\infty]`$ with $`0\cdot\infty=0`$, $`a/b=a\cdot b^{-1}`$ and natural-number powers with $`a^0=1`$. Write $`W=W_Z`$, $`K=K_F(g)`$, $`\mathcal I`$ for the full index set of the matrices of $`G`$, $`B_i=\{x\in A:\alpha^ix\in R\}`$ for the sizes of $`\Gamma`$, $`\Lambda=2/\mathrm{mod}_A(\alpha)`$ for its constant, $`\mathsf D_j(x)=\mathsf D_j(p,q,W,W;x)`$, and

```math
\mu_Z=\frac{\mathsf M(Z)\,\mathsf M(K)}{v^2}.
```

For $`S\subseteq G`$ put $`\rho(S)=\int^-_Sf\,d\mathsf M`$, the lower integral over $`S`$ (as in [the positions lemma](grh_gap_lintegral_positions_le.md)).

**Step 0 (standing facts).**

(a) *Gauges.* By [the gauge of a standard level](grh_is_std_level_gauge.md), for every $`\beta\in A^\times`$ with $`\beta\in R`$ and $`\bar\beta=\beta`$ there is a [gauge](../definitions/grh_gauge.md) $`\Gamma_\beta`$ for $`F`$ with sizes $`\{x:\beta^ix\in R\}`$ and constant $`2/\mathrm{mod}_A(\beta)`$; $`\Gamma=\Gamma_\alpha`$. Every gauge satisfies: its constant is at least $`2`$ (so at least $`1`$), and $`\mathrm{mod}_A(u)\le\Lambda_{\Gamma_\beta}^i`$ for every unit $`u`$ lying in its $`i`$-th size set. Since $`R`$ is stable under the involution (adelic condition of the [integral place](../definitions/grh_integral_place.md)), $`\bar u\in R`$ for $`u\in R`$.

(b) *Modulus.* $`\mathrm{mod}_A`$ is a multiplicative monoid homomorphism with $`\mathrm{mod}_A(\bar x)=\mathrm{mod}_A(x)`$ ([place structure](../definitions/grh_place_2.md)). For $`u\in A^\times`$, $`\mathrm{mod}_A(u)\mathrm{mod}_A(u^{-1})=\mathrm{mod}_A(1)=1`$, so $`\mathrm{mod}_A(u)\in(0,\infty)`$. The Plancherel constant is $`c(A)=1`$ (requirement 1 of an [integral place](../definitions/grh_integral_place.md)).

(c) *The Bessel vector.* By [the cut property of the finite Bessel vector](grh_is_cut_bessel_vector.md), $`W`$ is a [Bessel function](../definitions/grh_is_bessel.md) of frequency $`g^{-1}`$ and, whenever $`W(y)\ne0`$, some $`u\in\mathsf U`$ has $`uy\in B_{\mathrm{box}}`$. Since $`\mathsf U\subseteq Q_l`$ for every $`l`$ ([unitriangularity of the Bessel subgroup](grh_mem_unitri_group_of_mem_bessel_u.md)), $`W(y)\ne0`$ implies that $`y`$ is [near](../definitions/grh_is_near.md) at every floor $`l`$.

(d) *Numbers.* $`n=\varrho+1\ge1`$. The [standard level](../definitions/grh_is_std_level.md) gives $`\zeta_R(m)^n\le1+2^{-n}`$, $`m<9n`$, and the level condition $`k+1=|\iota|+2(m+1)+2`$. First, $`\zeta_R(m)\le2`$: otherwise $`\zeta_R(m)>2\ge1`$, so $`\zeta_R(m)^n\ge\zeta_R(m)>2\ge1+2^{-n}`$. Next, $`m\le9n-1\le50000n^2`$. Finally $`|\iota|=k-2m-3`$, so the [volume exponent](../definitions/grh_volume_exponent.md) of $`F\in\mathcal L(\iota,T,m+1)`$ satisfies, in $`\mathbb Z`$,

```math
s_F\ge|\iota|-(3n+1+(m+1))=k-3m-3n-5\ge k-30n-2\ge t+10^8n^4-30n-2\ge t+8\cdot10^7n^4 .
```

(e) *Lower integrals.* For any $`S\subseteq G`$, the restricted Borel measure $`\mathsf M_S`$ has value $`\mathsf M^*(B\cap S)`$ on each Borel set $`B`$, where $`\mathsf M^*`$ is the outer measure induced by $`\mathsf M`$. The Carathéodory property of Borel sets gives countable additivity in $`B`$. Thus $`\rho(S)=\int_G^- f\,d\mathsf M_S`$, including for the shells in Step 8, and $`\mathsf M_G=\mathsf M`$. If $`S\subseteq\bigcup_i S_i`$ is a countable cover, outer subadditivity on each $`B\cap S`$ gives $`\mathsf M_S\le\sum_i\mathsf M_{S_i}`$. For every nonnegative Borel simple function $`h\le f`$, it follows that

```math
\int_G^- h\,d\mathsf M_S\le\sum_i\int_G^- h\,d\mathsf M_{S_i}\le\sum_i\rho(S_i).
```

Taking the supremum over $`h`$ gives $`\rho(S)\le\sum_i\rho(S_i)`$, also giving monotonicity for a cover by one set.

**Step 1 (the group measure is Haar).** Give $`D=\mathrm{Mat}_{\mathcal I}(A)`$ the finite product topology. Since $`A`$ is locally compact and Polish (in particular Hausdorff), so are $`D`$ and $`D\times D`$. The units topology identifies $`\mathrm{GL}_{\mathcal I}(A)`$ with the closed subset of pairs $`(X,Y)`$ satisfying $`XY=YX=1`$, via $`X\mapsto(X,X^{-1})`$. The additional equation $`X^*J_TX=J_T`$ is closed because the involution and ring operations are continuous and $`D`$ is Hausdorff. Thus $`G`$ is locally compact, Hausdorff, and Polish, hence second countable. In these coordinates multiplication is $`(X,Y)(X',Y')=(XX',Y'Y)`$ and inversion interchanges the two coordinates, so both operations are continuous, making $`G`$ a locally compact Hausdorff topological group. In particular, on $`G`$ the inverse matrix is $`J_T^{-1}X^*J_T`$.

The standard-level box $`K_0=\Gamma_{J_T}(1)=B_{\mathrm{box}}`$ contains the identity and is open in $`G`$ because its finitely many entry conditions on $`X`$ and $`X^{-1}`$ are membership in the open subring $`R`$. By [the box bound for the standard level](grh_group_measure_box_set_le.md), $`\mathsf M(K_0)\le 1+2^{-n}<\infty`$. Since $`\mathsf M`$ is [right invariant](grh_is_mul_right_invariant_group_measure.md) as the group measure of the level $`F`$, every open right translate $`K_0x`$ ($`x\in G`$) has the same finite mass $`\mathsf M(K_0x)=\mathsf M(K_0)<\infty`$. Because these open translates cover $`G`$, every point of $`G`$ has an open neighbourhood of finite $`\mathsf M`$-measure, so $`\mathsf M`$ is a locally finite Borel measure; in particular, every compact subset of $`G`$ is covered by finitely many translates $`K_0x`$ and therefore has finite $`\mathsf M`$-measure. On a locally compact, Hausdorff, second-countable space, every open set is $`\sigma`$-compact, so every Borel measure that is finite on compact sets is regular, hence a Radon measure (Rudin, *Real and Complex Analysis*, Thm. 2.18). Moreover, by [nonvanishing of the stack measure](grh_stack_measure_ne_zero.md) for $`F`$ at $`(l,i)=(0,\varrho+2)`$, $`\mathsf M=\mathsf m_{0,\varrho+2}\ne0`$.

The [standard level](../definitions/grh_is_std_level.md) supplies a left Haar measure $`\nu`$ on $`G`$ that is also right invariant; in particular, $`\nu`$ is a nonzero right-invariant Radon measure. Pushing both $`\mathsf M`$ and $`\nu`$ forward by the homeomorphism $`\mathrm{inv}(x)=x^{-1}`$ yields two nonzero Radon measures $`\mathrm{inv}_*\mathsf M`$ and $`\mathrm{inv}_*\nu`$ on $`G`$ that are left invariant, because $`\mathrm{inv}^{-1}(xE)=E^{-1}x^{-1}`$ has the same measure as $`E^{-1}`$ by right invariance. By uniqueness of Haar measure on a locally compact Hausdorff group (Knapp, *Advanced Real Analysis*, Thm. 6.8), there exists $`d\in(0,\infty)`$ such that $`\mathrm{inv}_*\mathsf M=d\,\mathrm{inv}_*\nu`$, and pushing forward by $`\mathrm{inv}`$ again gives $`\mathsf M=d\nu`$. Since $`\nu`$ is a left Haar measure on $`G`$ and $`0< d<\infty`$, $`\mathsf M=d\nu`$ is a Haar measure on $`G`$.

**Step 2 (Claim 2: non-orthogonality).** *If $`x,y\in G`$ and $`\langle W(x),W(y)\rangle\ne0`$, there are $`u,v\in\mathsf U`$ with $`(ux)^{-1}(vy)\in K`$.*

The inner product is a sum over $`c\in\mathcal C_Z`$ of products of $`W(x)_c=\chi_g(xa_c^{-1})`$ and $`W(y)_c=\chi_g(ya_c^{-1})`$ (one of them conjugated), so for some $`c`$ both are nonzero. By the definition of the [Bessel phase](../definitions/grh_integral_place_phase.md), $`\chi_g(z)\ne0`$ forces some $`u'\in\mathsf U`$ with $`u'^{-1}z\in K`$. So there are $`u',v'\in\mathsf U`$ with $`k_1=u'^{-1}xa_c^{-1}\in K`$ and $`k_2=v'^{-1}ya_c^{-1}\in K`$. Put $`u=u'^{-1}`$ and $`v=v'^{-1}`$. Then $`(ux)^{-1}(vy)=a_c^{-1}(k_1^{-1}k_2)a_c`$. The group $`K`$ is normal in $`\Gamma_{J_T}(1)`$: for $`h\in\Gamma_{J_T}(1)`$ and $`k\in K`$, the matrices $`hkh^{-1}`$ and $`hk^{-1}h^{-1}`$ have entries in $`R`$, and $`g^{-1}(hkh^{-1}-1)=h\,\bigl(g^{-1}(k-1)\bigr)\,h^{-1}`$ has entries in $`R`$. Since $`a_c\in Z\le\Gamma_{J_T}(1)`$, $`(ux)^{-1}(vy)\in K`$.

**Step 3 (Claim 3: support).** *If $`f(x)\ne0`$ then $`x\in C_{\mathrm{pos}}`$.*

By hypothesis 1, $`\mathcal Q^+_j(x)\ge f(x)>0`$. By definition of the [form majorant](../definitions/grh_form_majorant.md), $`\mathcal Q^+_j(x)`$ is the lower integral against $`\mathsf m_{0,j}`$ of $`y\mapsto|k_0|_j(y,yx)\,|k_1|_j(w_p^{-1}y,w_p^{-1}yx)`$, where $`k_0(u,u')=\langle W(u),W(u')\rangle`$, $`k_1(u,u')=\langle W(u),W(w_q^{-1}w_pu')\rangle`$, and $`|\cdot|_j`$ is the [pivot modulus](../definitions/grh_pivot_modulus.md). A lower integral of the zero function vanishes, so for some $`y\in G`$ the integrand is nonzero, and in particular $`|k_0|_j(y,yx)\ne0`$. By [the nonvanishing of the pivot modulus](grh_exists_ne_zero_of_pivot_modulus.md) (with $`l=j`$, $`k=k_0`$), some $`s\in H_j`$ has $`\langle W(sy),W(syx)\rangle\ne0`$. Claim 2 gives $`u,v\in\mathsf U`$ with $`k:=(usy)^{-1}(vsyx)\in K`$. With $`z=sy`$ and $`w=v^{-1}u\in\mathsf U`$,

```math
z^{-1}wz\cdot k=z^{-1}v^{-1}u\,z\,z^{-1}u^{-1}v\,z\,x=x .
```

Hence $`x\in\{z^{-1}wz:z\in G,\ w\in\mathsf U\}\cdot K=C_{\mathrm{pos}}`$ (standard level).

**Step 4 (Claim 4: floor mass).** *For every $`h\in G`$, $`\theta_j(\{t\in G:th\text{ is near at floor }j+1\})\le V:=2^{1287n}`$.*

Let $`\Gamma_1`$ be the gauge of depth $`1`$ (Step 0(a)); its sizes are all equal to $`R`$ and its constant is $`2/\mathrm{mod}_A(1)=2`$. By [the fibre bound of the floor quadric](grh_has_fibre_bound_floor_quadric.md) for $`\Gamma_1`$, $`b=j\le\varrho`$ and size $`7`$, the floor quadric measure $`\mathsf q_j`$ has the fibre bound at floor $`j`$, size $`7`$, with constant $`2^{99n(7+6)}=2^{1287n}`$. By [the floor mass bound](grh_floor_mass_le_one.md) with $`b=j\in\{0,\ldots,n-1\}`$, for every $`h`$, $`\theta_j(\{\sigma:\exists\xi\in Q_{j+1},\ \xi\sigma h\in B_{\mathrm{box}}\})\le2^{1287n}\mathrm{vol}(R)^{|\iota|}=2^{1287n}`$. The set on the left is exactly the set in the claim. Note $`1\le V\le\Lambda^{1287n}\le\Lambda^{9999n}`$, since $`2\le\Lambda`$.

**Step 5 (Claim 5: content).** *Let $`L`$ be a finite set and $`p\colon L\to A`$ with $`p(\ell_0)=1`$ for some $`\ell_0`$. There is $`c\in A^\times`$ with $`c\in R`$ and $`\{\varepsilon\in A:\varepsilon p(\ell)\in R\ \forall\ell\}=cR`$.*

For $`a,b\in A`$, the [valuation-pair](../definitions/grh_is_valuation_pair.md) property of $`R`$ gives an idempotent $`e\in R`$ with $`Ra+Rb\subseteq Rd`$, $`d=a-e(a-b)=(1-e)a+eb\in Ra+Rb`$; so $`Ra+Rb=Rd`$. By induction on $`|L|`$, $`\sum_\ell Rp(\ell)=Rd`$ for some $`d\in A`$. As $`1=p(\ell_0)\in Rd`$, $`1=sd`$ with $`s\in R`$, so $`d`$ is a unit and $`d^{-1}=s\in R`$. For $`\varepsilon\in A`$: $`\varepsilon p(\ell)\in R`$ for all $`\ell`$ $`\iff`$ $`\varepsilon Rd\subseteq R`$ $`\iff`$ $`\varepsilon d\in R`$ $`\iff`$ $`\varepsilon\in d^{-1}R`$. Take $`c=d^{-1}`$.

**Step 6 (Claim 6: index).** *If $`c\in A^\times`$ and $`c\in R`$, then $`I=cR`$ is an ideal of $`R`$ of finite index $`[R:I]=\mathrm{mod}_A(c)^{-1}`$.*

By the place axiom for the $`1\times1`$ matrix $`(c^{-1})`$, for any Borel set $`E\subseteq A`$, $`\mathrm{vol}(cE)=\mathrm{vol}(\{x:c^{-1}x\in E\})=\mathrm{mod}_A(c^{-1})^{-1}\mathrm{vol}(E)=\mathrm{mod}_A(c)\mathrm{vol}(E)`$. So $`\mathrm{vol}(cR)=\mathrm{mod}_A(c)\in(0,\infty)`$. The set $`cR\subseteq R`$ is an additive subgroup and is open (image of the open $`R`$ under the homeomorphism $`x\mapsto cx`$). Its cosets form a disjoint open cover of the compact $`R`$, so there are finitely many, say $`N`$. Each has volume $`\mathrm{mod}_A(c)`$, so $`1=\mathrm{vol}(R)=N\mathrm{mod}_A(c)`$.

**Shells.** For $`x\in C_{\mathrm{pos}}`$ define $`D_x\colon\{*\}\sqcup(\mathcal I\times\mathcal I)\to A`$ by $`D_x(*)=1`$ and $`D_x(a,b)=(g^{-1}(x-1))_{ab}`$, and $`E_x=\{\varepsilon\in A:\varepsilon D_x(i)\in R\ \forall i\}`$. By Claim 5, $`E_x=c_xR`$ for some unit $`c_x\in R`$. For an ideal $`I`$ of $`R`$ put $`S(I)=\{x\in C_{\mathrm{pos}}:E_x=I\}`$. Then $`x\in S(c_xR)`$.

**Step 7 (Claim 7: pointwise bound on a shell).** Fix $`c\in A^\times`$ with $`c\in R`$, and $`I=cR`$. Let $`\sigma\in[0,\infty]`$ be the $`400n^2`$-th root with

```math
\sigma^{400n^2}=\mathrm{mod}_A(c)\,\Lambda^{99n(10n+1)},
```

and put $`\sigma_1=\min(\sigma,1)`$, $`\mu_0=\min(\sigma_1,e)`$, $`e_0=\mu_0^{s_F}\Lambda^{9999n}`$. *Then $`f(x)^2\le e_0^2\,\mathsf D_j(x)`$ for every $`x\in S(I)`$.*

Fix $`x\in S(I)`$; so $`x\in C_{\mathrm{pos}}`$ and $`E_x=cR`$.

*Case $`e<\sigma_1`$.* Then $`\mu_0=e<1`$, and hypothesis 2 gives $`f(x)^2\le(e^{s_F})^2\mathsf D_j(x)\le(e^{s_F}\Lambda^{9999n})^2\mathsf D_j(x)=e_0^2\mathsf D_j(x)`$, as $`\Lambda\ge1`$.

*Case $`\sigma_1\le e`$.* Then $`\mu_0=\sigma_1`$. Apply [the square bound for the form majorant](grh_form_majorant_sq_le.md) to $`W`$, $`W'=W`$, the gauge $`\Gamma`$, the head $`p`$, $`x\in C_{\mathrm{pos}}`$, $`j\le\varrho`$, the Haar measure $`\mathsf M`$, $`\sigma'=\sigma_1^2`$ and $`V=2^{1287n}`$. Its hypotheses hold. $`W`$ is cut and $`W'`$ is Bessel of frequency $`g^{-1}`$, and $`W'(y)\ne0`$ implies $`y`$ near at $`j`$ (Step 0(c)). The floor mass bound is Claim 4, and $`1\le V`$. The capping hypothesis is proved below. It yields $`\mathcal Q^+_j(x)^2\le(\sigma_1^2)^{s_F}V^2\mathsf D_j(x)`$. With hypothesis 1 and $`V\le\Lambda^{9999n}`$,

```math
f(x)^2\le\mathcal Q^+_j(x)^2\le\bigl(\sigma_1^{s_F}\Lambda^{9999n}\bigr)^2\mathsf D_j(x)=e_0^2\,\mathsf D_j(x).
```

*Capping hypothesis.* Assume $`\sigma_1^2<1`$. Let $`y\in G`$ with $`\langle W(y),W(yx)\rangle\ne0`$ and such that $`w_p^{-1}y`$ and $`w_q^{-1}(yx)`$ are near at $`j`$, where $`w_p=w_{T,j}(p)`$ and $`w_q=w_{T,j}(q)`$ are the [Weyl elements](../definitions/grh_weyl_elem.md). We must find $`a\in\{0,\ldots,\varrho-1\}`$ with $`j\le a`$ and $`\mathrm{vol}(\mathfrak g_a(y,yx))\le\sigma_1^2`$, where $`\mathfrak g_a`$ is the set of [floor values](../definitions/grh_floor_values.md). Suppose instead that $`\mathrm{vol}(\mathfrak g_a(y,yx))>\sigma_1^2`$ for all $`a\in\mathcal A:=\{a\in\{0,\ldots,\varrho-1\}:j\le a\}`$. From $`\sigma_1^2<1`$ we get $`\sigma<1`$ and $`\sigma_1=\sigma`$.

(i) For each $`a\in\{0,\ldots,\varrho-1\}`$, [the unit in the floor values](grh_exists_unit_mem_floor_values.md) (points $`y`$, $`x`$, $`yx`$; $`\langle W(y),W(yx)\rangle\ne0`$) gives $`d_a\in A^\times`$ with $`d_a\in R`$, $`d_a\in\mathfrak g_a(y,yx)`$ and $`\mathrm{vol}(\mathfrak g_a(y,yx))\le\mathrm{mod}_A(d_a)`$. Let $`C=\prod_{a\in\mathcal A}d_a`$. Then $`C\in A^\times\cap R`$, $`\bar C\in R`$, and $`Cd_a^{-1}=\prod_{b\in\mathcal A\setminus\{a\}}d_b\in R`$ for $`a\in\mathcal A`$.

(ii) Put $`\beta=\alpha^{10n+1}\bar CC`$, a unit in $`R`$ with $`\bar\beta=\beta`$. Let $`\Gamma''=\Gamma_\beta`$, with sizes $`B''_i=\{z:\beta^iz\in R\}`$. Apply [the matrix-size bound from floor values](grh_gap_has_mat_size_sub_one_of_floor_values.md) with its gauges $`\Gamma:=\Gamma''`$ and $`S:=\Gamma`$, the heads $`p,q`$ for $`\Gamma`$, $`j\le\varrho`$, and the points $`y`$ and $`x`$ (so that its $`xy`$ is our $`yx`$). Its hypotheses:
- if $`j\ne0`$ and $`c'\in B_{10n}`$: $`\alpha^{10n}c'\in R`$ and $`\alpha g^{-1}\in R`$ (as $`g^{-1}\in B_1`$), so $`\beta g^{-1}c'=\bar CC(\alpha^{10n}c')(\alpha g^{-1})\in R`$, i.e. $`g^{-1}c'\in B''_1`$;
- condition 1 holds by [close boxed translates](grh_exists_close_of_inner_ne_zero.md) for the gauge $`\Gamma''`$ and the points $`y`$, $`yx`$;
- condition 2 is the nearness assumption;
- condition 3: for $`a\in\mathcal A`$ the unit $`d_a\in\mathfrak g_a(y,yx)`$ satisfies $`\beta d_a^{-1}=\alpha^{10n+1}\bar C(Cd_a^{-1})\in R`$, i.e. $`d_a^{-1}\in B''_1`$.

So $`g^{-1}(x-1)`$ [has size](../definitions/grh_has_mat_size.md) $`99n`$ for $`\Gamma''`$: $`\beta^{99n}(g^{-1}(x-1))_{ab}\in R`$ for all $`a,b`$.

(iii) Let $`\varepsilon=\beta^{99n}`$. Then $`\varepsilon D_x(*)=\varepsilon\in R`$ and $`\varepsilon D_x(a,b)\in R`$ by (ii), so $`\varepsilon\in E_x=cR`$, i.e. $`c^{-1}\beta^{99n}\in R`$. Thus $`\alpha^{99n(10n+1)}\cdot c^{-1}(\bar CC)^{99n}\in R`$, so the unit $`c^{-1}(\bar CC)^{99n}`$ lies in $`B_{99n(10n+1)}`$. The gauge axiom for $`\Gamma`$ and Step 0(b) give

```math
\mathrm{mod}_A(c)^{-1}\mathrm{mod}_A(C)^{198n}\le\Lambda^{99n(10n+1)},\qquad\text{so}\qquad \mathrm{mod}_A(C)^{198n}\le\sigma^{400n^2}.
```

(iv) Let $`N=|\mathcal A|\le\varrho\le n-1`$, so $`396nN+1\le400n^2`$. Since $`\sigma\le1`$, $`\sigma^{400n^2}\le\sigma^{396nN+1}`$. For $`a\in\mathcal A`$, $`\sigma^2=\sigma_1^2<\mathrm{vol}(\mathfrak g_a(y,yx))\le\mathrm{mod}_A(d_a)`$, so $`\sigma^{396nN}=\prod_{a\in\mathcal A}(\sigma^2)^{198n}\le\mathrm{mod}_A(C)^{198n}`$. Together with (iii):

```math
\mathrm{mod}_A(C)^{198n}\le\sigma\cdot\sigma^{396nN}\le\sigma\cdot\mathrm{mod}_A(C)^{198n}.
```

As $`\mathrm{mod}_A(C)^{198n}\in(0,\infty)`$, this gives $`1\le\sigma`$, contradicting $`\sigma<1`$. The capping hypothesis holds, and Claim 7 is proved.

**Step 8 (Claim 8: the shell bound).** *With $`c`$, $`I=cR`$, $`\sigma`$, $`e_0`$ as in Claim 7,*

```math
[R:I]^m\,\kappa_j(p,q)\,\rho(S(I))\le V':=\min(1,e)^t\,\mu_Z\,\Lambda^{9\cdot10^8n^4}\,2^{10^5n^2}.
```

Let $`\Gamma'=\Gamma_{\bar cc}`$ (a self-conjugate unit in $`R`$), with sizes $`B'_i=\{z:(\bar cc)^iz\in R\}`$ and constant $`\Lambda'=2/\mathrm{mod}_A(\bar cc)=2\mathrm{mod}_A(c)^{-2}\ge2`$.

(i) $`c^{-1}\in B'_1`$, since $`\bar cc\,c^{-1}=\bar c\in R`$. So $`\mathrm{mod}_A(c^{-1})\le\Lambda'`$. By Claim 6, $`[R:I]=\mathrm{mod}_A(c)^{-1}=\mathrm{mod}_A(c^{-1})\le\Lambda'`$, and $`[R:I]^m\le\Lambda'^m\le\Lambda'^{50000n^2}`$ (Step 0(d), $`\Lambda'\ge1`$).

(ii) $`S(I)\subseteq C_{\mathrm{pos}}`$. For $`x\in S(I)`$, $`c\in cR=E_x`$, so $`c\,(g^{-1}(x-1))_{ab}\in R`$ and hence $`\bar cc\,(g^{-1}(x-1))_{ab}\in R`$: $`g^{-1}(x-1)`$ has size $`1`$ for $`\Gamma'`$.

(iii) Apply [the positions lemma](grh_gap_lintegral_positions_le.md) with the Haar measure $`\mathsf M`$, the gauges $`\Gamma,\Gamma'`$, $`W`$ cut, $`W'=W`$ Bessel of frequency $`g^{-1}`$, $`j\le\varrho`$, the head $`q`$ for $`\Gamma`$, $`\Theta=\mathcal N_F(W,W)`$ (so $`\mathcal N_F(W,W)\mathcal N_F(W,W)=\Theta^2`$), $`S=S(I)`$ (by (ii)), and $`e=e_0`$ with Claim 7. With $`c(A)=1`$:

```math
\kappa_j(p,q)\,\rho(S(I))\le e_0\,v\,\Lambda^{1500000n^3}\,\Lambda'^{50000n^2}\,\Theta\,\Lambda .
```

(iv) Since $`\mu_0\le1`$ and $`s_F\ge8\cdot10^7n^4+t`$ (Step 0(d)), $`\mu_0^{s_F}\le\mu_0^{8\cdot10^7n^4}\mu_0^t\le\sigma^{8\cdot10^7n^4}\min(1,e)^t`$, because $`\mu_0\le\sigma`$ and $`\mu_0\le\min(1,e)`$. Moreover $`\sigma^{8\cdot10^7n^4}=(\sigma^{400n^2})^{200000n^2}=\mathrm{mod}_A(c)^{2\cdot10^5n^2}\Lambda^{99n(10n+1)\cdot2\cdot10^5n^2}`$.

(v) Combining (i), (iii), (iv):

```math
[R:I]^m\kappa_j(p,q)\rho(S(I))\le\Lambda'^{10^5n^2}\mathrm{mod}_A(c)^{2\cdot10^5n^2}\cdot\min(1,e)^t\cdot\Lambda^{E}\cdot v\Theta,
```

with $`E=99n(10n+1)\cdot2\cdot10^5n^2+9999n+1500000n^3+1`$. Here $`\Lambda'^{10^5n^2}\mathrm{mod}_A(c)^{2\cdot10^5n^2}=(2\mathrm{mod}_A(c)^{-2}\mathrm{mod}_A(c)^2)^{10^5n^2}=2^{10^5n^2}`$ by Step 0(b). Also $`E\le(2.178\cdot10^8+1.5\cdot10^6+10^4)n^4\le9\cdot10^8n^4`$ and $`\Lambda\ge1`$. Finally $`v\Theta=\mathcal N_F(W,W)\,v\le\mu_Z`$ by [the pairing-norm bound](grh_pairing_norm_mul_le_mass_ratio.md). This proves Claim 8.

**Step 9 (summation over ideals).** Let $`\mathfrak F`$ be the set of ideals of $`R`$ of finite index. It is countable: $`\zeta_R(m)\le2<\infty`$ by Step 0(d), and every term $`[R:I]^{-m}`$ of the [ideal zeta sum](../definitions/grh_ideal_zeta.md) is positive. If $`\mathfrak F`$ were uncountable, then for some $`r\ge1`$ infinitely many terms would be at least $`1/r`$, and the partial sums would be unbounded. Let $`\mathfrak F_0=\{c_xR:x\in C_{\mathrm{pos}}\}\subseteq\mathfrak F`$ (Claim 6). Then $`C_{\mathrm{pos}}\subseteq\bigcup_{I\in\mathfrak F_0}S(I)`$. For $`I\in\mathfrak F_0`$, Claim 8 and $`[R:I]^m\in[1,\infty)`$ give $`\kappa_j(p,q)\rho(S(I))\le[R:I]^{-m}V'`$. By Step 0(e),

```math
\kappa_j(p,q)\,\rho(C_{\mathrm{pos}})\le\sum_{I\in\mathfrak F_0}\kappa_j(p,q)\,\rho(S(I))\le\sum_{I\in\mathfrak F_0}[R:I]^{-m}V'\le\zeta_R(m)\,V'\le2V'.
```

**Step 10 (conclusion).** $`C_{\mathrm{pos}}`$ is measurable (level data), and by Claim 3, $`f=0`$ on $`G\setminus C_{\mathrm{pos}}`$. So $`\rho(G\setminus C_{\mathrm{pos}})=0`$: every measurable simple function below $`f`$ vanishes on the set carrying the restricted measure. By subadditivity, $`\rho(G)\le\rho(C_{\mathrm{pos}})`$. Since $`2\le\Lambda`$, $`\Lambda\ge1`$ and $`1+10^5n^2+9\cdot10^8n^4\le10^9n^4`$,

```math
\kappa_j(p,q)\int^-_Gf\,d\mathsf M\le2V'=\min(1,e)^t\,\mu_Z\cdot2\cdot2^{10^5n^2}\Lambda^{9\cdot10^8n^4}\le\min(1,e)^t\cdot\frac{\mathsf M(Z)\,\mathsf M(K)}{v^2}\cdot\Lambda^{10^9n^4}.
```

$`\blacksquare`$

## Formalization

```lean
lemma lintegral_shells_le (hj : j ≤ 𝔰.ϱ) (hr : t + 10 ^ 8 * 𝔰.n ^ 4 ≤ 𝔰.k) {α a sα} (hΓ : Γ =
  gauge α a sα) (H : Γ.IsHead j p ∧ Γ.IsHead j q ∧ (j ≠ 0 → ↑F.g⁻¹ ∈ Γ.ofSize 1)) {f : _ →
  _} {e} (hf : ∀ {x}, f x ≤ F.formMajorant j
  p q Z.besselVector Z.besselVector x) (he : e < 1 → ∀ x ∈ F.positions, f x ^ 2 ≤ (e ^
  F.volumeExponent) ^ 2 * Γ.selfNormProduct j p q Z.besselVector Z.besselVector x) : F.headDensity j
  p q * ∫⁻ x, f x ∂F.groupMeasure ≤ min 1 e ^ t * Z.massRatio * Γ.Λ ^ (10 ^ 9 * 𝔰.n ^ 4) :=
```
