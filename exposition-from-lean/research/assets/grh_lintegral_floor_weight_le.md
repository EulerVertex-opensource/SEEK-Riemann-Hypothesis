---
type: lemma
title: "Heisenberg integral of the floor weight over positions of size one"
status: draft
source:
  kind: note
depends_on: [grh_exists_floor_group_mul_unipotent_below, grh_floor_weight_mul_left, grh_asc_conv_heisenberg_measure_invariant, grh_asc_conv_heisenberg_measure_dirac_comm, grh_exists_ne_zero_of_ae, grh_ae_asc_conv_mem_unipotent_below, grh_lintegral_heisenberg_measure_le, grh_set_l_integral_orthonormal_part_le, grh_has_fibre_bound_floor_volume, grh_heisenberg_elem_mem_floor_unipotent, grh_conj_mem_unipotent_below, grh_floor_weight_succ, grh_unipotent_below_mul_vec_apply, grh_heisenberg_elem_inv, grh_heisenberg_elem_mul_vec, lib_tonelli_nonnegative]
uses_definitions: [grh_place_2, grh_split_gram, grh_level_2, grh_gauge, grh_has_mat_size, grh_floor_weight, grh_is_near, grh_asc_conv, grh_heisenberg_measure, grh_floor_modulus, grh_shape_n, grh_floor_values, grh_close_pairs, grh_orthonormal_part, grh_heisenberg_elem, grh_floor_volume, grh_has_fibre_bound, grh_vecs_of_size, grh_floor_unipotent, grh_floor_of, grh_size_2, grh_volume_exponent, grh_e_star, grh_bessel_index]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Gauge.lintegral_floorWeight_le"
  module: "New.RealPlace.WeightPlancherel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/WeightPlancherel.lean"
  lines: "62-90"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$, with Plancherel constant $`c(A)`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ (the [number of frame vectors](../definitions/grh_shape_n.md)), and $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) with unit $`g_F\in A^\times`$ and positions $`C_{\mathrm{pos}}`$, and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$ with number $`\Lambda`$. Put

```math
C_1(\Gamma)=\{x\in C_{\mathrm{pos}}:\ g_F^{-1}(x-1)\text{ has size }1\}
```

(see [matrix size](../definitions/grh_has_mat_size.md)), and for $`l\in\mathbb N`$ let $`K_l=\mathrm{mod}^{(l)}(g_F)\,c(A)^{|\iota|}\,\Lambda^{4600\,n}`$, where $`\mathrm{mod}^{(l)}`$ is the [floor modulus](../definitions/grh_floor_modulus.md). Let $`\alpha_j=\eta_0*\cdots*\eta_{j-1}`$ be the [ascending convolution](../definitions/grh_asc_conv.md) of the [Heisenberg measures](../definitions/grh_heisenberg_measure.md), and let $`\wp_j`$ be the [floor weight](../definitions/grh_floor_weight.md) of $`F`$.

Let $`j\in\mathbb N`$ with $`j\le\varrho`$, and let $`g,y\in G`$ with $`g`$ [near](../definitions/grh_is_near.md) at $`j`$. Then

```math
\int_G^-\mathbf 1_{C_1(\Gamma)}\bigl(g^{-1}\nu y\bigr)\,\wp_j\bigl(g,\,g\cdot g^{-1}\nu y\bigr)\,d\alpha_j(\nu)\le\prod_{l=0}^{j-1}K_l .
```

Here $`\wp_j(g,g\cdot x')`$ is the floor weight of the pair $`(g,gx')`$ at $`x'=g^{-1}\nu y`$, so $`g\cdot g^{-1}\nu y=\nu y`$; the integrand is $`0`$ when $`g^{-1}\nu y\notin C_1(\Gamma)`$.

## Proof

