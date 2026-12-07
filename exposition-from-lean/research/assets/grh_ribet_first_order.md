---
type: lemma
title: "Ribet’s first-order lemma with a valuation bound"
status: draft
source:
  kind: note
depends_on: [grh_exists_rows_add_val_det_le, grh_mem_of_forall_form_eq_zero, grh_exists_mem_fitting_ideal_block, grh_sup_smul_top_le, grh_exists_ribet_element_cramer]
uses_definitions: [lib_fitting_ideal, grh_dvr, grh_is_trace_ideal, grh_ribet_normaliser, grh_obeying_cocycles, grh_has_triangle_cost, grh_is_ribet_element, grh_forms_mod]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ribet_first_order"
  module: "New.Selmer.RibetFirstOrder"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RibetFirstOrder.lean"
  lines: "91-245"
  statement_hash: "f0c0eb362311"
  proof_hash: "b0c62f44b4e7"
---

## Statement

Let $`O`$ be a [discrete valuation ring](../definitions/grh_dvr.md), let $`L`$ be a commutative $`O`$-algebra with structure map $`\iota`$, and write $`v=\mathrm{ord}_O`$ for the normalized additive valuation with values in $`\mathbb N\cup\{\infty\}`$ and $`v(0)=\infty`$. Let $`G`$ be a group, let $`Y,\sigma,J`$ be finite sets, and equip $`J`$ with a linear order. Let $`u_x:G\to\mathrm{Mat}_{\sigma}(O)`$ be a multiplicative monoid homomorphism for each $`x\in Y`$. Let $`S`$ be an $`O`$-subalgebra of the ring of functions $`Y\to L[X_j:j\in J]`$, and let $`\mathcal J`$ be an $`S`$-submodule of that ring. Write $`\mathrm C`$ for the inclusion of coefficients as constant polynomials.

Let $`r`$ be a finite index set, let $`t`$ be a nonzero natural number, and fix a bijection $`\epsilon:r\sqcup\mathrm{Fin}(t)\to\sigma`$, where $`\mathrm{Fin}(t)=\{0,\ldots,t-1\}`$. Fix $`\mathcal X\subseteq Y`$, $`\pi\in\mathcal X`$, multiplicative monoid homomorphisms $`\rho_x:G\to\mathrm{Mat}_r(O)`$ for $`x\in\mathcal X`$, and multiplicative monoid homomorphisms $`\xi_e:G\to O`$ for $`e\in\mathrm{Fin}(t)`$, with $`\xi_0=1`$. For every $`x\in\mathcal X`$ and $`g\in G`$, assume that $`u_x(g)`$ is the reindexing by $`\epsilon`$ of $`\mathrm{diag}(\rho_x(g),(\xi_e(g))_e)`$. Assume that the $`O`$-span of $`\rho_\pi(G)`$ is all of $`\mathrm{Mat}_r(O)`$. Let $`\gamma:\mathcal X\to G`$ and $`y:\mathcal X\to O`$ satisfy, for every $`x\in\mathcal X`$, the conditions $`\rho_x(\gamma(x))=y(x)I`$, $`y(x)-1\in O^\times`$, and $`\xi_e(\gamma(x))=1`$ for every $`e`$.

Let $`p\in O`$ be nonzero, let $`\tau,\phi:J\times\{\mathrm{false},\mathrm{true}\}\to G`$, and let $`\varepsilon_j\in O[T]`$ for $`j\in J`$. Assume that $`S`$ contains each constant family $`x\mapsto X_j`$ and every family $`x\mapsto\mathrm C(\iota([T^m]\mathrm{charpoly}(u_x(g))))`$ for $`g\in G`$ and $`m\in\mathbb N`$. For every $`g\in G`$, assume that $`\mathcal J`$ contains $`x\mapsto\mathrm C(\iota(p\mathrm{tr}(u_x(g))))`$ and, for every $`k=(j,b)\in J\times\{\mathrm{false},\mathrm{true}\}`$, the family

```math
x\longmapsto\mathrm C\!\left(\iota\left(\mathrm{tr}((u_x(\tau(k))-I)u_x(g))\right)\right)-X_j\mathrm C\!\left(\iota\left(\mathrm{tr}\left((((T-1)\varepsilon_j)(u_x(\phi(k))))u_x(g)\right)\right)\right).
```

Here and below, evaluation at a matrix sends constant coefficients to scalar matrices. Assume that $`p\mid\varepsilon_j(\xi_e(\phi(k)))-1`$ for every $`e`$ and $`k=(j,b)`$. Fix $`a\in G`$ and $`C\in O`$ with $`\prod_{k\in\mathrm{Fin}(t),\ k\ne e}(\xi_e(a)-\xi_k(a))\mid C`$ for every $`e`$. Fix an order-preserving map $`\mathrm{ty}:J\to\mathrm{Fin}(t)`$ and a nonzero $`p_0\in O`$. Let $`n:G\to\mathbb N`$ be finitely supported and let $`\beta:Y\to L`$ satisfy, for every $`x\in Y`$,

```math
\beta(x)=\iota\!\left(\det\!\left((u_x(\gamma(\pi)a)-I)-y(\pi)(u_x(a)-I)+p_0C\sum_{g\in G}n(g)(u_x(g)-I)\right)\right).
```

For a matrix representation $`\alpha`$ with index set $`d`$ and $`q\in O`$, write $`\mathcal C(\alpha,q)`$ for the submodule of functions $`c:G\to(O/qO)^d`$ satisfying $`c(gh)=c(g)+\alpha(g)c(h)`$ and the following linear relations. For every finitely supported $`\theta:G\to O`$ such that $`\sum_g\theta(g)(u_x(g)-I)=0`$ for every $`x\in Y`$, require $`\sum_g\theta(g)c(g)=0`$. Assume that $`b_0\in\mathbb N\cup\{\infty\}`$ satisfies $`b_0< v(p_0)`$ and that the submodule of $`\mathcal C(\rho_\pi,p_0)`$ consisting of functions that vanish on the image of $`\tau`$ and at $`\gamma(\pi)`$ has $`O`$-module length at most $`b_0`$.

