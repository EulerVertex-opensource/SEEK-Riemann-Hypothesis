---
type: lemma
title: "Few Hodge–Tate jumps force a unit combination with raised exponents"
status: draft
source:
  kind: note
depends_on: [grh_exists_span_forms_of_type_mod_pred, grh_value_at_mem_of_hodge_fil_le, grh_mem_with_exponents_of_mem_hodge_fil, grh_algebra_map_mem_hodge_fil_one_iff, grh_frob_e_unit_zpow_mem_with_exponents, grh_coord_retract_mem_with_exponents, grh_coord_retract_sum, grh_exists_coord_retract]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_is_unramified, grh_kummer_chart_coeffs, grh_jump_lattice, grh_ambient, grh_kummer_chart_letter, grh_step_back, grh_jump_multiplicity, grh_kisin_loc, grh_with_exponents, grh_kisin_loc_ainf, grh_letter_part, grh_forms_of_type, grh_jump_lattice_value_at, grh_hodge_fil, grh_bd_r_plus_2, grh_theta_bd_r, grh_coord_retract, grh_one_index, grh_chart_s, grh_chart_e, grh_frob_e, grh_frob_e_unit, lib_fontaine_theta, lib_bdr_plus]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.exists_comb_of_jumpMultiplicity_le"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "361-404"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$ with positive integer $`f`$. Let $`O`$ be [coefficient data](../definitions/grh_kummer_chart_coeffs.md) for $`k`$ and $`L`$ a [jump lattice](../definitions/grh_jump_lattice.md) over $`O`$ with jump sets $`U_L(j)`$ at the [letters](../definitions/grh_kummer_chart_letter.md) $`j`$ and [ambient module](../definitions/grh_ambient.md) $`X=W(C^\flat)\otimes_{\mathbb Z_p}L`$. Write $`\mathfrak M^{\mathrm{loc}}=\mathfrak M^{\mathrm{loc}}(L)`$ for its [localized Kisin module](../definitions/grh_kisin_loc.md), $`X^{o}_l`$ for the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`o`$ at the letter $`l`$, $`m_L(j,u)`$ for the [jump multiplicity](../definitions/grh_jump_multiplicity.md) of $`L`$, and $`l^{p^{-b}}`$ for the letter $`l`$ [stepped back](../definitions/grh_step_back.md) $`b`$ times.

For a family $`o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$, $`b\in\mathbb N`$ and $`u\in\mathbb Z`$, define the families

```math
o^{+E}(m,v)=o(m,v)+\begin{cases}1&\text{if }m=0,\\0&\text{otherwise,}\end{cases}\qquad o^{+(b,u)}(m,v)=o(m,v)+\begin{cases}1&\text{if }m=b\text{ and }v=u,\\0&\text{otherwise.}\end{cases}
```

Assume that $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md). Let $`o\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ be a family, let $`i`$ be a letter, $`u\in\mathbb Z`$ and $`n\in\mathbb N`$ with $`m_L(i,u)\le n`$. Let $`b\in\mathbb N`$ and let $`l`$ be a letter with $`l^{p^{-b}}=i`$. Assume that $`o(b,u)< o(b,v)`$ for every $`v\in U_L(i)`$ with $`v< u`$. Let $`x_0,\dots,x_{fn}\in\mathfrak M^{\mathrm{loc}}`$ with $`x_j\in X^{o}_l`$ for every $`j`$.

Then there are $`c_0,\dots,c_{fn}\in\mathbb Z_p`$ and an index $`j_0`$ with $`c_{j_0}=1`$ such that

```math
\sum_{j=0}^{fn}c_j\,x_j\ \in\ \bigl(\mathfrak M^{\mathrm{loc}}\cap X^{o^{+E}}_l\bigr)+\bigl(\mathfrak M^{\mathrm{loc}}\cap X^{o^{+(b,u)}}_l\bigr),
```

the sum of $`\mathbb Z_p`$-submodules of $`\mathfrak M^{\mathrm{loc}}`$.

## Proof