**Conventions and notation.** $`I`$ is the full ([Bessel](../definitions/grh_bessel_index.md)) index set, $`r=|I|`$, $`V=A^I`$, and $`M=\kappa\sqcup\{z\}`$ is the middle block. For $`a\in\{0,\ldots,\varrho-1\}`$ write $`\varepsilon_a`$ and $`\varepsilon^*_a`$ for the indices of $`a`$ in the first and last blocks (the [index](../definitions/grh_e_star.md) $`\varepsilon_a^*`$ is $`e_a^*`$ in the [floor values](../definitions/grh_floor_values.md) and $`e^*_{a+1}`$ in some dependencies). Both have [floor](../definitions/grh_floor_of.md) $`a`$; middle indices have floor $`\varrho`$ or $`\varrho+1`$. Put $`h(p,q)=p^*J_Tq=\sum_k\overline{p_k}(J_Tq)_k`$. Then $`h(\lambda p,q)=\bar\lambda h(p,q)`$, $`h(p,\lambda q)=\lambda h(p,q)`$, and $`h(\sigma p,\sigma q)=p^*\sigma^*J_T\sigma q=h(p,q)`$ for $`\sigma\in G`$. For $`\sigma\in G`$, $`\sigma^*J_T\sigma=J_T`$ gives $`\sigma^{-1}=J_T^{-1}\sigma^*J_T`$. $`G`$ carries the topology induced from $`A^{I\times I}`$, in which multiplication and inversion are continuous (inversion by the formula just given and continuity of the involution), and its Borel $`\sigma`$-algebra. Since $`A`$ is Polish, $`G`$ and $`A`$ are second countable, so Borel sets of $`G\times G`$ and $`G\times A`$ lie in the product $`\sigma`$-algebras. The lower integral of $`f\colon X\to[0,\infty]`$ is $`\int^-f\,d\mu=\sup\{\int k\,d\mu: k\text{ measurable},\ 0\le k\le f\}`$, and it agrees with the usual integral for measurable $`f`$. $`H_i`$, $`\mathcal N_{< i}`$, $`Q_i`$ are the subgroups of $`G`$ from [the factorization lemma](../assets/grh_exists_floor_group_mul_unipotent_below.md). $`B_k`$ are the [size](../definitions/grh_size_2.md) sets of $`\Gamma`$, $`B_k^E`$ the [vectors of size](../definitions/grh_vecs_of_size.md) $`k`$, $`\mathcal B^{(2)}`$ the [close pairs](../definitions/grh_close_pairs.md), $`\mathsf O`$ the [orthonormal part](../definitions/grh_orthonormal_part.md), $`s=s_F`$ the [volume exponent](../definitions/grh_volume_exponent.md), and $`E_i\colon A^{I_i}\to V`$ is extension by zero from $`I_i=\{k:\mathrm{fl}(k)\ge i+1\}`$. Put $`K'_l=\mathrm{mod}^{(l)}(g_F)\,\Lambda^{4600n}`$.

From the size axioms (see [gauge](../definitions/grh_gauge.md)) we get the following rules. $`B_k\subseteq B_{k+1}`$, since $`a=a\cdot1`$ and $`1\in B_1`$. If $`I\times I`$ matrices $`X,Y`$ have [sizes](../definitions/grh_has_mat_size.md) $`k,k'`$, then $`XY`$ has size $`k+k'+1`$: each entry is a sum of $`r\le r+1`$ terms in $`B_{k+k'}`$. If $`X,Y`$ both have size $`k`$, then $`X-Y`$ has size $`k+1`$: a sum of two terms of $`B_k`$, using $`-B_k=B_k`$ and $`2\le r+1`$. The matrix $`X^*`$ has the same size as $`X`$. $`J_T`$, $`J_T^{-1}`$, $`g_F`$ and every box element have size $`1`$.

**Claim 0 (integration against convolutions).** (a) Every $`\eta_l`$ and every $`\alpha_j`$ is s-finite (a countable sum of finite measures). (b) For s-finite $`\mu,\lambda`$ on $`G`$ and measurable $`H\colon G\times G\to[0,\infty]`$,