Let $`W`$ be a finite set, with $`\delta:W\to G`$ and $`o_w\in O[T]`$ for $`w\in W`$. Assume that $`\xi_e(\delta(w))=1`$ for every $`w,e`$, and that $`(o_w(T)(T-1))(u_x(\delta(w)))=0`$ for every $`w\in W`$ and $`x\in Y`$. Fix a finite subset $`s\subseteq G`$ and bounds $`b_e\in\mathbb N\cup\{\infty\}`$ for $`e\in\mathrm{Fin}(t)`$. Put $`I_e=\{j\in J:\mathrm{ty}(j)=e\}`$. Assume that for every $`e`$ and every $`O`$-submodule $`Z\subseteq(G\to O/pO)`$ with the following properties for every $`c\in Z`$,

- $`c\in\mathcal C(\xi_e,p)`$, where the scalar character is regarded as a matrix representation indexed by a singleton,
- $`c(\delta(w))=0`$ for all $`w\in W`$,
- for every $`m\in O/pO`$, if $`c(g)=(\xi_e(g)-1)m`$ for all $`g\in G`$, then $`(\xi_e(a)-1)c(g)=0`$ for all $`g\in G`$,

  the restriction of $`Z`$ to $`s`$ is injective and the following length and relation conditions hold. There exists a subset $`D\subseteq G`$ such that, writing $`Z_D=\{c\in Z:c|_D=0\}`$, both conditions below hold.

- For every $`j\in I_e`$ and $`c\in Z_D`$, suppose that for every $`i< j`$ the two $`\tau`$-values of $`c`$ at $`i`$ agree and that the two $`\phi`$-values of $`c`$ at $`i`$ also agree whenever $`i\in I_e`$. Then $`C\,c(\tau(j,\mathrm{true}))=C\,c(\tau(j,\mathrm{false}))`$.
- For every submodule $`Q\subseteq Z_D`$ whose elements vanish on the image of $`\tau`$ and have equal $`\phi`$-values at $`(j,\mathrm{true})`$ and $`(j,\mathrm{false})`$ for every $`j\in I_e`$, one has $`\mathrm{length}_O(Z/Z_D)+\mathrm{length}_O(Q/\{c\in Q:Cc=0\})\le b_e`$.

Then there exists $`c_*\in O`$ such that $`\beta^{\mathrm C}:x\mapsto\mathrm C(\beta(x))`$ lies in $`S`$ and there is $`f\in S`$ with $`f\beta^{\mathrm C}\in\mathcal J`$. For every $`x\in\mathcal X`$, one has $`\beta(x)=0`$ and every coefficient of $`f(x)`$ at a proper monomial divisor of $`\prod_{j\in J}X_j`$ is zero. The coefficient of $`\prod_{j\in J}X_j`$ in $`f(\pi)`$ is $`\iota(c_*)`$, and

```math
v(c_*)\le b_0+\left(\sum_{e\in\mathrm{Fin}(t)}b_e+t\left(\sum_{w\in W}v(o_w(1))+2|s|\,v(C)\right)+(|J|+1)v(C)\right).
```

The bound uses extended natural arithmetic, including $`0\cdot\infty=0`$. Empty sums and products have their usual values $`0`$ and $`1`$.

## Proof

Put $`\Lambda=O[X_j:j\in J]`$ and $`A=\Lambda[G]`$. Denote the basis element of $`A`$ at $`g`$ by $`U_g`$. Extend $`u_x`$ to a $`\Lambda`$-algebra map $`\chi_x:A\to\mathrm{Mat}_\sigma(\Lambda)`$ for each $`x\in Y`$. Extend $`\rho_x`$ to $`\psi_x:A\to\mathrm{Mat}_r(\Lambda)`$ for $`x\in\mathcal X`$, and extend $`\xi_e`$ to $`\eta_e:A\to\Lambda`$. Since the block identity holds on every $`U_g`$ and each map is $`\Lambda`$-linear, it holds on all of $`A`$. In particular, for $`x\in\mathcal X`$ and $`h\in A`$, $`\chi_x(h)`$ has blocks $`\psi_x(h)`$ and the diagonal entries $`\eta_e(h)`$ in the indexing given by $`\epsilon`$. Write $`\bar\iota:\Lambda\to L[X_j:j\in J]`$ for the map induced by $`\iota`$.

For each $`x\in\mathcal X`$, the element $`(y(x)-1)^{-1}(y(x)-U_{\gamma(x)})`$ maps to zero under $`\psi_x`$ and to $`1`$ under every $`\eta_e`$. Take their product $`k`$ in any fixed order. Thus $`\psi_x(k)=0`$ for all $`x\in\mathcal X`$ and $`\eta_e(k)=1`$ for all $`e`$. For each $`e`$, choose $`d\in O`$ with $`C=d\prod_{l\ne e}(\xi_e(a)-\xi_l(a))`$ and set

```math
q_e=d\prod_{l\ne e}(U_a-\xi_l(a)).
```

Evaluating the product gives $`\eta_e(q_e)=C`$ and $`\eta_l(q_e)=0`$ for $`l\ne e`$. This construction uses divisibility even when $`C=0`$.

The $`O`$-submodule generated by the families $`(u_x(g)-I)_{x\in Y}`$ lies in a finite free $`O`$-module. Since a DVR is Noetherian, this submodule has finitely many generators, and expressing those generators as combinations of the original families gives a finite subset $`s_0\subseteq G`$ whose families already span. Put $`F=W\sqcup s_0\sqcup s`$, and define $`g_i\in G`$ for $`i\in F`$ by $`\delta`$ on $`W`$ and by the inclusions on the other summands. Choose $`z_g\in O^F`$ for each $`g\in G`$ such that

```math
\sum_{i\in F}(z_g)_i(u_x(g_i)-I)=u_x(g)-I\qquad(x\in Y).
```

View $`O^F`$ inside $`A^F`$ by the scalar inclusion. Use $`\mathbf e_i`$ for the corresponding coordinate vector, and put $`V(h)=\sum_i h_i(U_{g_i}-1)`$ for $`h\in A^F`$. This is left $`A`$-linear. Set $`\gamma_*=\gamma(\pi)`$ and $`y_*=y(\pi)`$ and put

```math
\omega=z_{\gamma_*a}-y_*z_a+p_0C\sum_g n(g)z_g.
```

In particular, $`\bar\iota(\det\chi_x(V\omega))=\mathrm C(\beta(x))`$ for every $`x\in Y`$.

Let $`P`$ be the left $`A`$-span in $`A`$ of all $`h`$ such that $`x\mapsto\bar\iota(\mathrm{tr}(\chi_x(h)\chi_x(U_g)))`$ belongs to $`\mathcal J`$ for every $`g\in G`$. Define the left $`A`$-submodule

