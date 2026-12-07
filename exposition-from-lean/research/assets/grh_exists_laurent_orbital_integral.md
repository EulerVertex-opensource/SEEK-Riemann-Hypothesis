---
type: lemma
title: "Laurent polynomial regularization of the discrete-series orbital integral"
status: draft
source:
  kind: note
depends_on: [grh_weyl_denominator, grh_integral_decay_le, grh_norm_ds_coeff_le_pow, grh_sq_le_norm_det_block_diag_part, grh_exists_k_type_multiplicity, grh_weyl_character_k_type_char, grh_gap_is_k_dominant_lowest_k_type, grh_is_haar_measure_haar_u, grh_measure_preserving_haar_u]
uses_definitions: [grh_has_large_gap, grh_lower_count, grh_formal_degree, grh_ds_coeff, grh_is_cone_series_multiple, grh_lowest_k_type, grh_ds_coeff_smooth, grh_to_hc_param, grh_haar_k, grh_principal_minor, grh_haar_u, grh_flensted_jensen, grh_k_type_char, grh_is_k_dominant, grh_max_compact_u, grh_formalization_conventions, grh_weight_minors, grh_k_type_norm_sq]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Orbital.exists_laurent_orbital_integral"
  module: "Lib.DiscreteSeries.Character.FormalDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/FormalDegree.lean"
  lines: "36-135"
  statement_hash: "ce243e0f9dbb"
  proof_hash: "22847099153d"
---

## Statement

Let $`I`$ be a finite nonempty index set of cardinality $`m`$, let $`\varepsilon\colon I\to\{1,-1\}`$, and let $`l\in\mathbb Z^I`$. Assume that $`l`$ is injective, that $`l_i+m-1`$ is even for every $`i\in I`$, and that for every $`i,j\in I`$ with $`\varepsilon_i\ne\varepsilon_j`$,

```math
|l_i-l_j|\ge 2(500m^3+10m^5).
```

Write $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ for the diagonal sign matrix, $`U(J_\varepsilon)=\{g\in\mathrm{GL}_I(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$ for the indefinite unitary group, and $`W=\{w\in\mathrm{Sym}(I):\varepsilon\circ w=\varepsilon\}`$. Use the [Cayley-chart measure](../definitions/grh_haar_u.md) $`d\mu_{J_\varepsilon}`$ on $`U(J_\varepsilon)`$, written $`dg`$. Let $`B(M)`$ be the matrix obtained by retaining the entries $`M_{ij}`$ with $`\varepsilon_i=\varepsilon_j`$ and setting the others to zero. Put $`\lambda=l/2`$. Write $`\psi_\lambda(M)=\mathrm{FJ}_\lambda(B(M),B(M)^{-1}M)`$ for the [coefficient](../definitions/grh_ds_coeff.md), where $`\mathrm{FJ}_\lambda`$ is the [normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md). Set $`\deg_\lambda=(\int_{U(J_\varepsilon)}|\psi_\lambda(g)|^2\,dg)^{-1}`$, the [formal degree](../definitions/grh_formal_degree.md). The inverse at zero is zero, and all integrals are Bochner integrals, with value zero for a nonintegrable integrand.

In the Laurent polynomial ring $`R=\mathbb C[z_i^{\pm1}:i\in I]`$, write $`[Q]_\gamma`$ for the coefficient of $`z^\gamma`$ in $`Q`$. Set

```math
\delta_i=\#\{j\in I:\varepsilon_j=\varepsilon_i,\ l_j< l_i\},\qquad \mathcal V_{l,=}=\prod_{\substack{i,j\in I\\\varepsilon_i=\varepsilon_j,\ l_j< l_i}}(z_i-z_j),\qquad N=4m^2+1,\qquad D=\left(\prod_{\substack{i,j\in I\\\varepsilon_i\ne\varepsilon_j,\ l_i< l_j}}(z_i-z_j)\right)^N.
```

Here $`\delta_i=\#^{<}_{l,=}(i)`$ is the [lower count](../definitions/grh_lower_count.md) and $`\mathcal V_{l,=}`$ is the root product, both for the relation $`=`$ of equal signs.

Let $`\rho`$ be half the sum of the roots $`e_i-e_j`$ for $`l_i>l_j`$, and let $`\rho_c`$ be half the sum over those pairs with $`\varepsilon_i=\varepsilon_j`$. Set $`\Lambda=l/2+\rho-2\rho_c\in\mathbb Z^I`$. For $`\mu\in\mathbb Z^I`$ let $`a_{\varepsilon,\mu}=\sum_{w\in W}\mathrm{sgn}(w)z^{\mu\circ w}`$ be the alternant, and put

```math
C_l=\left\{\beta\in\mathbb Z^I:\ \forall o\in\mathbb Z^I,\ (\forall i,j\in I,\ l_j< l_i\Rightarrow o_i< o_j)\Rightarrow\sum_{i\in I}o_i\beta_i\le0\right\}.
```

There exists $`P\in R`$ whose coefficients satisfy $`[P]_{\gamma\circ w}=\mathrm{sgn}(w)[P]_\gamma`$ for every $`w\in W`$ and every $`\gamma\in\mathbb Z^I`$, and such that, for every $`x\in(S^1)^I`$,

```math
P(x)=(\mathcal V_{l,=}D)(x)\left(\deg_\lambda\int_{U(J_\varepsilon)}\psi_\lambda\bigl(g^{-1}\mathrm{diag}(x)g\bigr)\,dg\right).
```