```math
\int H\,d(\mu\otimes\lambda)=\int\!\!\int H(a,b)\,d\mu(a)\,d\lambda(b)=\int\!\!\int H(a,b)\,d\lambda(b)\,d\mu(a),
```

and for measurable $`f\ge0`$ on $`G`$, $`\int f\,d(\mu*\lambda)=\int\!\int f(ab)\,d\mu(a)\,d\lambda(b)`$. (c) For s-finite $`\mu`$, $`s\in G`$ and every $`f\colon G\to[0,\infty]`$, $`\int^-f\,d(\delta_s*\mu)=\int^-f(s\nu)\,d\mu(\nu)`$ and $`\int^-f\,d(\mu*\delta_s)=\int^-f(\nu s)\,d\mu(\nu)`$. (d) If $`\delta_s*\mu=\mu*\delta_s`$, then $`\int^-f(s\nu)\,d\mu(\nu)=\int^-f(\nu s)\,d\mu(\nu)`$ for every $`f`$.

*Proof.* (b) Write $`\mu=\sum_k\mu_k`$ and $`\lambda=\sum_l\lambda_l`$ with finite summands, so that $`\mu\otimes\lambda=\sum_{k,l}\mu_k\otimes\lambda_l`$. Apply the [Tonelli theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) to each pair of finite measures and sum, using that integration against a countable sum of measures is the sum of the integrals (monotone convergence). The convolution $`\mu*\lambda`$ is the pushforward of $`\mu\otimes\lambda`$ by the continuous multiplication map $`m`$. For measurable $`f`$, $`f\circ m`$ is product-measurable, and the formula follows. (a) For $`l<\varrho`$, $`\eta_l`$ is the pushforward of $`\mu_l\otimes\mathrm{vol}_{A^-}`$, a product of Haar measures on second-countable locally compact groups. Such a product is $`\sigma`$-finite, hence s-finite. A pushforward of a sum is the sum of the pushforwards, a pushforward of a finite measure is finite, and the zero measure is s-finite. For $`l\ge\varrho`$, $`\eta_l=\delta_1`$. The product of s-finite measures is $`\sum_{k,l}\mu_k\otimes\lambda_l`$, which is s-finite, so convolutions of s-finite measures are s-finite. By induction every $`\alpha_j`$ is s-finite. (c) By (b) with $`H=\mathbf 1_E`$, $`(\delta_s\otimes\mu)(E)=\mu\{b:(s,b)\in E\}`$, so $`\delta_s*\mu=(L_s)_*\mu`$ with $`L_s(\nu)=s\nu`$. Likewise $`\mu*\delta_s=(R_s)_*\mu`$, where $`R_s(\nu)=\nu s`$. These maps are homeomorphisms, hence measurable bijections with measurable inverses. Composition with such a map $`\phi`$ is a bijection $`k\mapsto k\circ\phi`$ between measurable minorants of $`f`$ and of $`f\circ\phi`$, and $`\int k\,d\phi_*\mu=\int k\circ\phi\,d\mu`$. Taking suprema gives (c). (d) follows from (c), since both sides are lower integrals of $`f`$ against the same measure. $`\square`$

**Claim 1 (measurability).** $`C_1(\Gamma)`$ is Borel in $`G`$. For every $`i\in\mathbb N`$ and $`g'\in G`$, the map $`x\mapsto\wp_i(g',g'x)`$ is Borel on $`G`$. Consequently, for fixed $`g',y'\in G`$, the map $`\nu\mapsto\mathbf 1_{C_1(\Gamma)}(g'^{-1}\nu y')\,\wp_i(g',\nu y')`$ is Borel.

