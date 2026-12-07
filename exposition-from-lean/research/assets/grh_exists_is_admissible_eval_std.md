---
type: lemma
title: "Existence of an admissible evaluation for the standard spaces at split prime level"
status: draft
source:
  kind: note
depends_on: [grh_disjoint_star, grh_star_norm_neg_one_mul_self, grh_name_box_indicator, grh_omega_name_on, grh_schrodinger_act_idem, grh_name_schrodinger_act_box_indicator, grh_exists_sub_residue_over_n_mem_iff, grh_is_admissible_comb_weil_vac_elem, grh_star_mem_weighted_translations, grh_norm_fin_multiplier_sq, grh_div_mem_integral_away, grh_left_inverse_arrow_tensor, grh_proj_on_fin_heis_op, grh_arrow_product_vac_elem, grh_fin_heis_op_arrow_product, grh_idem_mul_residue_over_n, grh_proj_on_vac_elem, grh_vac_elem_mem_finite_part, grh_fin_heis_op_mem_finite_part, grh_weil_model_complete_schwartz_bruhat, grh_is_admissible_comb_single, grh_bind]
uses_definitions: [grh_is_neighbour_vector, grh_is_admissible_eval, grh_arrow_tensor, grh_self_or_conj, grh_u_of, grh_norm_neg_one, grh_residue_over_n, grh_std_space_2, grh_flip_sum, grh_semichar, grh_fin_heis_op, grh_fin_multiplier, grh_weighted_translations, grh_translate_sum, grh_proj_on, grh_name, grh_det_on_2, grh_fin_vec_2, grh_af, grh_formalization_conventions, grh_integral_box_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isAdmissibleEval_std"
  module: "New.Seesaw.AdmissibleEvaluation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleEvaluation.lean"
  lines: "81-160"
  statement_hash: "3045405d22ca"
  proof_hash: "08ec972be016"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and Weil data. Write $`F=\mathbb A_{E,f}`$ and $`R=\widehat{\mathcal O}_E\subset F`$ for the finite adele ring and its subring of everywhere integral adeles. Write $`\bar x`$ and $`\bar w`$ for CM conjugation on adeles and finite places, respectively. For each finite place $`w`$, let $`\mathfrak p_w`$ be its prime ideal, let $`x_w`$ denote the component of an adele $`x`$, and let $`v_w`$ be the multiplicative valuation, with a uniformizer of value $`\exp(-1)`$.

Let $`X,X',X''`$ be finite sets. Put $`A=X\sqcup\{*\}`$, $`B=X''\sqcup\{*\}`$, $`T=A\sqcup B`$, and $`I=T\times X'`$. Let $`o,o'\in T`$ be the singleton indices from $`A,B`$, respectively. Take a prime natural number $`N`$, a finite idele $`\pi\in F^\times`$, a function $`\kappa:T\to F`$, a finite set $`P`$ of finite places, an adele $`\beta\in R`$, and an adele $`\delta\in F`$. Let $`d_\beta=\beta\sqcup\bar\beta:T\to F`$ be the [function equal](../definitions/grh_self_or_conj.md) to $`\beta`$ on $`A`$ and $`\bar\beta`$ on $`B`$. Assume all of the following.

- For every $`w`$ with $`N\in\mathfrak p_w`$, one has $`\delta_w=1`$ and $`v_w(\beta_w)=1`$.
- For every $`w\in P`$, one has $`\bar w\notin P`$, the residue field at $`w`$ has cardinality $`N`$, and $`v_w(N)=\exp(-1)`$. For every finite place $`w`$, one has $`N\in\mathfrak p_w`$ if and only if $`w\in P`$ or $`\bar w\in P`$.
- In $`F`$ one has $`N=\pi\bar\pi`$. At each finite place $`w`$, the value $`v_w(\pi_w)`$ is $`\exp(-1)`$ if $`w\in P`$ and $`1`$ otherwise, and $`w\in P`$ implies $`\bar w\notin P`$.
- One has $`\delta\bar\delta=1`$.
- For every $`i\in T`$, both $`\bar\beta\kappa(i)`$ and $`d_\beta(i)\kappa(i)`$ belong to $`R`$.
- For every $`i\in T`$, one has $`\kappa(i)=1`$ or $`\kappa(i)=\delta`$.

Let $`V_A=I_A`$, $`V_M=I_{X'}`$, $`V_B=I_B`$ be the [standard definite pointed spaces](../definitions/grh_std_space_2.md) on $`A,X',B`$, respectively. Put $`W_1=\mathrm{Hom}(V_A,V_M)`$, $`W_2=\mathrm{Hom}(V_M,V_B)`$, and $`Z=\mathrm{Hom}(V_M,V_A^-\oplus V_B)`$, where $`V_A^-\oplus V_B`$ is the [orthogonal sum with the first form negated](../definitions/grh_flip_sum.md). For a space $`W`$ write $`\varrho_{f,W}(t)`$ for its [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) and $`\varphi^\circ_W`$ for its vacuum in $`\mathcal S(W)`$. Write $`\mathcal W_f(W)`$ for the complex span of its finite Heisenberg translates $`\varrho_{f,W}(t)\varphi^\circ_W`$. Let $`\star_\otimes`$ be the [arrow tensor map](../definitions/grh_arrow_tensor.md) from $`\mathcal W_f(W_1)\otimes_{\mathbb C}\mathcal W_f(W_2)`$ to $`\mathcal S(Z)`$, and let $`\star_\otimes^{\mathrm L}`$ be its specified linear left inverse on $`\mathcal S(Z)`$.

There exist, in order, $`k\in G_f(E,I)=\{g\in\mathrm{GL}_I(F):g^*g=1\}`$, a matrix $`\gamma\in\mathrm{Mat}_{T\times T}(F)`$, and a function $`b:T\to F`$ with the following properties. The matrix of $`k`$ is the Kronecker product $`(\mathrm{diag}(\kappa)\gamma)\otimes I_{X'}`$. At each finite place $`w`$ with $`w\notin P`$ and $`\bar w\notin P`$, for every $`j\in T`$ one has $`(b(j))_w=0`$ and for every $`i\in T`$ one has $`(\gamma_{ij})_w=\mathbf 1_{i=j}`$. For every $`j\in T`$, write $`x_i=\gamma_{ij}`$ and let $`\varepsilon\in R^\times`$ be the [chosen unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$, so that $`\bar\varepsilon\varepsilon=-1`$. Then

```math
\begin{gathered}
\delta b(j)=b(j),\qquad x_i\in R\quad(i\ne o,\ i\ne o'),\qquad \bar\pi x_i\in R\quad(i\in T),\\
b(j)-\pi^{-1}x_o\in R,\qquad \bar\varepsilon\,b(j)-\pi^{-1}x_{o'}\in R.
\end{gathered}
```

Finally, writing $`\omega_Z`$ for the [adelic Weil representation](../definitions/grh_space_omega.md) on $`\mathcal S(Z)`$ and $`1`$ for the identity in its infinite factor, $`L=\star_\otimes^{\mathrm L}\circ\omega_Z(1,k)`$ is an [admissible evaluation](../definitions/grh_is_admissible_eval.md) at $`(N,P,\beta)`$ with the pointwise weight $`d=d_\beta\kappa`$, as follows. Put $`D=\#((R/(\beta))^I)`$, where $`(\beta)`$ is the principal ideal and the cardinality is taken to be $`0`$ for an infinite set. For $`u:P\to\mathbb Z/N\mathbb Z`$, let $`r(u)`$ be the [residue adele](../definitions/grh_residue_over_n.md) $`a(u)`$ of $`u`$; it has component $`\widetilde{u(w)}/N`$ at $`w\in P`$, using the least nonnegative representative, and component zero elsewhere. For each $`y:X'\to(P\to\mathbb Z/N\mathbb Z)`$, let $`a_y\in F^{X'\times A}`$ have entry $`-r(y(s))`$ at $`(s,*)`$ and zero elsewhere, and let $`b_y\in F^{B\times X'}`$ have entry $`-\overline{r(y(s))}`$ at $`(*,s)`$ and zero elsewhere. Let $`\tau_N`$ be the [finite Heisenberg translation sum](../definitions/grh_translate_sum.md), the sum over all such $`y`$ of $`\varrho_{f,W_1}(a_y)\otimes \varrho_{f,W_2}(b_y)`$ restricted to the tensor product of the finite parts.

There is a scalar $`C_*\in\mathbb C`$ such that for every $`n\in\mathbb N`$ and every proposition $`\mathcal Q`$, if $`\gcd(N,n)=1`$, then for every $`x\in F^I`$ for which $`d(i)x_{(i,s)}`$ is integral at every $`w`$ with $`n\notin\mathfrak p_w`$ for all $`(i,s)\in I`$, there is a finitely supported complex coefficient function $`\lambda`$ on $`F^{X'\times A}\times F^{B\times X'}`$ with

```math
L(\varrho_{f,Z}(x)\varphi^\circ_Z)=\sum_{(t_1,t_2)}\lambda(t_1,t_2)C_*\,\tau_N\bigl(\varrho_{f,W_1}(t_1)\varphi^\circ_{W_1}\otimes \varrho_{f,W_2}(t_2)\varphi^\circ_{W_2}\bigr).
```

For every pair in the support, $`\bar\beta t_1`$ and $`\bar\beta t_2`$ are integral in every coordinate at every $`w`$ with $`n\notin\mathfrak p_w`$. For every pair $`t`$ in the coefficient domain, every rational prime $`\ell`$ coprime to $`n`$, and every ring homomorphism $`\iota:\mathbb C\to\mathbb C_\ell`$, one has $`\|\iota(D\lambda(t))\|_\ell\le 1`$. If $`\mathcal Q`$ holds, then $`\sum_t|\sigma(\lambda(t))|\le 1`$ for every ring automorphism $`\sigma`$ of $`\mathbb C`$.

## Proof

Let $`S=\{w:\bar w\in P\}`$. Write $`e_P`$ and $`e_S=\bar e_P`$ for the idempotent adeles with component $`1`$ on the indicated set and $`0`$ elsewhere. These belong to $`R`$ by the integrality of the idempotent of a set of places. The split-level conditions give $`P\cap S=\varnothing`$ and identify $`P\cup S`$ with the places dividing $`N`$. Thus $`e_Pe_S=0`$, $`e_P\delta=e_P`$, and $`e_S\delta=e_S`$.

Use the chosen unit $`\varepsilon`$ with $`\bar\varepsilon\varepsilon=-1`$ [↗](grh_star_norm_neg_one_mul_self.md). Put $`p=\bar\pi`$, $`l=\varepsilon e_P`$, and

```math
\begin{aligned}
\varpi&=e_P+(1-e_P)\pi^{-1},\\
d_0&=p(e_P\bar p-e_P-e_S)+e_S,\\
a_0&=p^{-1}d_0=e_P(\pi-1)+e_S(p^{-1}-1).
\end{aligned}
```

The valuation condition on $`\pi`$ gives $`\pi\in R`$ and makes $`\pi^{-1}`$ integral outside $`P`$, so $`\varpi\in R`$. Conjugation preserves $`R`$ by the integrality of conjugates. Hence $`p\in R`$ and the formula for $`d_0`$ gives $`d_0\in R`$.

Let $`\mathbf e_i`$ be the $`i`$th coordinate vector and put $`\rho=\mathbf e_o+\bar l\,\mathbf e_{o'}`$. Define $`\gamma=I_T+a_0\rho\rho^*`$. Since $`l\bar l=\varepsilon\bar\varepsilon e_Pe_S=0`$, one has $`\rho^*\rho=1`$, so $`M=\rho\rho^*`$ is a self-adjoint idempotent. The scalar $`1+a_0`$ equals $`\pi`$ on $`P`$, $`p^{-1}`$ on $`S`$, and $`1`$ elsewhere. Conjugation exchanges $`P`$ and $`S`$ and sends $`\pi`$ to $`p`$, giving $`(1+a_0)(1+\bar a_0)=1`$. Since $`\gamma=(I_T-M)+(1+a_0)M`$ and the two idempotents have zero product, multiplication gives $`\gamma^*\gamma=\gamma\gamma^*=I_T`$. In particular $`\gamma\in G_f(E,T)`$, and its action on $`z\in F^T`$ is

```math
(\gamma z)_i=z_i+a_0\rho_i(z_o+l z_{o'}).
```

The diagonal matrix $`U_\kappa=\mathrm{diag}(\kappa)`$ is unitary because each diagonal entry is $`1`$ or $`\delta`$ and $`\delta\bar\delta=1`$. It is the identity on $`P\cup S`$, while $`\gamma`$ is the identity at every place outside $`P\cup S`$. Hence $`U_\kappa\gamma=\gamma U_\kappa`$. Let $`h:G_f(E,T)\to G_f(E,I)`$ be the group homomorphism $`h(u)=u\otimes I_{X'}`$ given by the Kronecker product homomorphism with the first factor fixed at the identity. Its matrix acts by $`u`$ on each column indexed by $`X'`$. If $`X'`$ is empty, $`h`$ is the homomorphism to the trivial group. Set $`g_0=h(U_\kappa)`$, $`g=h(\gamma)`$, and $`k=gg_0`$. By commutativity of $`U_\kappa`$ and $`\gamma`$, the matrix of $`k`$ is $`(U_\kappa\gamma)\otimes I_{X'}`$.

For $`j\in T`$ set

```math
b(j)=a_0\pi^{-1}\bigl(l\mathbf 1_{j=o'}+e_S\mathbf 1_{j=o}\bigr).
```

The adele $`a_0`$ is supported on $`P\cup S`$, so $`b(j)`$ and every entry of $`\gamma-I_T`$ vanish outside $`P\cup S`$, and $`\delta b(j)=b(j)`$. The rows of $`\gamma`$ outside $`o,o'`$ are rows of the identity, and $`p\gamma=pI_T+d_0\rho\rho^*`$ has entries in $`R`$. For the two congruences, note that $`\bar\varepsilon e_S=\bar l`$, $`\bar\varepsilon l=-e_P`$, and $`\pi^{-1}(1+a_0 e_P)=\varpi`$. In $`b(j)-\pi^{-1}\gamma_{oj}`$ the $`l\mathbf 1_{j=o'}`$ terms cancel, and $`a_0(1-e_S)=a_0 e_P`$, so the difference is $`-\varpi\mathbf 1_{j=o}`$. In $`\bar\varepsilon b(j)-\pi^{-1}\gamma_{o'j}`$ the $`\bar l\mathbf 1_{j=o}`$ terms cancel and $`\bar l l=0`$, so the difference is $`-\varpi\mathbf 1_{j=o'}`$. Both belong to $`R`$. This proves all the column conditions.

Write $`P^S_Z`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md) on $`\mathcal S(Z)`$. Let $`\Lambda_S\subset F^I`$ be the integral box, the group of vectors integral in all coordinates on $`S`$, with indicator $`\mathbf 1_{\Lambda_S}`$. For each residue family $`y:X'\to(P\to\mathbb Z/N\mathbb Z)`$ define

```math
m(y)_{(i,s)}=\varepsilon\rho_i\,\overline{r(y(s))}.
```

Each $`m(y)`$ is supported on $`S`$. We prove the function identity

```math
\mathbf 1_{\Lambda_S}(g^{-1}u)=\sum_y \mathbf 1_{\Lambda_S}(u+m(y))\qquad(u\in F^I).
```

Write $`u=gz`$. For each $`s\in X'`$ put $`q_s=l\pi^{-1}\overline{z_{(o,s)}}`$. By [local integrality after subtracting a residue lift divided by the split level](grh_exists_sub_residue_over_n_mem_iff.md), there is a residue function $`y_0(s):P\to\mathbb Z/N\mathbb Z`$ such that $`q_s-r(y(s))`$ is integral on $`P`$ exactly when $`Nq_s`$ is integral on $`P`$ and $`y(s)=y_0(s)`$. On $`P`$, the identity $`N=\pi p`$ gives $`Nq_s=\varepsilon p\,\overline{z_{(o,s)}}`$. Both $`\varepsilon`$ and $`p`$ are units there, since $`\pi`$ is a unit on $`S`$ and conjugation preserves the local valuations. Therefore $`Nq_s`$ is integral on $`P`$ exactly when $`z_{(o,s)}`$ is integral on $`S`$.

On $`S`$ we have $`l=0`$ and $`1+a_0=p^{-1}`$. The $`(o,s)`$ coordinate of $`gz+m(y)`$ there is $`p^{-1}z_{(o,s)}+\varepsilon\overline{r(y(s))}=-\varepsilon\overline{q_s-r(y(s))}`$, using $`\varepsilon\bar\varepsilon=-1`$. As $`\varepsilon`$ is a unit, this coordinate is integral on $`S`$ exactly when $`z_{(o,s)}`$ is integral there and $`y(s)=y_0(s)`$. For every $`i`$, the action of $`\gamma`$ on $`S`$ gives

```math
(gz+m(y))_{(i,s)}=z_{(i,s)}+\rho_i\bigl((gz+m(y))_{(o,s)}-z_{(o,s)}\bigr).
```

Once both $`(o,s)`$ coordinates are integral on $`S`$, the correction term is integral there because $`\rho_i\in R`$. Thus the integrality of the left side is equivalent to that of $`z_{(i,s)}`$ on $`S`$. Combining the columns, $`gz+m(y)\in\Lambda_S`$ if and only if $`z\in\Lambda_S`$ and $`y=y_0`$. For integral $`z`$ exactly one summand contributes, proving the indicator identity.

By the description of the subgroup supported on a set of places, $`g`$ is supported on $`S\cup\bar S`$. The set $`S`$ is disjoint from its conjugate, so [the naming of the projection by the integral-box indicator](grh_name_box_indicator.md) identifies $`P^S_Z`$ with $`\mathcal N_S(\mathbf 1_{\Lambda_S})`$, the image of $`\mathbf 1_{\Lambda_S}`$ under the [naming map](../definitions/grh_name.md). The box $`\Lambda_S`$ is the inverse image of the standard lattice $`R^I`$ under the continuous projection $`u\mapsto e_Su`$. Since $`e_S^2=e_S`$, projecting $`u`$ leaves the indicator unchanged. The lattice is open because $`I`$ is finite, so its inverse image is an open additive subgroup and hence closed. Its indicator is therefore locally constant. Whenever the indicator is nonzero, $`e_Su`$ lies in the compact lattice $`R^I`$. These are the three conditions verified in [part 2 of the Schwartz–Bruhat result for the box indicator](grh_weil_model_complete_schwartz_bruhat.md). Applying [the finite Weil action on a name supported at conjugate pairs](grh_omega_name_on.md) expresses $`\omega_Z(1,g)P^S_Z`$ as $`C=\overline{\chi_{\mathbb A}(\det_S g)}`$ times the name of $`u\mapsto \mathbf 1_{\Lambda_S}(g^{-1}u)`$, with $`\det_S g`$ the [determinant idele supported](../definitions/grh_det_on_2.md) on $`S`$. For each summand of the indicator identity, [the Schrödinger action of the part supported](grh_schrodinger_act_idem.md) on $`S`$ gives the translate $`u\mapsto \mathbf 1_{\Lambda_S}(u+m(y))`$ as the Schrödinger action at $`m(y)`$, since $`e_Sm(y)=m(y)`$. By [the operator associated to a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md), its name is the Heisenberg operator at $`\lambda_f(m(y))`$ after $`P^S_Z`$, where $`\lambda_f`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md). Here cutting $`m(y)`$ to $`S\cup\bar S`$ leaves it unchanged. Each product $`\overline{m(y)_{(i,s)}}m(y)_{(i,s)}`$ is zero since $`P\cap S=\varnothing`$, so the argument of the character in the [semicharacter](../definitions/grh_semichar.md) $`\mathrm{sc}`$ is zero. The semicharacter is therefore $`1`$ and the Heisenberg operator is $`\varrho_{f,Z}(m(y))`$. By linearity of the name, for every $`f\in\mathcal S(Z)`$ we obtain

