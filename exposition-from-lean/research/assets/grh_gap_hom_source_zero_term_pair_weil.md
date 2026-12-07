---
type: lemma
title: "Zero term on the source Hom space intertwines the twisted Weil representations"
status: draft
source:
  kind: note
depends_on: [grh_gram_at_point_eq_map, grh_gap_zero_term_omega]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_aut_char, grh_g, grh_g_mat, grh_k_adelic, grh_i_adelic, grh_splitting_zero_term, grh_pair_weil, grh_upsilon_u1, grh_space_char, grh_space_hom, grh_chi_adelic, grh_space_omega, grh_std_form_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.homSource_zeroTerm_pairWeil"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "304-310"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`V`$, $`V_0`$ and $`T`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$, $`(E,n_0,s_0)`$ and $`(E,n',s')`$, let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md), and let $`a,b\in\widehat{[U(1)]}`$ be [characters of the norm-one adeles](../definitions/grh_aut_char.md). Let $`g\in G(E,s)`$ and $`g_0\in G(E,s_0)`$ (the [adelic unitary groups](../definitions/grh_g.md)) and $`m\in\mathrm{GL}_p(\mathbb A_E)`$ satisfy, for the [adelic matrices](../definitions/grh_g_mat.md) of $`g`$ and $`g_0`$,

```math
g\,\tilde k=\tilde k\,m,\qquad J_{s_0,\mathbb A}\,\tilde\iota^{*}J_{s,\mathbb A}\,g\,\tilde\iota=g_0,
```

where $`\tilde k`$ and $`\tilde\iota`$ are the [isotropic frame](../definitions/grh_k_adelic.md) and the [inclusion](../definitions/grh_i_adelic.md) of $`D`$ in adelic coordinates and $`J_{s,\mathbb A}`$, $`J_{s_0,\mathbb A}`$ are the standard diagonal forms. Let $`Z`$ be the [zero term](../definitions/grh_splitting_zero_term.md) of the splitting of the [Hom space](../definitions/grh_space_hom.md) $`\mathrm{Hom}(V,T)`$ over $`\mathrm{Hom}(V_0,T)`$ induced by $`D`$ on the source. Then for every $`h\in G(E,s')`$ and every $`f\in\mathcal S(\mathrm{Hom}(V,T))`$,

```math
Z\Bigl(\omega_{a\,\upsilon_{U(1)}^{|p|},\,b}(g,h)f\Bigr)=\chi_{b,|n'|}(\det m)^{-1}\,\Bigl(\sqrt{|\det m|_{\mathbb A}}\Bigr)^{|n'|}\;\omega_{a,b}(g_0,h)\bigl(Zf\bigr),
```

where $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) on the relevant Hom space, $`\upsilon_{U(1)}`$ is the [restricted splitting character](../definitions/grh_upsilon_u1.md), $`\chi_{b,k}`$ is the [twisted base change](../definitions/grh_space_char.md) of $`b`$, and $`|\cdot|_{\mathbb A}`$ is the idèle module.

## Proof

Write $`x_V,x_{V_0},x_T`$ for the adelic frames and $`J_V,J_{V_0},J_T`$ for the Gram matrices, $`M_{\mathbb A}`$ for the entrywise diagonal image of a matrix $`M`$ over $`E`$, $`\tilde\ell=x_V^{-1}l_{\mathbb A}`$ for the second isotropic frame of $`D=(k,l,i)`$ in adelic coordinates, and $`\tilde\iota^\vee=J_{s_0,\mathbb A}\tilde\iota^*J_{s,\mathbb A}`$, so the second hypothesis reads $`\tilde\iota^\vee g\tilde\iota=g_0`$. Group elements are identified with their adelic matrices; an element $`u`$ of $`G(E,t)`$ satisfies $`u^*J_{t,\mathbb A}u=J_{t,\mathbb A}`$, so $`u^{-1}=J_{t,\mathbb A}u^*J_{t,\mathbb A}`$, and the determinants of $`g,g_0,h`$ lie in the norm-one group $`U(1)(\mathbb A)`$. The [standard forms](../definitions/grh_std_form_2.md) are diagonal with entries $`\pm1`$ (identity at the finite places), so $`J_{t,\mathbb A}^2=1`$ and $`\overline{J_{t,\mathbb A}}=J_{t,\mathbb A}=J_{t,\mathbb A}^*`$. Each frame identity $`x^*J_{\mathbb A}x=J_{t,\mathbb A}`$ gives