```math
N=V^{-1}\bigl(P+(\ker\eta_0)V(\omega)\bigr)\subseteq A^F.
```

If $`\chi_x(Vh)=0`$ for all $`x\in Y`$, then $`h\in N`$ by the definition of $`P`$. In particular, $`N`$ contains the vectors

```math
z_{gh}-z_g-U_g z_h,\qquad z_{g_i}-\mathbf e_i,\qquad\sum_g\theta(g)z_g
```

for all $`g,h\in G`$, all $`i\in F`$, and all finitely supported $`\theta:G\to O`$ such that $`\sum_g\theta(g)(u_x(g)-I)=0`$ for every $`x\in Y`$. The first membership follows from $`u_x(gh)-I=(u_x(g)-I)+u_x(g)(u_x(h)-I)`$. The other two follow from the defining identities for $`z_g`$. Also, for $`k'=(j,b)`$ the trace relations give

```math
z_{\tau(k')}-X_j\varepsilon_j(U_{\phi(k')})z_{\phi(k')}\in N,\qquad pA^F\subseteq N.
```

For the first inclusion, applying $`\chi_xV`$ gives the difference $`u_x(\tau(k'))-I-X_j\varepsilon_j(u_x(\phi(k')))(u_x(\phi(k'))-I)`$, whose trace against $`u_x(g)`$ gives the stated generator condition for $`P`$. For the second, the trace condition for $`p\mathrm{tr}(u_x(g))`$ puts $`p\cdot1`$ in $`P`$ and hence $`pV(h)\in P`$ for every $`h`$. Finally, $`(U_g-1)\omega\in N`$ because $`\eta_0(U_g-1)=0`$.

Let $`\psi_0:A\to\mathrm{Mat}_r(O)`$ denote $`\psi_\pi`$ followed by specialization of the variables to zero. It is surjective since its image contains $`\rho_\pi(G)`$ and is an $`O`$-submodule. Consider $`w\in((O/p_0O)^r)^F`$ with $`\sum_i\psi_0(h_i)w_i=0`$ for every $`h\in N`$. Define $`\ell(m)=\sum_i m_iw_i`$ for $`m\in O^F`$ and $`c(g)=\ell(z_g)`$. The first and third relations above give the $`\rho_\pi`$-cocycle identity and the defining linear relations for $`c`$. Specializing the $`\tau`$-relation gives $`c(\tau(k'))=0`$ for every $`k'`$. To check vanishing at $`\gamma_*`$, evaluate the annihilation condition on the vector in $`N`$ given by

```math
(U_{\gamma_*}-1)\bigl(\omega-(z_{\gamma_*a}-z_{\gamma_*}-U_{\gamma_*}z_a)\bigr)
=(U_{\gamma_*}-1)\left(z_{\gamma_*}+(U_{\gamma_*}-y_*)z_a+p_0C\sum_g n(g)z_g\right).
```

Under $`\psi_0`$ the factor $`U_{\gamma_*}-y_*`$ is zero, and $`p_0`$ acts by zero on the coefficient module. Thus $`(y_*-1)c(\gamma_*)=0`$, so $`c(\gamma_*)=0`$. By $`z_{g_i}-\mathbf e_i\in N`$, $`w_i=c(g_i)`$ for every $`i`$. The module of such $`w`$ is therefore contained in the image of the length-bounded cocycle module under $`c\mapsto(c(g_i))_i`$. By the length bound for submodules of a linear image, that image has length at most $`b_0`$. Apply [the block determinant valuation bound from the length of an annihilator](grh_exists_rows_add_val_det_le.md) with $`\psi_0`$, $`N`$, $`p_0`$, and this image. The surjectivity, annihilator inclusion, length bound, and strict inequality $`b_0< v(p_0)`$ give an $`F\times F`$ matrix $`B_0`$ over $`A`$, with rows in $`N`$, such that

```math
v\bigl(\det(\psi_0(B_0))\bigr)\le b_0.
```

Here a matrix obtained by applying a matrix-valued representation to each entry is viewed as an ordinary matrix of blocks.

For each $`e`$, let $`E_e:A^F\to\Lambda^{s_0\sqcup s}`$ apply $`\eta_e`$ to the coordinates and retain the $`s_0`$ and $`s`$ coordinates. We record how the hypothesis on scalar cocycles applies to this map. Let $`D_e:\Lambda^{s_0\sqcup s}\to\Lambda^U`$ be any $`\Lambda`$-linear map with $`U`$ finite. Let $`K`$ be a $`\Lambda`$-submodule containing $`D_eE_e(N)`$, and write $`\Phi=D_eE_e|_{O^F}`$. Take the [module of reduced forms](../definitions/grh_forms_mod.md) $`Z=\mathcal M_p(\Phi,z,K)`$ of functions $`c(g)=\Psi(z_g)`$ for $`O`$-linear maps $`\Psi:O^F\to O/pO`$ vanishing on $`\Phi^{-1}(K)`$. This is that definition with a single coordinate. Whenever two vectors have the same image under $`D_eE_e`$ and one of them lies in $`N`$, the other vector, if in $`O^F`$, is killed by $`\Psi`$. Apply this observation to the cocycle and linear relations in $`N`$, evaluating $`U_g`$ as $`\xi_e(g)`$. It gives $`c\in\mathcal C(\xi_e,p)`$. The relation $`z_{\delta(w)}-\mathbf e_w\in N`$ gives $`c(\delta(w))=0`$ because $`E_e`$ drops the $`W`$ coordinates. The relation $`(U_g-1)\omega\in N`$ gives

```math
(\xi_e(g)-1)\Psi(\omega)=0\qquad(g\in G).
```

Suppose $`c(g)=(\xi_e(g)-1)m`$ for every $`g`$. Writing $`R_e'=\sum_g n(g)(\xi_e(g)-1)`$, the definition of $`\omega`$ and $`\xi_e(\gamma_*)=1`$ give

```math
\Psi(\omega)=\bigl((1-y_*)(\xi_e(a)-1)+p_0C R_e'\bigr)m.
```

If $`\xi_e(a)-1=0`$, the desired annihilation of $`c`$ is immediate. Otherwise $`e\ne0`$, so the factor with index $`0`$ in the divisibility hypothesis gives $`C=(\xi_e(a)-1)d`$ for some $`d\in O`$. Now $`1-y_*+p_0dR_e'`$ is a unit. Indeed, $`1-y_*`$ is a unit and $`p_0`$ is in the maximal ideal since $`v(p_0)>b_0\ge0`$. Substituting the expression for $`\Psi(\omega)`$ in the last annihilation relation and canceling this unit proves $`(\xi_e(a)-1)c(g)=0`$ for every $`g`$. Thus the hypothesis on scalar submodules supplies both that $`Z`$ [has triangle cost](../definitions/grh_has_triangle_cost.md) at most $`b_e`$ for $`I_e`$ and $`C`$, and injectivity of restriction to $`s`$ for this $`Z`$.

