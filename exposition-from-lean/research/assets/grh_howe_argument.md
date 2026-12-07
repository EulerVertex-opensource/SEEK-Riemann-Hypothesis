---
type: lemma
title: "Howe's argument: a column-stable space of polynomials containing the joint harmonic and the row relations is everything"
status: draft
source:
  kind: note
depends_on: [grh_gap_unique, grh_polarisation_eq_of_is_compact_primitive, grh_sign_mul_lowest_k_type_sub_nonneg, grh_exists_eigenvector_of_commute]
uses_definitions: [grh_fock_dual_pair, grh_fock_dual_pair_swap, grh_is_joint_harmonic, grh_osc_rows, grh_lowest_k_type, grh_root_cone, grh_hc_param_2, grh_gl_op, grh_raise_op, grh_lower_op, grh_var_sign, grh_is_joint_highest, grh_is_match_2, grh_hc_param_has_gap, grh_centred_param]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsJointHarmonic.howe_argument"
  module: "Lib.DiscreteSeries.Theta.HoweArgument"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/HoweArgument.lean"
  lines: "13-35"
---

## Statement

Let $`R`$, $`C`$, $`\iota`$ be finite index sets, let $`\varepsilon\colon R\to\{\pm1\}`$ and $`\varepsilon'\colon C\to\{\pm1\}`$ be sign functions, let $`T`$ be a [Fock dual pair](../definitions/grh_fock_dual_pair.md) for $`(\varepsilon,\varepsilon',\iota)`$, and let $`l\colon R\to\mathbb Z`$ and $`l'\colon C\to\mathbb Z`$ be [Harish-Chandra parameters](../definitions/grh_hc_param_2.md). Let $`\Phi\in\mathbb C[X_i]_{i\in\iota}`$ be [jointly harmonic](../definitions/grh_is_joint_harmonic.md) for $`(T,l,l')`$. Write $`\rho_T`$ for the [row oscillator action](../definitions/grh_osc_rows.md) of $`T`$ on $`\mathbb C[X_i]_{i\in\iota}`$, $`\rho_{T^{\mathrm{swap}}}`$ for that of the [swapped pair](../definitions/grh_fock_dual_pair_swap.md), $`E^R_{ab}=\rho_T(E_{ab})`$ for $`a,b\in R`$, $`\Lambda`$ for the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$ for the signs $`\varepsilon`$, and $`C_l`$ for the [root cone](../definitions/grh_root_cone.md) of $`l`$. Let $`\mathcal G\subseteq\mathbb C[X_i]_{i\in\iota}`$ be a complex linear subspace with the following five properties.

1. $`\rho_{T^{\mathrm{swap}}}(X)\,\mathcal G\subseteq\mathcal G`$ for every complex $`C\times C`$ matrix $`X`$.
2. $`\Phi\in\mathcal G`$.
3. For every $`\nu\colon R\to\mathbb Z`$ and every polynomial $`P`$ such that $`E^R_{aa}P=\nu_aP`$ for all $`a\in R`$ and $`E^R_{ab}P=0`$ whenever $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$: if $`\nu-\Lambda\notin C_l`$, then $`\rho_T(X)P\in\mathcal G`$ for every complex $`R\times R`$ matrix $`X`$.
4. For all $`a,b\in R`$ with $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$, and every polynomial $`P`$, one has $`E^R_{ba}P\in\mathcal G`$.
5. For every $`a\in R`$ and every polynomial $`P`$, one has $`E^R_{aa}P-\Lambda_aP\in\mathcal G`$, with $`\Lambda_a`$ acting as a complex scalar.

Then $`\mathcal G=\mathbb C[X_i]_{i\in\iota}`$.

## Proof

**Notation.** Write $`\mathcal P=\mathbb C[X_i]_{i\in\iota}`$. For a multi-index $`m\colon\iota\to\mathbb N`$ write $`X^m=\prod_iX_i^{m_i}`$, $`|m|=\sum_im_i`$ and $`m!=\prod_im_i!`$, and $`F_m`$ for the coefficient of $`X^m`$ in $`F\in\mathcal P`$. For $`j\in\mathbb Z`$ let $`P_j\subseteq\mathcal P`$ be the span of the monomials $`X^m`$ with $`|m|\le j`$. Then $`P_j=0`$ for $`j<0`$, and each $`P_j`$ is finite-dimensional because $`\iota`$ is finite.