```math
J_{\mathbb A}\,x=(x^*)^{-1}J_{t,\mathbb A},\qquad x^{-1}J_{\mathbb A}^{-1}=J_{t,\mathbb A}\,x^{*}.
```

By the [Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md) and the [splitting](../definitions/grh_splitting.md) relations, $`\tilde k^*J_{s,\mathbb A}\tilde k=\tilde\ell^*J_{s,\mathbb A}\tilde\ell=0`$, $`\tilde k^*J_{s,\mathbb A}\tilde\ell=\tilde\ell^*J_{s,\mathbb A}\tilde k=I_p`$, $`\tilde k^*J_{s,\mathbb A}\tilde\iota=\tilde\ell^*J_{s,\mathbb A}\tilde\iota=0`$ and $`\tilde\iota^*J_{s,\mathbb A}\tilde\iota=x_{V_0}^*(J_{V_0})_{\mathbb A}x_{V_0}=J_{s_0,\mathbb A}`$; hence $`\tilde\iota^\vee\tilde\iota=I`$ and $`\tilde\iota^\vee\tilde k=\tilde\iota^\vee\tilde\ell=0`$.

**Step 1: $`\det g=\dfrac{\det m}{\overline{\det m}}\,\det g_0`$.** Put $`P=(\tilde\ell\mid\tilde\iota\mid\tilde k)`$, a square matrix since $`|n|=|n_0|+2|p|`$, and let $`Q`$ be the matrix with row blocks $`\tilde k^*J_{s,\mathbb A}`$, $`\tilde\iota^\vee`$, $`\tilde\ell^*J_{s,\mathbb A}`$. The relations above give $`QP=I`$, so $`P`$ is invertible with $`P^{-1}=Q`$ (square matrices over a commutative ring), and $`\det g=\det(QgP)`$. From $`g^*J_{s,\mathbb A}g=J_{s,\mathbb A}`$ and $`g^{-1}\tilde k=\tilde km^{-1}`$,

```math
\tilde k^*J_{s,\mathbb A}\,g=\bigl(g^{-1}\tilde k\bigr)^*J_{s,\mathbb A}=(m^{-1})^*\,\tilde k^*J_{s,\mathbb A},
```

so the first row block of $`QgP`$ is $`(m^{-1})^*`$ times the first row block of $`QP=I`$, namely $`((m^{-1})^*,0,0)`$. The last column block is $`Qg\tilde k=Q\tilde k\,m=(0,0,m)^{\mathsf T}`$, and the middle diagonal block is $`\tilde\iota^\vee g\tilde\iota=g_0`$. So $`QgP`$ is block lower triangular with diagonal blocks $`(m^{-1})^*`$, $`g_0`$, $`m`$, and $`\det g=\overline{\det m}^{\,-1}\det g_0\det m`$.

**Step 2: the source Hom splitting in adelic coordinates.** Let $`H=\mathrm{Hom}(V,T)`$ and $`H_0=\mathrm{Hom}(V_0,T)`$. By the definition of the [Hom space](../definitions/grh_space_hom.md), $`H`$ has index set $`n'\times n`$, signs $`t=s'\otimes s`$ (so $`J_{t,\mathbb A}=J_{s',\mathbb A}\otimes J_{s,\mathbb A}`$), Gram matrix $`J_H=J_T\otimes(J_V^{-1})^{\mathsf T}`$ and frame $`x_H=x_T\otimes(x_V^{-1})^{\mathsf T}`$, and likewise $`H_0`$ has index set $`n'\times n_0`$, signs $`t_0=s'\otimes s_0`$, Gram matrix $`J_{H_0}=J_T\otimes(J_{V_0}^{-1})^{\mathsf T}`$ and frame $`x_{H_0}=x_T\otimes(x_{V_0}^{-1})^{\mathsf T}`$. For each of $`V,V_0,T`$, the frame identity $`x^*J_{\mathbb A}x=J_{r,\mathbb A}`$ gives $`J_{\mathbb A}=(x^{-1})^*J_{r,\mathbb A}x^{-1}`$, which is invertible and Hermitian since $`J_{r,\mathbb A}^2=1`$ and $`J_{r,\mathbb A}^*=J_{r,\mathbb A}`$; as the diagonal embedding $`E\hookrightarrow\mathbb A_E`$ is an injective $`*`$-homomorphism, each of $`J_V,J_{V_0},J_T`$ is invertible and Hermitian over $`E`$ (hence its inverse is also Hermitian).