For this $`P`$ there exists a function $`t\colon\mathbb Z^I\to\mathbb C`$ such that $`[P]_\gamma=\sum_{\beta\in\mathrm{supp}(D)}[D]_\beta\,t(\gamma-\beta)`$ for every $`\gamma\in\mathbb Z^I`$, $`t(\Lambda+\delta)=1`$, and for every $`\gamma`$ with $`t(\gamma)\ne0`$ there exists $`\mu\in\mathbb Z^I`$ with $`[a_{\varepsilon,\mu}]_\gamma\ne0`$ and $`\mu-(\Lambda+\delta)\in C_l`$.

## Proof

Let $`K_\varepsilon=U(J_\varepsilon)\cap U(m)`$ be the maximal compact subgroup, with its [probability Haar measure](../definitions/grh_haar_k.md) $`dk_\varepsilon`$, and put $`T_x=\mathrm{diag}(x)\in K_\varepsilon`$. Every $`k\in K_\varepsilon`$ commutes with $`J_\varepsilon`$ (since $`k^*=k^{-1}`$ and $`k^*J_\varepsilon k=J_\varepsilon`$), so it is block-diagonal with unitary blocks on the two sign sets; diagonalizing each unitary block gives $`y\in K_\varepsilon`$ and $`x\in(S^1)^I`$ with $`k=yT_xy^{-1}`$. Call an integral weight $`v`$ dominant if $`v_i\ge v_j`$ whenever $`\varepsilon_i=\varepsilon_j`$ and $`l_i>l_j`$. Equivalently, $`v`$ is $`K`$-dominant for the order $`-l`$. The parity hypothesis makes $`l/2+\rho`$ integral, since $`(2\rho)_i`$ is the number of entries below $`l_i`$ minus the number above, and hence is congruent to $`m-1`$ modulo $`2`$. Thus the formula for $`\Lambda`$ agrees with the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$, including the integer division in its definition.

Fix $`\gamma\in\mathbb Z^I`$. If two distinct indices in the same sign block have equal $`\gamma`$-coordinates, their transposition belongs to $`W`$ and fixes $`\gamma`$. Every Weyl-antisymmetric coefficient function $`b`$ then satisfies $`b(\gamma)=-b(\gamma)=0`$, so take $`s_\gamma=0`$ and $`v_\gamma=0`$. Otherwise choose $`w\in W`$ minimizing $`\gamma\circ w`$ lexicographically with the indices in increasing $`l`$-order. Within each sign block the coordinates of $`\gamma\circ w`$ increase strictly, since swapping an inverted pair would give a smaller tuple. Set $`v_\gamma=\gamma\circ w-\delta`$ and $`s_\gamma=\mathrm{sgn}(w)`$. Between consecutive indices of a block, the sorted integer coordinates increase by at least one and $`\delta`$ increases by exactly one, so $`v_\gamma`$ is dominant. Antisymmetry and $`\mathrm{sgn}(w)^2=1`$ give $`b(\gamma)=s_\gamma b(v_\gamma+\delta)`$, which also holds for the zero choices in the repeated-coordinate case. The coefficient symmetry $`[a_{\varepsilon,\eta}]_\gamma=[a_{\varepsilon,\gamma}]_\eta`$ follows by replacing each permutation in the sum by its inverse. Apply the sign identity to the coefficient function of $`a_{\varepsilon,\eta}`$, which is Weyl-antisymmetric by the Weyl antisymmetry of the alternant coefficients. Using coefficient symmetry for both terms gives

```math
a_{\varepsilon,\gamma}=s_\gamma a_{\varepsilon,v_\gamma+\delta}.
```

For dominant $`u`$ and $`v`$, since $`\delta`$ is strictly increasing in $`l`$-order on each sign block, both $`u+\delta`$ and $`v+\delta`$ are strictly increasing in $`l`$-order on each sign block. If $`w\in W`$ satisfies $`(v+\delta)\circ w=u+\delta`$, then for any $`a,b`$ in the same sign block with $`l_a< l_b`$ we have $`(v+\delta)_{w(a)}=(u+\delta)_a<(u+\delta)_b=(v+\delta)_{w(b)}`$, forcing $`l_{w(a)}< l_{w(b)}`$; hence $`w`$ restricts to an order-preserving bijection of each finite sign block, so $`w=\mathrm{id}`$ and $`u=v`$. Consequently, only $`w=\mathrm{id}`$ can contribute to $`[a_{\varepsilon,v+\delta}]_{u+\delta}`$, giving $`[a_{\varepsilon,v+\delta}]_{u+\delta}=\mathbf 1_{u=v}`$. In particular $`[a_{\varepsilon,\gamma}]_{v_\gamma+\delta}=s_\gamma`$, and $`s_\gamma\in\{0,1,-1\}\subset\mathbb Z`$. Taking $`\gamma=u+\delta`$ with $`u`$ dominant and comparing coefficients at $`u+\delta`$ in $`a_{\varepsilon,\gamma}=s_\gamma a_{\varepsilon,v_\gamma+\delta}`$ gives $`1=s_\gamma\mathbf 1_{u=v_\gamma}`$, hence $`v_\gamma=u`$ and $`s_\gamma=1`$.

