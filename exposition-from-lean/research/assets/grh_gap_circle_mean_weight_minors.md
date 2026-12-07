---
type: lemma
title: "Circle mean of a holomorphic function of given weight against a torus character"
status: draft
source:
  kind: note
depends_on: [grh_eventually_exists_torus_entire_factor, grh_exists_polar, grh_weight_minors_eq_det_zpow_mul_prod]
uses_definitions: [grh_is_hol_of_weight, grh_weight_minors, grh_exp_u_2, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsHolOfWeight.circle_mean_weightMinors"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean"
  lines: "167-189"
---

## Statement

Let $`n`$ and $`\Phi`$ be finite index sets, let $`\varepsilon,\varepsilon'\colon n\to\mathbb Z^\times`$ be sign vectors with $`\varepsilon'=\mathbf 1`$ (all signs $`+1`$) or $`\varepsilon'=\varepsilon`$, let $`o\colon n\to\mathbb Z`$ be injective, and let $`u\colon\Phi\to(n\to\mathbb Z)`$. Let $`F\colon U(J_\varepsilon)^\Phi\to\mathbb C`$ be a function on families of elements of the indefinite unitary group that is [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`u`$ for $`\varepsilon`$, $`o`$ and $`\varepsilon'`$. Assume that each $`u(\tau)`$ is $`K`$-dominant [↗](../definitions/grh_is_k_dominant.md) for $`o`$ relative to $`\varepsilon'`$, and let $`g\in U(J_\varepsilon)^\Phi`$ be such that each $`g_\tau`$ lies in the block-diagonal algebra $`\mathfrak k_{\varepsilon',\mathbb C}`$. Let $`q\colon\mathbb C\to\mathbb C`$ be complex analytic at every point of the closed unit disc. For $`\theta\in\mathbb R/\mathbb Z`$ put $`s=e^{2\pi i\theta}`$ and let $`\mathrm{diag}(s^{o})\in U(J_\varepsilon)`$ be the diagonal torus element with entries $`s^{o_i}`$. Then, integrating against the Haar probability measure on $`\mathbb R/\mathbb Z`$,

```math
\int_{\mathbb R/\mathbb Z}F\bigl((\mathrm{diag}(s^{o})\,g_\tau)_{\tau\in\Phi}\bigr)\Bigl(\prod_{\tau\in\Phi}\prod_{i\in n}(s^{o_i})^{u(\tau)_i}\Bigr)^{-1}q(s)\,d\theta
=q(0)\Bigl(\prod_{\tau\in\Phi}m_{u(\tau)}(g_\tau)\Bigr)F(1),
```

where $`m_w`$ denotes the [weight minors](../definitions/grh_weight_minors.md) and $`1`$ is the family with every entry the identity.

## Proof

**Notation.** Write $`J=J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$, $`M=M_n(\mathbb C)`$ and $`\mathfrak k'=\mathfrak k_{\varepsilon',\mathbb C}`$. Thus $`x\in\mathfrak k'`$ means $`x_{ij}=0`$ whenever $`\varepsilon'_i\ne\varepsilon'_j`$. Equivalently, $`xJ_{\varepsilon'}=J_{\varepsilon'}x`$, because $`(xJ_{\varepsilon'})_{ij}=x_{ij}\varepsilon'_j`$ and $`(J_{\varepsilon'}x)_{ij}=\varepsilon'_ix_{ij}`$. In particular $`\mathfrak k'`$ is a unital subalgebra of $`M`$ that contains every diagonal matrix and is closed under inverses. A matrix $`b`$ is *Borel* if $`b_{ij}=0`$ whenever $`o_j< o_i`$ and $`\det b\neq0`$. For $`|s|=1`$ put $`D(s)=\mathrm{diag}(s^{o_i})`$ and

```math
P(s)=\prod_{\tau\in\Phi}\prod_{i\in n}(s^{o_i})^{u(\tau)_i},\qquad \kappa(\theta)=P(s)^{-1}q(s)\quad(s=e^{2\pi i\theta}).
```

Since $`|s^{o_i}|=1`$, we have $`D(s)^*JD(s)=J`$, so $`D(s)\in U(J)`$. Also $`D(s)\in\mathfrak k'`$ and $`P(s)\ne0`$. Families in $`U(J)^\Phi`$ and $`M^\Phi`$ are multiplied entrywise, and $`1`$ is the family of identities. Fix a function $`F'\colon M^\Phi\to\mathbb C`$ witnessing that $`F`$ is [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`u`$. That is, for $`h\in U(J)^\Phi`$ and $`b\in M^\Phi`$ with every $`b_\tau`$ Borel and every $`h_\tau,b_\tau\in\mathfrak k'`$, the function $`F'`$ is complex analytic at $`z=(h_\tau b_\tau)_\tau`$, and

```math
F'(z)=\Bigl(\prod_{\tau}\prod_{i}(b_\tau)_{ii}^{u(\tau)_i}\Bigr)F(h).\qquad\text{(W)}
```

**Claim 0 (Borel matrices).** Since $`o`$ is injective, listing $`n`$ in increasing order of $`o`$ makes a matrix $`b`$ with $`b_{ij}=0`$ for $`o_j< o_i`$ upper triangular. Hence a Borel matrix has $`\det b=\prod_ib_{ii}`$, so every $`b_{ii}\ne0`$. Products of Borel matrices are Borel: if $`o_j< o_i`$, every term $`x_{ik}y_{kj}`$ of $`(xy)_{ij}`$ needs $`o_i\le o_k\le o_j`$ to be nonzero, which is impossible. The inverse of an invertible upper triangular matrix is upper triangular with diagonal entries $`1/b_{ii}`$, so $`b^{-1}`$ is Borel and $`(b^{-1})_{ii}=b_{ii}^{-1}`$. Diagonal matrices with nonzero entries are Borel.

**Claim 1 (an analytic path).** There is a map $`c\colon\mathbb R\to U(J)^\Phi`$ with $`c(0)=1`$ and $`c(1)=g`$, whose matrix entries are real-analytic functions of $`t`$, and with $`c_\tau(t)\in\mathfrak k'`$ for all $`t`$ and $`\tau`$.