For any matrix $`B`$ over $`E`$ with $`n`$ rows, put $`U_B=(B^*J_V)^{\mathsf T}=J_V^{\mathsf T}\overline B`$, and set $`q=iJ_{V_0}^{-1}`$ so that $`U_q=(q^*J_V)^{\mathsf T}=(J_{V_0}^{-1}i^*J_V)^{\mathsf T}`$. Define the triple $`(K,L,M)`$ indexed by $`n'\times p`$ by

```math
K=J_T^{-1}\otimes U_k=J_T^{-1}\otimes(k^*J_V)^{\mathsf T},\qquad L=I_{n'}\otimes U_l=I_{n'}\otimes(l^*J_V)^{\mathsf T},\qquad M=I_{n'}\otimes U_q=I_{n'}\otimes(J_{V_0}^{-1}i^*J_V)^{\mathsf T}.
```

Since $`J_V^*=J_V`$ gives $`\overline{J_V}=J_V^{\mathsf T}`$, we have $`U_B^*=B^{\mathsf T}\overline{J_V}=B^{\mathsf T}J_V^{\mathsf T}`$, and therefore for any matrices $`B,C`$ over $`E`$ with $`n`$ rows,

```math
U_B^*(J_V^{-1})^{\mathsf T}U_C=B^{\mathsf T}J_V^{\mathsf T}(J_V^{-1})^{\mathsf T}J_V^{\mathsf T}\overline C=B^{\mathsf T}J_V^{\mathsf T}\overline C=\bigl(C^*J_VB\bigr)^{\mathsf T}.
```

Using $`(A_1\otimes B_1)^*=A_1^*\otimes B_1^*`$, the mixed-product rule $`(A_1\otimes B_1)(A_2\otimes B_2)=A_1A_2\otimes B_1B_2`$, $`J_T^*=J_T`$, and the [splitting](../definitions/grh_splitting.md) relations for $`D=(k,l,i)`$ (together with their conjugate transposes $`k^*J_Vl=I_p`$ and $`k^*J_Vi=l^*J_Vi=0`$), we obtain

```math
\begin{aligned}
K^*J_HK&=J_T^{-1}\otimes(k^*J_Vk)^{\mathsf T}=0, & L^*J_HL&=J_T\otimes(l^*J_Vl)^{\mathsf T}=0, & L^*J_HK&=I_{n'}\otimes(k^*J_Vl)^{\mathsf T}=I_{n'\times p},\\
M^*J_HK&=I_{n'}\otimes(k^*J_Vi\,J_{V_0}^{-1})^{\mathsf T}=0, & M^*J_HL&=J_T\otimes(l^*J_Vi\,J_{V_0}^{-1})^{\mathsf T}=0, & M^*J_HM&=J_T\otimes(q^*J_Vq)^{\mathsf T}=J_T\otimes(J_{V_0}^{-1})^{\mathsf T}=J_{H_0},
\end{aligned}
```

where $`q^*J_Vq=J_{V_0}^{-1}i^*J_Vi\,J_{V_0}^{-1}=J_{V_0}^{-1}J_{V_0}J_{V_0}^{-1}=J_{V_0}^{-1}`$. Moreover, multiplying $`|n|=|n_0|+2|p|`$ by $`|n'|`$ gives $`|n'\times n|=|n'\times n_0|+2|n'\times p|`$. Hence $`(K,L,M)\in\mathrm{Spl}_{n'\times p}(H,H_0)`$ is a [splitting](../definitions/grh_splitting.md) of $`H`$ over $`H_0`$, namely the source-induced splitting defining the [zero term](../definitions/grh_splitting_zero_term.md) $`Z=Z_{(K,L,M)}`$.

Since $`x_H^{-1}=x_T^{-1}\otimes x_V^{\mathsf T}`$, the mixed-product rule $`(A\otimes B)(C\otimes D)=AC\otimes BD`$ and the displayed frame identities give

```math
\tilde K=x_H^{-1}K_{\mathbb A}=Y\otimes\bigl(k_{\mathbb A}^*(J_V)_{\mathbb A}x_V\bigr)^{\mathsf T}=Y\otimes\bigl(\tilde k^*J_{s,\mathbb A}\bigr)^{\mathsf T},\qquad Y=x_T^{-1}(J_T)_{\mathbb A}^{-1},
```

