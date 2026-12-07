---
type: lemma
title: "Coefficients of K-highest vectors are holomorphic of their weight"
status: draft
source:
  kind: note
depends_on: [grh_lower_lie_part_mem_unitary_lie, lib_mean_value_inequality_banach, lib_local_inversion_theorem, lib_holomorphic_several_variables_analytic]
uses_definitions: [grh_is_hol_of_weight, grh_exp_u_2, grh_lower_lie_part, grh_lower_mask, grh_entry_mask]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.IsKHighest.isHolOfWeight_coeffMap"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean"
  lines: "99-141"
---

## Statement

Let $`n`$ and $`\Phi`$ be finite index sets, let $`\varepsilon,\varepsilon'\colon n\to\{1,-1\}`$ be signs, and let $`o\colon n\to\mathbb Z`$ be injective. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, $`U(J_\varepsilon)=\{g\in\mathrm{GL}_n(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$ and $`\mathfrak u(J_\varepsilon)=\{Y\in\mathbb C^{n\times n}:Y^*J_\varepsilon+J_\varepsilon Y=0\}`$, with the [exponential map](../definitions/grh_exp_u_2.md) $`\exp\colon\mathfrak u(J_\varepsilon)\to U(J_\varepsilon)`$. Let $`M`$ be a complex vector space and $`X`$ a complex Banach space. For each $`\tau\in\Phi`$ let $`\rho_\tau`$ be a $`\mathfrak{gl}_n(\mathbb C)`$-module structure on $`M`$ (a complex-linear map $`\rho_\tau\colon\mathbb C^{n\times n}\to\mathrm{End}_{\mathbb C}(M)`$ with $`\rho_\tau(YZ-ZY)=\rho_\tau(Y)\rho_\tau(Z)-\rho_\tau(Z)\rho_\tau(Y)`$), write $`E^\tau_{ab}=\rho_\tau(e_{ab})`$ for the matrix units $`e_{ab}`$, let $`x_\tau\in M`$, let $`u_\tau\colon n\to\mathbb Z`$, and let $`c_\tau(g)\colon M\to X`$, $`g\in U(J_\varepsilon)`$, be complex-linear maps. Assume for every $`\tau\in\Phi`$:

1. $`x_\tau`$ is $`K`$-highest of weight $`u_\tau`$ for the parameter $`-o`$ and the signs $`\varepsilon'`$: $`E^\tau_{aa}x_\tau=u_\tau(a)\,x_\tau`$ for all $`a\in n`$, and $`E^\tau_{ab}x_\tau=0`$ whenever $`\varepsilon'_a=\varepsilon'_b`$ and $`o(a)< o(b)`$;
2. $`c_\tau`$ is a coefficient map for $`\rho_\tau`$: for all $`g\in U(J_\varepsilon)`$, $`Y\in\mathfrak u(J_\varepsilon)`$, $`y\in M`$ and $`t\in\mathbb R`$, the function $`s\mapsto c_\tau(g\exp(sY))\,y`$ from $`\mathbb R`$ to $`X`$ is differentiable at $`t`$ with derivative

   $`\displaystyle c_\tau\bigl(g\exp(tY)\bigr)\bigl(\rho_\tau(Y)\,y\bigr);`$

3. for every $`y\in M`$ the map $`g\mapsto c_\tau(g)\,y`$ from $`U(J_\varepsilon)`$ to $`X`$ is continuous.

Let $`\ell\colon X^\Phi\to\mathbb C`$ be a continuous complex multilinear form. Then the function

```math
F(h)=\ell\bigl((c_\tau(h_\tau)\,x_\tau)_{\tau\in\Phi}\bigr),\qquad h\colon\Phi\to U(J_\varepsilon),
```