*Proof.* It suffices to treat one $`\tau`$. Write $`\mathfrak u(J)=\{X:X^*J+JX=0\}`$ and recall that $`\exp`$ maps $`\mathfrak u(J)`$ into $`U(J)`$ ([the exponential](../definitions/grh_exp_u_2.md) on $`\mathfrak u(J)`$). First, a sub-claim: every $`k\in U(J)`$ that is also unitary is $`k=\exp X`$ with $`X\in\mathfrak u(J)`$ and $`XJ=JX`$. Indeed, $`k^*Jk=J`$ and $`k^*k=I`$ give $`Jk=kJ`$. By the spectral theorem for normal matrices, $`k=\sum_\lambda\lambda E_\lambda`$, where the $`E_\lambda`$ are the orthogonal spectral projections, $`\sum_\lambda E_\lambda=I`$, $`E_\lambda E_\mu=\delta_{\lambda\mu}E_\lambda`$, and $`|\lambda|=1`$. Each $`E_\lambda`$ is a polynomial in $`k`$ by Lagrange interpolation on the spectrum, so it commutes with $`J`$. Write $`\lambda=e^{i\alpha_\lambda}`$ with $`\alpha_\lambda\in\mathbb R`$ and put $`X=\sum_\lambda i\alpha_\lambda E_\lambda`$. Then $`X^*=-X`$ and $`XJ=JX`$, so $`X^*J+JX=0`$, and $`\exp X=\sum_\lambda e^{i\alpha_\lambda}E_\lambda=k`$.

Case $`\varepsilon'=\mathbf 1`$. Then $`\mathfrak k'=M`$. By [polar decomposition](grh_exists_polar.md) in $`U(J)`$, $`g_\tau=kz`$ with $`k\in U(J)`$ unitary and $`z=\exp Y`$ for some $`Y\in\mathfrak u(J)`$. By the sub-claim, $`k=\exp X`$ with $`X\in\mathfrak u(J)`$. Put $`c_\tau(t)=\exp(tX)\exp(tY)`$. Since $`tX,tY\in\mathfrak u(J)`$, this lies in $`U(J)`$. We have $`c_\tau(0)=I`$ and $`c_\tau(1)=kz=g_\tau`$.

Case $`\varepsilon'=\varepsilon`$. Here $`g_\tau\in\mathfrak k'`$ means $`g_\tau J=Jg_\tau`$. Then $`g_\tau^*g_\tau J=g_\tau^*Jg_\tau=J`$, so $`g_\tau^*g_\tau=I`$ and $`g_\tau`$ is unitary. The sub-claim gives $`g_\tau=\exp X`$ with $`X\in\mathfrak u(J)`$ commuting with $`J`$. Put $`c_\tau(t)=\exp(tX)`$. It lies in $`U(J)`$ and commutes with $`J`$ (a limit of polynomials in $`X`$), so $`c_\tau(t)\in\mathfrak k'`$. Moreover $`c_\tau(0)=I`$ and $`c_\tau(1)=g_\tau`$.