Write $`\chi_v`$ for the [normalized character](../definitions/grh_k_type_char.md) of the $`K`$-type $`v`$, and put $`X_\gamma=s_\gamma\chi_{v_\gamma}`$. Each $`\chi_v`$ is a continuous class function. Conjugation invariance follows from its defining average over $`K_\varepsilon`$ by left translation of the averaging variable. The torus polynomial in the [Weyl character formula](grh_weyl_character_k_type_char.md), multiplied by $`s_\gamma`$, gives a polynomial $`Y_\gamma`$ with $`X_\gamma(yT_xy^{-1})=Y_\gamma(x)`$. The character formula, the identity for $`a_{\varepsilon,\gamma}`$, and injectivity of torus evaluation give $`\mathcal V_{l,=}Y_\gamma=a_{\varepsilon,\gamma}`$.

For $`Q\in R`$, let $`\Phi(Q)=\sum_\gamma[Q]_\gamma X_\gamma`$, a finite sum of continuous class functions. Let $`\mathrm{Alt}(Q)`$ be the Laurent polynomial whose value at $`x`$ is $`\sum_{w\in W}\mathrm{sgn}(w)Q(x\circ w)`$. On the monomial $`z^\gamma`$ this gives $`a_{\varepsilon,\gamma}`$, by inversion of the summation permutation. Consequently $`\mathcal V_{l,=}\sum_\gamma[Q]_\gamma Y_\gamma=\mathrm{Alt}(Q)`$. The product $`\mathcal V_{l,=}`$ is nonzero in the Laurent polynomial domain. Also, the [Weyl denominator formula](grh_weyl_denominator.md) gives $`\mathcal V_{l,=}=a_{\varepsilon,\delta}`$, so $`\mathcal V_{l,=}(x\circ w)=\mathrm{sgn}(w)\mathcal V_{l,=}(x)`$. Applying the preceding polynomial identity to $`\mathcal V_{l,=}Q`$ and cancelling $`\mathcal V_{l,=}`$ gives

```math
\Phi(\mathcal V_{l,=}Q)(yT_xy^{-1})=\sum_{w\in W}Q(x\circ w).
```

Use the inner product $`\langle f,h\rangle=\int_{K_\varepsilon}\overline{f(k)}h(k)\,dk_\varepsilon`$, linear in the second argument. Suppose $`b`$ is a continuous class function with torus polynomial $`Q`$, and put $`Q^*=\sum_\beta\overline{[Q]_\beta}z^{-\beta}`$. On the torus $`Q^*`$ evaluates to $`\overline{Q(x)}`$. This evaluation is $`W`$-invariant: for each $`w\in W`$, the permutation matrix with $`(i,j)`$-entry $`\mathbf 1_{j=w(i)}`$ is unitary and commutes with $`J_\varepsilon`$, hence lies in $`K_\varepsilon`$, and conjugates $`T_x`$ to $`T_{x\circ w}`$, so $`Q(x\circ w)=b(T_{x\circ w})=b(T_x)=Q(x)`$ because $`b`$ is a class function. It follows that $`\mathrm{Alt}(Q^*z^\gamma)=Q^*a_{\varepsilon,\gamma}`$, by evaluating the two polynomials and using injectivity. The torus polynomial for $`\Phi(Q^*z^\gamma)`$ therefore equals $`Q^*Y_\gamma`$ after cancelling $`\mathcal V_{l,=}`$. Conjugacy to the torus now gives $`\Phi(Q^*z^\gamma)=\overline b X_\gamma`$ on $`K_\varepsilon`$. Expanding the finite sum and conjugating its coefficients in the first slot yields, for every continuous $`f`$ on $`K_\varepsilon`$,

```math
\langle X_\gamma,bf\rangle=\sum_\beta[Q]_\beta\langle X_{\gamma-\beta},f\rangle.
```

We next verify that $`\int_{K_\varepsilon}\overline{\chi_v(k)}\,dk_\varepsilon=\mathbf 1_{v=0}`$ for every weight $`v\in\mathbb Z^I`$. By the [definition](../definitions/grh_k_type_char.md) of $`\chi_v`$, $`\chi_v(g)=c_v^{-1}\int_{K_\varepsilon}m_v(y^{-1}gy)\,dk_\varepsilon(y)`$, where $`m_v`$ is the [weight-minor function](../definitions/grh_weight_minors.md) and $`c_v=\int_{K_\varepsilon}|m_v(k)|^2\,dk_\varepsilon\in\mathbb R`$ is the [squared](../definitions/grh_k_type_norm_sq.md) $`K`$-type norm. Since $`(g,y)\mapsto m_v(y^{-1}gy)`$ is continuous on the compact group $`K_\varepsilon\times K_\varepsilon`$ and the probability Haar measure $`dk_\varepsilon`$ is bi-invariant, Fubini's theorem and the substitution $`g=yky^{-1}`$ give

```math
\int_{K_\varepsilon}\chi_v(g)\,dk_\varepsilon(g)=c_v^{-1}\int_{K_\varepsilon}\left(\int_{K_\varepsilon}m_v(y^{-1}gy)\,dk_\varepsilon(g)\right)\,dk_\varepsilon(y)=c_v^{-1}\int_{K_\varepsilon}m_v(k)\,dk_\varepsilon.
```