*Proof.* $`C_{\mathrm{pos}}`$ is measurable ([level](../definitions/grh_level_2.md)). $`B_1`$ is compact, hence closed in the Hausdorff space $`A`$, and $`x\mapsto g_F^{-1}(x-1)`$ is continuous. So $`C_1(\Gamma)`$ is the intersection of a measurable set with a closed set.

Fix $`a<\varrho`$ and let $`S=\{(x,c)\in G\times A: c\in\mathfrak g_a(g',g'x)\}`$. We show that $`S`$ is open. Let $`(x_0,c_0)\in S`$, witnessed by $`w\in V`$ with $`w(\varepsilon_a^*)=c_0`$, $`w(\varepsilon_b^*)=0`$ for $`b< a`$, and $`(g'^{-1}w,(g'x_0)^{-1}w)\in\mathcal B^{(2)}`$. Put $`w_c=w+(c-c_0)\mathbf e_{\varepsilon^*_a}`$. The set $`\mathcal B^{(2)}`$ is open in $`V\times V`$, being the preimage of $`\mathcal B\times\mathcal B`$ under the continuous map $`(p,q)\mapsto(p,g_F^{-1}(p-q))`$. The map $`(x,c)\mapsto(g'^{-1}w_c,\,x^{-1}g'^{-1}w_c)`$ is continuous. So $`O=\{(x,c):(g'^{-1}w_c,(g'x)^{-1}w_c)\in\mathcal B^{(2)}\}`$ is open and contains $`(x_0,c_0)`$. Moreover $`O\subseteq S`$, because $`w_c(\varepsilon_a^*)=c`$ and $`w_c(\varepsilon_b^*)=w(\varepsilon_b^*)=0`$ for $`b< a`$. Hence $`S`$ is open, so it lies in the product $`\sigma`$-algebra. Haar measure on the second-countable locally compact group $`A`$ is $`\sigma`$-finite. The [Tonelli theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) applied to $`\mathbf 1_S`$, with the finite measure $`\delta_1`$ on $`G`$, says in particular that $`x\mapsto\mathrm{vol}(S_x)=\mathrm{vol}(\mathfrak g_a(g',g'x))`$ is Borel. Now $`\wp_i(g',g'x)`$ is a finite product of the functions $`t\mapsto t^s`$ applied to these maps, so it is Borel. The last assertion follows by composing with the continuous map $`\nu\mapsto g'^{-1}\nu y'`$, since $`g'\cdot g'^{-1}\nu y'=\nu y'`$. $`\square`$

**Claim 2 (size 14).** Let $`g'\in B_{\mathrm{box}}`$, $`x_0,x_1\in C_1(\Gamma)`$ and $`\sigma=g'x_0(g'x_1)^{-1}`$. Then $`g_F^{-1}(\sigma-1)`$ has size $`14`$.

*Proof.* Put $`P=g_F^{-1}(x_0-1)`$ and $`Q=g_F^{-1}(x_1-1)`$, both of size $`1`$. Then $`\sigma-1=g'x_0(g'x_1)^{-1}-g'x_1(g'x_1)^{-1}=g'(x_0-x_1)(g'x_1)^{-1}`$, so

```math
g_F^{-1}(\sigma-1)=\bigl(g'(P-Q)\bigr)(g'x_1)^{-1}.
```

$`P-Q`$ has size $`2`$, so $`g'(P-Q)`$ has size $`1+2+1=4`$. The entries of $`x_1=1+g_FQ`$ are $`\delta_{pq}+g_FQ_{pq}`$, with $`g_FQ_{pq}\in B_2`$ and $`\delta_{pq}\in B_1\subseteq B_2`$, so $`x_1`$ has size $`3`$ and $`g'x_1`$ has size $`5`$. Then $`(g'x_1)^{-1}=J_T^{-1}(g'x_1)^*J_T`$ has size $`(1+5+1)+1+1=9`$. The product has size $`4+9+1=14`$. $`\square`$