In both cases the entries of $`\exp(tX)`$ are power series in $`t`$ with infinite radius of convergence. So the entries of $`c_\tau`$ are real-analytic on $`\mathbb R`$. $`\square`$

**Claim 2 (the extension on the group).** Let $`h\in U(J)^\Phi`$ have every $`h_\tau\in\mathfrak k'`$. Then $`F'`$ is analytic at $`h`$ and $`F'(h)=F(h)`$. In particular $`F'(1)=F(1)`$. Also, for $`|s|=1`$ and $`t\in\mathbb R`$, $`F'`$ is analytic at $`(D(s)c_\tau(t))_\tau`$ and agrees with $`F`$ there.

*Proof.* Apply (W) with $`b=1`$. The identity is Borel and lies in $`\mathfrak k'`$, and its diagonal character is $`1`$. For the last assertion, $`D(s)c_\tau(t)\in U(J)\cap\mathfrak k'`$ by Claim 1 and the notation paragraph. $`\square`$

For all $`a\in M^\Phi`$, define the following, using item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md) to define the Bochner integral even away from the admissible products in (W).

```math
\Lambda(a)=\int_{\mathbb R/\mathbb Z}F'\bigl((D(s)a_\tau)_\tau\bigr)\,\kappa(\theta)\,d\theta,\qquad R(a)=q(0)\Bigl(\prod_\tau m_{u(\tau)}(a_\tau)\Bigr)F(1).
```

By Claim 2 with $`t=1`$ (so $`c(1)=g`$), the left side of the statement is $`\Lambda(g)`$, and the right side is $`R(g)`$.

**Claim 3 (analyticity).** For every $`t\in\mathbb R`$, $`\Lambda`$ and $`R`$ are complex analytic at $`c(t)`$. Consequently $`\Lambda\circ c`$ and $`R\circ c`$ are real-analytic on $`\mathbb R`$.

*Proof.* First, $`q`$ is analytic at every point of the unit circle, hence continuous there, so $`\kappa`$ is continuous on $`\mathbb R/\mathbb Z`$. Fix $`a^0=c(t)`$ and use the sup norm on the finite-dimensional space $`M^\Phi\cong\mathbb C^N`$. For each $`\theta_0`$ (with $`s_0=e^{2\pi i\theta_0}`$), $`F'`$ is analytic at $`(D(s_0)a^0_\tau)_\tau`$ by Claim 2. So $`F'`$ is holomorphic on some ball $`B_{\theta_0}`$ around that point. The map $`(a,\theta)\mapsto(D(s)a_\tau)_\tau`$ is continuous. Hence there are $`\delta_{\theta_0}>0`$ and an open $`W_{\theta_0}\ni\theta_0`$ such that $`(D(s)a_\tau)_\tau\in B_{\theta_0}`$ whenever $`\|a-a^0\|<\delta_{\theta_0}`$ and $`\theta\in W_{\theta_0}`$. Finitely many $`W_{\theta_0}`$ cover the compact $`\mathbb R/\mathbb Z`$. Let $`\delta`$ be the least of the corresponding $`\delta_{\theta_0}`$. Then $`G(a,\theta)=F'((D(s)a_\tau)_\tau)\kappa(\theta)`$ is jointly continuous on $`\{\|a-a^0\|<\delta\}\times\mathbb R/\mathbb Z`$. For every $`a`$ in this ball, the section $`G(a,\cdot)`$ is integrable because it is continuous on the compact circle with its Haar probability measure.

If $`N=0`$, which occurs when $`n`$ or $`\Phi`$ is empty, the parameter space $`M^\Phi`$ is a singleton, so $`\Lambda`$ is constant. When $`n`$ is empty, every principal determinant and every normalization determinant is $`1`$, so every weight minor is $`1`$. When $`\Phi`$ is empty, the product of weight minors is $`1`$ by the empty product convention. Thus $`R`$ is constant as well, and both assertions of Claim 3 follow in dimension zero.