Let $`S=(\sigma_S,\gamma_S,\gamma'_S,v_S)`$ be a [Fock dual pair](../definitions/grh_fock_dual_pair.md) with rows $`R_S`$ of signs $`\varepsilon^S`$ and columns $`C_S`$ of signs $`\varepsilon'^S`$. Write:
- $`X^S_{rc}=X_{v_S(r,c)}`$ and $`\partial^S_{rc}=\partial/\partial X^S_{rc}`$;
- $`\eta^S_{rc}=\sigma_S\varepsilon^S(r)\varepsilon'^S(c)`$ for the [sign of the variable](../definitions/grh_var_sign.md) $`X^S_{rc}`$;
- $`A^S_{rc},B^S_{rc}`$ for the [raising](../definitions/grh_raise_op.md) and [lowering](../definitions/grh_lower_op.md) operators of the variable $`v_S(r,c)`$ for this sign, that is $`(A,B)=(X,\partial)`$ if $`\eta^S_{rc}=1`$ and $`(A,B)=(-\partial,X)`$ if $`\eta^S_{rc}=-1`$, both acting by multiplication or differentiation in the variable $`X^S_{rc}`$;
- $`E^S_{ab}=\rho_S(E_{ab})=s_{ab}\sum_{c\in C_S}A^S_{ac}B^S_{bc}+\gamma_S\delta_{ab}`$ for the [row oscillator action](../definitions/grh_osc_rows.md), with $`s_{ab}=1`$ if $`\varepsilon^S(a)=\varepsilon^S(b)`$ and $`s_{ab}=\sigma_S`$ otherwise; the products are the [composites](../definitions/grh_gl_op.md) $`A\circ B`$.

For rows $`a,b`$ of $`S`$ with $`\varepsilon^S(a)\ne\varepsilon^S(b)`$ define the Laplacian

```math
\Delta^S_{ab}=\sum_{c\in C_S,\ \eta^S_{ac}=-1}A^S_{ac}B^S_{bc}.
```

For a parameter $`p\colon R_S\to\mathbb Z`$, a polynomial $`F`$ is *compact primitive for $`p`$&#8203;* if $`E^S_{ab}F=0`$ whenever $`\varepsilon^S(a)=\varepsilon^S(b)`$ and $`p_b< p_a`$. It is *$`K`$-highest of weight $`\nu`$&#8203;* if moreover $`E^S_{aa}F=\nu_aF`$ for all rows $`a`$. This is the condition in hypothesis 3 and in the definition of a [joint highest weight vector](../definitions/grh_is_joint_highest.md).