**Claim 3 (floor values lie in the gauge set).** Let $`g'\in B_{\mathrm{box}}`$, $`y,\tau\in G`$ with $`x_0:=g'^{-1}\tau y\in C_{\mathrm{pos}}`$, and let $`\phi`$ and $`W=\{w':(g'^{-1}\mathsf Ow',(\tau y)^{-1}\mathsf Ow')\in\mathcal B^{(2)}\}`$ be as in the gauge axiom for the box point $`g'`$, the position $`x_0`$ and $`v=0`$ (note $`g'x_0=\tau y`$). Let $`i<\varrho`$, $`\nu\in\mathcal N_{< i}`$, $`t=(w,\beta)`$ a Heisenberg parameter, $`n_t=\nu_i(w,\beta)`$ the [Heisenberg element](../definitions/grh_heisenberg_elem.md), and $`x=g'^{-1}\nu n_t\tau y`$. Put $`u_t=\mathsf O^*J_T(g_F^{-1}E_iw)`$. Then $`\mathfrak g_i(g',g'x)\subseteq E_{u_t}`$, where $`E_u`$ is the set of the gauge axiom.

*Proof.* Let $`c\in\mathfrak g_i(g',g'x)`$: $`c=w'(\varepsilon_i^*)`$ with $`(g'^{-1}w',(g'x)^{-1}w')\in\mathcal B^{(2)}`$ and $`w'(\varepsilon^*_b)=0`$ for $`b< i`$. Let $`u'\in W`$. Take $`(p,q)=(g'^{-1}w',(g'x)^{-1}w')`$ and $`(p',q')=(g'^{-1}\mathsf Ou',(\tau y)^{-1}\mathsf Ou')`$, both in $`\mathcal B^{(2)}`$. We must show $`\overline{cu_t}\cdot u'=g_F^{-1}(h(p,p')-h(q,q'))`$.

Right side: $`h(p,p')=h(w',\mathsf Ou')`$ by invariance under $`g'^{-1}`$. Since $`g'x=\nu n_t\tau y`$, we have $`(g'x)^{-1}=(\tau y)^{-1}n_t^{-1}\nu^{-1}`$, so $`h(q,q')=h(n_t^{-1}\nu^{-1}w',\mathsf Ou')`$ by invariance under $`(\tau y)^{-1}`$. Hence the right side is $`g_F^{-1}h(w'-n_t^{-1}\nu^{-1}w',\mathsf Ou')`$.

Left side: put $`v_t=g_F^{-1}E_iw`$. Then $`\overline{cu_t}\cdot u'=\bar c\,(\mathsf O^*J_Tv_t)^*u'=\bar c\,v_t^*J_T^*\mathsf Ou'=\bar c\,h(v_t,\mathsf Ou')`$, since $`J_T`$ is Hermitian. Since $`\bar g_F=g_F`$, also $`\overline{g_F^{-1}}=g_F^{-1}`$, so the left side is $`g_F^{-1}h(cE_iw,\mathsf Ou')`$.

The vector $`\mathsf Ou'`$ vanishes on the two outer blocks (definition of $`\mathsf O`$). $`J_T`$ maps vectors supported on $`M`$ to vectors supported on $`M`$ (middle block $`T`$, zero blocks between middle and outer). Hence $`h(a,\mathsf Ou')=\sum_{k\in M}\overline{a_k}(J_T\mathsf Ou')_k`$ depends only on the middle coordinates $`a|_M`$. It remains to show $`(w'-n_t^{-1}\nu^{-1}w')|_M=c\,(E_iw)|_M`$. Put $`w''=\nu^{-1}w'`$. Since $`\nu^{-1}\in\mathcal N_{< i}`$ and $`w'(\varepsilon^*_b)=0`$ for $`b< i`$, [the unipotent action lemma](../assets/grh_unipotent_below_mul_vec_apply.md) gives $`w''_k=w'_k`$ for every $`k`$ of floor $`\ge i`$. This covers all $`k\in M`$ (floor $`\ge\varrho>i`$) and $`k=\varepsilon_i^*`$, so $`w''(\varepsilon_i^*)=c`$. By [the inverse formula](../assets/grh_heisenberg_elem_inv.md), $`n_t^{-1}=\nu_i(-w,\beta'')`$ with $`\beta''`$ skew. By [the action formula](../assets/grh_heisenberg_elem_mul_vec.md), applied with extension $`-E_iw`$, there is a scalar $`\theta`$ with $`n_t^{-1}w''=w''-w''(\varepsilon_i^*)E_iw+\theta\,\mathbf e_{\varepsilon_i}`$. Restricting to $`M`$, where $`\mathbf e_{\varepsilon_i}`$ vanishes and $`w''=w'`$, gives $`(w'-n_t^{-1}w'')|_M=c\,(E_iw)|_M`$. $`\square`$