```math
\omega_Z(1,g)P^S_Z f=C\sum_y \varrho_{f,Z}(m(y))P^S_Z f.
```

Set $`\Delta=\Delta_f(g_0)`$, the [finite multiplier](../definitions/grh_fin_multiplier.md) of $`g_0`$, and $`C_*=\Delta C`$. Fix $`n,\mathcal Q,x`$ as in the statement. Let $`\mathcal U\subset F^I`$ be the set of $`t`$ for which $`d_\beta(i)t_{(i,s)}`$ is integral at each $`w`$ with $`n\notin\mathfrak p_w`$, for every $`(i,s)\in I`$. For every $`z\in R^I`$ one has $`g_0(x+z)\in\mathcal U`$. Its weighted $`(i,s)`$ coordinate is

```math
d_\beta(i)\kappa(i)x_{(i,s)}+d_\beta(i)\kappa(i)z_{(i,s)}.
```

The first term is integral at the required places by the condition on $`x`$. The second belongs to $`R`$ by the hypothesis on $`d_\beta(i)\kappa(i)`$.

For the denominator condition in [the admissible expansion of a finite Weil translate of a shifted vacuum](grh_is_admissible_comb_weil_vac_elem.md), put $`\mathcal L=R^I`$ and $`K=\{z\in\mathcal L:g_0z\in\mathcal L\}`$. By [the squared modulus of the finite multiplier](grh_norm_fin_multiplier_sq.md), $`|\Delta|^2`$ equals the index $`[\mathcal L:K]`$, with index taken as the natural cardinality of the quotient. The additive map from $`\mathcal L`$ to $`(R/(\beta))^I`$ given by coordinatewise conjugation followed by reduction modulo $`(\beta)`$ has kernel contained in $`K`$. Indeed, every coordinate of a vector in its kernel has the form $`\bar\beta\bar v`$ with $`v\in R`$, and multiplying by $`\kappa(i)`$ gives an integral coordinate by the hypothesis on $`\bar\beta\kappa(i)`$. For finite target, $`\mathcal L/K`$ is a quotient of the image, so its order divides the order of that image, which divides $`D`$. For an infinite target, $`D=0`$ by item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md), so the natural index divides $`D`$ as well. Thus [the integrality of a quotient away](grh_div_mem_integral_away.md) from $`n`$, with exponent $`0`$, makes $`D/|\Delta|^2`$ integral away from $`n`$, with division in $`\mathbb C`$ as in item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Apply that admissible expansion to $`g_0,x`$ with allowed set $`\mathcal U`$, denominator parameter $`D`$, proposition $`\mathcal Q`$, and its two scalar parameters chosen as $`\Delta`$ and $`1`$. Their product is $`\Delta`$, the support and denominator conditions have just been proved, and every complex ring automorphism fixes $`1`$, of norm $`1`$. The result expresses $`\omega_Z(1,g_0)\varrho_{f,Z}(x)\varphi^\circ_Z`$ as an admissible combination of $`\Delta \varrho_{f,Z}(t)\varphi^\circ_Z`$ with labels $`t\in\mathcal U`$. Apply the linear map $`\star_\otimes^{\mathrm L}\circ\omega_Z(1,g)`$, which carries admissible combinations to admissible combinations. Since the Weil representation is multiplicative and $`k=gg_0`$, the mapped vector is $`L(\varrho_{f,Z}(x)\varphi^\circ_Z)`$.