First use this conclusion with $`D_e`$ the projection onto $`s_0`$ and $`K=D_eE_e(N)`$. For $`g\in s`$, the coordinate relation for the copy of $`g`$ in $`s`$ shows $`\Phi(z_g)\in K`$. Hence every $`\Psi`$ occurring in $`\mathcal M_p(\Phi,z,K)`$ gives a function zero on $`s`$, so its function is zero on $`G`$. In particular all these $`\Psi`$ kill $`z_{g_i}`$ for $`i`$ in the $`s_0`$ summand. Also $`\Phi(p m)\in K`$ for every $`m\in O^F`$ by $`pA^F\subseteq N`$. By [the detection of membership in a preimage by linear forms modulo a principal ideal](grh_mem_of_forall_form_eq_zero.md), $`\Phi(z_{g_i})\in K`$. The relation at $`i`$ now puts the $`i`$th standard basis vector in $`K`$. Choose $`m_{e,i}\in N`$ with evaluated $`s_0`$ coordinates equal to that vector.

For every $`i\in s_0`$, construct a row $`\nu_i\in N`$ whose evaluated $`s_0`$ coordinates are the $`i`$th basis vector for every $`e`$ at once. Start with the zero row. Given a row $`h`$ that works for the characters treated so far, add

```math
\sum_{j\in s_0}(\mathbf 1_{j=i}-h_j)m_{e,j}
```

for the next character $`e`$, where $`h_j`$ uses the $`s_0`$ coordinates and the coefficients multiply on the left in $`A`$. At every earlier character the evaluated coefficients of this correction vanish. At $`e`$ itself the evaluations of the $`m_{e,j}`$ on $`s_0`$ are the standard basis, so the correction gives the desired row. This constructs the $`\nu_i`$ by finite induction.

For each $`e`$, let $`R_e`$ be the $`s_0\times s`$ matrix of the $`s`$ coordinates of $`\nu_i`$ after applying $`\eta_e`$. Now take $`D_e(v_0,v_s)=v_s-v_0R_e`$ and set $`K_e^0=D_eE_e(N)`$. Define $`H=\prod_{j\in J}X_j`$, $`H_e=\prod_{j\in I_e}X_j`$, and $`H_{< e}=\prod_{\mathrm{ty}(j)< e}X_j`$. Let $`\mathfrak q\subseteq\Lambda`$ consist of polynomials whose coefficients at all monomial divisors of $`H`$ are zero. This is the ideal of polynomials supported on the complement of the lower set of exponent vectors bounded by that of $`H`$. Indeed a monomial outside that lower set remains outside it upon multiplication by any monomial. Put

```math
K_e=K_e^0+(\mathfrak q:(H_{< e}))\Lambda^s.
```

With $`\Phi=D_eE_e|_{O^F}`$ and $`K=K_e`$, the scalar submodule argument gives the triangle cost for $`\mathcal M_p(\Phi,z,K_e)`$. The remaining hypotheses of [the Fitting ideal bound under a triangular cost hypothesis](grh_exists_mem_fitting_ideal_block.md) hold as follows. First, $`\Phi(p m)\in K_e`$ for every $`m\in O^F`$. For the copy of $`g\in s`$ in $`F`$, the coordinate relation gives $`\Phi(z_g)-\mathbf e_g\in K_e^0`$ because $`D_e`$ sends a pure $`s`$ basis vector to itself. For $`k'=(j,b)`$, applying $`D_eE_e`$ to the trace relation gives $`\Phi(z_{\tau(k')})-X_j\varepsilon_j(\xi_e(\phi(k')))\Phi(z_{\phi(k')})\in K_e^0`$. Since $`\varepsilon_j(\xi_e(\phi(k')))-1`$ is a multiple of $`p`$, the relation remains in $`K_e^0`$ with that evaluation replaced by $`1`$. Finally, if $`i< j`$ and $`j\in I_e`$, monotonicity gives either $`i\in I_e`$ or $`\mathrm{ty}(i)< e`$. In the latter case $`X_iH_{< e}`$ has a squared factor $`X_i`$ and lies in $`\mathfrak q`$, so $`X_i\Lambda^s\subseteq K_e`$.

The block Fitting bound therefore gives $`\Gamma_e\in\Lambda`$ with

```math
v(\Gamma_e(0))\le b_e+(|I_e|+|s|)v(C),\qquad \Gamma_eH_e\in\mathrm{Fitt}_0(\Lambda^s/K_e).
```

Here $`0`$ means specialization of all variables to zero, and $`\mathrm{Fitt}_0`$ is the [Fitting ideal](../library/eisenbud_commutative_algebra/definitions/lib_fitting_ideal.md). By [the Fitting ideal containment after adjoining](grh_sup_smul_top_le.md) $`IR^s`$, write $`\Gamma_eH_e=d_e+\zeta_e`$ with $`d_e\in\mathrm{Fitt}_0(\Lambda^s/K_e^0)`$ and $`\zeta_eH_{< e}\in\mathfrak q`$. The Fitting ideal is generated by determinants of matrices with rows in $`K_e^0`$. Choose a finite expansion $`d_e=\sum_l w_{e,l}\det B_{e,l}`$ with $`w_{e,l}\in\Lambda`$ and each row of $`B_{e,l}`$ in $`K_e^0`$. For each such row at $`g\in s`$, choose $`h_{e,l,g}\in N`$ projecting under $`D_eE_e`$ to that row. Expanding the difference of two ordered products yields

```math
H\prod_e\Gamma_e-\prod_e d_e
=\sum_e\left(\prod_{l< e}\Gamma_l H_l\right)\zeta_e\left(\prod_{l>e}d_l\right)\in\mathfrak q.
```

In fact the earlier factors in each term contain $`H_{< e}`$, so the term belongs to $`\mathfrak q`$ by the defining membership of $`\zeta_e`$.

For each tuple $`\lambda=(l_e)_e`$ of indices in the finite expansions, form an $`F\times F`$ matrix $`M_\lambda`$ with rows indexed by $`W,s_0,s`$ respectively given by