Taking complex conjugates (with $`c_v\in\mathbb R`$) yields $`\int_{K_\varepsilon}\overline{\chi_v(k)}\,dk_\varepsilon=c_v^{-1}\overline{\int_{K_\varepsilon}m_v(k)\,dk_\varepsilon}`$. For $`v=0`$, the threshold sets $`S_r=\{i\in I:v_i\ge r\}`$ are $`I`$ for $`r\le0`$ and $`\varnothing`$ for $`r>0`$, so every factor in the product defining $`m_0(k)`$ is $`1`$; hence $`m_0(k)=1`$ identically on $`K_\varepsilon`$, $`c_0=1`$, and $`\int_{K_\varepsilon}\overline{\chi_0(k)}\,dk_\varepsilon=1`$. For general $`v`$ and any $`t\in(S^1)^I`$, left multiplication of $`k\in K_\varepsilon`$ by $`T_t=\mathrm{diag}(t)\in K_\varepsilon`$ multiplies each threshold minor $`\det k[S_r,S_r]`$ by $`\prod_{i\in S_r}t_i`$ and multiplies the normalizing determinant $`\det k`$ by $`\prod_{i\in I}t_i`$. Outside the finite range $`-\max_j|v_j|< r\le\max_j|v_j|`$ these factors cancel or equal $`1`$, so in $`m_v(T_tk)`$ each $`t_i`$ acquires the net exponent $`\sum_{r\in\mathbb Z}(\mathbf 1_{r\le v_i}-\mathbf 1_{r\le0})=v_i`$; thus $`m_v(T_tk)=t^v m_v(k)`$. By left invariance of $`dk_\varepsilon`$,

```math
\int_{K_\varepsilon}m_v(k)\,dk_\varepsilon=\int_{K_\varepsilon}m_v(T_tk)\,dk_\varepsilon=t^v\int_{K_\varepsilon}m_v(k)\,dk_\varepsilon.
```

If $`v\ne0`$, pick $`i_0\in I`$ with $`v_{i_0}\ne0`$ and take $`t\in(S^1)^I`$ with $`t_{i_0}=e^{\mathrm i\pi/|v_{i_0}|}`$ and $`t_i=1`$ for $`i\ne i_0`$; then $`t^v=-1\ne1`$, forcing $`\int_{K_\varepsilon}m_v(k)\,dk_\varepsilon=0`$ and hence $`\int_{K_\varepsilon}\overline{\chi_v(k)}\,dk_\varepsilon=0`$ (whether or not $`c_v=0`$, using the total-function convention $`0^{-1}=0`$). Thus $`\int_{K_\varepsilon}\overline{\chi_v(k)}\,dk_\varepsilon=\mathbf 1_{v=0}`$. Since $`0`$ is dominant and $`s_\eta\in\mathbb Z`$, it follows that $`\langle X_\eta,1\rangle=s_\eta\mathbf 1_{v_\eta=0}=[a_{\varepsilon,\eta}]_\delta`$. Taking $`b=X_\mu`$ and $`f=1`$ in the pairing identity gives

```math
\langle X_\gamma,X_\mu\rangle=\sum_\beta[Y_\mu]_\beta[a_{\varepsilon,\gamma-\beta}]_\delta=[\mathcal V_{l,=}Y_\mu]_\gamma=[a_{\varepsilon,\mu}]_\gamma.
```

The middle equality uses coefficient symmetry and $`\mathcal V_{l,=}=a_{\varepsilon,\delta}`$. In particular the functions $`E_v=X_{v+\delta}=\chi_v`$, indexed by dominant $`v`$, are orthonormal in $`L^2(K_\varepsilon,dk_\varepsilon)`$.

Let $`I_+=\{i\in I:\varepsilon_i=1\}`$ and $`I_-=\{i\in I:\varepsilon_i=-1\}`$. Since $`l`$ is injective, every pair $`(i,j)\in I_+\times I_-`$ contributes either $`z_i-z_j`$ or $`z_j-z_i=-(z_i-z_j)`$ to the product defining $`D`$, so $`D(x)=\sigma^N\prod_{(i,j)\in I_+\times I_-}(x_i-x_j)^N`$ for a constant sign $`\sigma\in\{1,-1\}`$. Because every $`w\in W`$ permutes $`I_+`$ and $`I_-`$ separately, $`D(x\circ w)=D(x)`$ for all $`w\in W`$. Define $`b_D=\Phi(\mathcal V_{l,=}D/|W|)`$. The averaging identity gives $`b_D(yT_xy^{-1})=D(x)`$. For $`g\in U(J_\varepsilon)`$ write $`\psi_g(k)=\psi_\lambda(g^{-1}kg)`$. By continuity of the [smooth restriction](../definitions/grh_ds_coeff_smooth.md) of $`\psi_\lambda`$ to $`U(J_\varepsilon)`$ and its agreement with $`\psi_\lambda`$, the function $`(g,k)\mapsto\psi_g(k)`$ is jointly continuous. Compactness of $`K_\varepsilon`$ then makes $`g\mapsto b_D\psi_g`$ continuous with values in $`C(K_\varepsilon)`$ with its supremum norm.