```math
\tilde M=x_H^{-1}M_{\mathbb A}\,x_{H_0}=I_{n'}\otimes\bigl(x_{V_0}^{-1}(J_{V_0})_{\mathbb A}^{-1}i_{\mathbb A}^*(J_V)_{\mathbb A}x_V\bigr)^{\mathsf T}=I_{n'}\otimes\bigl(J_{s_0,\mathbb A}\tilde\iota^*J_{s,\mathbb A}\bigr)^{\mathsf T}=I_{n'}\otimes(\tilde\iota^\vee)^{\mathsf T}.
```

Here $`Y`$ is invertible. The dual coordinate map of $`\tilde M`$ is

```math
\tilde M^\vee=J_{t_0,\mathbb A}\tilde M^*J_{t,\mathbb A}=J_{s',\mathbb A}^2\otimes J_{s_0,\mathbb A}\overline{\tilde\iota^\vee}J_{s,\mathbb A}=I_{n'}\otimes J_{s_0,\mathbb A}^2\,\tilde\iota^{\mathsf T}J_{s,\mathbb A}^2=I_{n'}\otimes\tilde\iota^{\mathsf T}.
```

By the definition of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), $`\omega_{c,b}(g',h)=c(\det h)\,b(\det g')^{-1}\,\omega(\rho(g',h))`$ for any character $`c`$, where $`\rho(g',h)=h\otimes(g'^{-1})^{\mathsf T}`$ and $`\omega`$ is the [adelic Weil representation](../definitions/grh_space_omega.md) of the relevant Hom space.

*Claim A: $`\tilde M^\vee\rho(g,h)\tilde M=\rho(g_0,h)`$.* By the mixed-product rule, $`\tilde M^\vee\rho(g,h)\tilde M=h\otimes\tilde\iota^{\mathsf T}(g^{-1})^{\mathsf T}(\tilde\iota^\vee)^{\mathsf T}=h\otimes(\tilde\iota^\vee g^{-1}\tilde\iota)^{\mathsf T}`$. Using $`J_{s,\mathbb A}g^{-1}=g^*J_{s,\mathbb A}`$ and $`\tilde\iota^*J_{s,\mathbb A}g\tilde\iota=J_{s_0,\mathbb A}g_0`$ (the second hypothesis multiplied by $`J_{s_0,\mathbb A}`$),

```math
\tilde\iota^\vee g^{-1}\tilde\iota=J_{s_0,\mathbb A}\,\tilde\iota^*g^*J_{s,\mathbb A}\tilde\iota=J_{s_0,\mathbb A}\bigl(\tilde\iota^*J_{s,\mathbb A}g\tilde\iota\bigr)^*=J_{s_0,\mathbb A}\,g_0^*J_{s_0,\mathbb A}=g_0^{-1}.
```

*Claim B: $`\rho(g,h)\tilde K=\tilde K\,m'`$ with $`m'=(Y^{-1}hY)\otimes\overline m\in\mathrm{GL}_{n'\times p}(\mathbb A_E)`$.* Using $`J_{s,\mathbb A}g^{-1}=g^*J_{s,\mathbb A}`$ and $`g\tilde k=\tilde km`$, $`\tilde k^*J_{s,\mathbb A}g^{-1}=(g\tilde k)^*J_{s,\mathbb A}=m^*\tilde k^*J_{s,\mathbb A}`$, whose transpose is $`(\tilde k^*J_{s,\mathbb A})^{\mathsf T}\,\overline m`$. Hence

```math
\rho(g,h)\tilde K=hY\otimes\bigl(\tilde k^*J_{s,\mathbb A}g^{-1}\bigr)^{\mathsf T}=\bigl(Y\otimes(\tilde k^*J_{s,\mathbb A})^{\mathsf T}\bigr)\bigl(Y^{-1}hY\otimes\overline m\bigr)=\tilde K\,m',
```

and $`m'`$ has inverse $`Y^{-1}h^{-1}Y\otimes\overline{m^{-1}}`$.