```math
o_w(U_{\delta(w)})\mathbf e_w,\qquad \nu_i,\qquad\sum_e q_e h_{e,l_e,g}.
```

The first kind of row belongs to $`N`$ because its image under $`\chi_xV`$ is $`(o_w(T)(T-1))(u_x(\delta(w)))=0`$ for every $`x\in Y`$. The other rows belong to $`N`$ by construction and left $`A`$-linearity. Put $`A_*=(\prod_w o_w(1))C^{|s|}`$. Applying $`\eta_e`$ entrywise to $`M_\lambda`$ yields a top row of blocks with diagonal block $`\mathrm{diag}(o_w(1))`$ and zero off that block. After taking its determinant factor, the remaining $`s_0\sqcup s`$ block matrix has top blocks $`I,R_e`$. Its bottom blocks are $`C`$ times the corresponding evaluated coordinates of the chosen lifts $`h_{e,l_e,g}`$, since only $`q_e`$ evaluates to $`C`$ and the other $`q_l`$ evaluate to zero. Subtracting the product of the lower-left and upper-right blocks from the lower-right block gives $`C B_{e,l_e}`$ by the definition of $`D_e`$. The two block determinant identities, for a block lower triangular matrix and for a block matrix with identity upper-left block, give

```math
\det(\eta_e(M_\lambda))=A_*\det B_{e,l_e}.
```

The determinant of a zero-size matrix is $`1`$, so this argument applies to empty summands as well.