**Step 1 (reduction to a box point).** Since $`g`$ is near at $`j`$, there is $`\xi\in Q_j`$ with $`g':=\xi g\in B_{\mathrm{box}}`$. By [the factorization lemma](../assets/grh_exists_floor_group_mul_unipotent_below.md), $`\xi=\gamma\zeta`$ with $`\gamma\in H_j`$ and $`\zeta\in\mathcal N_{< j}`$. Put $`\Theta(x')=\mathbf 1_{C_1(\Gamma)}(x')\,\wp_j(g',g'x')`$. By [left invariance of the floor weight](../assets/grh_floor_weight_mul_left.md) ($`\xi\in Q_j`$), $`\wp_j(g,gx')=\wp_j(\xi g,\xi gx')`$. So the integrand of the target is $`\Theta(g^{-1}\nu y)`$, where $`g^{-1}=g'^{-1}\gamma\zeta`$. By [invariance](../assets/grh_asc_conv_heisenberg_measure_invariant.md) of $`\alpha_j`$, $`\alpha_j=\delta_{\zeta^{-1}}*\alpha_j`$ because $`\zeta^{-1}\in\mathcal N_{< j}`$. Claim 0(c) then gives

```math
\int^-\Theta(g^{-1}\nu y)\,d\alpha_j(\nu)=\int^-\Theta(g'^{-1}\gamma\nu y)\,d\alpha_j(\nu)=\int^-\Theta(g'^{-1}\nu\gamma y)\,d\alpha_j(\nu),
```

the last equality by Claim 0(d) and [the commutation](../assets/grh_asc_conv_heisenberg_measure_dirac_comm.md) $`\delta_\gamma*\alpha_j=\alpha_j*\delta_\gamma`$ for $`\gamma\in H_j`$. For $`i\le\varrho`$ and $`y'\in G`$ put

```math
I_i(y')=\int\mathbf 1_{C_1(\Gamma)}(g'^{-1}\nu y')\,\wp_i(g',\nu y')\,d\alpha_i(\nu)
```

(the integrand is Borel by Claim 1). The left side of the target equals $`I_j(\gamma y)`$. The gauge gives $`c(A)\ge1`$, so $`c(A)^{|\iota|}\ge1`$ and $`K'_l\le K_l`$ in $`[0,\infty]`$. It therefore suffices to prove the following, for all $`i\le\varrho`$ and all $`y\in G`$:

```math
I_i(y)\le\prod_{l< i}K'_l.\qquad(\ast)
```

**Step 2 (induction on $`i`$).** For $`i=0`$: $`\alpha_0=\delta_1`$, $`\wp_0\equiv1`$ (empty product), and the integrand is at most $`1`$, so $`I_0(y)\le1`$.