is [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`u=(u_\tau)_{\tau\in\Phi}`$ for $`\varepsilon`$, $`o`$ and $`\varepsilon'`$.

## Proof

If $`n`$ is empty, the empty matrix is the identity and is the only matrix. Thus both $`(\mathbb C^{n\times n})^\Phi`$ and $`U(J_\varepsilon)^\Phi`$ are singletons. Let $`h_0`$ be the unique group tuple and take $`F'`$ to be the constant function with value $`F(h_0)`$ on the ambient matrix product. It is complex analytic everywhere. For every admissible $`h,b`$, each product over $`i\in n`$ in the [weight identity](../definitions/grh_is_hol_of_weight.md) is empty and equals $`1`$. The full weight factor is therefore $`1`$, and $`F'(hb)=F(h_0)=F(h)`$. For the rest of the proof assume $`n`$ is nonempty.

**Conventions.** Write $`\mathcal A=\mathbb C^{n\times n}`$, normed by the operator norm on $`\mathbb C^n`$. This norm is submultiplicative with $`\lVert I\rVert=1`$. All norms on a finite-dimensional space are equivalent, so continuity and (real or complex) Fréchet differentiability do not depend on the choice. Put $`J=J_\varepsilon`$ and $`J'=J_{\varepsilon'}=\mathrm{diag}(\varepsilon')`$, and let $`e_{ab}`$ be the matrix units. The group $`U(J)`$ carries the topology of $`\mathrm{GL}_n(\mathbb C)`$: a map into $`U(J)`$ is continuous when its matrix and the matrix of its inverse depend continuously on the argument. We use the following objects.

- $`\mathcal B=\{Y\in\mathcal A:YJ'=J'Y\}`$. Since $`(YJ')_{ac}=Y_{ac}\varepsilon'_c`$ and $`(J'Y)_{ac}=\varepsilon'_aY_{ac}`$, we have $`Y\in\mathcal B`$ if and only if $`Y_{ac}=0`$ whenever $`\varepsilon'_a\ne\varepsilon'_c`$. Thus $`\mathcal B`$ is a closed subalgebra of $`\mathcal A`$ containing $`I`$.
- $`\Pi\colon\mathcal A\to\mathcal A`$ keeps the entries $`(a,c)`$ with $`\varepsilon'_a=\varepsilon'_c`$ and replaces the others by $`0`$. It is complex-linear and continuous, takes values in $`\mathcal B`$, and fixes every element of $`\mathcal B`$.
- $`\mathcal T=\{Y\in\mathcal A:Y_{ac}=0\text{ whenever }o(c)< o(a)\}`$. A matrix is a Borel matrix for $`o`$ (in the sense of the [definition](../definitions/grh_is_hol_of_weight.md)) if and only if it lies in $`\mathcal T`$ and is invertible.
- $`P_-=\mathrm{pr}^{<}_{\varepsilon',o}`$ is the [lower mask](../definitions/grh_lower_mask.md). It keeps the entries in $`S_-=\{(a,c):o(c)< o(a),\ \varepsilon'_a=\varepsilon'_c\}`$. We also put $`S_+=\{(a,c):o(a)< o(c),\ \varepsilon'_a=\varepsilon'_c\}`$.
- $`L=L_{\varepsilon,\varepsilon',o,0}`$ is the [lower Lie part](../definitions/grh_lower_lie_part.md) with $`c=0`$. Thus $`L(Z)=P_-Z-J(P_-Z)^*J`$.
- For $`w\colon n\to\mathbb Z`$ and $`b\in\mathcal A`$, put $`\chi_w(b)=\prod_{a\in n}b_{aa}^{w(a)}`$.

Since $`o`$ is injective, $`o(a)\le o(c)\le o(a)`$ forces $`c=a`$.

**Claim 1 (triangular and block-diagonal algebra).**
(a) $`\mathcal T`$ is a subalgebra of $`\mathcal A`$ containing $`I`$, and $`(bb')_{aa}=b_{aa}b'_{aa}`$ for $`b,b'\in\mathcal T`$.
(b) $`\det b=\prod_ab_{aa}`$ for $`b\in\mathcal T`$. In particular, every diagonal entry of a Borel matrix is nonzero.
(c) Let $`\mathcal S`$ be a subalgebra of $`\mathcal A`$ containing $`I`$, and let $`b\in\mathcal S`$ be invertible. Then $`b^{-1}\in\mathcal S`$. Hence products and inverses of Borel matrices are Borel, and the inverse of an invertible element of $`\mathcal B`$ lies in $`\mathcal B`$.
(d) For Borel matrices $`b,b'`$ and every $`w`$, $`\chi_w(bb')=\chi_w(b)\chi_w(b')`$.
(e) $`\Pi(XYZ)=X\,\Pi(Y)\,Z`$ for $`X,Z\in\mathcal B`$ and $`Y\in\mathcal A`$.

*Proof.* (a) Clearly $`I\in\mathcal T`$ and $`\mathcal T`$ is a subspace. In $`(bb')_{ac}=\sum_kb_{ak}b'_{kc}`$, a nonzero term requires $`o(a)\le o(k)\le o(c)`$. So every term vanishes when $`o(c)< o(a)`$. For $`c=a`$, only $`k=a`$ survives, by injectivity.
(b) In the Leibniz expansion $`\det b=\sum_\sigma\mathrm{sgn}(\sigma)\prod_ib_{i\sigma(i)}`$, a nonzero term requires $`o(i)\le o(\sigma(i))`$ for all $`i`$. Since $`\sum_io(\sigma(i))=\sum_io(i)`$, all these inequalities are equalities. So $`\sigma(i)=i`$ for every $`i`$ by injectivity, and only the identity contributes. If $`b`$ is Borel, then $`\det b\ne0`$, so every $`b_{aa}\ne0`$.
(c) Put $`d=|n|`$. Let $`p(X)=\det(XI-b)=X^d+\sum_{j=0}^{d-1}p_jX^j`$, where $`p_0=(-1)^d\det b\ne0`$. By the Cayley–Hamilton theorem $`p(b)=0`$, so $`b^{-1}=-p_0^{-1}(b^{d-1}+\sum_{j=1}^{d-1}p_jb^{j-1})`$, which lies in $`\mathcal S`$. Apply this to $`\mathcal S=\mathcal T`$ and $`\mathcal S=\mathcal B`$. A product of invertible matrices is invertible, so with (a) the product of Borel matrices is Borel.
(d) By (a) the diagonal entries multiply, and they are nonzero by (b). Integer powers are multiplicative on $`\mathbb C^\times`$.
(e) We have $`(XYZ)_{ac}=\sum_{k,l}X_{ak}Y_{kl}Z_{lc}`$, and a nonzero term needs $`\varepsilon'_a=\varepsilon'_k`$ and $`\varepsilon'_l=\varepsilon'_c`$. If $`\varepsilon'_a=\varepsilon'_c`$, this forces $`\varepsilon'_k=\varepsilon'_l`$, so $`Y_{kl}=\Pi(Y)_{kl}`$ in every surviving term. Then both sides have the same $`(a,c)`$ entry. If $`\varepsilon'_a\ne\varepsilon'_c`$, the left side has entry $`0`$ by definition of $`\Pi`$. The right side lies in $`\mathcal B`$, as a product of elements of $`\mathcal B`$, so its entry is also $`0`$. $`\square`$

**Claim 2 (action on the highest vectors).** For every $`\tau\in\Phi`$ and every $`Y\in\mathcal B\cap\mathcal T`$,

```math
\rho_\tau(Y)\,x_\tau=\Bigl(\sum_{a\in n}u_\tau(a)\,Y_{aa}\Bigr)x_\tau .
```

*Proof.* By linearity, $`\rho_\tau(Y)x_\tau=\sum_{a,c}Y_{ac}E^\tau_{ac}x_\tau`$ with $`Y=\sum_{a,c}Y_{ac}e_{ac}`$. Take $`a\ne c`$ with $`Y_{ac}\ne0`$. Then $`\varepsilon'_a=\varepsilon'_c`$ because $`Y\in\mathcal B`$, and $`o(a)\le o(c)`$ because $`Y\in\mathcal T`$. Hence $`o(a)< o(c)`$ by injectivity, and $`E^\tau_{ac}x_\tau=0`$ by hypothesis 1. The diagonal terms give $`Y_{aa}u_\tau(a)x_\tau`$ by hypothesis 1. $`\square`$

**Claim 3 (unitary Borel matrices are diagonal).** Let $`t\in U(J)`$ have its matrix in $`\mathcal T`$. Then there are $`\theta_a\in\mathbb R`$ with $`t=\mathrm{diag}(e^{i\theta_a})_{a\in n}`$.

*Proof.* From $`t^*Jt=J`$ and $`J^2=I`$ we get $`(Jt^*J)t=I`$, so $`t^{-1}=Jt^*J`$. Its $`(a,c)`$ entry is $`\varepsilon_a\varepsilon_c\overline{t_{ca}}`$, which vanishes when $`o(a)< o(c)`$. On the other hand, $`t^{-1}\in\mathcal T`$ by Claim 1(c), so this entry also vanishes when $`o(c)< o(a)`$. By injectivity of $`o`$, $`t^{-1}`$ is diagonal, hence so is $`t`$. On the diagonal, $`1/t_{aa}=(t^{-1})_{aa}=\overline{t_{aa}}`$, so $`|t_{aa}|=1`$. Take $`\theta_a=\arg t_{aa}`$. $`\square`$

**Claim 4 (the extension is well defined).** For $`y\in\mathcal A`$ let $`P(y)`$ be the set of pairs $`(h,b)`$ with $`h\in U(J)`$, $`b\in\mathcal A`$ Borel, $`h,b\in\mathcal B`$, and $`\Pi(y)=hb`$. Then, for each $`\tau`$, the vector $`\chi_{u_\tau}(b)\,c_\tau(h)\,x_\tau`$ does not depend on the choice of $`(h,b)\in P(y)`$.

*Proof.* Fix $`\tau`$ and write $`u,\rho,x,c`$ for $`u_\tau,\rho_\tau,x_\tau,c_\tau`$. Let $`(h,b),(h',b')\in P(y)`$ and put $`t=h^{-1}h'\in U(J)`$. Then $`hb=\Pi(y)=h'b'=htb'`$, so $`b=tb'`$ and $`t=bb'^{-1}`$. This is Borel by Claim 1(c). By Claim 3, $`t=\mathrm{diag}(e^{i\theta_a})`$ for some real $`\theta_a`$. Put $`Y=\mathrm{diag}(i\theta_a)`$. Then $`Y^*=-Y`$ and $`Y`$ commutes with the diagonal matrix $`J`$, so $`Y^*J+JY=0`$, that is, $`Y\in\mathfrak u(J)`$. The [exponential](../definitions/grh_exp_u_2.md) of a diagonal matrix is computed entrywise from the series, so $`\exp Y=\mathrm{diag}(e^{i\theta_a})=t`$. Since $`Y`$ is diagonal, $`Y\in\mathcal B\cap\mathcal T`$, and Claim 2 gives $`\rho(Y)x=\lambda x`$ with $`\lambda=i\sum_au(a)\theta_a`$.

Let $`f(s)=c(h\exp(sY))x`$ for $`s\in\mathbb R`$. By hypothesis 2 (with $`g=h`$ and $`y=x`$) and the complex-linearity of $`c(h\exp(sY))`$, $`f`$ is differentiable at every $`s`$ with $`f'(s)=c(h\exp(sY))(\lambda x)=\lambda f(s)`$. So $`k(s)=e^{-\lambda s}f(s)`$ is differentiable with $`k'(s)=-\lambda e^{-\lambda s}f(s)+e^{-\lambda s}\lambda f(s)=0`$. By the [mean value inequality](../library/dieudonne_foundations_modern_analysis/assets/lib_mean_value_inequality_banach.md), $`k`$ is constant. Comparing $`k(1)`$ with $`k(0)`$ gives $`e^{-\lambda}c(ht)x=c(h)x`$, that is, $`c(h')x=e^{\lambda}c(h)x`$. Now

```math
e^\lambda=\prod_ae^{iu(a)\theta_a}=\prod_a(e^{i\theta_a})^{u(a)}=\chi_u(t).
```

Since $`b=tb'`$, Claim 1(d) gives $`\chi_u(b)=\chi_u(t)\chi_u(b')`$. Hence $`\chi_u(b')c(h')x=\chi_u(b')\chi_u(t)c(h)x=\chi_u(b)c(h)x`$. $`\square`$

For $`\tau\in\Phi`$ define $`G_\tau\colon\mathcal A\to X`$ by $`G_\tau(y)=\chi_{u_\tau}(b)\,c_\tau(h)\,x_\tau`$ for any $`(h,b)\in P(y)`$ when $`P(y)\ne\varnothing`$, and $`G_\tau(y)=0`$ otherwise. Let $`\Omega=\{y\in\mathcal A:P(y)\ne\varnothing\}`$.

**Claim 5 (the matrix exponential).**
(a) $`\exp\colon\mathcal A\to\mathcal A`$ is continuously differentiable, and $`D\exp(0)`$ is the identity.
(b) $`\exp(Y)\in\mathcal B`$ for every $`Y\in\mathcal B`$.

*Proof.* (a) For $`X,W\in\mathcal A`$ put $`E'_X(W)=\sum_{k\ge1}\frac1{k!}\sum_{j=0}^{k-1}X^jWX^{k-1-j}`$. The $`k`$-th term has norm at most $`\lVert X\rVert^{k-1}\lVert W\rVert/(k-1)!`$. So the series converges absolutely, $`E'_X`$ is linear in $`W`$, $`\lVert E'_X\rVert\le e^{\lVert X\rVert}`$, and $`E'_0(W)=W`$.

*Derivative.* $`(X+W)^k-X^k-\sum_jX^jWX^{k-1-j}`$ is the sum of the words of length $`k`$ in $`X`$ and $`W`$ that contain $`W`$ at least twice. Bounding each word by the product of the norms of its letters, with $`\alpha=\lVert X\rVert`$ and $`\omega=\lVert W\rVert`$, its norm is at most $`(\alpha+\omega)^k-\alpha^k-k\alpha^{k-1}\omega`$. Dividing by $`k!`$ and summing over $`k`$ gives

```math
\lVert\exp(X+W)-\exp X-E'_X(W)\rVert\le e^{\alpha}\bigl(e^{\omega}-1-\omega\bigr)\le e^{\alpha}\omega^2e^{\omega},
```

which is $`o(\omega)`$. So $`D\exp(X)=E'_X`$.

*Continuity of the derivative.* Let $`\lVert X\rVert,\lVert X'\rVert\le r`$. The telescoping identity $`X^j-X'^j=\sum_{i< j}X^i(X-X')X'^{j-1-i}`$ gives $`\lVert X^j-X'^j\rVert\le jr^{j-1}\lVert X-X'\rVert`$. Hence, for $`j+m=k-1`$,

```math
\lVert X^jWX^m-X'^jWX'^m\rVert\le (k-1)r^{k-2}\lVert X-X'\rVert\,\lVert W\rVert .
```

Summing over the $`k`$ values of $`j`$ and dividing by $`k!`$ gives a bound $`r^{k-2}/(k-2)!`$ for $`k\ge2`$; the term $`k=1`$ does not depend on $`X`$. Therefore $`\lVert E'_X-E'_{X'}\rVert\le e^r\lVert X-X'\rVert`$. So $`X\mapsto D\exp(X)`$ is continuous, and in particular $`\exp`$ is continuous.
(b) The partial sums of the exponential series of $`Y\in\mathcal B`$ lie in the subalgebra $`\mathcal B`$, and $`\mathcal B`$ is closed. $`\square`$

**Claim 6 (properties of $`L`$).** For every $`Z\in\mathcal A`$:
(a) $`L`$ is real-linear and continuous, and $`L(Z)\in\mathfrak u(J)`$;
(b) $`L(Z)\in\mathcal B`$, and $`L(Z)`$ has zero diagonal;
(c) $`N(Z)=L(Z)-P_-Z=-J(P_-Z)^*J`$ lies in $`\mathcal B\cap\mathcal T`$ and has zero diagonal;
(d) $`P_-(L(Z))=P_-Z`$;
(e) $`\rho_\tau(L(Z))x_\tau=\rho_\tau(P_-Z)x_\tau`$ for every $`\tau`$.

*Proof.* (a) $`P_-`$ is complex-linear, and $`A\mapsto JA^*J`$ is real-linear; both are continuous. The lemma [the lower Lie part lies in the unitary Lie algebra](grh_lower_lie_part_mem_unitary_lie.md), with $`c=0`$, gives $`L(Z)\in\mathfrak u(J)`$.
(b), (c) The matrix $`P_-Z`$ is supported in $`S_-`$, and $`(P_-Z)^*`$ is supported in the transposed set $`S_+`$. Conjugation by $`J`$ multiplies the $`(a,c)`$ entry by $`\varepsilon_a\varepsilon_c`$, so $`N(Z)`$ is supported in $`S_+`$. Both $`S_-`$ and $`S_+`$ lie in $`\{\varepsilon'_a=\varepsilon'_c,\ a\ne c\}`$, which gives membership in $`\mathcal B`$ and zero diagonals. Pairs in $`S_+`$ have $`o(a)< o(c)`$, so $`N(Z)\in\mathcal T`$.
(d) $`S_+\cap S_-=\varnothing`$, so $`P_-N(Z)=0`$, and $`P_-P_-Z=P_-Z`$.
(e) By (c) and Claim 2, $`\rho_\tau(N(Z))x_\tau=\bigl(\sum_au_\tau(a)N(Z)_{aa}\bigr)x_\tau=0`$. Now use linearity of $`\rho_\tau`$. $`\square`$

**Claim 7 (Borel chart near $`I`$).** There are a map $`\psi\colon\mathcal A\to\mathcal A`$ and an open neighbourhood $`V`$ of $`I`$ with the following properties. First, $`\psi(I)=0`$ and $`\psi(I+K)=K+o(\lVert K\rVert)`$ as $`K\to0`$. Second, for every $`S\in V\cap\mathcal B`$, with $`Z=\psi(S)`$, $`a(Z)=\exp(L(Z))`$ and $`T(Z)=I+Z-L(Z)`$:

- $`S=a(Z)T(Z)`$;
- $`a(Z)\in U(J)\cap\mathcal B`$;
- $`T(Z)`$ is a Borel matrix in $`\mathcal B`$ with $`T(Z)_{aa}=1+Z_{aa}`$.

*Proof.* Let $`\Theta(Z)=\exp(L(Z))\,(I+Z-L(Z))`$ on the real vector space $`\mathcal A`$. By Claim 5(a) and the linearity of $`L`$, $`\Theta`$ is continuously differentiable, being a product (a continuous bilinear operation) of two continuously differentiable maps. By the product rule and $`L(0)=0`$,

```math
D\Theta(0)W=D\exp(0)(L(W))\cdot I+I\cdot(W-L(W))=W .
```

So $`D\Theta(0)`$ is the identity, and $`\Theta(0)=I`$. The [local inversion theorem](../library/dieudonne_foundations_modern_analysis/assets/lib_local_inversion_theorem.md) gives open sets $`U_0\ni0`$ and $`V_0\ni I`$ such that $`\Theta\colon U_0\to V_0`$ is a bijection whose inverse $`\psi_0`$ is differentiable at $`I`$ with derivative the identity. Let $`\psi=\psi_0`$ on $`V_0`$ and $`\psi=0`$ elsewhere. Then $`\psi(I)=0`$, and differentiability at $`I`$ is the stated expansion. Put $`V=V_0\cap\mathrm{GL}_n(\mathbb C)`$, which is open and contains $`I`$.

Let $`S\in V\cap\mathcal B`$ and $`Z=\psi(S)\in U_0`$. Then $`\Theta(Z)=S`$, that is, $`S=a(Z)T(Z)`$. Since $`L(Z)\in\mathfrak u(J)`$ (Claim 6(a)), $`a(Z)\in U(J)`$ by the definition of the exponential map. Also $`a(Z)\in\mathcal B`$ by Claims 5(b) and 6(b). Hence $`a(Z)^{-1}\in\mathcal B`$ by Claim 1(c), so $`T(Z)=a(Z)^{-1}S\in\mathcal B`$, and $`T(Z)`$ is invertible because $`S`$ and $`a(Z)`$ are.

Next, $`T(Z)\in\mathcal T`$. Take $`(i,j)`$ with $`o(j)< o(i)`$; then $`i\ne j`$, so $`I_{ij}=0`$. If $`\varepsilon'_i=\varepsilon'_j`$, then $`(i,j)\in S_-`$, and $`(Z-L(Z))_{ij}=\bigl(P_-(Z-L(Z))\bigr)_{ij}=0`$ by Claim 6(d). If $`\varepsilon'_i\ne\varepsilon'_j`$, then $`T(Z)_{ij}=0`$ because $`T(Z)\in\mathcal B`$. Finally, $`L(Z)`$ has zero diagonal (Claim 6(b)), so $`T(Z)_{aa}=1+Z_{aa}`$. $`\square`$

**Claim 8 (differentiability from rays).** Let $`E`$ be a finite-dimensional complex normed space, $`f\colon E\to X`$ a map, and $`D\colon E\to\mathcal L_{\mathbb C}(E,X)`$ continuous for the operator norm. Assume that for every $`W\in E`$ and $`t\in\mathbb R`$, the map $`s\mapsto f(sW)`$ is differentiable at $`t`$ with derivative $`D(tW)(W)`$. Then $`f`$ is complex Fréchet differentiable at $`0`$ with derivative $`D(0)`$.

*Proof.* Let $`\eta>0`$, and choose $`\delta>0`$ with $`\lVert D(Z)-D(0)\rVert\le\eta`$ whenever $`\lVert Z\rVert\le\delta`$. Fix $`W`$ with $`\lVert W\rVert\le\delta`$ and put $`g(s)=f(sW)-sD(0)W`$. This map is differentiable on $`\mathbb R`$ with $`g'(s)=(D(sW)-D(0))W`$, so $`\lVert g'(s)\rVert\le\eta\lVert W\rVert`$ for $`s\in[0,1]`$. The [mean value inequality](../library/dieudonne_foundations_modern_analysis/assets/lib_mean_value_inequality_banach.md) gives

```math
\lVert f(W)-f(0)-D(0)W\rVert=\lVert g(1)-g(0)\rVert\le\eta\lVert W\rVert .
```

Since $`D(0)`$ is complex-linear and continuous, the claim follows. $`\square`$

**Claim 9 (local holomorphy of $`G_\tau`$).** Let $`\tau\in\Phi`$ and $`y_0\in\Omega`$. Then there is a neighbourhood $`\mathcal N`$ of $`y_0`$ contained in $`\Omega`$, and $`G_\tau`$ is complex Fréchet differentiable at $`y_0`$. Consequently $`\Omega`$ is open, and $`G_\tau`$ is complex differentiable at every point of $`\Omega`$.

*Proof.* Write $`u,\rho,x,c`$ for the $`\tau`$-data, and fix $`(h,b)\in P(y_0)`$. The matrices $`h`$ and $`b`$ are invertible elements of $`\mathcal B`$, so $`h^{-1},b^{-1}\in\mathcal B`$ by Claim 1(c). Define $`A(y)=\Pi(h^{-1}yb^{-1})`$. Then $`A`$ is complex-linear and continuous with values in $`\mathcal B`$, and by Claim 1(e), $`A(y)=h^{-1}\Pi(y)b^{-1}`$. In particular $`A(y_0)=h^{-1}hbb^{-1}=I`$. Let $`\mathcal N=A^{-1}(V)`$, an open neighbourhood of $`y_0`$.

For $`y\in\mathcal N`$, put $`Z=\psi(A(y))`$. Claim 7, applied to $`S=A(y)\in V\cap\mathcal B`$, gives

```math
\Pi(y)=h\,A(y)\,b=\bigl(h\,a(Z)\bigr)\bigl(T(Z)\,b\bigr).
```

Here $`h\,a(Z)\in U(J)\cap\mathcal B`$, and $`T(Z)b`$ is Borel (Claim 1(c)) and lies in $`\mathcal B`$. So $`(h\,a(Z),T(Z)b)\in P(y)`$, hence $`y\in\Omega`$. By Claim 4 and Claim 1(a), with $`T(Z)_{aa}=1+Z_{aa}`$,

```math
G_\tau(y)=\chi_u\bigl(T(Z)b\bigr)\,c\bigl(h\exp(L(Z))\bigr)x=q(Z)\,C(Z),
```

where $`q(Z)=\prod_a\bigl((1+Z_{aa})b_{aa}\bigr)^{u(a)}`$ and $`C(Z)=c(h\exp(L(Z)))\,x`$ are defined for all $`Z\in\mathcal A`$. Thus $`G_\tau=H\circ\psi\circ A`$ on $`\mathcal N`$, where $`H=qC`$.

*$`H`$ is complex differentiable at $`0`$.* Each factor $`Z\mapsto(1+Z_{aa})b_{aa}`$ is complex-affine and takes the value $`b_{aa}\ne0`$ at $`0`$ (Claim 1(b)). The map $`w\mapsto w^{k}`$, $`k\in\mathbb Z`$, is holomorphic on $`\mathbb C\setminus\{0\}`$. So $`q`$ is complex differentiable at $`0`$.

For $`C`$, apply Claim 8 with $`E=\mathcal A`$, $`f=C`$ and $`D_Z(W)=c(h\exp(L(Z)))\bigl(\rho(P_-W)x\bigr)`$. Each $`D_Z`$ is complex-linear, because $`P_-`$, $`\rho`$ and $`c(\cdot)`$ are. Writing $`P_-W=\sum_{(a,d)\in S_-}W_{ad}e_{ad}`$, we get $`D_Z(W)=\sum_{(a,d)\in S_-}W_{ad}\,v_{ad}(Z)`$ with $`v_{ad}(Z)=c(h\exp(L(Z)))(E^\tau_{ad}x)`$. The map $`Z\mapsto h\exp(L(Z))\in U(J)`$ is continuous, since its matrix and the inverse matrix $`\exp(-L(Z))h^{-1}`$ are continuous in $`Z`$ (Claims 5(a) and 6(a)). Hence each $`v_{ad}`$ is continuous by hypothesis 3, with $`y=E^\tau_{ad}x`$. Let $`\kappa_{ad}`$ be the norm of the coordinate functional $`W\mapsto W_{ad}`$. Then

```math
\lVert D_Z-D_{Z'}\rVert\le\sum_{(a,d)\in S_-}\kappa_{ad}\lVert v_{ad}(Z)-v_{ad}(Z')\rVert,
```

so $`D`$ is continuous.

For the ray condition, fix $`W`$. By real-linearity of $`L`$, $`C(sW)=c(h\exp(sL(W)))x`$ for real $`s`$. Since $`L(W)\in\mathfrak u(J)`$, hypothesis 2 (with $`g=h`$, $`Y=L(W)`$, $`y=x`$) shows that $`s\mapsto C(sW)`$ is differentiable at $`t`$ with derivative $`c(h\exp(tL(W)))(\rho(L(W))x)`$. By Claim 6(e), this equals $`c(h\exp(L(tW)))(\rho(P_-W)x)=D_{tW}(W)`$. Claim 8 then shows that $`C`$ is complex differentiable at $`0`$. By the product rule, $`H=qC`$ is complex differentiable at $`0`$.

*Chain rule.* By Claim 7, $`\psi(I)=0`$ and $`\psi(I+K)=K+o(\lVert K\rVert)`$. Since the identity is complex-linear, $`\psi`$ is complex Fréchet differentiable at $`I`$ with derivative the identity. Also $`A`$ is complex-linear with $`A(y_0)=I`$. By the chain rule, $`H\circ\psi\circ A`$ is complex differentiable at $`y_0`$, and so is $`G_\tau`$, which agrees with it on the neighbourhood $`\mathcal N`$. Since $`y_0\in\Omega`$ was arbitrary, the consequences follow. $`\square`$

**Claim 10 (conclusion).** Define $`F'\colon\mathcal A^\Phi\to\mathbb C`$ by $`F'(y)=\ell\bigl((G_\tau(y_\tau))_{\tau\in\Phi}\bigr)`$. This single function witnesses that $`F`$ is [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`u`$.

*Proof.* Let $`h\colon\Phi\to U(J)`$ and $`b\colon\Phi\to\mathcal A`$ satisfy the conditions of the definition: each $`b_\tau`$ is Borel, and $`h_\tau,b_\tau\in\mathcal B`$. Put $`z_\tau=h_\tau b_\tau`$. Then $`z_\tau\in\mathcal B`$, so $`\Pi(z_\tau)=z_\tau`$ and $`(h_\tau,b_\tau)\in P(z_\tau)`$. In particular $`z_\tau\in\Omega`$ and

```math
G_\tau(z_\tau)=\chi_{u_\tau}(b_\tau)\,c_\tau(h_\tau)\,x_\tau .
```

*Analyticity.* The set $`\mathcal U=\{y\in\mathcal A^\Phi:y_\tau\in\Omega\text{ for all }\tau\}`$ is open, because $`\Omega`$ is open (Claim 9) and $`\Phi`$ is finite, and it contains $`z`$. Take $`y\in\mathcal U`$. Each map $`y\mapsto G_\tau(y_\tau)`$ is complex differentiable at $`y`$, by Claim 9 composed with the complex-linear projection onto the $`\tau`$-th factor. The continuous multilinear form $`\ell`$ is complex differentiable everywhere, with derivative $`w\mapsto\sum_{\tau\in\Phi}\ell(v^{(\tau,w)})`$ at $`v\in X^\Phi`$, where $`v^{(\tau,w)}`$ is the tuple $`v`$ with coordinate $`\tau`$ replaced by $`w_\tau`$. By the chain rule, $`F'`$ is complex differentiable at every point of the open set $`\mathcal U`$. The space $`\mathcal A^\Phi\cong\mathbb C^{\Phi\times n\times n}`$ is finite-dimensional. So the theorem that [complex differentiable functions of several variables are analytic](../library/hormander_complex_analysis_several_variables/assets/lib_holomorphic_several_variables_analytic.md) shows that $`F'`$ is complex analytic at $`z`$.

*Weight identity.* Since $`\ell`$ is multilinear, the scalars $`\chi_{u_\tau}(b_\tau)`$ can be pulled out of their slots:

```math
F'(z)=\ell\bigl((\chi_{u_\tau}(b_\tau)\,c_\tau(h_\tau)x_\tau)_\tau\bigr)=\Bigl(\prod_{\tau\in\Phi}\prod_{i\in n}(b_\tau)_{ii}^{u_\tau(i)}\Bigr)\,\ell\bigl((c_\tau(h_\tau)x_\tau)_\tau\bigr)=\Bigl(\prod_{\tau}\chi_{u_\tau}(b_\tau)\Bigr)F(h).
```

This is the required identity. $`\square`$

## Formalization

```lean
lemma HCParam.IsKHighest.isHolOfWeight_coeffMap {c : Φ → USign ε → M →ₗ[ℂ] X} (hx : ∀ τ,
  (toHCParam ε' (-o)).IsKHighest (ρ τ) (u τ) (x τ)) (hd : ∀ τ, (ρ τ).IsCoeffMap (c τ)) (ℓ :
  ContinuousMultilinearMap ℂ _ ℂ) (hc : ∀ τ y, Continuous (c τ · y)
  := by dsimp; fun_prop) : IsHolOfWeight ε o u (fun h ↦ ℓ fun τ ↦ c τ (h τ) (x τ)) ε' := by
```

Section variables: `{n Φ} [Fintype n] [Fintype Φ] (ε ε' : n → ℤˣ) (o : n → ℤ)`, `{M X} [AddCommGroup M] [Module ℂ M] {u ρ x : Φ → _}`, `[NormedAddCommGroup X] [NormedSpace ℂ X] [CompleteSpace X] (ho : o.Injective)`.