**Step 0 (notation and standard facts).** Write $`J=\{0,1,\dots,fn\}`$ for the index set of the $`x_j`$. Let $`S\subseteq A_{\inf}`$ be the [chart ring](../definitions/grh_chart_s.md). It contains the image of $`W(\mathbb F_{p^f})`$, hence of $`\mathbb Z_p`$. Let $`E\in S`$ be the [chart element](../definitions/grh_chart_e.md) and $`z\in S`$ the chart coordinate. Let $`\mathfrak M^{\mathrm{loc}}_{\inf}\subseteq X`$ be the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md). Then $`\mathfrak M^{\mathrm{loc}}\subseteq\mathfrak M^{\mathrm{loc}}_{\inf}`$ is an $`S`$-submodule, and every $`X^c_l`$ is an $`A_{\inf}`$-submodule of $`X`$ contained in $`\mathfrak M^{\mathrm{loc}}_{\inf}`$. Let $`\lambda_0=\lambda_{i_0}\colon A_{\inf}\to S`$ be the chart coordinate at the [distinguished index](../definitions/grh_one_index.md). It is $`S`$-linear and the identity on $`S`$, so $`\lambda_0(1)=1`$. Let $`r_L\colon\mathfrak M^{\mathrm{loc}}_{\inf}\to\mathfrak M^{\mathrm{loc}}`$ be the $`S`$-linear [coordinate retraction](../definitions/grh_coord_retract.md); it exists by [the existence of a coordinate retraction](grh_exists_coord_retract.md). Write $`\iota\colon B_{\mathrm{dR}}^+\to B_{\mathrm{dR}}`$ for the inclusion; elements of $`A_{\inf}`$ act on $`B_{\mathrm{dR}}`$ through $`A_{\inf}\to B_{\mathrm{dR}}^+`$. We use the following standard facts.

- (V) *Semilinearity.* For a form $`\mu`$, $`a\in\mathbb N`$, $`r\in A_{\inf}`$ and $`x\in X`$, we have $`\mu(\varphi^{-a}(rx))=\iota(\varphi^{-a}(r))\,\mu(\varphi^{-a}x)`$ (the [inverse Frobenius twist](../definitions/grh_jump_lattice_value_at.md)). In particular $`\mu(\varphi^{-b}(\varphi^b(r)x))=\iota(r)\,\mu(\varphi^{-b}x)`$. Forms are added and scaled pointwise, so $`\mu\mapsto\mu(\varphi^{-b}x)`$ is additive and commutes with scalars.
- (F) *Filtration.* By definition $`\mathrm{Fil}^n=\mathrm{Fil}^nB_{\mathrm{dR}}=\iota(B_{\mathrm{dR}}^+)t^n`$ ([the de Rham filtration](../definitions/grh_hodge_fil.md)). Hence: (F1) $`\mathrm{Fil}^{n'}\subseteq\mathrm{Fil}^n`$ for $`n\le n'`$, since $`t\in B_{\mathrm{dR}}^+`$. (F2) If $`\iota(D)\in\mathrm{Fil}^1`$, then $`t^n\iota(D)\in\mathrm{Fil}^{n+1}`$: write $`\iota(D)=\iota(D')t`$. (F3) Each $`\mathrm{Fil}^n`$ is a $`B_{\mathrm{dR}}^+`$-submodule, hence stable under $`\overline{\mathbb Q}_p`$, which embeds in $`B_{\mathrm{dR}}^+`$ ($`B_{\mathrm{dR}}^+`$ [↗](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md)).
- (T) *Theta.* [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) $`\theta\colon A_{\inf}\to\mathcal O_C`$ is surjective. The map $`\theta_{\mathrm{dR}}\colon B_{\mathrm{dR}}^+\to\mathbb C_p`$ [↗](../definitions/grh_theta_bd_r.md) is a ring homomorphism that restricts to $`\theta`$ on $`A_{\inf}`$, because it is induced by Fontaine's map on $`B^+`$, which extends $`\theta`$.

Recall that $`i=l^{p^{-b}}`$.

**Step 1 (leading terms).** By [the spanning lemma for forms modulo lower type](grh_exists_span_forms_of_type_mod_pred.md) at $`(i,u)`$, there are $`r\in\mathbb N`$ with $`r\le m_L(i,u)\le n`$ and forms $`\nu_0,\dots,\nu_{r-1}\in\mathcal F_L(i,u)`$ with the following property:

(R) for every $`\mu\in\mathcal F_L(i,u)`$ there are $`\beta_0,\dots,\beta_{r-1}\in\overline{\mathbb Q}_p`$ with $`\mu-\sum_m\beta_m\nu_m\in\mathcal F_L(i,u-1)`$.