For any allowed label $`t\in\mathcal U`$, Bézout's identity and $`\gcd(N,n)=1`$ imply $`n\notin\mathfrak p_w`$ at every $`w\in P\cup S`$. Both $`\beta`$ and $`\bar\beta`$ are units at these places, by the first hypothesis and conjugation. Thus every coordinate of $`t`$ is integral on $`P\cup S`$. By [the invariance of the vacuum under the projection](grh_proj_on_vac_elem.md) the vacuum is fixed by $`P^S_Z`$, and by [the projection of a finite Heisenberg translate](grh_proj_on_fin_heis_op.md) its translate $`\varrho_{f,Z}(t)\varphi^\circ_Z`$ is fixed by $`P^S_Z`$ because the integral-box indicator on $`S\cup\bar S`$ is $`1`$ at $`t`$. Hence the action formula for $`\omega_Z(1,g)P^S_Z`$ applies to $`\varrho_{f,Z}(t)\varphi^\circ_Z`$.

Define $`t_1\in F^{X'\times A}`$ and $`t_2\in F^{B\times X'}`$ by

```math
t_1(s,a)=\varepsilon\,\overline{t_{(a,s)}}\ (a\in A),\qquad t_2(b,s)=t_{(b,s)}\ (b\in B).
```

The integrality of $`\bar\beta t_1`$ away from $`n`$ follows from the integrality there of $`\beta t`$ on the left block, since conjugation fixes $`n`$, preserves integrality, and $`\varepsilon\in R`$. This is the coordinate instance of [the behaviour of weighted translations under conjugation](grh_star_mem_weighted_translations.md). The integrality of $`\bar\beta t_2`$ away from $`n`$ is the right-block condition on $`t`$. Put $`\zeta(t)=\mathrm{sc}((t_{(a,s)})_{(s,a)\in X'\times A})^2`$. The semicharacter is a value of the finite additive character by its definition, so the finite order of the values of that character gives finite multiplicative order for $`\zeta(t)`$. From [the arrow product of two vacuum vectors](grh_arrow_product_vac_elem.md), [the finite Heisenberg action on the arrow product](grh_fin_heis_op_arrow_product.md), and the definition of $`\star_\otimes`$, we get