Assume $`(\ast)`$ for $`i`$ and all $`y`$, and let $`i+1\le\varrho`$, so $`i<\varrho`$. Fix $`y`$. If $`I_{i+1}(y)=0`$ there is nothing to prove. Otherwise, $`\alpha_{i+1}`$-almost every point lies in $`\mathcal N_{< i+1}`$ ([support lemma](../assets/grh_ae_asc_conv_mem_unipotent_below.md)), so [the nonvanishing lemma](../assets/grh_exists_ne_zero_of_ae.md) gives $`\tau\in\mathcal N_{< i+1}`$ with $`\mathbf 1_{C_1(\Gamma)}(g'^{-1}\tau y)\wp_{i+1}(g',\tau y)\ne0`$. Hence $`x_0:=g'^{-1}\tau y\in C_1(\Gamma)\subseteq C_{\mathrm{pos}}`$. Apply the gauge axiom to the box point $`g'`$, the position $`x_0`$ and $`v=0`$. This gives a measurable $`\phi`$ with $`\mathrm{vol}(E_u)\le\phi(u)`$ for all $`u`$, and $`\int_{B_k^\iota}\phi^s\,d\mathrm{vol}\le\Lambda^{99n(k+1)}`$ for all $`k`$, with $`W`$ as in Claim 3.

Let $`f(\mu)=\mathbf 1_{C_1(\Gamma)}(g'^{-1}\mu y)\wp_{i+1}(g',\mu y)`$, which is Borel. Use [invariance](../assets/grh_asc_conv_heisenberg_measure_invariant.md) $`\alpha_{i+1}=\alpha_{i+1}*\delta_\tau`$ (since $`\tau\in\mathcal N_{< i+1}`$), Claim 0(c), $`\alpha_{i+1}=\alpha_i*\eta_i`$ and Claim 0(b). This gives

```math
I_{i+1}(y)=\int f(\mu\tau)\,d\alpha_{i+1}(\mu)=\int\Phi\,d\eta_i,\qquad \Phi(n')=\int f(\nu n'\tau)\,d\alpha_i(\nu).
```

Apply [the Heisenberg integral bound](../assets/grh_lintegral_heisenberg_measure_le.md) with $`a=i`$, size $`14`$, unit $`u=g_F`$, $`\Psi(v)=\phi(\mathsf O^*J_Tv)^s`$, $`C=\prod_{l< i}K'_l`$, $`M=\Lambda^{99n\cdot20}\Lambda^{99n\cdot19}`$ and $`K=K'_i`$. Its hypotheses hold, as follows.

