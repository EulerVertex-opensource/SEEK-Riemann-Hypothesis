---
type: lemma
title: "Uniqueness of pre-joint harmonics up to a scalar"
status: draft
source:
  kind: note
depends_on: [grh_polarisation_eq_of_is_compact_primitive, grh_sign_mul_lowest_k_type_sub_nonneg]
uses_definitions: [grh_fock_dual_pair, grh_fock_dual_pair_swap, grh_hc_param_2, grh_is_match_2, grh_osc_rows, grh_lowest_k_type, grh_var_sign, grh_centred_param, grh_is_matched_pair, grh_hc_param_has_gap, grh_vacuum_weight]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsMatch.unique"
  module: "Lib.DiscreteSeries.Theta.JointHarmonicUnique"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/JointHarmonicUnique.lean"
  lines: "107-132"
---

## Statement

Let $`R`$, $`C`$ and $`\iota`$ be finite index sets, let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be sign functions, let $`T`$ be a [Fock dual pair](../definitions/grh_fock_dual_pair.md) for $`(\varepsilon,\varepsilon',\iota)`$, and let $`l,l'`$ be [Harish-Chandra parameters](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ and $`\varepsilon'`$ that are [matched](../definitions/grh_is_match_2.md) for $`T`$. Call a polynomial $`\Phi\in\mathbb C[X_i\mid i\in\iota]`$ pre-joint harmonic for $`(T,l,l')`$ if $`\Phi\ne0`$; $`\Phi`$ is compact primitive for $`l'`$ under the column oscillator action $`\rho_{T^{\mathrm{swap}}}`$ (the [row oscillator action](../definitions/grh_osc_rows.md) of the [swapped pair](../definitions/grh_fock_dual_pair_swap.md)); $`\Phi`$ is killed by the row Laplacians of $`T`$, that is, for rows $`a,b`$ with $`\varepsilon(a)\ne\varepsilon(b)`$ the sum of $`\partial_{ac}\partial_{bc}\Phi`$ over the columns $`c`$ for which the variable $`X_{ac}`$ has sign $`-1`$ vanishes; $`\Phi`$ is $`K`$-highest for $`l`$ under $`\rho_T`$, of weight the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda(l)`$; and $`\Phi`$ is killed by the row Laplacians of $`T^{\mathrm{swap}}`$. If $`P`$ and $`Q`$ are both pre-joint harmonic for $`(T,l,l')`$, then $`P=cQ`$ for some $`c\in\mathbb C`$.

## Proof

**Notation.** Write $`X_{rc}=X_{v_T(r,c)}`$ and $`\partial_{rc}=\partial/\partial X_{rc}`$, and $`\eta_{rc}=\sigma\varepsilon(r)\varepsilon'(c)`$ for the [sign of the variable](../definitions/grh_var_sign.md) $`X_{rc}`$. Let $`\xi_r=l(r)-2\gamma+|C|`$ and $`\xi'_c=l'(c)-2\gamma'+|R|`$ be the [centred parameters](../definitions/grh_centred_param.md) of $`T`$ and $`T^{\mathrm{swap}}`$. Rows $`r`$ and columns $`c`$ are [matched](../definitions/grh_is_matched_pair.md) when $`\xi_r=-\xi'_c`$ and $`\bigl||R|-|C|\bigr|<\eta_{rc}\xi_r`$; write $`r\sim c`$. Put $`\delta=\bigl||R|-|C|\bigr|\ge0`$. Since $`(l,l')`$ are [matched](../definitions/grh_is_match_2.md) for $`T`$, both $`l`$ and $`l'`$ [have a gap](../definitions/grh_hc_param_has_gap.md), and in particular are injective. For rows $`a,b`$ and a sign $`s`$ put $`D^s_{ab}F=\sum_{c\in C,\ \eta_{bc}=s}X_{ac}\partial_{bc}F`$, as in [the polarisation lemma](grh_polarisation_eq_of_is_compact_primitive.md).

**Claim 1 (uniqueness of partners).** For every row $`a`$ there is at most one column $`c`$ with $`a\sim c`$, and for every column $`d`$ there is at most one row $`r`$ with $`r\sim d`$.

*Proof.* If $`a\sim c`$ and $`a\sim c'`$, then $`\xi'_c=-\xi_a=\xi'_{c'}`$, so $`l'(c)=l'(c')`$, and $`c=c'`$ by injectivity of $`l'`$. Symmetrically, $`r\sim d`$ and $`r'\sim d`$ give $`\xi_r=\xi_{r'}`$, so $`l(r)=l(r')`$ and $`r=r'`$. $`\square`$

**The test point.** Define $`x\in\mathbb C^\iota`$ by $`x_{v_T(r,c)}=1`$ if $`r\sim c`$ and $`x_{v_T(r,c)}=0`$ otherwise ($`v_T`$ is a bijection, so this defines $`x`$). Let $`\tau=\tau_x`$ be the $`\mathbb C`$-algebra endomorphism of $`\mathbb C[X_i\mid i\in\iota]`$ with $`\tau(X_i)=X_i+x_i`$, so $`(\tau F)(Y)=F(Y+x)`$.

**Claim 2 (translation).** (i) $`\tau`$ is bijective, with inverse $`\tau_{-x}`$. (ii) $`\tau(\partial_iF)=\partial_i(\tau F)`$ for all $`i`$ and $`F`$. (iii) The constant coefficient of $`\tau F`$ is $`F(x)`$.

*Proof.* (i) $`\tau_{-x}\tau_x`$ and $`\tau_x\tau_{-x}`$ are algebra endomorphisms fixing every $`X_i`$, hence the identity. (ii) Both $`F\mapsto\tau(\partial_iF)`$ and $`F\mapsto\partial_i(\tau F)`$ are $`\mathbb C`$-linear maps satisfying $`D(FG)=D(F)\,\tau G+\tau F\,D(G)`$ (by the Leibniz rule and multiplicativity of $`\tau`$). Such a map is determined by its values on the generators, and both send $`X_j`$ to $`\delta_{ij}`$. (iii) Evaluating $`\tau F`$ at $`Y=0`$ gives $`F(x)`$. $`\square`$

**Claim 3 (key claim).** If $`F`$ is pre-joint harmonic for $`(T,l,l')`$, then $`F(x)\ne0`$.

*Proof.* Suppose $`F(x)=0`$ and put $`G=\tau F`$. By Claim 2(i), $`G\ne0`$, since $`F\ne0`$. Choose a monomial $`n`$ in the support of $`G`$ of minimal total degree, and write $`G_m`$ for the coefficient of a monomial $`m`$ in $`G`$. By Claim 2(iii), the constant coefficient $`G_1`$ of $`G`$ is $`F(x)=0`$, so $`n\ne1`$. Choose a variable dividing $`n`$; it is $`X_{rc}`$ for a unique pair $`(r,c)`$, and $`n=t\,X_{rc}`$ for a monomial $`t`$ of degree $`\deg n-1`$. Put $`s=\eta_{rc}`$. Thus $`G_n\ne0`$, and $`G_m=0`$ for every monomial $`m`$ with $`\deg m<\deg n`$.

*Step 3a (extraction).* Let $`S`$ be a finite set, let $`\alpha,\beta\colon S\to\iota`$, and suppose that

```math
\sum_{k\in S}X_{\alpha(k)}\,\partial_{\beta(k)}F=H,
```

where the coefficient of $`t`$ in $`\tau H`$ is $`0`$. Suppose further that there is $`j\in S`$ such that $`x_{\alpha(k)}\ne0`$ holds exactly for $`k=j`$. Then $`\beta(j)\ne v_T(r,c)`$. Indeed, apply $`\tau`$ and use Claim 2(ii): $`\tau H=\sum_{k\in S}(X_{\alpha(k)}+x_{\alpha(k)})\,\partial_{\beta(k)}G`$. Compare the coefficients of $`t`$. For any $`u,w\in\iota`$, the coefficient of $`t`$ in $`X_u\partial_w G`$ is zero if $`X_u`$ does not divide $`t`$. If $`X_u`$ divides $`t`$, the coefficient is a multiple of $`G_m`$ with $`m=tX_w/X_u`$ and $`\deg m=\deg t<\deg n`$, so it is zero in this case as well. For each $`i\in\iota`$, let $`t_i`$ be the exponent of $`X_i`$ in $`t`$. The coefficient of $`t`$ in $`\partial_w G`$ is $`(t_w+1)\,G_{tX_w}`$. Since $`x_{\alpha(k)}=0`$ for $`k\ne j`$ and $`x_{\alpha(j)}=1`$, we get $`0=(t_{\beta(j)}+1)\,G_{tX_{\beta(j)}}`$. If $`\beta(j)=v_T(r,c)`$, this reads $`0=(t_{rc}+1)\,G_n\ne0`$, a contradiction.

The hypothesis on $`H`$ holds for $`H=0`$, and for $`H=\kappa F`$ with $`\kappa\in\mathbb C`$: the coefficient of $`t`$ in $`\tau(\kappa F)=\kappa G`$ is $`\kappa G_t=0`$, because $`\deg t<\deg n`$.

*Step 3b (four facts).* The data satisfy the hypotheses of [the polarisation lemma](grh_polarisation_eq_of_is_compact_primitive.md) for $`T`$: $`l`$ is injective, $`F`$ is compact primitive for $`l`$ under $`\rho_T`$ (part of $`K`$-highest), and $`F`$ is killed by the row Laplacians of $`T^{\mathrm{swap}}`$. They also satisfy its hypotheses for $`T^{\mathrm{swap}}`$ (rows $`C`$, columns $`R`$, signs $`\varepsilon',\varepsilon`$, sign of $`X_{rc}`$ equal to $`-\eta_{rc}`$, parameter $`l'`$): $`l'`$ is injective, $`F`$ is compact primitive for $`l'`$ under $`\rho_{T^{\mathrm{swap}}}`$, and $`F`$ is killed by the row Laplacians of $`(T^{\mathrm{swap}})^{\mathrm{swap}}=T`$. Here $`(T^{\mathrm{swap}})^{\mathrm{swap}}=(\sigma,\gamma,\gamma',v_T)=T`$ by the [definition of the swap](../definitions/grh_fock_dual_pair_swap.md).

(F1) *If $`d`$ is a column with $`\varepsilon'(d)=\varepsilon'(c)`$ and $`s\,l'(d)< s\,l'(c)`$, then $`r\not\sim d`$.* The lemma for $`T^{\mathrm{swap}}`$ with row $`d`$, row $`c`$ and sign $`-s`$ (part 1; $`(-s)l'(c)<(-s)l'(d)`$) gives $`\sum_{r'\in R,\ \eta_{r'c}=s}X_{r'd}\,\partial_{r'c}F=0`$. Here the swap polarisation runs over the $`r'`$ with $`-\eta_{r'c}=-s`$. Suppose $`r\sim d`$. Then by Claim 1, $`x_{v_T(r',d)}\ne0`$ exactly for $`r'=r`$, and $`r`$ lies in the index set, since $`\eta_{rc}=s`$. Step 3a with $`H=0`$, $`\alpha(r')=v_T(r',d)`$, $`\beta(r')=v_T(r',c)`$ and $`j=r`$ gives $`v_T(r,c)\ne v_T(r,c)`$, which is absurd.

(F2) *If $`a`$ is a row with $`\varepsilon(a)=\varepsilon(r)`$ and $`s\,l(r)< s\,l(a)`$, then $`a\not\sim c`$.* Part 1 of the lemma for $`T`$ (row $`a`$, row $`r`$, sign $`s`$) gives $`D^s_{ar}F=\sum_{c'\in C,\ \eta_{rc'}=s}X_{ac'}\partial_{rc'}F=0`$. If $`a\sim c`$, then by Claim 1, $`x_{v_T(a,c')}\ne0`$ exactly for $`c'=c`$, and $`c`$ is in the index set. Step 3a with $`H=0`$ and $`j=c`$ gives $`v_T(r,c)\ne v_T(r,c)`$, which is absurd.

(F3) *If $`|C|-|R|< s\,\xi_r`$, then $`r\not\sim c`$.* By [the sign lemma](grh_sign_mul_lowest_k_type_sub_nonneg.md), $`k=s(\Lambda_r-\nu^0_T(\varepsilon(r)))\ge0`$, where $`\Lambda=\Lambda(l)`$ is the lowest $`K`$-type and $`\nu^0_T`$ the [vacuum weight](../definitions/grh_vacuum_weight.md). Since $`F`$ is $`K`$-highest of weight $`\Lambda`$, $`\rho_T(E_{rr})F=\Lambda_rF`$. Part 2 of the lemma for $`T`$ (row $`r`$, sign $`s`$) gives $`D^s_{rr}F=\sum_{c'\in C,\ \eta_{rc'}=s}X_{rc'}\partial_{rc'}F=kF`$. If $`r\sim c`$, then by Claim 1, $`x_{v_T(r,c')}\ne0`$ exactly for $`c'=c`$. Step 3a with $`H=kF`$ and $`j=c`$ is absurd.

(F4) *$`s\,\xi_r\ge|R|-|C|`$.* Otherwise $`|C|-|R|<(-s)\xi_r`$, and the sign lemma with sign $`-s`$ gives $`(-s)(\Lambda_r-\nu^0_T(\varepsilon(r)))\ge0`$. Part 2 of the lemma for $`T`$ (row $`r`$, sign $`-s`$) gives $`\partial_{rc'}F=0`$ for every column $`c'`$ with $`\eta_{rc'}=s`$, in particular $`\partial_{rc}F=0`$. By Claim 2(ii), $`\partial_{rc}G=\tau(\partial_{rc}F)=0`$. But the coefficient of $`t`$ in $`\partial_{rc}G`$ is $`(t_{rc}+1)G_n\ne0`$, a contradiction.

*Step 3c (case analysis).* Because $`(l,l')`$ are matched, either $`r\sim c_0`$ for some column $`c_0`$, or $`|\xi_r|<|R|-|C|`$.

- If $`|\xi_r|<|R|-|C|`$, then $`s\xi_r\le|\xi_r|<|R|-|C|`$, contradicting (F4).
- Suppose $`r\sim c_0`$ with $`c_0=c`$. Then $`s\xi_r=\eta_{rc}\xi_r>\delta\ge|C|-|R|`$, so (F3) gives $`r\not\sim c`$, a contradiction.
- Suppose $`r\sim c_0`$ with $`c_0\ne c`$, and put $`s_0=\eta_{rc_0}`$, so $`s_0\xi_r>\delta`$ and $`\xi'_{c_0}=-\xi_r`$. If $`s=-s_0`$, then $`s\xi_r<-\delta\le|R|-|C|`$, contradicting (F4). Hence $`s=s_0`$, that is $`\varepsilon'(c)=\varepsilon'(c_0)`$, and $`s\xi_r>\delta`$. If $`s\,l'(c_0)< s\,l'(c)`$, (F1) with $`d=c_0`$ gives $`r\not\sim c_0`$, a contradiction. So $`s\,l'(c_0)\ge s\,l'(c)`$, and since $`l'`$ is injective and $`c\ne c_0`$, $`s\,l'(c)< s\,l'(c_0)`$. Hence $`s\xi'_c< s\xi'_{c_0}=-s\xi_r<-\delta`$. Because $`(l,l')`$ are matched, either $`|\xi'_c|<|C|-|R|`$ or $`a\sim c`$ for some row $`a`$.
  - If $`|\xi'_c|<|C|-|R|`$, then $`s\xi'_c>|R|-|C|\ge-\delta`$, contradicting $`s\xi'_c<-\delta`$.
  - If $`a\sim c`$, then $`\xi_a=-\xi'_c`$ and $`\eta_{ac}\xi_a>\delta\ge0`$. Also $`s\xi_a=-s\xi'_c>-s\xi'_{c_0}=s\xi_r>\delta\ge0`$. If $`\varepsilon(a)\ne\varepsilon(r)`$, then $`\eta_{ac}=-\eta_{rc}=-s`$, and $`\eta_{ac}\xi_a=-s\xi_a<0`$, a contradiction. So $`\varepsilon(a)=\varepsilon(r)`$. Moreover $`s\xi_a>s\xi_r`$ means $`s\,l(a)>s\,l(r)`$, since $`\xi_a-\xi_r=l(a)-l(r)`$. Now (F2) gives $`a\not\sim c`$, a contradiction.

Every case is contradictory, so $`F(x)\ne0`$. $`\square`$

**Conclusion.** By Claim 3, $`Q(x)\ne0`$. Put $`c=P(x)/Q(x)`$ and suppose $`P\ne cQ`$. Every defining condition of pre-joint harmonicity other than $`\Phi\ne0`$ is linear in $`\Phi`$: compact primitivity and the Laplacian conditions say that certain linear operators kill $`\Phi`$, and $`K`$-highest of weight $`\Lambda(l)`$ says in addition that $`\rho_T(E_{aa})\Phi=\Lambda_a\Phi`$ for every row $`a`$. All of these hold for $`P`$ and $`Q`$, hence for $`P-cQ`$. Since $`P-cQ\ne0`$, it is pre-joint harmonic, and Claim 3 gives $`(P-cQ)(x)\ne0`$. But $`(P-cQ)(x)=P(x)-\frac{P(x)}{Q(x)}Q(x)=0`$, a contradiction. Hence $`P=cQ`$. $`\blacksquare`$

## Formalization

```lean
lemma IsMatch.unique {P Q} (hP : T.IsPreJointHarmonic l l' P) (hQ : T.IsPreJointHarmonic l l' Q) :
    ∃ c : ℂ, P = c • Q :=
```