```math
\varrho_{f,Z}(t)\varphi^\circ_Z=\zeta(t)\star_\otimes\bigl(\varrho_{f,W_1}(t_1)\varphi^\circ_{W_1}\otimes \varrho_{f,W_2}(t_2)\varphi^\circ_{W_2}\bigr).
```

Apply [the finite Heisenberg action on the arrow product](grh_fin_heis_op_arrow_product.md) again, this time with $`m(y)`$ acting on the arrow product in this expression. The semicharacter of the left coordinates of $`m(y)`$ is $`1`$ since all of them are supported on $`S`$. The resulting first-factor translation has coordinates $`\varepsilon\,\overline{m(y)_{(a,s)}}`$ for $`a\in A`$. They vanish outside the distinguished column and equal $`\varepsilon\bar\varepsilon\,r(y(s))=-r(y(s))`$ in that column. The second-factor translation is the right part of $`m(y)`$. It vanishes outside the distinguished row and equals $`\varepsilon\bar l\,\overline{r(y(s))}=-\overline{r(y(s))}`$ there because $`\varepsilon\bar l=-e_S`$. These are precisely $`a_y,b_y`$. The vacuum and all successive translates belong to the corresponding finite parts by [the vacuum lying in the finite part](grh_vac_elem_mem_finite_part.md) and [the invariance of the finite part under finite Heisenberg operators](grh_fin_heis_op_mem_finite_part.md). Thus every resulting arrow product is the image under $`\star_\otimes`$ of the tensor of those translates. Summing over $`y`$ in the action formula and using [the left inverse of the arrow tensor map](grh_left_inverse_arrow_tensor.md) yields