Fix $`j\in J`$ and $`m< r`$. Apply [the value lemma](grh_value_at_mem_of_hodge_fil_le.md) with $`a=b`$, the letter $`l`$, $`c=o`$, $`x=x_j\in X^o_l`$, the form $`\nu_m`$ of type $`u`$ at $`l^{p^{-b}}=i`$, and $`W=\mathrm{Fil}^{o(b,u)}`$. Its hypothesis holds: if $`v\in U_L(i)`$ and $`v\le u`$, then $`o(b,u)\le o(b,v)`$ (trivially if $`v=u`$, and by assumption if $`v< u`$), so $`\mathrm{Fil}^{o(b,v)}\subseteq\mathrm{Fil}^{o(b,u)}`$ by (F1). Hence $`\nu_m(\varphi^{-b}x_j)\in\mathrm{Fil}^{o(b,u)}`$, and we choose $`\tau_{jm}\in B_{\mathrm{dR}}^+`$ with

```math
\nu_m(\varphi^{-b}x_j)=\iota(\tau_{jm})\,t^{o(b,u)},\qquad \vartheta_{jm}:=\theta_{\mathrm{dR}}(\tau_{jm})\in\mathbb C_p .
```

**Step 2 (Claim 1: Auerbach selection).** Let $`U\subseteq\mathbb C_p^{J}`$ be the $`\mathbb C_p`$-span of the $`r`$ columns $`\vartheta_{\cdot m}=(\vartheta_{jm})_{j\in J}`$, and let $`d=\dim U`$, so $`d\le r\le n`$. *Claim: there are $`s_0,\dots,s_{d-1}\in J`$ and a basis $`h_0,\dots,h_{d-1}`$ of $`U`$ with $`h_k(s_{k'})=\delta_{kk'}`$ and $`|h_k(j)|\le1`$ for all $`j\in J`$ and all $`k`$.*

*Proof of Claim 1.* If $`d=0`$ there is nothing to prove. Otherwise choose a basis $`v_1,\dots,v_d`$ of $`U`$ and let $`V`$ be the $`J\times d`$ matrix with these columns; it has rank $`d`$. For a $`d`$-tuple $`\sigma=(\sigma_0,\dots,\sigma_{d-1})\in J^d`$, let $`V_\sigma`$ be the $`d\times d`$ matrix whose $`k`$-th row is row $`\sigma_k`$ of $`V`$. Since $`V`$ has rank $`d`$, some $`\det V_\sigma\ne0`$. There are finitely many tuples, so choose $`s=(s_0,\dots,s_{d-1})`$ maximizing $`|\det V_\sigma|`$; then $`\det V_s\ne0`$. Put $`H=VV_s^{-1}`$ and let $`h_k`$ be its $`k`$-th column. The $`h_k`$ form a basis of $`U`$, because $`V_s^{-1}`$ is invertible. Row $`s_{k'}`$ of $`H`$ is row $`k'`$ of $`V_sV_s^{-1}`$, which gives $`h_k(s_{k'})=\delta_{kk'}`$. For $`j\in J`$, the row $`\eta=(h_0(j),\dots,h_{d-1}(j))`$ solves $`\eta V_s=(\text{row }j\text{ of }V)`$. By Cramer's rule, $`h_k(j)=\det V_{s'}/\det V_s`$, where $`s'`$ is $`s`$ with its $`k`$-th entry replaced by $`j`$. Maximality gives $`|h_k(j)|\le1`$. $`\square`$

Writing $`v\in U`$ as $`\sum_k\alpha_kh_k`$ and evaluating at $`s_{k'}`$ gives $`\alpha_{k'}=v(s_{k'})`$. So every $`v\in U`$ satisfies $`v=\sum_kv(s_k)h_k`$. Applied to the columns $`\vartheta_{\cdot m}`$, this gives

```math
\vartheta_{jm}=\sum_{k< d}\vartheta_{s_km}\,h_k(j)\qquad(j\in J,\ m< r).\qquad\text{(2.1)}
```

**Step 3 (integral lifts).** By Claim 1, $`h_k(j)\in\mathcal O_C`$. By (T) we choose $`a_{jk}\in A_{\inf}`$ with $`\theta(a_{jk})=h_k(j)`$ for $`j\in J`$, $`k< d`$.