To prove its Bochner integrability, set $`p=|I_+|`$, $`q=|I_-|`$, and $`M=pq`$, and use the matrix operator norm. For $`k=yT_xy^{-1}`$ put $`u=y^{-1}g`$ and $`H=u^{-1}T_xu`$, so $`\|u\|=\|g\|`$ and $`\psi_g(k)=\psi_\lambda(H)`$. Form the matrix polynomial $`F(H)=\prod_{j\in I_-}(H-x_j\mathbf 1)`$. Since $`|x_j|=1`$, and $`\|H\|\ge1`$ (as $`H^{-1}=J_\varepsilon H^*J_\varepsilon`$ gives $`\|H^{-1}\|=\|H\|`$ and $`1=\|\mathbf 1\|\le\|H^{-1}\|\|H\|=\|H\|^2`$ because $`I`$ is nonempty), submultiplicativity gives $`\|F(H)\|\le(2\|H\|)^q`$. The matrix $`F(T_x)`$ vanishes on the minus block, and on the plus block its diagonal entries are $`\prod_{j\in I_-}(x_i-x_j)`$. Taking the plus principal minor of $`F(H)=u^{-1}F(T_x)u`$ therefore gives

```math
\left|\det F(H)_{++}\right|=|\det u_{++}|^2\prod_{i\in I_+,\,j\in I_-}|x_i-x_j|.
```

Indeed, the plus block of the product is $`(u^{-1})_{++}F(T_x)_{++}u_{++}`$, and $`u^{-1}=J_\varepsilon u^*J_\varepsilon`$ makes $`(u^{-1})_{++}=u_{++}^*`$. Empty products and determinants have value one. Writing $`u`$ and $`u^{-1}`$ in $`(I_+,I_-)`$-block form and multiplying $`u`$ on the right by the block-lower-triangular matrix with diagonal blocks $`(u^{-1})_{++}`$ and $`\mathbf 1`$ and lower-left block $`(u^{-1})_{-+}`$ yields the block-upper-triangular matrix with diagonal blocks $`\mathbf 1`$ and $`u_{--}`$; taking determinants gives $`(\det u)\det((u^{-1})_{++})=\det u_{--}`$. Since $`u^*J_\varepsilon u=J_\varepsilon`$ implies $`|\det u|=1`$ and $`(u^{-1})_{++}=u_{++}^*`$, we get $`|\det u_{--}|=|\det u_{++}|`$, so $`|\det B(u)|=|\det u_{++}|\,|\det u_{--}|=|\det u_{++}|^2`$. The [determinant bound for the sign block-diagonal part](grh_sq_le_norm_det_block_diag_part.md) therefore gives $`|\det u_{++}|^2\ge(\|u\|/2)^2`$. Moreover, restricting to $`\mathbb C^{I_+}`$ gives $`\|F(H)_{++}\|\le\|F(H)\|`$, so the product of the $`p`$ eigenvalues of $`F(H)_{++}`$ satisfies $`|\det F(H)_{++}|\le\|F(H)_{++}\|^p\le\|F(H)\|^p\le(2\|H\|)^M`$. Each opposite-sign pair occurs in exactly one orientation in the defining product for $`D`$, so taking absolute values and raising the resulting bound to the power $`N`$ gives

```math
|D(x)|\le (2/\|u\|)^{2N}(2\|H\|)^{MN}.
```

Since $`m\ge1`$, one has $`MN\le m^2(4m^2+1)\le5m^4\le500m^3+10m^5`$. Thus the [operator-norm decay](grh_norm_ds_coeff_le_pow.md) of $`\psi_\lambda`$ gives $`|\psi_\lambda(H)|\le(2/\|H\|)^{MN}`$. Multiplying the two estimates yields

```math
\|b_D\psi_g\|_\infty\le 4^{MN}(2/\|g\|)^{2N}.
```

The Cayley-chart measure $`dg`$ is finite on compact sets and left-invariant by [the left Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md), and right-invariant by [Haar measure preservation under two-sided matrix multiplication](grh_measure_preserving_haar_u.md) (with $`a=1`$, $`b=x\in U(J_\varepsilon)`$, and scalar $`1`$). Hence the right side is integrable by the [integrability of inverse powers of the operator norm](grh_integral_decay_le.md) for the identity homomorphism of $`U(J_\varepsilon)`$ and the identity translate, since $`2N=8m^2+2>8m^2`$. Because $`g\mapsto b_D\psi_g`$ is continuous into the separable Banach space $`C(K_\varepsilon)`$, this proves the required Bochner integrability.

Define $`h=\deg_\lambda\int_{U(J_\varepsilon)} b_D\psi_g\,dg`$ in $`C(K_\varepsilon)`$. Evaluation at a point is continuous linear and commutes with the integral. For $`y\in K_\varepsilon`$, evaluating at $`yT_xy^{-1}`$ gives the same value as at $`T_x`$ by the substitution $`g=yu`$ and left invariance of Haar measure, with the scalar $`D(x)`$ common to the two evaluations. Thus $`h`$ is a class function. At $`T_x`$ its value is

```math
h(T_x)=D(x)\left(\deg_\lambda\int_{U(J_\varepsilon)}\psi_\lambda(g^{-1}T_xg)\,dg\right).
```

If $`D(x)=0`$, both sides vanish even when the unweighted integrand is nonintegrable, by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The inverse in the formal degree uses item 1 of the same conventions. When $`D(x)\ne0`$, the established integrability after evaluation implies integrability of the unweighted integrand there.

For each dominant $`v`$, the [orbital integral formula](grh_exists_k_type_multiplicity.md) for $`K`$-type multiplicities gives an integral multiplicity $`m_v`$ with

```math
\deg_\lambda\int_{U(J_\varepsilon)}\left(\int_{K_\varepsilon}\psi_g(k)\overline{\chi_v(k)}\,dk_\varepsilon\right)dg=m_v.
```