We use two pairs. For $`S=T`$ (rows $`R`$, columns $`C`$) write $`X_{rc}`$, $`\partial_{rc}`$, $`\eta_{rc}=\sigma\varepsilon(r)\varepsilon'(c)`$, $`E^R_{ab}`$ and $`\Delta_{ab}`$. For $`S=T^{\mathrm{swap}}=(-\sigma,\gamma',\gamma,(c,r)\mapsto v_T(r,c))`$ (the [swapped pair](../definitions/grh_fock_dual_pair_swap.md): rows $`C`$, columns $`R`$), we have $`X^{\mathrm{swap}}_{cr}=X_{rc}`$ and $`\eta^{\mathrm{swap}}_{cr}=-\sigma\varepsilon'(c)\varepsilon(r)=-\eta_{rc}`$; write $`E^C_{ab}=\rho_{T^{\mathrm{swap}}}(E_{ab})`$ and $`\Delta^C_{cd}`$. Finally let $`\xi_r=l(r)-2\gamma+|C|`$ be the [centred parameter](../definitions/grh_centred_param.md). Since $`\Phi`$ is jointly harmonic, $`(l,l')`$ are [matched](../definitions/grh_is_match_2.md) for $`T`$. In particular $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h=500(|R|+|C|)^3`$: it is injective, and $`|l(a)-l(b)|\ge2h`$ whenever $`\varepsilon(a)\ne\varepsilon(b)`$.

**Claim 1 (Fischer inner product).** The form $`\langle F,H\rangle=\sum_m m!\,\overline{F_m}\,H_m`$ on $`\mathcal P`$ is conjugate-linear in $`F`$, linear in $`H`$, Hermitian ($`\langle F,H\rangle=\overline{\langle H,F\rangle}`$) and positive definite. For every $`i\in\iota`$ and $`F,H\in\mathcal P`$,

```math
\langle X_iF,H\rangle=\langle F,\partial_iH\rangle,\qquad\langle\partial_iF,H\rangle=\langle F,X_iH\rangle .
```

*Proof.* The sum is finite. Sesquilinearity and the Hermitian property are clear, and $`\langle F,F\rangle=\sum_mm!|F_m|^2>0`$ for $`F\ne0`$. Write $`e_i`$ for the $`i`$-th unit multi-index. The coefficient of $`X^m`$ in $`X_iF`$ is $`F_{m-e_i}`$ if $`m_i\ge1`$ and $`0`$ otherwise, and the coefficient of $`X^n`$ in $`\partial_iH`$ is $`(n_i+1)H_{n+e_i}`$. Hence

```math
\langle X_iF,H\rangle=\sum_n(n+e_i)!\,\overline{F_n}\,H_{n+e_i}=\sum_nn!\,\overline{F_n}\,(n_i+1)H_{n+e_i}=\langle F,\partial_iH\rangle .
```

The second identity follows by conjugating the first with $`F`$ and $`H`$ exchanged. $`\square`$

Consequently, for $`i,k\in\iota`$: $`\langle X_i\partial_kF,H\rangle=\langle\partial_kF,\partial_iH\rangle=\langle F,X_k\partial_iH\rangle`$ and $`\langle X_iX_kF,H\rangle=\langle F,\partial_i\partial_kH\rangle`$.

**Claim 2 (explicit formulas).** Let $`S`$ be a Fock dual pair and $`a,b`$ rows of $`S`$; drop the superscript $`S`$.

(i) If $`\varepsilon(a)=\varepsilon(b)`$, then $`\eta_{ac}=\eta_{bc}`$ for every column $`c`$, and

```math
E_{ab}=\sum_{c:\ \eta_{ac}=1}X_{ac}\partial_{bc}-\sum_{c:\ \eta_{ac}=-1}X_{bc}\partial_{ac}+\delta_{ab}\bigl(\gamma_S-\#\{c:\eta_{ac}=-1\}\bigr).
```

(ii) If $`\varepsilon(a)\ne\varepsilon(b)`$, then $`\eta_{bc}=-\eta_{ac}`$ for every $`c`$, $`\Delta_{ab}=-\sum_{c:\ \eta_{ac}=-1}\partial_{ac}\partial_{bc}`$, and $`E_{ba}=\sigma_S\bigl(M_{ba}+\Delta_{ba}\bigr)`$ with $`M_{ba}=\sum_{c:\ \eta_{ac}=-1}X_{ac}X_{bc}`$.

(iii) In case (i), $`E_{ab}P_j\subseteq P_j`$ for all $`j`$. In case (ii), $`\Delta_{ab}P_j\subseteq P_{j-2}`$, $`\Delta_{ba}P_j\subseteq P_{j-2}`$ and $`M_{ba}P_j\subseteq P_{j+2}`$.

(iv) In case (i), $`\langle E_{ab}F,H\rangle=\langle F,E_{ba}H\rangle`$ for all $`F,H`$.

(v) In case (ii), $`\langle M_{ba}F,H\rangle=-\langle F,\Delta_{ab}H\rangle`$ for all $`F,H`$.

*Proof.* (i) We have $`\eta_{ac}=\sigma\varepsilon(a)\varepsilon'(c)=\eta_{bc}`$, and $`s_{ab}=1`$. If $`\eta_{ac}=1`$, then $`A_{ac}B_{bc}=X_{ac}\partial_{bc}`$. If $`\eta_{ac}=-1`$, then $`A_{ac}B_{bc}F=-\partial_{ac}(X_{bc}F)=-X_{bc}\partial_{ac}F-\delta_{ab}F`$, since $`v_S`$ is a bijection and so $`X_{ac}=X_{bc}`$ exactly when $`a=b`$. Summing over $`c`$ and adding $`\gamma_S\delta_{ab}`$ gives the formula. (ii) Now $`\eta_{bc}=-\eta_{ac}`$. For $`c`$ with $`\eta_{ac}=-1`$ we have $`A_{ac}B_{bc}=-\partial_{ac}\partial_{bc}`$, which gives $`\Delta_{ab}`$. For $`E_{ba}=\sigma_S\sum_cA_{bc}B_{ac}`$ (here $`a\ne b`$): if $`\eta_{ac}=-1`$ then $`\eta_{bc}=1`$ and $`A_{bc}B_{ac}=X_{bc}X_{ac}`$. If $`\eta_{ac}=1`$ then $`\eta_{bc}=-1`$ and $`A_{bc}B_{ac}=-\partial_{bc}\partial_{ac}`$; summed over these $`c`$ (which are the $`c`$ with $`\eta_{bc}=-1`$), this is $`\Delta_{ba}`$. (iii) An operator $`X_i\partial_k`$ does not raise the degree, $`\partial_i\partial_k`$ lowers it by $`2`$, and $`X_iX_k`$ raises it by $`2`$. (iv) By the consequence of Claim 1 (all coefficients are real), the adjoint of $`X_{ac}\partial_{bc}`$ is $`X_{bc}\partial_{ac}`$, and that of $`X_{bc}\partial_{ac}`$ is $`X_{ac}\partial_{bc}`$. So $`\langle E_{ab}F,H\rangle=\langle F,E'H\rangle`$ with $`E'=\sum_{\eta_{ac}=1}X_{bc}\partial_{ac}-\sum_{\eta_{ac}=-1}X_{ac}\partial_{bc}+\delta_{ab}(\gamma_S-\#\{c:\eta_{ac}=-1\})`$. Since $`\eta_{bc}=\eta_{ac}`$, formula (i) for the pair $`(b,a)`$ shows $`E'=E_{ba}`$. (v) $`\langle X_{ac}X_{bc}F,H\rangle=\langle F,\partial_{ac}\partial_{bc}H\rangle`$; sum over $`c`$ with $`\eta_{ac}=-1`$. $`\square`$

**Claim 3 (commutator with a Laplacian).** Let $`S`$ be a Fock dual pair, $`x,z`$ rows with $`\varepsilon(x)=\varepsilon(z)`$, and $`a,b`$ rows with $`\varepsilon(a)\ne\varepsilon(b)`$. Then

```math
E_{xz}\Delta_{ab}-\Delta_{ab}E_{xz}=\delta_{za}\,\Delta_{xb}-\delta_{xb}\,\Delta_{az}.
```

When $`z=a`$ we have $`\varepsilon(x)=\varepsilon(a)\ne\varepsilon(b)`$, and when $`x=b`$ we have $`\varepsilon(z)=\varepsilon(b)\ne\varepsilon(a)`$, so the right side is defined.

*Proof.* For a variable $`i`$ with sign $`\eta_i`$, let $`A_i,B_i`$ be its raising and lowering operators. Then $`A_iA_k=A_kA_i`$, $`B_iB_k=B_kB_i`$ and $`B_iA_k-A_kB_i=\delta_{ik}`$. For $`i\ne k`$ the operators act in different variables and commute. For $`i=k`$: if $`\eta_i=1`$, $`\partial_iX_i-X_i\partial_i=1`$; if $`\eta_i=-1`$, $`X_i(-\partial_i)-(-\partial_i)X_i=1`$. For operators with $`[X',Z']=[Y',W']=0`$ one has $`[X'Y',Z'W']=X'[Y',Z']W'+Z'[X',W']Y'`$. Hence

```math
[A_pB_q,A_rB_t]=\delta_{qr}A_pB_t-\delta_{pt}A_rB_q .
```

Here $`s_{xz}=1`$, so $`E_{xz}=\sum_cA_{v(x,c)}B_{v(z,c)}+\gamma_S\delta_{xz}`$, and the scalar term commutes. With $`D=\{d:\eta_{ad}=-1\}`$ we get

```math
[E_{xz},\Delta_{ab}]=\sum_{c}\sum_{d\in D}\bigl(\delta_{v(z,c),v(a,d)}A_{v(x,c)}B_{v(b,d)}-\delta_{v(x,c),v(b,d)}A_{v(a,d)}B_{v(z,c)}\bigr)=\delta_{za}\sum_{d\in D}A_{xd}B_{bd}-\delta_{xb}\sum_{d\in D}A_{ad}B_{zd}.
```

If $`z=a`$, then $`\eta_{xd}=\eta_{ad}`$ because $`\varepsilon(x)=\varepsilon(a)`$, so the first sum is $`\Delta_{xb}`$. The second sum is $`\Delta_{az}`$ by definition. $`\square`$

**Claim 4 (highest vectors).** Let $`S`$ be a Fock dual pair, $`p\colon R_S\to\mathbb Z`$, and $`V\subseteq\mathcal P`$ a nonzero finite-dimensional subspace with $`E^S_{ab}V\subseteq V`$ whenever $`\varepsilon^S(a)=\varepsilon^S(b)`$. Then some $`v\in V\setminus\{0\}`$ is compact primitive for $`p`$.

*Proof.* Since $`\rho_S`$ is a Lie algebra map, $`[E^S_{cc},E^S_{dd}]=\rho_S([E_{cc},E_{dd}])=0`$, and $`[E^S_{cc},E^S_{ab}]=\rho_S(\delta_{ca}E_{cb}-\delta_{bc}E_{ac})=(\delta_{ca}-\delta_{cb})E^S_{ab}`$. Let $`\mathcal M`$ be the set of $`\mu\colon R_S\to\mathbb C`$ for which some $`v\in V\setminus\{0\}`$ has $`E^S_{cc}v=\mu_cv`$ for all $`c`$. Apply the [common eigenvector lemma](grh_exists_eigenvector_of_commute.md) with $`k=\mathbb C`$, the operators $`E^S_{cc}`$ ($`c\in R_S`$), the invariant subspace $`V`$ on which they commute, and the proper subspace $`U=0`$. It shows $`\mathcal M\ne\emptyset`$. Each $`\mu_c`$ is an eigenvalue of $`E^S_{cc}|_V`$, so $`\mathcal M`$ is finite. Choose $`\mu\in\mathcal M`$ maximizing $`\mathrm{Re}\sum_cp_c\mu_c`$, and a corresponding $`v\ne0`$. Let $`\varepsilon^S(a)=\varepsilon^S(b)`$ with $`p_b< p_a`$, so $`a\ne b`$, and put $`u=E^S_{ab}v\in V`$. Then $`E^S_{cc}u=E^S_{ab}E^S_{cc}v+(\delta_{ca}-\delta_{cb})E^S_{ab}v=(\mu+e_a-e_b)_cu`$. If $`u\ne0`$, then $`\mu+e_a-e_b\in\mathcal M`$ and $`\mathrm{Re}\sum_cp_c(\mu+e_a-e_b)_c=\mathrm{Re}\sum_cp_c\mu_c+p_a-p_b`$ exceeds the maximum, which is impossible. So $`u=0`$. $`\square`$

**The complement in degree $`j`$.** For a subspace $`N\subseteq\mathcal P`$ and $`j\in\mathbb Z`$ put $`W_j(N)=\{u\in P_j:\langle z,u\rangle=0\text{ for all }z\in P_j\cap N\}`$. If $`u\in W_j(N)\cap N`$, then $`\langle u,u\rangle=0`$, so $`u=0`$. Also $`W_j(\mathcal P)=0`$.

**Claim 5.** If $`W_j(\mathcal G)=0`$, then $`P_j\subseteq\mathcal G`$.

*Proof.* Let $`g_1,\dots,g_r`$ be a basis of $`U=P_j\cap\mathcal G`$. Then $`W_j(\mathcal G)`$ is the kernel of the linear map $`P_j\to\mathbb C^r`$, $`u\mapsto(\langle g_k,u\rangle)_k`$. So $`0=\dim W_j(\mathcal G)\ge\dim P_j-r`$, that is $`\dim U\ge\dim P_j`$. Hence $`U=P_j`$. $`\square`$

**Claim 6.** Let $`S\in\{T,T^{\mathrm{swap}}\}`$, let $`a,b`$ be rows of $`S`$ with $`\varepsilon^S(a)=\varepsilon^S(b)`$, and let $`N`$ be a subspace with $`E^S_{ba}(N)\subseteq\mathcal G`$. Then $`E^S_{ab}(W_j(\mathcal G))\subseteq W_j(N)`$.

*Proof.* Let $`y\in W_j(\mathcal G)`$. By Claim 2(iii), $`E_{ab}y\in P_j`$. For $`z\in P_j\cap N`$, the polynomial $`E_{ba}z`$ lies in $`P_j`$ (Claim 2(iii)) and in $`\mathcal G`$, so by Claim 2(iv), $`\langle z,E_{ab}y\rangle=\langle E_{ba}z,y\rangle=0`$. $`\square`$

**Claim 7 (Fischer step).** Assume $`P_k\subseteq\mathcal G`$ for all $`k< j`$. Let $`S\in\{T,T^{\mathrm{swap}}\}`$, let $`a,b`$ be rows of $`S`$ with $`\varepsilon^S(a)\ne\varepsilon^S(b)`$, let $`y\in W_j(\mathcal G)`$ and $`Q=\Delta^S_{ab}y`$, and suppose that $`Q\in\mathcal G`$ implies $`E^S_{ba}Q\in\mathcal G`$. Then $`Q=0`$.

*Proof.* By Claim 2(iii), $`Q\in P_{j-2}\subseteq\mathcal G`$, so $`E_{ba}Q\in\mathcal G`$. By Claim 2(ii), $`M_{ba}Q=\sigma_SE_{ba}Q-\Delta_{ba}Q`$, using $`\sigma_S^2=1`$. Here $`\Delta_{ba}Q\in P_{j-4}\subseteq\mathcal G`$, so $`M_{ba}Q\in\mathcal G`$, and $`M_{ba}Q\in P_j`$. Hence $`\langle M_{ba}Q,y\rangle=0`$, and by Claim 2(v), $`\langle Q,Q\rangle=\langle Q,\Delta_{ab}y\rangle=-\langle M_{ba}Q,y\rangle=0`$. So $`Q=0`$. $`\square`$

**Main induction.** We show $`P_j\subseteq\mathcal G`$ for every $`j\in\mathbb Z`$ by strong induction. For $`j<0`$, $`P_j=0`$. Let $`j\ge0`$ and assume $`P_k\subseteq\mathcal G`$ for all $`k< j`$. Suppose $`P_j\not\subseteq\mathcal G`$. By Claim 5, $`W:=W_j(\mathcal G)\ne0`$, and $`W\subseteq P_j`$ is finite-dimensional.

*(a) A column-highest vector.* By hypothesis 1, $`E^C_{ba}(\mathcal G)\subseteq\mathcal G`$ for all columns $`a,b`$. Claim 6 with $`S=T^{\mathrm{swap}}`$ and $`N=\mathcal G`$ shows $`E^C_{ab}W\subseteq W`$ whenever $`\varepsilon'(a)=\varepsilon'(b)`$. Claim 4 with $`S=T^{\mathrm{swap}}`$, $`p=l'`$ and $`V=W`$ gives $`y\in W`$ with $`y\ne0`$ that is compact primitive for $`l'`$ under $`\rho_{T^{\mathrm{swap}}}`$.

*(b) $`E^R_{aa}y=\Lambda_ay`$ for every $`a\in R`$.* For $`P\in\mathcal G`$, hypothesis 5 gives $`E^R_{aa}P=(E^R_{aa}P-\Lambda_aP)+\Lambda_aP\in\mathcal G`$. Claim 6 with $`S=T`$, $`b=a`$ and $`N=\mathcal G`$ gives $`E^R_{aa}y\in W`$. So $`u=E^R_{aa}y-\Lambda_ay\in W`$. By hypothesis 5, $`u\in\mathcal G`$. Hence $`u\in W\cap\mathcal G=0`$.

*(c) $`y`$ is compact primitive for $`l`$ under $`\rho_T`$.* Let $`\varepsilon(a)=\varepsilon(b)`$ and $`l_b< l_a`$. By hypothesis 4, $`E^R_{ba}(\mathcal P)\subseteq\mathcal G`$. Claim 6 with $`N=\mathcal P`$ gives $`E^R_{ab}y\in W_j(\mathcal P)=0`$.

With (b), $`y`$ is $`K`$-highest of weight $`\Lambda`$ for $`l`$ under $`\rho_T`$.

*(d) The column Laplacians kill $`y`$.* Let $`c,d\in C`$ with $`\varepsilon'(c)\ne\varepsilon'(d)`$. By hypothesis 1, $`Q\in\mathcal G`$ implies $`E^C_{dc}Q\in\mathcal G`$. Claim 7 with $`S=T^{\mathrm{swap}}`$ gives $`\Delta^C_{cd}y=0`$. By Claim 2(ii) and $`\eta^{\mathrm{swap}}_{cr}=-\eta_{rc}`$, $`\Delta^C_{cd}=-\sum_{r\in R,\ \eta_{rc}=1}\partial_{rc}\partial_{rd}`$. So $`\sum_{r:\ \eta_{rc}=1}\partial_{rc}\partial_{rd}y=0`$.

*(e) Vanishing derivatives.* Let $`a\in R`$ and $`s\in\{1,-1\}`$ with $`|C|-|R|< s\,\xi_a`$. Then $`\partial_{ac}y=0`$ for every column $`c`$ with $`\eta_{ac}=-s`$. Indeed, $`l`$ is injective. By (c) and (d), $`y`$ satisfies hypotheses (a) and (b) of [the polarisation lemma](grh_polarisation_eq_of_is_compact_primitive.md). By (b) above, $`\rho_T(E_{aa})y=\Lambda_ay`$. By [the sign lemma](grh_sign_mul_lowest_k_type_sub_nonneg.md), applied to the matched parameters $`(l,l')`$, $`k=s(\Lambda_a-\nu^0_T(\varepsilon(a)))\ge0`$, where $`\nu^0_T`$ is the [vacuum weight](../definitions/grh_vacuum_weight.md). Part 2 of the polarisation lemma gives the claim.

*(f) The row Laplacians kill $`y`$.* Put $`Q_{ab}=\Delta_{ab}y`$ for rows $`a,b`$ with $`\varepsilon(a)\ne\varepsilon(b)`$. Suppose some $`Q_{ab}\ne0`$, and among the finitely many such pairs choose one with $`Q_{ab}\ne0`$ and $`l_b-l_a`$ minimal.

First, $`Q_{ab}`$ is $`K`$-highest of weight $`\nu=\Lambda+e_a-e_b`$. For $`x\in R`$, Claim 3 with $`z=x`$ and (b) give $`E^R_{xx}Q_{ab}=\Delta_{ab}E^R_{xx}y+\delta_{xa}Q_{xb}-\delta_{xb}Q_{ax}=(\Lambda_x+\delta_{xa}-\delta_{xb})Q_{ab}`$. Now let $`\varepsilon(x)=\varepsilon(z)`$ and $`l_z< l_x`$. Claim 3 and (c) give $`E^R_{xz}Q_{ab}=\delta_{za}Q_{xb}-\delta_{xb}Q_{az}`$. If $`z=a`$, then $`\varepsilon(x)=\varepsilon(a)\ne\varepsilon(b)`$ and $`l_b-l_x< l_b-l_a`$, so $`Q_{xb}=0`$ by minimality. If $`x=b`$, then $`\varepsilon(z)=\varepsilon(b)\ne\varepsilon(a)`$ and $`l_z-l_a< l_b-l_a`$, so $`Q_{az}=0`$ by minimality. Hence $`E^R_{xz}Q_{ab}=0`$.

*Case $`\nu-\Lambda=e_a-e_b\notin C_l`$.* Hypothesis 3, with this $`\nu`$, $`P=Q_{ab}`$ and $`X=E_{ba}`$, gives $`E^R_{ba}Q_{ab}\in\mathcal G`$. Claim 7 with $`S=T`$ gives $`Q_{ab}=0`$, a contradiction.

*Case $`e_a-e_b\in C_l`$.* Test the [root cone](../definitions/grh_root_cone.md) condition with $`o=-l`$. It is admissible, since $`l_j< l_i`$ implies $`-l_i<-l_j`$. Since $`a\ne b`$, we get $`-l_a+l_b\le0`$, and so $`l_b< l_a`$ by injectivity. Suppose both $`\xi_a\le|C|-|R|`$ and $`-\xi_b\le|C|-|R|`$. Then $`0< l_a-l_b=\xi_a-\xi_b\le2(|C|-|R|)\le2(|R|+|C|)`$. But $`\varepsilon(a)\ne\varepsilon(b)`$ gives $`l_a-l_b\ge1000(|R|+|C|)^3>2(|R|+|C|)`$, since $`|R|+|C|\ge2`$. This is a contradiction. So one of the following holds.
- $`|C|-|R|<\xi_a`$. By (e) with $`s=1`$, $`\partial_{ac}y=0`$ whenever $`\eta_{ac}=-1`$. So every term of $`Q_{ab}=-\sum_{\eta_{ac}=-1}\partial_{bc}\partial_{ac}y`$ vanishes.
- $`|C|-|R|<-\xi_b`$. By (e) with row $`b`$ and $`s=-1`$, $`\partial_{bc}y=0`$ whenever $`\eta_{bc}=1`$. For $`c`$ with $`\eta_{ac}=-1`$ we have $`\eta_{bc}=1`$, so every term of $`Q_{ab}=-\sum_{\eta_{ac}=-1}\partial_{ac}\partial_{bc}y`$ vanishes.

Either way $`Q_{ab}=0`$, a contradiction. Hence $`\Delta_{ab}y=0`$ for all $`a,b`$ with $`\varepsilon(a)\ne\varepsilon(b)`$, that is $`\sum_{c:\ \eta_{ac}=-1}\partial_{ac}\partial_{bc}y=0`$.

*(g) Conclusion of the step.* By (a), (b), (c), (d) and (f), $`y`$ is pre-joint harmonic for $`(T,l,l')`$ in the sense of [the uniqueness lemma](grh_gap_unique.md). That is, $`y\ne0`$, $`y`$ is compact primitive for $`l'`$ under $`\rho_{T^{\mathrm{swap}}}`$, $`y`$ is killed by the row Laplacians of $`T`$ and of $`T^{\mathrm{swap}}`$, and $`y`$ is $`K`$-highest of weight $`\Lambda`$ for $`l`$ under $`\rho_T`$. So is $`\Phi`$, by the five conditions of [joint harmonicity](../definitions/grh_is_joint_harmonic.md). Indeed, $`\Phi\ne0`$. Condition 2 contains compact primitivity for $`l'`$. Condition 4 is $`K`$-highest of weight $`\Lambda`$. Condition 3 gives $`\partial_{ac}\partial_{bc}\Phi=0`$ for every $`c`$ when $`\varepsilon(a)\ne\varepsilon(b)`$, so the row Laplacians of $`T`$ kill $`\Phi`$. Condition 5 gives $`\partial_{rc}\partial_{rd}\Phi=0`$ for every $`r`$ when $`\varepsilon'(c)\ne\varepsilon'(d)`$, so the row Laplacians of $`T^{\mathrm{swap}}`$ kill $`\Phi`$. Since $`(l,l')`$ are matched for $`T`$, the uniqueness lemma gives $`y=\kappa\Phi`$ for some $`\kappa\in\mathbb C`$. By hypothesis 2, $`y\in\mathcal G`$. Then $`y\in W\cap\mathcal G=0`$, contradicting $`y\ne0`$. Hence $`P_j\subseteq\mathcal G`$, which completes the induction.

**Conclusion.** Every $`F\in\mathcal P`$ lies in $`P_j`$ for $`j`$ its total degree, so $`F\in\mathcal G`$. Hence $`\mathcal G=\mathbb C[X_i]_{i\in\iota}`$. $`\blacksquare`$

## Formalization

```lean
lemma IsJointHarmonic.howe_argument {R C ι} [Fintype R] [Fintype C] [Fintype ι] {ε ε' l l' y}
    {T : @FockDualPair R C ε ε' ι} (hΦ : IsJointHarmonic T l l' y) G (hG : ∀ X,
  G ∈ (T.swap.oscRows X).invtSubmodule) (h0 : y ∈ G) (hc : ∀ {ν} P X, l.IsKHighest T.oscRows ν P →
  ν - l.lowestKType ∉ l.rootCone → T.oscRows X P ∈ G) (K : ∀ a b {P}, ε a = ε b → l b < l a →
  T.oscRows.E b a P ∈ G) (L : ∀ a {P}, T.oscRows.E a a P - (l.lowestKType a : ℂ)
  • P ∈ G) : G = ⊤
```