**Step 4 (Claim 2: division by $`E`$).** *Claim: every $`s\in S`$ can be written $`s=w+Ey`$ with $`w\in W(\mathbb F_{p^f})`$ (viewed in $`S`$) and $`y\in S`$.*

*Proof of Claim 2.* Write $`Z`$ for the chart indeterminate. Since $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md), $`E=z+p=\alpha(Z+p)`$, where $`\alpha\colon W(\mathbb F_{p^f})[[Z]]\to S`$ is the chart map, a surjective $`W(\mathbb F_{p^f})`$-algebra homomorphism. Write $`s=\alpha(F)`$ with $`F=\sum_{k\ge0}f_kZ^k`$. The ring $`W(\mathbb F_{p^f})`$ is $`p`$-adically complete, so $`w:=\sum_kf_k(-p)^k`$ and $`g_j:=\sum_{k>j}f_k(-p)^{k-1-j}`$ converge in it. Put $`G=\sum_jg_jZ^j`$. In $`(Z+p)G`$, the coefficient of $`Z^j`$ for $`j\ge1`$ is $`g_{j-1}+pg_j=\sum_{k\ge j}f_k(-p)^{k-j}-\sum_{k>j}f_k(-p)^{k-j}=f_j`$. The constant coefficient is $`pg_0=-\sum_{k>0}f_k(-p)^k=f_0-w`$. Hence $`F-w=(Z+p)G`$ in $`W(\mathbb F_{p^f})[[Z]]`$. Applying the ring homomorphism $`\alpha`$, which sends the constant $`w`$ to the image of $`w`$, gives $`s-w=E\,\alpha(G)`$; take $`y=\alpha(G)`$. $`\square`$

Applying Claim 2 to $`\lambda_0(\varphi^b(a_{jk}))\in S`$, we choose $`w_{jk}\in W(\mathbb F_{p^f})`$ and $`y_{jk}\in S`$ with

```math
\lambda_0\bigl(\varphi^b(a_{jk})\bigr)=w_{jk}+E\,y_{jk}\qquad(j\in J,\ k< d).\qquad\text{(4.1)}
```

**Step 5 (Claim 3: a normalized relation).** *Claim: there are $`c_j\in\mathbb Z_p`$ ($`j\in J`$) and $`j_0\in J`$ with $`c_{j_0}=1`$ and $`\sum_{j\in J}c_jw_{jk}=0`$ in $`W(\mathbb F_{p^f})`$ for every $`k< d`$.*

*Proof of Claim 3.* The ring $`W(\mathbb F_{p^f})`$ is the ring of integers of the unramified extension of $`\mathbb Q_p`$ of degree $`f`$ (Serre, *Local Fields*, Ch. II, §5). So it is a free $`\mathbb Z_p`$-module of rank $`f`$ (ibid., Ch. II, §2, Prop. 3), and $`W(\mathbb F_{p^f})^d`$ is free of rank $`fd\le fn`$. The $`fn+1`$ vectors $`\mathbf w_j=(w_{jk})_{k< d}`$, $`j\in J`$, become linearly dependent in the $`fd`$-dimensional $`\mathbb Q_p`$-space $`\mathbb Q_p\otimes_{\mathbb Z_p}W(\mathbb F_{p^f})^d`$, into which the free module embeds. Clearing denominators gives $`\gamma_j\in\mathbb Z_p`$, not all $`0`$, with $`\sum_j\gamma_j\mathbf w_j=0`$. Choose $`j_0`$ with $`v_p(\gamma_{j_0})`$ minimal (with $`v_p(0)=\infty`$); then $`\gamma_{j_0}\ne0`$ and $`c_j:=\gamma_j/\gamma_{j_0}\in\mathbb Z_p`$, $`c_{j_0}=1`$, $`\sum_jc_j\mathbf w_j=0`$. $`\square`$

**Step 6 (Claim 4: the key Hodge estimate).** For $`j\in J`$ put

```math
T_j=x_j-\sum_{k< d}\varphi^b(a_{jk})\,x_{s_k}\in X^o_l ,
```

which lies in $`X^o_l`$ because $`X^o_l`$ is an $`A_{\inf}`$-submodule containing every $`x_j`$. *Claim: $`T_j\in X^{o^{+(b,u)}}_l`$.*