Invoke [Ribet's trace element from a block Cramer identity](grh_exists_ribet_element_cramer.md) for the representations $`\chi_x`$, the map $`V`$, the column vector $`\omega`$, and $`\ker\eta_0`$ as the submodule used in its row condition. In this application the coefficient ring of the group algebra is $`\Lambda`$ and the target coefficient ring is $`L[X_j:j\in J]`$. The scalar map $`\Lambda\to S`$ exists by the variable membership in the trace hypothesis, and its composite with the inclusion is the constant-family map arising from $`\bar\iota`$. The required characteristic-polynomial coefficients belong to $`S`$ by the same trace hypothesis and compatibility of characteristic polynomials with coefficient maps. The index set $`\sigma`$ is nonempty since $`t>0`$ and $`\epsilon`$ is a bijection. The required determinant input is exactly the identity for $`\chi_x(V\omega)`$ established above. The Cramer lemma gives $`\beta^{\mathrm C}\in S`$. For each tuple $`\lambda`$ use the lemma with the group-algebra element and row matrix

```math
h_\lambda=k\left(\prod_e w_{e,l_e}\right)q_0,\qquad B_\lambda=B_0+k(M_\lambda-B_0).
```

Each row of $`B_\lambda`$ lies in $`N`$, which is precisely the row condition after applying $`V`$. The lemma gives $`f_\lambda\in S`$ with $`f_\lambda\beta^{\mathrm C}\in\mathcal J`$. Its evaluation formula applies at every $`x\in\mathcal X`$. Indeed, for $`m\in\ker\eta_0`$, the large block of $`\chi_x(mh_\lambda)`$ vanishes because $`\psi_x(k)=0`$. Every character block with index other than $`0`$ vanishes by $`q_0`$, and the block with index $`0`$ vanishes by $`m\in\ker\eta_0`$. Thus the formula reads $`f_\lambda(x)=\bar\iota(\det(\chi_x(B_\lambda))\mathrm{tr}(\chi_x(h_\lambda)))`$.

For $`x\in\mathcal X`$, write $`D_x=\det(\psi_x(B_0))\in\Lambda`$. In the large block, $`B_\lambda`$ evaluates to $`B_0`$ under $`\psi_x`$, and in every character block it evaluates to $`M_\lambda`$ under $`\eta_e`$. Simultaneously permuting the block matrix's row and column indices groups those evaluations into diagonal blocks, so its determinant is $`D_x\prod_e\det(\eta_e(M_\lambda))`$. The trace of $`\chi_x(h_\lambda)`$ is $`C\prod_e w_{e,l_e}`$, since only the trivial-character block can contribute. Taking $`f=\sum_\lambda f_\lambda`$ and distributing the finite product of determinant sums now gives $`f\in S`$, $`f\beta^{\mathrm C}\in\mathcal J`$, and

```math
f(x)=\bar\iota\left(D_x C A_*^t\prod_e d_e\right)\qquad(x\in\mathcal X).
```

The product congruence modulo $`\mathfrak q`$ shows that the coefficients at monomial divisors of $`H`$ agree with those of $`\bar\iota(D_x C A_*^t H\prod_e\Gamma_e)`$. Hence the proper-divisor coefficients vanish, and the coefficient of $`H`$ at $`\pi`$ is $`\iota(c_*)`$ for

```math
c_*=D_\pi(0) C A_*^t\prod_e\Gamma_e(0)\in O.
```

Also, for each $`x\in\mathcal X`$, the trivial-character column of every $`u_x(g)-I`$ is zero in the reindexed basis. The matrix defining $`\beta(x)`$ has that zero column, so $`\beta(x)=0`$.

Specialization commutes with the determinant, so $`D_\pi(0)=\det(\psi_0(B_0))`$. Using the additive valuation of a finite product, its bound, and the bounds for $`\Gamma_e(0)`$, we obtain

```math
\begin{aligned}
v(c_*)&\le b_0+v(C)+t\left(\sum_w v(o_w(1))+|s|v(C)\right)+\sum_e\left(b_e+(|I_e|+|s|)v(C)\right)\\
&=b_0+\left(\sum_e b_e+t\left(\sum_w v(o_w(1))+2|s|v(C)\right)+(|J|+1)v(C)\right).
\end{aligned}
```

The last equality uses the partition of $`J`$ by the fibers $`I_e`$. The valuation product identity holds also for zero factors in extended natural arithmetic, so the calculation covers all the allowed zero values and empty index sets.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RibetFirstOrder.lean#L91-L245)

```lean
/-- Ribet's lemma to first order: on 𝓧, u_x is a block plus characters ξ_e, ξ_0 = 1; β_x is the
determinant of the combination `ribetNormaliser` of the u_x(g) − 1. Some f in S has fβ ∈ 𝒥; on 𝓧,
β = 0 and f has no term properly dividing ∏X_j; that coefficient at π has valuation ≤ b₀ + Σ
b_e + explicit losses.

Ribet's method with congruent blocks and tied auxiliary primes. -/
lemma ribet_first_order [DVR O] [Fintype Y] [Fintype J] [LinearOrder J] {r : Type} [Fintype r] {t}
  [NeZero t] ϵ {𝓧 : Set Y} π (ρ : 𝓧 → G →* Matrix r r O) {ξ : Fin t → G →* O} (ξ₀ : ξ 0 = 1)
  (hu : ∀ (x : 𝓧) g, u x g = reindex ϵ ϵ (fromBlocks (ρ x g) 0 0 (diagonal (ξ · g)))) (hρ : span O
  (.range (ρ π)) = ⊤) {γ : 𝓧 → G} {y : 𝓧 → O} (h₀ : ∀ x, ρ x (γ x) = y x • 1) (hy : ∀ x, IsUnit
  (y x - 1)) (hγ : ∀ x e, ξ e (γ x) = 1) {p τ φ ε C p₀ n b₀} (hp : p ≠ 0) (h𝒥 : IsTraceIdeal 𝒥 (u ·)
  p τ φ Prod.fst ε) (hε : ∀ e k, p ∣ (ε k.1).eval (ξ e (φ k)) - 1) a (hC : ∀ e, ∏ k ∈ {e}ᶜ, (ξ e a -
  ξ k a) ∣ C) (ty : J →o _) (hp₀ : p₀ ≠ 0) {β : _ → _} (hβ : ∀ x, β x = algebraMap O L
  (Finsupp.linearCombination O (u x · - 1) (ribetNormaliser (γ π) a (y π) (p₀ * C) n)).det) (hlt :
  b₀ < addVal O p₀) (hb₀ : length O ↥(obeyingCocycles u (ρ π) p₀ ⊓ .pi (.range τ) ⊥ ⊓
  (LinearMap.proj (γ π)).ker) ≤ b₀) [Fintype W] {δ : W → G} {o : W → _} (hδ : ∀ v e,
  ξ e (δ v) = 1) (hH : ∀ v x, Polynomial.aeval (u x (δ v)) (o v * (.X - 1)) = 0) {s} {b : _ →
  _} (hb : ∀ e Z, (∀ c ∈ Z, c ∈ obeyingCocycles u ((scalar Unit).1.comp (ξ e)) p ∧
  (∀ v, c (δ v) = 0) ∧ ∀ m, (∀ g, c g = (ξ e g - 1) • m) → ∀ g, (ξ e a - 1) • c g = 0) →
  HasTriangleCost Z τ φ {j | ty j = e} C (b e) ∧ ∀ c ∈ Z, (∀ g ∈ s, c g = 0) → c = 0) : ∃ c,
  IsRibetElement 𝒥 β π (algebraMap O L c) ∧ addVal O c ≤ b₀ + (∑ e, b e + t * (∑ v, addVal O
  (Polynomial.eval 1 (o v)) + 2 * #s * addVal O C) + (Fintype.card J + 1) * addVal O C) := by
  let Λ := MvPolynomial J O
  let U := of Λ G
  let κ := Algebra.ofId O Λ
  let μ := κ.mapMatrix (m := σ)
  let χ x := (lift Λ ..) (μ.1.1.comp (u x))
  let ψ x := (lift Λ ..) (κ.mapMatrix.1.1.comp (ρ x))
  let η e := (lift Λ ..) (κ.1.1.comp (ξ e))
  have hη e g : η e (U g) = .C _ := lift_of ..
  obtain ⟨k, hk', hk⟩ := univ.induction_on (motive := (∃ k, (∀ e, η e k = 1) ∧ ∀ x ∈ ·, ψ x k = 0))
    ⟨1, by simp⟩ fun x _ _ ⟨k, h', h⟩ ↦ (hy x).exists_left_inv.elim fun z e ↦ ⟨k * z • (κ (y x)
    • 1 - U (γ x)), by simpa [h', hη, hγ, κ, Λ] using congr(κ $e), by
    simp +contextual [h]; simp +zetaDelta [h₀, smul_one_eq_diagonal]⟩
  choose q hq using fun e ↦ show ∃ q, ∀ k, η k q = ite (k = e) (.C C) 0 from (hC e).elim fun w h ↦
    ⟨w • Polynomial.aeval (U a) (Lagrange.nodal {e}ᶜ (κ <| ξ · a)), fun k ↦ by split <;> simp [κ, Λ,
    mul_comm, Lagrange.nodal, -aeval_eq_sum_range, ← aeval_algHom_apply, prod_eq_zero (i := k), *]⟩
  obtain ⟨⟨s₀, h₁⟩, _⟩ := ((fg_iff_compact _).1 .of_finite).exists_finset_of_le_iSup
    (fun g ↦ O ∙ (u · g - 1)) le_rfl, ϵ.symm.nonempty
  let x : W ⊕ s₀ ⊕ s → G := δ ⊕ᵥ ((↑) ⊕ᵥ (↑))
  let T := Fintype.linearCombination O fun i ↦ (u · (x i) - 1)
  choose z hz using by simpa using h₁.trans (c := T.range) (by
    simp [T]; exact (subset_span ⟨inr <| inl ⟨·, ·⟩, rfl⟩))
  let V := Fintype.linearCombination Λ[G] (U ∘ x - 1)
  let v {ι} := (LinearMap.toSpanSingleton O _ (U 1)).compLeft ι
  have hU y g : χ y (U g) = _ := lift_of ..
  have hv y m : χ y (V (v m)) = μ (T m y) := by simp [V, v, T, hU, Fintype.linearCombination]
  let ω := Finsupp.linearCombination O z (ribetNormaliser (γ π) a (y π) (p₀ * C) n)
  let N := Submodule.comap V (span _ {r | ∀ g, (fun x ↦ algebraMap _ _ (χ x r * χ x (U g)).trace) ∈
    𝒥} ⊔ .map (.mulRight _ (V (v ω))) (RingHom.ker (η 0)))
  have le r (h : ∀ x, χ x (V r) = 0) : r ∈ N := mem_sup_left (subset_span (by
    simp [h, ← Pi.zero_def]))
  have hg g h := le (v (z (g * h) - z g) - U g • v (z h)) (by simp [*, mul_sub])
  have hx i := le (v (z (x i)) - Pi.single i 1) (by simp [V, *])
  have hK θ (h : Finsupp.linearCombination O (fun g ↦ (u · g - 1)) θ = 0) :=
    le (v (Finsupp.linearCombination O z θ)) (by simp [↓hv, Function.comp_def, *])
  have tr A : .C (algebraMap O L A.trace) = algebraMap _ (MvPolynomial J L) (μ A).trace := by
    simp +zetaDelta [trace]
  have hτ k : v (z (τ k)) - (.X k.1 : Λ) • Polynomial.aeval (U (φ k)) (ε k.1) • v (z (φ k)) ∈ N :=
    mem_sup_left
    (subset_span fun g ↦ by simpa [*, Λ, mul_comm (Polynomial.X - _), sub_mul] using (h𝒥.2.2 g).2 k)
  have hω g : (U g - 1) • v ω ∈ N := mem_sup_right ⟨U g - 1, by simp [*]⟩
  have hW w : p • w ∈ N := mem_sup_left ((by simp : V w • p • U 1 = V (p • w)) ▸ smul_mem _ _
    (subset_span fun g ↦ by simpa [*, Λ] using (h𝒥.2.2 g).1))
  let ψ₀ := (MvPolynomial.aeval (S₁ := O) 0).mapMatrix.comp ((ψ π).restrictScalars O)
  have ψU g : ψ₀ (U g) = ρ π g := Matrix.ext (by simp +zetaDelta)
  obtain ⟨B₀, hB₀, e₀⟩ := exists_rows_addVal_det_le ψ₀ (ψ₀.toLinearMap.range_eq_top.1
    (eq_top_mono (by simp [span_le, ← ψU]) hρ)) N hp₀ hlt ((length_le_of_le_map
    (.funLeft _ _ x) _ le_rfl).trans hb₀) fun w H ↦ let l := Fintype.linearCombination O w
    ⟨l ∘ z, .imp (.imp_right (hy π).smul_eq_zero.1) _root_.funext (by
    simpa [show ∀ m, ∑ j, ψ₀ (v m j) • w j = l m by simp [v, l, Fintype.linearCombination],
      mul_smul, ← smul_sum, sub_smul, ψU, ω, ribetNormaliser, smul_sub, h₀,
      add_smul, ↓Set.forall_mem_range, show ∀ j a, ψ₀ ((.X j : Λ) • a) = 0 by simp [ψ₀,
      Matrix.map_smul'], show ∀ b : r → QuotSpan p₀, p₀ • b = 0 by simp [↓funext_iff,
      smul_quot_eq_zero_of_dvd], ← Finsupp.apply_linearCombination] using
      (⟨⟨⟨⟨(H _ <| hg · ·), (H _ <| hK · ·)⟩, (H _ <| hτ ·)⟩, H _ (sub_mem (hω (γ π)) (N.smul_mem
      (U (γ π) - 1) (hg (γ π) a)))⟩, (H _ <| hx ·)⟩ : (((_ ∧ _) ∧ _) ∧ _) ∧ _))⟩
  have R x a : χ x.1 a = reindex ϵ ϵ (fromBlocks (ψ x a) 0 0 (diagonal (η · a))) :=
    (Equiv.symm_apply_eq _).1 (by ext1 ⟨⟩ ⟨⟩ <;> simp +zetaDelta [hu, lift_apply,
    diagonal, apply_ite κ])
  have D (x : 𝓧) (M : type_of% B₀) :=
    (((Matrix.comp ..) (M.map (χ x))).det_submatrix_equiv_self
    (.trans (.symm (.prodSumDistrib ..)) (.prodCongr 1 ϵ))).symm.trans (by
    convert ((Matrix.comp ..) (M.map (ψ x))).det_fromBlocks_zero₂₁ 0 (blockDiagonal (M.map <| η ·))
    ext1 ⟨⟩ ⟨⟩ <;> simp [R, blockDiagonal, diagonal])
  let E e := .funLeft _ _ inr ∘ₗ (η e).toLinearMap.compLeft (W ⊕ s₀ ⊕ s)
  have B {e r} {A : _ →ₗ[_] r → _} {K} (l : (N.restrictScalars _).map (A ∘ₗ E e) ≤ K) :=
    hb e (formsMod ((A ∘ₗ E e).restrictScalars O ∘ₗ v) z K p) (fun _ ⟨Ψ, H, Q⟩ ↦ Q ▸
    have h m {w} k (q : ∀ x, η e _ = η e _) := @H m (l ⟨w, k, congr(A $(_root_.funext q))⟩)
    ⟨by simpa using! And.intro (fun g g' ↦ h (z (g * g') - z g - ξ e g • z g') (hg g g') (by
      simp [hη, Λ])) (H <| l ⟨_, hK · ·, rfl⟩), fun v ↦ h _ (hx (inl v)) (by simp [x]),
      fun m L g ↦ L g ▸ by_contra fun b ↦ by
    obtain ⟨w, W⟩ := (dvd_prod_of_mem (a := 0) _ (by simp; rintro rfl; simp [ξ₀] at b)).trans (hC e)
    have K : Ψ ω = _ := congr($(show Ψ ∘ₗ Finsupp.linearCombination O z =
      (Finsupp.linearCombination O (ξ e · - 1)).smulRight m by ext : 2; simpa using L _) _)
    simp [ribetNormaliser, *] at K; set r := Finsupp.linearCombination O (M := O) _ _
    refine IsLocalRing.nonunits_add (b <| ·.smul_eq_zero.1 ?_) (by
      simp [← addVal_eq_zero_iff, hlt.ne_zero]) ((sub_add_cancel _ (p₀ * (w * r))).substr (hy π))
    linear_combination (norm := module) (ξ e g - 1) • K - (Ψ.map_smul ..).symm.trans (h ((ξ e g - 1)
      • ω) (hω g) (by simp [hη, Λ]))⟩)
  choose m hm k₁ using fun e i ↦ (((N.restrictScalars _).map (.funLeft _ _ inl ∘ₗ E
    e)).sub_mem_iff_right (mem_of_forall_form_eq_zero hp (by exact ⟨_, hW <|
    v ·, by simp⟩) fun Ψ h ↦ congr($((B le_rfl).2 _ ⟨Ψ, h, rfl⟩ (h ⟨_, hx <| inr <|
    inr ⟨·, ·⟩, by ext; simp [E, x]⟩)) _))).1 ⟨_, hx (inr (inl i)), map_sub ..⟩
  simp [E, funext_iff] at k₁
  choose ν hn hn' using fun i ↦ univ.induction_on (motive := (∃ w ∈ N, ∀ e ∈ ·, ∀ j, η e (w (inr
    (inl j))) = ite (j = i) 1 0)) ⟨0, by simp⟩ fun e _ _ ⟨w, h, H⟩ ↦ ⟨_, add_mem h (N.sum_smul_mem
    (t := univ) (Pi.single i 1 - w ∘ inr ∘ inl) fun j _ ↦ hm e j), by simp +contextual [H, k₁]⟩
  let A e := vecMulLinear (fromRows (m₂ := s) (-(of (E e <| ν ·)).toCols₂) 1)
  let 𝔮 := restrictSupportIdeal O _ (isLowerSet_Iic (∑ j : J, .single j 1)).compl
  choose Γ hl hΓ using fun e ↦ exists_mem_fittingIdeal_block hp (@B e _ (A e)
    (_ ⊔ 𝔮.colon {∏ j with ty j < e, .X j} • ⊤) le_sup_left).1
    (mem_sup_left ⟨_, hW <| v ·, by simp⟩) (mem_sup_left ⟨_,
    hx <| inr <| inr ·, by ext1; simp [E, A, x, vecMul_eq_sum]⟩) (fun k ↦ (hε e k).elim fun d h ↦
    mem_sup_left ⟨_, add_mem (hτ k) (hW ((.X _ : Λ) • v (d • z (φ k)))), by
    erw [← (A e).map_smul, ← (A e).map_sub]; congrm A e fun _ ↦ ?_
    simp [E, hη, Λ, by simpa [κ, Λ] using congr(κ $h)]; ring⟩) fun j h i hi ↦
    ((mem_filter.1 h).2 ▸ ty.mono hi.le).eq_or_lt.imp (by simp) fun k _ ↦ mem_sup_right
    (smul_mem_smul (by simpa [MvPolynomial.X, ← monomial_sum_one, 𝔮, Finsupp.le_def,
      ← 𝔮.restrictScalars_mem O] using ⟨i, by simp [k, Finsupp.single_apply]⟩) trivial)
  choose d hd ζ hI h₃ using (mem_sup.1 <| fittingIdeal.sup_smul_top_le <| hΓ ·)
  let a := (∏ v, (o v).eval 1) * C ^ #s
  choose _ w z hw using (mem_span_set'.1 <| hd ·)
  choose B h e' using (z · · |>.2)
  choose w' h k' using h
  let M (i : ∀ _, _) := of ((fun v ↦
    Pi.single (inl v) (Polynomial.aeval (U (δ v)) (o v))) ⊕ᵥ (ν ⊕ᵥ (∑ e, q e • w' e (i e) ·)))
  have e j i : (of (η i <| M j · ·)).det = .C a * (B i (j i)).det := by
    rw [← fromBlocks_toBlocks (of _), (_ : toBlocks₁₂ _ = 0), det_fromBlocks_zero₁₂',
      ← IsDiag.diagonal_diag (A := toBlocks₁₁ _), ← fromBlocks_toBlocks (toBlocks₂₂ _), (_ :
      (toBlocks₂₂ _).toBlocks₁₁ = 1), det_fromBlocks_one₁₁', (_ : _ - _ = κ C • B i (j i))] <;> simp
      +contextual [IsDiag, Pairwise, a, κ, Λ, M, ← ext_iff, toBlocks₁₁, toBlocks₁₂,
      toBlocks₂₁, toBlocks₂₂, Matrix.mul_apply, hn', hη, hδ, hq, ← k', A, E, vecMul_eq_sum, eq_comm,
      mul_assoc, mul_add, sub_eq_neg_add]
  have hd' D := by simpa [𝔮, ← 𝔮.restrictScalars_mem O, mem_restrictSupport_iff, not_imp_not,
    mul_sub, h₃, sum_fiberwise, MvPolynomial.X, ← mul_assoc, ← monomial_sum_one,
    coeff_mul_monomial'] using 𝔮.mul_mem_left D ((sub_eq_of_eq_add' (prod_add_ordered univ d
    ζ)).symm.subst (sum_mem fun e _ ↦ 𝔮.mem_of_dvd (by simp [h₃, mul_dvd_mul_left,
    prod_fiberwise_eq_prod_filter, Dvd.dvd.mul_right]) (hI e ⟨_, rfl, rfl⟩)))
  have ⟨hS, P⟩ := exists_ribet_element_cramer χ (MvPolynomial.aeval (⟨_, h𝒥.1 ·⟩)).1 (by ext <;>
    simp [Λ]) (by simp +zetaDelta [Algebra.ofId, ↓charpoly_map, h𝒥.2.1]) 𝒥 (v ω) V (.C <| β ·)
    (by simp [hβ, hv, ω, μ, hz, Finsupp.linearCombination, det_apply', κ, Λ])
  choose f hf hf' using fun i ↦ P (k * (∏ e, w e (i e)) • q 0) (B₀ + k • (M i - B₀)) fun j ↦
    add_mem (hB₀ j) (N.smul_mem _ (sub_mem (j.rec (fun v ↦ le (Pi.single _ _) fun y ↦ by
    simpa [V, x, hU] using congr(μ $(hH v y))) (Sum.rec hn
      (N.sum_smul_mem _ fun e _ ↦ h e _ ·))) (hB₀ j)))
  have H (y : 𝓧) n hn : ((∑ i, f i).1 y).coeff n = _ := .trans (by
    simp [(hf · y fun m (k : _ = _) ↦ by simp +contextual [*]), ↓D, (det_classical _).symm.trans
      (det_blockDiagonal _), R, trace, e, ← hw, ← e', hq, Fintype.prod_sum, hk, hk', ← ϵ.sum_comp,
      Matrix.map, κ, Λ, ← MvPolynomial.coeff_map]
    ac_rfl) (congrArg (algebraMap O L) (hd' (((Matrix.comp ..)
    (B₀.map (ψ y))).det * κ (C * a ^ t)) n
      hn).symm)
  exact ⟨_, ⟨hS, _, by simp [sum_mul, sum_mem, hf'], fun y ↦ ⟨by simp +contextual [*,
    det_eq_zero_of_column_eq_zero (ϵ (inr 0)), ϵ.surjective.forall, Finsupp.linearCombination,
    diagonal], fun d h ↦ by simp [↓H y d h.le, h.not_ge]⟩, H π _ le_rfl⟩, by
    simp [← constantCoeff_eq]
    grw [addVal_prod, hl, ← e₀]
    simp +zetaDelta [det_apply', addVal_prod, ← sum_mul, ← Nat.cast_sum,
      ← card_eq_sum_card_fiberwise]
    ring_nf; rfl⟩
```