For $`N>0`$, $`G(a,\theta)`$ is holomorphic in $`a`$ for fixed $`\theta`$, since $`a\mapsto (D(s)a_\tau)_\tau`$ is complex linear. Let $`\Delta`$ be the closed polydisc of polyradius $`\delta/2`$ about $`a^0`$ and $`T`$ its distinguished boundary. By the Cauchy integral formula on a polydisc (Hörmander, *An Introduction to Complex Analysis in Several Variables*, §2.2), for $`a`$ in the interior of $`\Delta`$,

```math
G(a,\theta)=\frac1{(2\pi i)^N}\int_T\frac{G(\zeta,\theta)}{\prod_{j}(\zeta_j-a_j)}\,d\zeta .
```

Integrate over $`\theta`$. The integrand is continuous on the compact set $`T\times\mathbb R/\mathbb Z`$, so Fubini's theorem gives

```math
\Lambda(a)=\frac1{(2\pi i)^N}\int_T\frac{\Lambda(\zeta)}{\prod_j(\zeta_j-a_j)}\,d\zeta,
```

where $`\Lambda`$ is continuous on $`T`$. For $`\|a-a^0\|<\delta/4`$, expand each factor $`(\zeta_j-a_j)^{-1}`$ as a geometric series in $`(a_j-a^0_j)/(\zeta_j-a^0_j)`$. The series converges uniformly on $`T`$, and integrating term by term gives a convergent power series for $`\Lambda`$ about $`a^0`$.

Next consider $`R`$. Let $`\ell=u(\tau)`$ and $`B=\sum_{i\in n}|\ell_i|`$. Then $`-B\le\ell_i\le B`$ for every $`i`$. On the open set $`\{\det x\ne0\}`$, the [finite product formula](grh_weight_minors_eq_det_zpow_mul_prod.md) with bounds $`-B,B`$ expresses the [weight minors](../definitions/grh_weight_minors.md) $`m_\ell(x)`$ as $`(\det x)^{-B}`$ times the product of principal minors over $`-B< t\le B`$. The minors are polynomials in the entries, and the determinant is nonzero on this open set, so the expression is analytic there. Each $`c_\tau(t)\in U(J)`$ is invertible, so $`R`$ is analytic at $`c(t)`$.

Finally, a complex-analytic function composed with a map whose entries are real-analytic is real-analytic, since a convergent power series can be substituted into a convergent power series. With Claim 1 this proves the last assertion. $`\square`$

**Claim 4 (agreement near $`t=0`$).** There is $`\eta>0`$ such that $`\Lambda(c(t))=R(c(t))`$ for $`|t|<\eta`$.

*Proof.* By Claim 2, $`F'`$ is analytic at $`1\in M^\Phi`$, hence analytic at every point of a neighbourhood of $`1`$. That neighbourhood contains a product $`\prod_\tau V_\tau`$ of neighbourhoods $`V_\tau`$ of $`I`$ in $`M`$. Fix $`\tau`$. Apply [the local entire factorization along the unit circle](grh_eventually_exists_torus_entire_factor.md) with sign vector $`\varepsilon'`$, the injective $`o`$, $`w=u(\tau)`$ (which is $`K`$-dominant for $`o`$ relative to $`\varepsilon'`$ by hypothesis) and $`P=V_\tau`$. It gives a neighbourhood $`U_\tau`$ of $`I`$. Since $`c`$ is continuous with $`c(0)=1`$ and $`\Phi`$ is finite, there is $`\eta>0`$ with $`c_\tau(t)\in U_\tau`$ for all $`\tau`$ and all $`|t|<\eta`$. Fix such a $`t`$. Since $`c_\tau(t)\in\mathfrak k'`$, the lemma provides, for each $`\tau`$, an entire $`A_\tau\colon\mathbb C\to M`$ and a Borel $`b_\tau\in\mathfrak k'`$. These satisfy $`A_\tau(0)=I`$, $`A_\tau(z)\in V_\tau`$ for $`|z|\le1`$, $`m_{u(\tau)}(c_\tau(t))=\prod_ib_{\tau,ii}^{u(\tau)_i}`$, and $`D(s)c_\tau(t)=A_\tau(s)D(s)b_\tau`$ for $`|s|=1`$.

Fix $`s`$ with $`|s|=1`$. By Claim 0, $`\beta_\tau=(D(s)b_\tau)^{-1}`$ is Borel, and it lies in $`\mathfrak k'`$. Its diagonal entries are $`(s^{o_i}b_{\tau,ii})^{-1}`$. Apply (W) with $`h=(D(s)c_\tau(t))_\tau`$, which is admissible by Claim 2, and with $`b=\beta`$. Since $`h_\tau\beta_\tau=A_\tau(s)`$, this gives