*Proof of Claim 4.* Apply [the exponent-raising criterion](grh_mem_with_exponents_of_mem_hodge_fil.md) with $`c=o`$ and $`c'=o^{+(b,u)}`$ to $`T_j\in X^o_l`$. Let $`a\in\mathbb N`$ and $`v\in U_L(l^{p^{-a}})`$ with $`o(a,v)< o^{+(b,u)}(a,v)`$. Then $`(a,v)=(b,u)`$, since otherwise the two values agree, and $`o^{+(b,u)}(b,u)=o(b,u)+1`$. Also $`l^{p^{-b}}=i`$. So we must show $`\mu(\varphi^{-b}T_j)\in\mathrm{Fil}^{o(b,u)+1}`$ for every $`\mu\in\mathcal F_L(i,u)`$.

(a) By (R), choose $`\beta_m\in\overline{\mathbb Q}_p`$ with $`\mu':=\mu-\sum_m\beta_m\nu_m\in\mathcal F_L(i,u-1)`$. Apply the [value lemma](grh_value_at_mem_of_hodge_fil_le.md) with $`a=b`$, $`c=o`$, $`x=T_j\in X^o_l`$, the form $`\mu'`$ of type $`u-1`$ at $`i`$, and $`W=\mathrm{Fil}^{o(b,u)+1}`$. If $`v'\in U_L(i)`$ and $`v'\le u-1`$, then $`v'< u`$, so $`o(b,v')>o(b,u)`$ by hypothesis; that is, $`o(b,v')\ge o(b,u)+1`$, and (F1) gives $`\mathrm{Fil}^{o(b,v')}\subseteq\mathrm{Fil}^{o(b,u)+1}`$. Hence $`\mu'(\varphi^{-b}T_j)\in\mathrm{Fil}^{o(b,u)+1}`$.

(b) Let $`m< r`$. By (V) and Step 1,

```math
\nu_m(\varphi^{-b}T_j)=\nu_m(\varphi^{-b}x_j)-\sum_k\iota(a_{jk})\,\nu_m(\varphi^{-b}x_{s_k})=t^{o(b,u)}\,\iota(D_{jm}),\qquad D_{jm}=\tau_{jm}-\sum_ka_{jk}\tau_{s_km}\in B_{\mathrm{dR}}^+ .
```

By (T), Step 3 and (2.1), $`\theta_{\mathrm{dR}}(D_{jm})=\vartheta_{jm}-\sum_kh_k(j)\vartheta_{s_km}=0`$. By the $`\mathrm{Fil}^1`$ [criterion](grh_algebra_map_mem_hodge_fil_one_iff.md), $`\iota(D_{jm})\in\mathrm{Fil}^1`$, so $`\nu_m(\varphi^{-b}T_j)\in\mathrm{Fil}^{o(b,u)+1}`$ by (F2).

(c) By (V), $`\mu(\varphi^{-b}T_j)=\mu'(\varphi^{-b}T_j)+\sum_m\beta_m\,\nu_m(\varphi^{-b}T_j)`$. This lies in $`\mathrm{Fil}^{o(b,u)+1}`$ by (a), (b) and (F3). $`\square`$

**Step 7 (the two pieces).** Fix $`j\in J`$.

*First piece.* Put $`Y_j=\sum_ky_{jk}x_{s_k}`$ and $`P_j=E\,Y_j`$. Since the $`x_{s_k}`$ lie in the $`S`$-module $`\mathfrak M^{\mathrm{loc}}`$ and $`E,y_{jk}\in S`$, we get $`P_j\in\mathfrak M^{\mathrm{loc}}`$. Since $`X^o_l`$ is an $`A_{\inf}`$-submodule, $`Y_j\in X^o_l`$. Apply [the Frobenius-unit lemma](grh_frob_e_unit_zpow_mem_with_exponents.md) with $`b=0`$, $`m=1`$, $`c=o`$, $`c'=o^{+E}`$. Its hypothesis $`o^{+E}(a,v)\le o(a,v)+[a=0]`$ holds with equality. Since $`\varphi^0(E)=E`$, as a [unit](../definitions/grh_frob_e_unit.md) of $`W(C^\flat)`$, acts on $`X`$ as multiplication by $`E`$, it gives $`P_j\in X^{o^{+E}}_l`$. So $`P_j\in\mathfrak M^{\mathrm{loc}}\cap X^{o^{+E}}_l`$.