The inner integral as a function of $`g`$ is integrable. The same fact gives $`m_\Lambda=1`$ because $`\Lambda`$ is [dominant for a parameter with a gap](grh_gap_is_k_dominant_lowest_k_type.md), and gives $`v-\Lambda\in C_l`$ whenever $`m_v\ne0`$. Set $`t(\gamma)=s_\gamma m_{v_\gamma}`$. The functional $`f\mapsto\langle X_\gamma,f\rangle`$ is continuous on $`C(K_\varepsilon)`$, so it commutes with the defining integral for $`h`$. Applying the pairing identity with $`b=b_D`$ to each integrand and then using the multiplicity formula gives

```math
\langle X_\gamma,h\rangle=\sum_\beta[D]_\beta\,t(\gamma-\beta).
```

Here the sum is finite and each scalar integral on its right is integrable by the multiplicity fact. Since $`D`$ is a product of differences of monomials raised to an integer power, its coefficients are integers. Hence every coefficient in this pairing is integral. In particular $`\alpha_v=\langle E_v,h\rangle`$ is integral for each dominant $`v`$. Bessel's inequality for the orthonormal family $`(E_v)`$ gives $`\sum_v|\alpha_v|^2\le\|h\|_2^2`$. Each nonzero $`\alpha_v`$ has modulus at least one, so only finitely many are nonzero.

To recover $`h`$ from these coefficients, take any continuous class function on $`K_\varepsilon`$. Its torus restriction is $`W`$-invariant. By the uniform density of Laurent polynomials on the torus, it can be approximated uniformly on the torus by Laurent polynomials $`Q`$. Averaging $`Q(x\circ w)`$ over $`W`$ preserves the uniform error bound because the target is invariant. The averaged polynomial is the torus restriction of $`\Phi(\mathcal V_{l,=}Q/|W|)`$, a finite linear combination of the $`E_v`$ because each $`X_\gamma=s_\gamma E_{v_\gamma}`$. Conjugacy to the torus gives the same uniform error bound on all of $`K_\varepsilon`$. In particular $`h`$ is in the $`L^2`$ closure of the span of the $`E_v`$. The continuous class function $`h-\sum_v \alpha_vE_v`$ is in that closure and is orthogonal to every $`E_v`$ by the definition of $`\alpha_v`$ and orthonormality. Its $`L^2`$ norm is therefore zero. Haar measure on $`K_\varepsilon`$ has full support, since finitely many translates of any nonempty open set cover $`K_\varepsilon`$. Continuity now gives $`h=\sum_v \alpha_vE_v`$ at every point of $`K_\varepsilon`$.

Set $`P=\sum_v \alpha_va_{\varepsilon,v+\delta}`$, a finite Laurent polynomial with Weyl-antisymmetric coefficients. On the torus, $`a_{\varepsilon,v+\delta}(x)=\mathcal V_{l,=}(x)E_v(T_x)`$ by the character identity. Hence $`P(x)=\mathcal V_{l,=}(x)h(T_x)`$, which is the asserted orbital integral formula at every $`x`$. Moreover,

```math
[P]_\gamma=\sum_v \alpha_v[a_{\varepsilon,v+\delta}]_\gamma=\langle X_\gamma,h\rangle=\sum_\beta[D]_\beta\,t(\gamma-\beta),
```

where the second equality uses $`h=\sum_v \alpha_vE_v`$ and $`\langle X_\gamma,E_v\rangle=[a_{\varepsilon,v+\delta}]_\gamma`$.

For $`\gamma=\Lambda+\delta`$ the dominant representative is $`\Lambda`$ with scalar one, so $`t(\Lambda+\delta)=m_\Lambda=1`$. Finally, if $`t(\gamma)\ne0`$, both $`s_\gamma`$ and $`m_{v_\gamma}`$ are nonzero. Put $`\mu=v_\gamma+\delta`$. The sign identity applied to the coefficients of $`a_{\varepsilon,\mu}`$ gives $`[a_{\varepsilon,\mu}]_\gamma=s_\gamma\ne0`$, and the multiplicity support property gives $`\mu-(\Lambda+\delta)=v_\gamma-\Lambda\in C_l`$. This proves the required support condition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/FormalDegree.lean#L36-L135)