```math
\star_\otimes^{\mathrm L}\omega_Z(1,g)\bigl(\Delta \varrho_{f,Z}(t)\varphi^\circ_Z\bigr)=\zeta(t)C_*\,\tau_N\bigl(\varrho_{f,W_1}(t_1)\varphi^\circ_{W_1}\otimes \varrho_{f,W_2}(t_2)\varphi^\circ_{W_2}\bigr).
```

Let $`c(t)`$ be the coefficients of the admissible expansion for $`g_0`$ and let $`H=\mathrm{supp}(c)\subseteq\mathcal U`$. Applying the linear map to that finite sum preserves its coefficients. For each $`t\in\mathcal U`$, write $`\eta(t)=(t_1,t_2)`$ for the allowed pair constructed above. The term indexed by $`\eta(t)`$ has the [single-term expansion](grh_is_admissible_comb_single.md) with coefficient $`1`$. The displayed identity multiplies that coefficient by $`\zeta(t)`$. Since some positive power of $`\zeta(t)`$ is $`1`$, its image has absolute value $`1`$ under every embedding into $`\mathbb C_\ell`$ and every complex field automorphism. Thus the scaled single-term expansion has denominator and size bound $`1`$.

The [composition of admissible combinations](grh_bind.md) applies with outer denominator $`D`$, inner denominator $`1`$, and both size bounds equal to $`1`$. Explicitly, for each pair $`u`$ put
```math
\lambda(u)=\sum_{\substack{t\in H\\ \eta(t)=u}}c(t)\zeta(t).
```
Regrouping the mapped sum by $`u`$ gives the stated evaluation, and $`\mathrm{supp}(\lambda)\subseteq\eta(H)`$ consists of finitely many allowed pairs. For each prime $`\ell`$ coprime to $`n`$ and each ring homomorphism $`\iota:\mathbb C\to\mathbb C_\ell`$, every summand of $`\iota(D\lambda(u))`$ has norm $`\|\iota(Dc(t))\|_\ell\le 1`$. The ultrametric inequality gives $`\|\iota(D\lambda(u))\|_\ell\le 1`$, including for an empty sum. If $`\mathcal Q`$ holds, the triangle inequality on each fiber gives, for every complex field automorphism $`\sigma`$,
```math
\sum_{u\in\eta(H)}|\sigma(\lambda(u))|
\le \sum_{t\in H}|\sigma(c(t))|\,|\sigma(\zeta(t))|
=\sum_{t\in H}|\sigma(c(t))|\le 1.
```
The scalar $`C_*\!`$ was fixed using $`g_0`$ and $`g`$ before choosing $`n,\mathcal Q,x`$, so the asserted admissibility holds with the stated quantifier order.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleEvaluation.lean#L81-L160)