*Second piece.* Put $`Q_j=r_L(T_j)\in\mathfrak M^{\mathrm{loc}}`$; this is defined since $`T_j\in X^o_l\subseteq\mathfrak M^{\mathrm{loc}}_{\inf}`$. By Claim 4, $`T_j`$ lies in $`\mathfrak M^{\mathrm{loc}}_{\inf}`$ and in the letter part $`X^{\zeta=[l]}`$ ([letter part](../definitions/grh_letter_part.md)), and it satisfies the exponent conditions for $`o^{+(b,u)}`$. So [the retraction lemma](grh_coord_retract_mem_with_exponents.md) gives $`Q_j\in X^{o^{+(b,u)}}_l`$, and $`Q_j\in\mathfrak M^{\mathrm{loc}}\cap X^{o^{+(b,u)}}_l`$. Next, $`T_j=1\cdot x_j+\sum_k(-\varphi^b(a_{jk}))\,x_{s_k}`$ with all $`x_j,x_{s_k}\in\mathfrak M^{\mathrm{loc}}`$. So [the retraction-sum formula](grh_coord_retract_sum.md), $`S`$-linearity of $`\lambda_0`$, $`\lambda_0(1)=1`$ and (4.1) give

```math
Q_j=x_j-\sum_k\lambda_0\bigl(\varphi^b(a_{jk})\bigr)x_{s_k}=x_j-\sum_k w_{jk}x_{s_k}-E\sum_ky_{jk}x_{s_k}.
```

Hence

```math
P_j+Q_j=x_j-\sum_{k< d}w_{jk}\,x_{s_k}.\qquad\text{(7.1)}
```

**Step 8 (conclusion).** Put $`V_E=\mathfrak M^{\mathrm{loc}}\cap X^{o^{+E}}_l`$ and $`V_b=\mathfrak M^{\mathrm{loc}}\cap X^{o^{+(b,u)}}_l`$. Each is the intersection of an $`S`$-submodule and an $`A_{\inf}`$-submodule of $`X`$, hence a $`\mathbb Z_p`$-submodule of $`\mathfrak M^{\mathrm{loc}}`$, since $`\mathbb Z_p\subseteq S\subseteq A_{\inf}`$. By Step 7, $`\sum_jc_j(P_j+Q_j)\in V_E+V_b`$, with $`c_j`$ and $`j_0`$ from Claim 3. By (7.1) and Claim 3, using that $`W(\mathbb F_{p^f})`$ acts on $`\mathfrak M^{\mathrm{loc}}`$ through $`S`$ compatibly with its $`\mathbb Z_p`$-algebra structure,

```math
\sum_{j\in J}c_j(P_j+Q_j)=\sum_{j\in J}c_jx_j-\sum_{k< d}\Bigl(\sum_{j\in J}c_jw_{jk}\Bigr)x_{s_k}=\sum_{j=0}^{fn}c_jx_j .
```

Thus $`\sum_jc_jx_j\in\bigl(\mathfrak M^{\mathrm{loc}}\cap X^{o^{+E}}_l\bigr)+\bigl(\mathfrak M^{\mathrm{loc}}\cap X^{o^{+(b,u)}}_l\bigr)`$ with $`c_{j_0}=1`$. $`\blacksquare`$

## Formalization

```lean
lemma exists_comb_of_jumpMultiplicity_le {p} [ThePrime p] [Γ : GroupOverGp p] {k :
  KummerChart Γ} {O} {L : JumpLattice O} o (hk : IsUnramified) {i u n} (hn :
  L.jumpMultiplicity i u ≤ n) b l (f : .stepBack l b = i) (ho : ∀ v ∈ L.U i, v < u → o b u < o b v)
  (x : Fin (k.f * n + 1) → kisinLoc) (X : ∀ j, ↑(x j) ∈ L.withExponents l o) : ∃ᵉ (c :
  _ → ℤ_[p]) (j), c j = 1 ∧ ∑ j, c j • x j ∈ locKisinPart (L.withExponents l fun a v ↦
  o a v + ite (0 = a) 1 0) ⊔ locKisinPart (withExponents l (raiseExponent o b u))
```