```lean
/-- Let λ have gap 500n³+10n⁵, Θ(x) = deg_λ∫ψ_λ(g⁻¹xg)dg on the torus, V_c = ∏(x_a−x_b) over
positive compact roots, D the (4n²+1)-th power of that over negative noncompact roots. Then
V_cDΘ is a W_K-antisymmetric Laurent polynomial with coefficients D convolved with t, t(Λ+δ)
= 1, t supported on W_K(Λ+δ+`HCParam.rootCone` l), δ_a = #{b : ε_b = ε_a, λ_b < λ_a},
Λ = `HCParam.lowestKType` l. -/
lemma Orbital.exists_laurent_orbital_integral [Nonempty n] (hg :
  l.HasLargeGap (10 * card n ^ 5)) : let δ := l.lowerCount Eq
  let Vc := l.rootProd Eq; let N := 4 * card n ^ 2 + 1; let D := (-l).rootProd Ne ^ N
      ∃ P, IsWeylAntisymm ε P.1 ∧ (∀ x, torusEval x P =
        torusEval x (Vc * D) * (l.formalDegree * ∫ g, l.dsCoeff (g⁻¹ * diagTorus ε x * g :))) ∧
        IsConeSeriesMultiple l (l.lowestKType + δ) D P := by
  intro δ Vc N D; let c (y : maxCompactU ε) := mk (y * diagTorusK · * y⁻¹); let W :=
    {w : Perm n // ε ∘ w = ε}
  let ψ := (mk fun p : _ × maxCompactU ε ↦ l.dsCoeffSmooth.1 (p.1⁻¹ * p.2 * p.1)).curry
  choose s ν hν hs using exists_sign_isKDominant hg.1; choose b v bv using
    exists_conj_diagTorusK (ε := ε)
  have ac {μ} h γ := alternant_coeff_of_isKDominant hg.1 h (hν γ) ▸ hs γ
    (alternant ε (μ + δ)).1 isWeylAntisymm_alternant
  have z {μ} h :=
    alternant_coeff_of_isKDominant hg.1 h h ▸ (ac h (μ + δ)).symm; simp [ite_eq_iff] at z
  let X γ := (s γ : ℂ) • (toHCParam ε (ν γ)).kTypeChar; have : Nonempty W := ⟨1, rfl⟩
  choose Y he hA using fun γ ↦ ((weyl_character_kTypeChar hg.1 (hν γ)).elim fun ⟨P, h⟩ k ↦ ⟨s γ * P,
    fun y x ↦ by simp [X, c, ← h]; exact .inl congr($(.trans (by group) (integral_mul_left_eq_self _
    y⁻¹)) / _), eq_of_torusEval_eq fun x ↦ (hs γ (torusEval x <| alternant ε ·) (by simp +contextual
    [IsWeylAntisymm, torusEval_alternant, ← det_permute', submatrix, funext_iff])).trans
    (by simp [← k, h, field])⟩ : ∃ P, (∀ y x, X γ (c y x) = torusEval x P) ∧ alternant ε γ = Vc * P)
  let e (i : Subtype (IsKDominant ε (-l))) := X (i + δ)
  let Φ p := (coeff p).lift _ ℂ _ X; let L := toLp (E := ℂ) 2 (haarK ε) ℂ
  have hX p x : torusEval x (Vc * p.1.lift _ ℂ _ Y) = ∑ w : W,
    w.1.sign * torusEval (x ∘ w.1) p := by
    simp [← hA, torusEval_alternant, det_apply', Fintype.prod_ite_zero, ← sum_filter]
    simp [torusEval, mul_left_comm]; rw [sum_comm, sum_subtype]; simp [funext_iff]
  have key p q (H : ∀ x, _) y x : Φ p (c y x) = torusEval x q := .trans (by simp [Φ, *])
    congr(torusEval x $(mul_left_cancel₀ (by simpa [*, ·] using ac (hν 0) (ν 0 + δ))
    (eq_of_torusEval_eq fun x ↦ (hX p x).trans (H x))))
  have av p := key (Vc * p) (∑ w : W, ⟨p.1.equivMapDomain (w.1.arrowCongr 1)⟩) (by simp [Vc,
    weyl_denominator hg.1, ← torusEval_comp_perm, (torusEval_comp_eq_mul_iff _).2
    (isWeylAntisymm_alternant _ (_ : W).2), ← mul_assoc, ← cast_mul])
  have pair {d D} (hd : ∀ y x, d (c y x) = torusEval x D) γ ψ : ⟪L (X γ), L (d * ψ)⟫_ℂ =
      D.1.sum fun β a ↦ a * ⟪L (X (-β + γ)), L ψ⟫_ℂ := by
    let S : ℂ[n → ℤ] := D.1.sum fun β a ↦ .single (-β) (star a)
    have hS x : torusEval x S =
      star (torusEval x D) := by simp [S, torusEval, ← Circle.coe_inv_eq_conj]
    trans ⟪L (Φ (S * .single γ 1)), L ψ⟫_ℂ; simp [L]; congr with k
    erw [← bv k, key _ (S * Y γ) fun x ↦ ?_, hd, he]
    simp [*, field]; simp [mul_left_comm Vc, by simpa using hX (.single γ 1), hS,
      apply_comp_perm_of_conj_invariant _ (_ :
      W).2 hd]; ac_rfl; simp [Φ, S, sum_mul, sum_inner, -Finsupp.lift_apply]; simp [-Finsupp.sum]
  have xe γ μ : ⟪L (X γ), L (X μ)⟫_ℂ = (alternant ε μ).1 γ := by
    simpa [hA μ, ↓mul_comm Vc, X, L, Vc, weyl_denominator hg.1, coeff_mul_apply_left, δ,
      zero_add δ ▸ ac (by tauto), ← @integral_conj_kTypeChar _ _ ε] using pair (he μ) γ 1
  have o : Orthonormal ℂ (L ∘ e) := by simp +contextual [orthonormal_iff_ite, e, xe, ac, z]
  have hd y x : _ = torusEval x D := (av ((card W : ℂ)⁻¹ • D) y x).trans (by
    simp [D, ↓map_sum, ↓← torusEval_comp_perm,
      torusEval_rootProd_noncompact_comp hg.neg.1 (_ : W).2]); generalize Φ _ = d at hd
  have hI : Integrable (d * ψ ·) := .mono' (.const_mul (integral_decay_le _ .monoidHom_id (c := 2 *
    N) (by omega) 1).1 (2 ^ (#(oppositePairs ε) * N * 2))) (by fun_prop) (.of_forall fun x ↦
    (norm_le_of_nonempty _).2 fun k ↦ by
    let u := (b k)⁻¹ * x; let g := u⁻¹ * diagTorus ε (v k) * u
    let φ := (MulSemiringAction.toAlgHom ℂ (Matrix n n ℂ) (toConjAct u.1⁻¹)).comp (diagonalAlgHom ℂ)
    have p s : ‖φ (∏ i ∈ s, ((v k · : n → ℂ) - (v k i).1 • 1))‖ ≤ (‖g.1.1‖ + ‖g.1.1‖) ^ #s := by
      induction s using cons_induction <;> simp [*, show φ _ = g by rfl, pow_succ',
        norm_mul_le_of_le, norm_sub_le_of_le, U.one_le_norm]
    erw [← bv k, norm_mul, hd]; simp [D, ψ, pow_mul,
      torusEval_rootProd_noncompact hg.neg.1, -norm_prod]
    grw [show _ * _ = g.1.1 by simp [g, u, mul_assoc], norm_dsCoeff_le_pow hg (c := #(oppositePairs
      ε) * N), (le_div_iff₀' (by simp)).2 (?_ : ‖principalMinor (φ _) (ε · = 1)‖ ≥
      (‖u.1.1‖ / 2) ^ 2 * ‖_‖), norm_principalMinor_le_pow, Fintype.card_subtype, p {i | ε i ≠ 1}]
    · simp [div_pow, field, oppositePairs, u, norm_mem_unitary_mul, Unitary.mem_iff, star,
        ← maxCompactU.coe_inv, conjTranspose_nonsing_inv]; ring; rfl
    · grw [sq_le_norm_det_blockDiagPart]; erw [norm_det_blockDiagPart 1, principalMinor_mul,
        principalMinor_mul, U.principalMinor_coe_inv] <;> simp [principalMinor_eq_det,
        oppositePairs, prod_product, ← diagonal_one, sub_ite, diagonal_apply,
        prod_eq_zero_iff] <;> clear * - <;> grind
    grw [card_le_univ]; simp [N, field]; nlinarith [one_le_cast_card n])
  let h := l.formalDegree • ∫ g, d * ψ g
  have hh y x : h (c y x) = h (c 1 x) := by
    simp [h, *, ← integral_mul_left_eq_self (ψ · (c y x)) y.1]
    simp [c, ψ, mul_assoc]
  choose hm m hm' _ _ using (by simpa using exists_kType_multiplicity <| hν ·); let t γ : ℂ :=
    s γ * m γ
  have ha γ : ⟪L (X γ), L h⟫_ℂ = D.1.sum fun β c ↦ c * t (-β + γ) := by
    simp [h, inner_smul_right_eq_smul, ← by simpa [pair hd] using
      (innerSL ℂ (L (X γ)) ∘L L).integral_comp_comm hI]; simp [X, L, t, ψ, ← hm',
      mul_left_comm (l.formalDegree : ℂ), integral_finsetSum, ((hm _).const_mul _).const_mul]
  have ⟨Z, hZ⟩ : ∃ Z, mapRingHom _ (castRingHom ℂ) Z = D := ⟨(∏ a, ∏ b ∈ _,
    (.single (Pi.single a 1) 1 - .single (Pi.single b 1) 1)) ^ N, by simp; rfl⟩
  let a := Finsupp.ofSupportFinite (⟪L <| e ·, L h⟫_ℂ) (((o.inner_products_summable (L h)
    ).tendsto_cofinite_zero.eventually_lt_const one_pos).subset fun i ↦ by
    simp [e, ha, ← hZ, t]; exact_mod_cast one_le_abs)
  let A := innerSLFlip ℂ (L (h - a.lift _ ℂ _ e)) ∘SL L
  have k i : A (e i) = 0 := by simpa [A] using! (o.inner_right_finsupp a i).symm.trans
                                 (inner_sum ..)
  have eq := toLp_injective _ (L.sub_mem_ker_iff.1 (inner_self_eq_zero.1 (sub_mem ((mem_of_closed'
    A.isClosed_ker).2 fun r q ↦ (denseRange_torusEval.exists_dist_lt (h.comp (c 1)) q).elim fun p
    o ↦ ⟨Φ (Vc * (card W : ℝ)⁻¹ • p), by clear * - k z hν; simp_all [Φ, X, e], (dist_lt_iff q).2 (by
    erw [← bv ·, av, hh, dist_comm]; simp_rw [map_sum, ← torusEval_comp_perm,
      AlgHom.map_smul_of_tower]; exact (convex_ball ..).sum_mem (by simp) (by simp) fun w _ ↦
      apply_comp_perm_of_conj_invariant _ w.2 hh ▸ mem_ball'.2 ((dist_lt_iff q).1 o _))⟩)
    (by simp [k]))))
  refine ⟨a.lift _ ℂ _ (alternant ε <| ·.1 + δ), by simp +contextual [IsWeylAntisymm,
    isWeylAntisymm_alternant _, mul_left_comm (a _)], fun x ↦ ?_, t, by simp [↓← ha,
    e, *], by simp [t, hg.isKDominant_lowestKType, *],
    fun γ ↦ .intro (ν γ + δ) ∘ by simp +contextual [t, ↓ac, *]⟩; trans torusEval x Vc * h (c 1 x)
  simp [e, *]; ac_rfl; simp [h, hI, hd]; simp [c, ψ, field]
```