- *Measurability of $`\Psi`$.* $`v\mapsto\mathsf O^*J_Tv`$ is continuous, being built from coordinates by ring operations and constants, and $`\phi`$ and $`t\mapsto t^s`$ are measurable.
- *Floor-volume bound.* By [the fibre bound for the floor volume](../assets/grh_has_fibre_bound_floor_volume.md) at floor $`i+1\le\varrho`$ and size $`14`$, $`\mathrm{vol}_{\ge i+1}`$ has a [fibre bound](../definitions/grh_has_fibre_bound.md) $`\Lambda^{99n\cdot20}`$. The gauge gives $`\int_{B_{18}^\iota}\phi^s\le\Lambda^{99n\cdot19}`$, and $`\phi^s`$ is measurable. So [the orthonormal-part integral bound](../assets/grh_set_l_integral_orthonormal_part_le.md) gives $`\int_{B_{14}^I}\Psi\,d\mathrm{vol}_{\ge i+1}\le M`$ ([floor volume](../definitions/grh_floor_volume.md)).
- *Constants.* $`\mathrm{mod}^{(i)}(g_F)\Lambda^{16}M=\mathrm{mod}^{(i)}(g_F)\Lambda^{16+3861n}\le\mathrm{mod}^{(i)}(g_F)\Lambda^{4600n}=K'_i`$, because $`16+3861n\le4600n`$ for $`n\ge1`$ and $`1\le 2\le\Lambda<\infty`$.
- *Pointwise conditions.* Let $`t=(w,\beta)`$ with $`\Phi(n_t)\ne0`$, where $`n_t=\nu_i(w,\beta)`$. As above ([support](../assets/grh_ae_asc_conv_mem_unipotent_below.md), [nonvanishing](../assets/grh_exists_ne_zero_of_ae.md)), there is $`\nu_1\in\mathcal N_{< i}`$ with $`f(\nu_1n_t\tau)\ne0`$, so $`x_1:=g'^{-1}\nu_1n_t\tau y\in C_1(\Gamma)`$.
  (i) *Column condition.* By [membership of Heisenberg elements](../assets/grh_heisenberg_elem_mem_floor_unipotent.md), $`n_t\in H_i\cap\mathcal N_{< i+1}`$, so $`n_t^{-1}\in H_i`$. By [conjugation invariance](../assets/grh_conj_mem_unipotent_below.md), $`\xi':=n_t^{-1}\nu_1^{-1}n_t\in\mathcal N_{< i}`$. Now $`\xi'n_t^{-1}=n_t^{-1}\nu_1^{-1}=\tau y(\tau y)^{-1}n_t^{-1}\nu_1^{-1}=g'x_0(g'x_1)^{-1}`$. By Claim 2, $`g_F^{-1}(\xi'n_t^{-1}-1)`$ has size $`14`$, so its column $`\varepsilon_i^*`$ lies in $`B_{14}^I`$.
  (ii) *Bound.* For every $`\nu\in\mathcal N_{< i}`$, put $`x=g'^{-1}\nu n_t\tau y`$. We claim $`f(\nu n_t\tau)\le\mathbf 1_{C_1(\Gamma)}(x)\wp_i(g',g'x)\,\Psi(g_F^{-1}E_iw)`$. Both sides vanish if $`x\notin C_1(\Gamma)`$. Otherwise, by [the floor-weight recursion](../assets/grh_floor_weight_succ.md), $`\wp_{i+1}(g',g'x)=\wp_i(g',g'x)\mathrm{vol}(\mathfrak g_i(g',g'x))^s`$. By Claim 3 and the gauge, $`\mathrm{vol}(\mathfrak g_i(g',g'x))\le\mathrm{vol}(E_{u_t})\le\phi(u_t)`$, and $`\phi(u_t)^s=\Psi(g_F^{-1}E_iw)`$. The inequality holds for $`\alpha_i`$-almost every $`\nu`$ ([support lemma](../assets/grh_ae_asc_conv_mem_unipotent_below.md)). The right side is a Borel function of $`\nu`$ (Claim 1) times a constant $`\kappa\in[0,\infty]`$, and $`\int k\kappa=\kappa\int k`$ for measurable $`k\ge0`$: this is linearity if $`\kappa<\infty`$; if $`\kappa=\infty`$, both sides are $`0`$ when $`k=0`$ a.e. and $`\infty`$ otherwise. So

```math
\Phi(n_t)\le I_i(n_t\tau y)\,\Psi(g_F^{-1}E_iw)\le C\,\Psi(g_F^{-1}E_iw)
```

by the induction hypothesis at $`n_t\tau y`$.

The Heisenberg integral bound now yields $`I_{i+1}(y)=\int\Phi\,d\eta_i\le CK=\prod_{l< i+1}K'_l`$, which completes the induction. Applying $`(\ast)`$ with $`i=j`$ and $`y`$ replaced by $`\gamma y`$, and using $`K'_l\le K_l`$, gives the statement. $`\blacksquare`$

## Formalization

```lean
lemma Gauge.lintegral_floorWeight_le (hj : j ≤ 𝔰.ϱ) g y : F.IsNear j g → ∫⁻ ν,
  Γ.positionsOfSize.indicator (F.floorWeight j g) (g⁻¹ * (ν * y))
  ∂ascConv heisenbergMeasure j ≤ ∏ l ∈ .range j, Γ.floorConst l := fun ⟨ξ, h, hg⟩ ↦ by
```