```lean
/-- Let N = ππ̄ along P, δδ̄ = 1, δ = 1 and β a unit above N, κ_b ∈ {1, δ} with βκ, β̄κ integral
as in hG. Some unitary k = diag(κ)γ ⊗ 1 has γ = 1, b = 0 off P ∪ P̄, each (b_j, column j of
γ) in `IsNeighbourVector`, and ω(1,k) followed by the left inverse of `arrowTensor`
satisfies `IsAdmissibleEval` for β, κ. -/
lemma exists_isAdmissibleEval_std : ∃ k : Gf E (_ × X'), ∃ γ, ∃ b : _ → _, k.1.1 =
  (diagonal κ * γ) ⊗ₖ 1 ∧ (∀ w, ¬(w ∈ P ∨ star w ∈ P) → ∀ j, evalAt w (b j) = 0 ∧ ∀ i,
  evalAt w (γ i j) = ite (i = j) 1 0) ∧ (∀ j, IsNeighbourVector π δ (b j) (γ · j)) ∧
  IsAdmissibleEval N P β (arrowTensor.leftInverse <| ω _ (1, k) ·) (selfOrConj β * κ) := by
  let k := U.of isUnit_one (diagonal κ) (by simp [funext_iff]; grind [star_one])
  let j : Ô E := ⟨_, idem_mem_Ô P⟩; let S := star ⁻¹' SetLike.coe P; have K :=
    hP.disjoint_star.preimage star
  have b : (j.1 * j, j * δ, π.1 * π⁻¹) = (j.1, j.1, 1) := by
    simp_all [j, DFunLike.ext_iff (F := 𝔸f E), idem_apply, hP.natCast_mem_iff]
  let ϖ := j + ⟨(1 - j) * π⁻¹, by simp +contextual [j, ← idem_compl, idem_mul_mem_Ô, v_inv, hq.2]⟩
  let p : Ô E := ⟨star π, by simp [mem_Ô, hq.2]; intro; split <;> tauto⟩
  let c : Ô E := normNegOne.1; let l := c * j; let d := p * (j * star p - j - star j) + star j
  have a := congr(($b, $(idem_mul_star hP.disjoint_star), $h1, $(hq.1), $(star_normNegOne_mul_self
    (E := E)), star $b))
  push_cast [Prod.star_def] at a
  let T := (X ⊕ Unit) ⊕ X'' ⊕ Unit
  let e : T := .inl (.inr ()); let e' : T := .inr (.inr ())
  let A := star π⁻¹.1 * d
  let θ (i m : T) : Ô E := ⟨ite (i = m) 1 0, by simp [ite_mem]⟩
  let ρ i := θ i e + star l * θ i e'
  let n (y : X' → P → ZMod N) (i : _ × _) := c * ρ i.1 * star (residueOverN (y i.2))
  have O {x} (y : Ô E) (e : x = y.1 := by
    push_cast +zetaDelta [q, of_apply, kv, ↓hv, ← star_idem]
    clear * - a; grind [star_zero, star_one]) : x ∈ Ô E := e ▸ y.2
  obtain ⟨γ, q⟩ : ∃ γ : Gf E T, γ.1.1 = of fun i m ↦ θ i m + A * (θ e m + l * θ e' m) * ρ i :=
    ⟨U.of isUnit_one _ (by
      simp +zetaDelta [entrywise, mul_add, add_mul, apply_ite star]; clear * - a; grind), rfl⟩
  have hv x i : (γ *ᵥ x) i = x i + A * (x e + l * x e') * ρ i := by
    simp [entrywise, q, θ, T, add_mul, mul_add]; ring
  let h : Gf E T →* Gf E (_ × X') := (U.kron (one_mul 1) (by simp)).comp (.inr ..)
  have kv γ x q : ((h γ).1.1 *ᵥ x) q = (γ.1.1 *ᵥ (x ⟨·, q.2⟩)) q.1 := by
    simp [h, entrywise, Fintype.sum_prod_type]
  let Z := (stdSpace E X').hom (flipSum (stdSpace E (X ⊕ Unit)) (stdSpace E (X'' ⊕ Unit)))
  have s {ι : Type} [Fintype ι] (v : ι → _) : semichar (star j.1 * v ·) = 1 := by
    simp [semichar, entrywise, j, mul_mul_mul_comm _ (star _), idem_mul_star hP.disjoint_star]
  refine ⟨h (γ * k), γ, fun m ↦ A * π⁻¹ * (l * θ e' m + star j * θ e m), by
    simp [h]; ext1; simp +zetaDelta [q]; clear * - a hκ; grind, have u w h i := (by
    simp +zetaDelta [*, not_or.1 h, star_idem, apply_ite (· w : 𝔸f E → _)]); ⟨u, fun m ↦ ⟨by
    simp +zetaDelta; grind, by simp +zetaDelta [q, ite_mem], fun i ↦ O (p * θ i m + d * star (ρ m) *
    ρ i), O (-ϖ * θ e m), O (-ϖ * θ e' m)⟩, ?_⟩⟩
  obtain ⟨C, H⟩ : ∃ C : ℂ, ∀ f, Z.ω (h γ) (Z.projOn S f) = C • ∑ y, Z.finHeisOp (star j.1 * n y ·)
      (Z.projOn S f) := ⟨_, fun f ↦ by
    nth_rw 1 [← name_boxIndicator K, ω_name_on K _ (Gf.mem_supportedOn.2 fun w a b ↦ by
      ext; simp [Gf.atPlace, h, u w (not_or.2 ⟨star_star w ▸ b, a⟩), ← ite_and, and_comm,
      Prod.ext_iff, apply_ite (evalAt w)]),
      (?_ : (boxIndicator _ _ <| _ *ᵥ ·) = ∑ y, (boxIndicator _ S <| · + n y))]
    · simp +zetaDelta only [finHeisOp, s, one_smul, map_sum, _root_.sum_apply,
        ← IsSchwartzBruhat.schrodingerAct_idem K,
        name_schrodingerAct_boxIndicator K, smul_smul, show idem S.conjClosure * idem S = idem S by
        ext; simp +contextual [idem_apply]]; rw [← star_idem]; rfl
    ext x; obtain ⟨x, rfl⟩ := mulVec_surjective_iff_isUnit.2 (h γ).1.isUnit x
    choose b B using fun i ↦ hP.exists_sub_residueOverN_mem_iff (l * π⁻¹.1 * star (x (e, i)))
    have z y : h γ *ᵥ x + n y ∈ integralBox _ S ↔ x ∈ integralBox _ S ∧ b = y := by
      simp_rw [mem_integralBox]; exact
        ⟨fun r ↦ have H i := (B i (y i)).1 (O (c * star ⟨_, r (e, i)⟩))
        ⟨fun i ↦ O (⟨_, r i⟩ - ρ i.1 * (⟨_, r (e, i.2)⟩ + c * ϖ * star ⟨_, (H i.2).1⟩)), funext
          (H · |>.2)⟩, fun r i ↦ O (⟨_, r.1 i⟩ - ρ i.1 * (⟨_, r.1 (e, i.2)⟩ + c * star ⟨_, (B i.2
        (y i.2)).2 ⟨O (p * c * star ⟨_, r.1 (e, i.2)⟩), congrFun r.2 _⟩⟩))⟩
    simp [z, ite_and]; rfl⟩
  simp only [← Prod.one_mk_mul_one_mk, map_mul]
  refine ⟨finMultiplier (h k) * C, fun Q _ o x hx ↦ ((isAdmissibleComb_weil_vacElem Z (A :=
    (weightedTranslations Q (selfOrConj β ·.1)).carrier) (one_mul _) (fun y hy i w e ↦ ?_) ?_
    (by simp)).map (arrowTensor.leftInverse ∘ₗ (Z.ω (h γ)).1)).of_eq_isOfFinOrder_smul fun p hp
    ↦ ⟨semichar (fun (a, b) ↦ p (.inl b, a)) ^ 2, (isOfFinOrder_ψf _).pow, ⟨_, _⟩,
    ⟨star_mem_weightedTranslations c.2 hp fun q ↦ (.inl q.2, q.1), fun q ↦ hp (.inr q.1, q.2)⟩, ?_⟩⟩
  · simpa [kv, k, mul_assoc] using
      add_mem hx (fun i w _ ↦ mem_Ô.1 (mul_mem (hG _).2 (hy i)) w) i w e
  · erw [mul_one_div, ← Complex.ofReal_pow, norm_finMultiplier_sq]
    refine div_mem_integralAway (k := 0) (.trans (dvd_index_map _ (f := .mk' ((Ô E ∙ β).mkQ ⟨_,
      star_mem_Ô <| ·.2 ·⟩) (by simp; tauto)) fun x hx i ↦ ?_) ((index_dvd_card _).mul_right _))
    obtain ⟨z, hz⟩ := (Ideal.Quotient.eq_zero_iff_dvd ..).1 congr($hx i)
    simpa [kv, k, mul_left_comm (κ _), mul_assoc, eq_star_of_eq_star
      congr($(hz).1).symm] using! mul_mem (hG _).1 (star_mem_Ô z.2)
  erw [← leftInverse_arrowTensor (_ • _)]
  simp [translateSum, arrowTensor, smul_sum,
    smul_smul, by simpa +contextual [projOn_finHeisOp, mem_integralBox, S, idem_mul_mem_Ô, or_comm,
    ← hP.natCast_mem_iff, (by simpa +contextual [selfOrConj, apply_ite, hN] using
    (fun i w ↦ hp i w ∘ w.2.notMem_of_isCoprime_of_mem o.cast))] using H (Z.finHeisOp p Z.vacElem)]
  simp [← arrowProduct_vacElem, finHeisOp_arrowProduct, s, Z, smul_smul, mul_comm (_ * C)]; congr! 7
  all_goals simp +zetaDelta [apply_ite star]; clear * - a; grind [star_mul', idem_mul_residueOverN]
```