```math
F'(A(s))=\prod_\tau\prod_i\bigl(s^{o_i}b_{\tau,ii}\bigr)^{-u(\tau)_i}\,F(h)=P(s)^{-1}\Bigl(\prod_\tau m_{u(\tau)}(c_\tau(t))\Bigr)^{-1}F(h),
```

where $`A(s)=(A_\tau(s))_\tau`$. All bases are nonzero, so integer powers are multiplicative. By Claim 2, $`F(h)=F'(h)`$. Hence the integrand of $`\Lambda(c(t))`$ is

```math
F'(h)\,P(s)^{-1}q(s)=\Bigl(\prod_\tau m_{u(\tau)}(c_\tau(t))\Bigr)\,q(s)\,F'(A(s)).
```

Put $`\varphi(z)=q(z)F'(A(z))`$. For $`|z|\le1`$, $`q`$ is analytic at $`z`$, $`A`$ is entire, and $`A(z)\in\prod_\tau V_\tau`$, where $`F'`$ is analytic. So $`\varphi`$ is holomorphic on an open set containing the closed unit disc, and by compactness on some disc $`|z|< r`$ with $`r>1`$. By Cauchy's integral formula (Rudin, *Real and Complex Analysis*, 3rd ed., Theorem 10.15) on the circle $`|z|=1`$, parametrized by $`z=e^{2\pi i\theta}`$,

```math
\int_{\mathbb R/\mathbb Z}\varphi(e^{2\pi i\theta})\,d\theta=\frac1{2\pi i}\oint_{|z|=1}\frac{\varphi(z)}{z}\,dz=\varphi(0)=q(0)F'(1)=q(0)F(1),
```

using $`A(0)=1`$ and Claim 2. Therefore $`\Lambda(c(t))=\prod_\tau m_{u(\tau)}(c_\tau(t))\,q(0)F(1)=R(c(t))`$. $`\square`$

**Claim 5 (identity theorem).** A real-analytic function $`f\colon\mathbb R\to\mathbb C`$ that vanishes on a neighbourhood of $`0`$ vanishes identically.

*Proof.* Let $`Z`$ be the set of $`t`$ such that $`f`$ vanishes on a neighbourhood of $`t`$. It is open and contains $`0`$. Let $`t_k\in Z`$ with $`t_k\to t_*`$. All derivatives of $`f`$ vanish at each $`t_k`$, so by continuity of the derivatives they all vanish at $`t_*`$. The Taylor series of $`f`$ at $`t_*`$ is therefore zero, and since $`f`$ is analytic at $`t_*`$, $`f`$ vanishes near $`t_*`$. Thus $`Z`$ is closed, and $`Z=\mathbb R`$ by connectedness. $`\square`$

**Conclusion.** By Claims 3 and 4, $`f=\Lambda\circ c-R\circ c`$ is real-analytic on $`\mathbb R`$ and vanishes for $`|t|<\eta`$. By Claim 5, $`f(1)=0`$, that is, $`\Lambda(g)=R(g)`$. By the remark after Claim 2, this is exactly

```math
\int_{\mathbb R/\mathbb Z}F\bigl((D(s)g_\tau)_\tau\bigr)P(s)^{-1}q(s)\,d\theta=q(0)\Bigl(\prod_\tau m_{u(\tau)}(g_\tau)\Bigr)F(1).\qquad\blacksquare
```

## Formalization

```lean
lemma IsHolOfWeight.circle_mean_weightMinors (hF : IsHolOfWeight ε o u F ε') (hw : ∀ τ,
  IsKDominant ε' o (u τ)) (hg : ∀ τ, ↑(g τ) ∈ blockDiagAlg ε') q
  (hq : AnalyticOnNhd ℂ q (closedBall 0 |1|)) (hε : ε' = 1 ∨ ε' = ε := by simp) :
  ∫ θ : UnitAddCircle, (letI s := θ.toCircle; F ((fun _ ↦ diagTorus ε (s ^ o ·)) * g) *
    ((∏ τ, ∏ i, (s.1 ^ o i) ^ u τ i)⁻¹ * q s.1)) = q 0 * (∏ τ, weightMinors (u τ) (g τ)) * F 1 :=
```