*Claim C: $`d:=\det m'=(\det h)^{|p|}\,\overline{\det m}^{\,|n'|}`$.* For square $`A`$ of size $`|n'|`$ and $`B`$ of size $`|p|`$ over a commutative ring, $`A\otimes B=(A\otimes I_p)(I_{n'}\otimes B)`$; the second factor is block diagonal with $`|n'|`$ copies of $`B`$, and the first is conjugate by a permutation matrix (reordering the index pairs) to the block diagonal matrix with $`|p|`$ copies of $`A`$. So $`\det(A\otimes B)=(\det A)^{|p|}(\det B)^{|n'|}`$. Apply this with $`A=Y^{-1}hY`$ and $`B=\overline m`$, using $`\det\overline m=\overline{\det m}`$.

By Claims A and B, the [Weil equivariance of the zero term](grh_gap_zero_term_omega.md) applies to the splitting of $`H`$ over $`H_0`$, the elements $`\rho(g,h)\in G(E,t)`$ and $`\rho(g_0,h)\in G(E,t_0)`$, the matrix $`m'`$ and $`d=\det m'`$, and gives

```math
Z\bigl(\omega(\rho(g,h))f\bigr)=\chi_{\mathbb A}(d)^{-1}\,\omega(\rho(g_0,h))(Zf).
```

**Step 3: the character value.** By the definition of the [normalized splitting character](../definitions/grh_chi_adelic.md), $`\chi_{\mathbb A}(d)^{-1}=\upsilon(d)^{-1}\sqrt{|d|_{\mathbb A}}`$. The [Weil datum](../definitions/grh_weil_data.md) gives $`\upsilon(\bar x)=\upsilon(x)^{-1}`$, so $`\upsilon(d)=\upsilon(\det h)^{|p|}\upsilon(\det m)^{-|n'|}`$. The idèle norm is invariant under conjugation (at an infinite place $`|\bar z|=|z|`$, and conjugation carries $`E_w`$ isometrically onto $`E_{\bar w}`$ at the finite places), so $`|\overline{\det m}|_{\mathbb A}=|\det m|_{\mathbb A}`$ and $`|\det h|_{\mathbb A}^2=|\det h\cdot\overline{\det h}|_{\mathbb A}=1`$, whence $`|\det h|_{\mathbb A}=1`$. As the square root is multiplicative on positive reals,

```math
\chi_{\mathbb A}(d)^{-1}=\upsilon(\det h)^{-|p|}\,\upsilon(\det m)^{|n'|}\,\Bigl(\sqrt{|\det m|_{\mathbb A}}\Bigr)^{|n'|}.
```

**Step 4: the scalars.** The [restricted splitting character](../definitions/grh_upsilon_u1.md) gives $`\upsilon_{U(1)}(\det h)=\upsilon(\det h)`$, and Step 1 gives $`b(\det g)=b(\det m/\overline{\det m})\,b(\det g_0)`$. Since $`Z`$ is linear, Steps 2 and 3 give, with $`x=\det m`$,

```math
\begin{aligned}
Z\bigl(\omega_{a\upsilon_{U(1)}^{|p|},b}(g,h)f\bigr)&=a(\det h)\,\upsilon(\det h)^{|p|}\,b(\det g)^{-1}\,\chi_{\mathbb A}(d)^{-1}\,\omega(\rho(g_0,h))(Zf)\\
&=b\Bigl(\frac{x}{\bar x}\Bigr)^{-1}\upsilon(x)^{|n'|}\Bigl(\sqrt{|x|_{\mathbb A}}\Bigr)^{|n'|}\cdot a(\det h)\,b(\det g_0)^{-1}\,\omega(\rho(g_0,h))(Zf)\\
&=\chi_{b,|n'|}(x)^{-1}\Bigl(\sqrt{|x|_{\mathbb A}}\Bigr)^{|n'|}\,\omega_{a,b}(g_0,h)(Zf),
\end{aligned}
```

by the definition of the [twisted base change](../definitions/grh_space_char.md) $`\chi_{b,k}(x)=b(x/\bar x)\upsilon(x)^{-k}`$. This is the claim.

## Formalization

```lean
lemma homSource_zeroTerm_pairWeil h f : (D.homSource T).zeroTerm (pairWeil V T (a * upsilonU1 ^ card
  p) b (g, h) f) = (((b.spaceChar (card n')).1 m.det).1⁻¹ * √(ideleAbs m.det) ^ card n') • pairWeil
  _ T a b (g₀, h) ((D.homSource T).zeroTerm
  f) :=
```
