---
type: lemma
title: "Weak approximation for the adelic unitary group of a framed Hermitian space"
status: draft
source:
  kind: note
depends_on: [grh_is_unit_j, grh_conj_transpose_j, lib_strong_approximation]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_space_gamma, grh_rat_embed, grh_to_rat_coords, grh_g_mat, grh_g_inf_2, grh_std_form_2, grh_to_adele_2, grh_component_on]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.weak_approximation"
  module: "Lib.Adelic.Landherr.WeakApprox"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Landherr/WeakApprox.lean"
  lines: "47-59"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), $`n`$ a finite index set, $`s\colon n\to\mathbb Z^\times`$, and $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ on $`n`$, with [rational subgroup](../definitions/grh_space_gamma.md) $`\Gamma_V\subseteq G(E,s)=G_\infty\times G_f`$. Let $`S`$ be a finite set of finite places of $`E`$ and let $`G_f^{S}=\{h\in G_f: h_w=1\text{ for every }w\in S\}`$, where $`h_w`$ is the component of $`h`$ at $`w`$. Then the map

```math
\Gamma_V\times G_f^{S}\longrightarrow G(E,s),\qquad(\gamma,h)\longmapsto\gamma\,(1,h),
```

has dense image.

## Proof

Throughout, $`c\mapsto\bar c`$ is complex conjugation of the CM field $`E`$, the nontrivial automorphism of $`E`$ over its maximal totally real subfield $`E^+`$. $`V_\infty`$ is the set of infinite places of $`E`$. For $`w\in V_\infty`$, $`\Phi_w\colon E\to\mathbb C`$ is the chosen embedding inducing $`w`$. Write $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$ for the adelic point of $`V`$ and $`J\in M_n(E)`$ for its matrix, so that $`x_V^{\mathrm H}\iota(J)x_V=J_{s,\mathbb A}`$, with $`\iota`$ the [diagonal embedding](../definitions/grh_to_adele_2.md) applied entrywise and $`J_{s,\mathbb A}`$ the [standard form](../definitions/grh_std_form_2.md).

**Conventions.**

(a) *Embeddings commute with conjugation:* $`\sigma(\bar c)=\overline{\sigma(c)}`$ for every ring homomorphism $`\sigma\colon E\to\mathbb C`$. Pick $`\alpha\in E\setminus E^+`$ and put $`\delta=\alpha-\bar\alpha`$. Then $`\delta\ne0`$, $`\bar\delta=-\delta`$, $`\delta\notin E^+`$, $`\delta^2\in E^+`$ and $`E=E^+\oplus E^+\delta`$. Since $`E^+`$ is totally real, $`\sigma(E^+)\subseteq\mathbb R`$, so $`\sigma(\delta)^2\in\mathbb R`$. If $`\sigma(\delta)`$ were real, then $`\sigma(E)\subseteq\mathbb R`$, contradicting that $`E`$ is totally complex. Hence $`\sigma(\delta)\in i\mathbb R`$. For $`c=a+b\delta`$ with $`a,b\in E^+`$ this gives $`\overline{\sigma(c)}=\sigma(a)-\sigma(b)\sigma(\delta)=\sigma(\bar c)`$.

(b) *The involution of $`\mathbb A_E`$&#8203;* is the one induced by complex conjugation of $`E`$, as fixed in the ambient setting (see [the rational embedding](../definitions/grh_rat_embed.md)). On $`\prod_{w\in V_\infty}\mathbb C`$ it is complex conjugation in each coordinate. For a finite place $`w`$, let $`\bar w`$ be the finite place with $`|c|_{\bar w}=|\bar c|_w`$. Conjugation is an isometry $`(E,|\cdot|_{\bar w})\to(E,|\cdot|_w)`$, so it extends to a continuous ring isomorphism $`\kappa_w\colon E_{\bar w}\to E_w`$, which maps $`\mathcal O_{\bar w}`$ onto $`\mathcal O_w`$. On $`\mathbb A_{E,f}`$ the involution is $`(a^*)_w=\kappa_w(a_{\bar w})`$. Both involutions are continuous. By (a), $`\iota(\bar c)=\iota(c)^*`$. For a matrix $`X`$ over a ring with involution, $`X^{\mathrm H}`$ is the conjugate transpose. It satisfies $`(XY)^{\mathrm H}=Y^{\mathrm H}X^{\mathrm H}`$ and $`(X^{-1})^{\mathrm H}=(X^{\mathrm H})^{-1}`$.

(c) *Unitary groups.* For a ring $`\Lambda`$ with involution and $`B\in M_n(\Lambda)`$, $`U(B)(\Lambda)=\{g\in\mathrm{GL}_n(\Lambda):g^{\mathrm H}Bg=B\}`$. Thus $`G(E,s)=G_\infty\times G_f`$ with $`G_\infty=\prod_{w\in V_\infty}U(\mathrm{diag}(s))(\mathbb C)`$ ([definition](../definitions/grh_g_inf_2.md)) and $`G_f=U(I_n)(\mathbb A_{E,f})`$. For $`g\in G`$, $`\mathrm{mat}(g)\in M_n(\mathbb A_E)`$ is its [adelic matrix](../definitions/grh_g_mat.md). Since evaluation is componentwise, $`\mathrm{mat}(g)^{\mathrm H}J_{s,\mathbb A}\mathrm{mat}(g)=J_{s,\mathbb A}`$ for every $`g\in G`$: at $`w\in V_\infty`$ this reads $`g_w^{\mathrm H}\mathrm{diag}(s)g_w=\mathrm{diag}(s)`$, and at the finite part it reads $`g_f^{\mathrm H}g_f=1`$. Also $`\mathrm{mat}`$ is multiplicative.

**Claim 0 (topology).** The map $`\mathrm{mat}\colon G\to M_n(\mathbb A_E)`$ is a topological embedding.

*Proof.* $`G`$ carries the product topology of the subspace topologies of $`U(\mathrm{diag}(s))(\mathbb C)\subseteq\mathrm{GL}_n(\mathbb C)`$, one per $`w\in V_\infty`$, and of $`G_f\subseteq\mathrm{GL}_n(\mathbb A_{E,f})`$. Here $`\mathrm{GL}_n`$ of a topological ring carries the unit-group topology, for which $`g\mapsto(g,g^{-1})\in M_n\times M_n`$ is an embedding. Let $`B`$ be an invertible Hermitian matrix. On $`U(B)`$ we have $`g^{-1}=B^{-1}g^{\mathrm H}B`$, a continuous function of the matrix $`g`$ because the involution is continuous. So on $`U(B)`$ the unit-group topology equals the subspace topology from $`M_n`$. Finally, $`M_n(\mathbb A_E)=\prod_{w\in V_\infty}M_n(\mathbb C)\times M_n(\mathbb A_{E,f})`$ as topological spaces, and $`\mathrm{mat}`$ is the product of the inclusions. $`\square`$

**Notation for the finitely many relevant places.** Put $`T=S\cup\overline S`$, where $`\overline S=\{\bar w:w\in S\}`$. Since $`w\mapsto\bar w`$ is an involution, $`T`$ is finite and closed under $`w\mapsto\bar w`$. Put $`P=V_\infty\sqcup T`$. For $`w\in V_\infty`$ put $`E_w=\mathbb C`$ and $`c^{(w)}=\Phi_w(c)`$. For $`w\in T`$, $`c^{(w)}`$ is the image of $`c`$ in the completion $`E_w`$. Let

```math
R=\prod_{w\in P}E_w,
```

with componentwise operations and the product topology. Give $`R`$ the involution $`(a^*)_w=\overline{a_w}`$ for $`w\in V_\infty`$ and $`(a^*)_w=\kappa_w(a_{\bar w})`$ for $`w\in T`$. This makes sense because $`\bar w\in T`$, and it is continuous. Let $`\rho\colon E\to R`$, $`c\mapsto(c^{(w)})_{w\in P}`$, and let $`r\colon\mathbb A_E\to R`$ send an adele to its components at the places of $`P`$. Both are ring homomorphisms and $`r`$ is continuous. Moreover $`r\circ\iota=\rho`$, $`\rho(\bar c)=\rho(c)^*`$ by (a) and (b), and $`r(a^*)=r(a)^*`$ by (b), since $`T`$ is closed under conjugation. Apply $`\rho`$ and $`r`$ entrywise to matrices; they commute with $`{}^{\mathrm H}`$, with products and with inverses. Note $`M_n(R)=\prod_{w\in P}M_n(E_w)`$. A matrix $`X\in M_n(R)`$ is invertible iff $`\det X\in R^\times=\prod_wE_w^\times`$, and on the invertible matrices $`X\mapsto X^{-1}=(\det X)^{-1}\mathrm{adj}X`$ is continuous, since $`R^\times`$ is open in $`R`$ and inversion on it is continuous.

By [invertibility of the Gram matrix](grh_is_unit_j.md), $`J`$ is invertible. By [the Gram matrix is Hermitian](grh_conj_transpose_j.md), $`J^{\mathrm H}=J`$. Put $`J_R=\rho(J)\in M_n(R)`$. Then $`J_R`$ is invertible and $`J_R^{\mathrm H}=J_R`$.

**Claim 1 (Cayley transform).** Let $`\Lambda`$ be a commutative ring with involution $`\lambda\mapsto\lambda^*`$ in which $`2`$ is invertible. Let $`H\in M_n(\Lambda)`$ be invertible with $`H^{\mathrm H}=H`$, and let $`\mu\in\Lambda`$ with $`\mu^*\mu=1`$. Call $`Y\in M_n(\Lambda)`$ *$`H`$-skew* if $`Y^{\mathrm H}H+HY=0`$.

1. If $`Y`$ is $`H`$-skew and $`1-Y`$ is invertible, then $`C_\mu(Y):=\mu(1+Y)(1-Y)^{-1}`$ lies in $`U(H)(\Lambda)`$.
2. If $`Z\in U(H)(\Lambda)`$ and $`Z+\mu`$ is invertible, then $`Y:=(Z-\mu)(Z+\mu)^{-1}`$ is $`H`$-skew, $`1-Y`$ is invertible, and $`C_\mu(Y)=Z`$.

*Proof.* (i) Skewness gives $`(1+Y)^{\mathrm H}H=H-HY=H(1-Y)`$ and $`(1-Y)^{\mathrm H}H=H(1+Y)`$. With $`C=C_\mu(Y)`$, $`\mu^*\mu=1`$ and the fact that $`1+Y`$ and $`1-Y`$ commute, we get

```math
C^{\mathrm H}HC=((1-Y)^{\mathrm H})^{-1}H(1-Y)(1+Y)(1-Y)^{-1}=((1-Y)^{\mathrm H})^{-1}H(1+Y)=((1-Y)^{\mathrm H})^{-1}(1-Y)^{\mathrm H}H=H.
```

Taking determinants gives $`\det(C)^*\det(C)=1`$, so $`C`$ is invertible and $`C\in U(H)(\Lambda)`$.

(ii) All matrices below are polynomials in $`Z`$ or inverses of such, so they commute. We have $`1-Y=\big((Z+\mu)-(Z-\mu)\big)(Z+\mu)^{-1}=2\mu(Z+\mu)^{-1}`$, which is invertible because $`\mu`$ is a unit ($`\mu^*\mu=1`$). Similarly $`1+Y=2Z(Z+\mu)^{-1}`$. Hence $`C_\mu(Y)=\mu\cdot2Z(Z+\mu)^{-1}\cdot(Z+\mu)(2\mu)^{-1}=Z`$.

For skewness, $`Z^{\mathrm H}HZ=H`$ gives $`Z^{\mathrm H}=HZ^{-1}H^{-1}`$, so $`(Z\pm\mu)^{\mathrm H}=H(Z^{-1}\pm\mu^*)H^{-1}`$. Using $`\mu^*\mu=1`$ one checks $`Z^{-1}+\mu^*=\mu^*Z^{-1}(Z+\mu)`$ and $`Z^{-1}-\mu^*=\mu^*Z^{-1}(\mu-Z)`$. In particular $`Z^{-1}+\mu^*`$ is invertible, and

```math
Y^{\mathrm H}=\big((Z+\mu)^{\mathrm H}\big)^{-1}(Z-\mu)^{\mathrm H}=H(Z^{-1}+\mu^*)^{-1}(Z^{-1}-\mu^*)H^{-1}=H(Z+\mu)^{-1}(\mu-Z)H^{-1}=-HYH^{-1}.
```

Thus $`Y^{\mathrm H}H=-HY`$. $`\square`$

**Claim 2 (norm-one elements).** The set $`\{\mu\in E:\mu\bar\mu=1\}`$ is infinite.

*Proof.* Let $`\delta`$ be as in (a). For $`t\in\mathbb Q`$, $`t\pm\delta\ne0`$ because $`\delta\notin\mathbb Q`$. Put $`\mu_t=(t+\delta)(t-\delta)^{-1}`$. Since $`\bar\delta=-\delta`$, $`\bar\mu_t=(t-\delta)(t+\delta)^{-1}=\mu_t^{-1}`$. If $`\mu_t=\mu_{t'}`$, then $`(t+\delta)(t'-\delta)=(t'+\delta)(t-\delta)`$, i.e. $`2(t'-t)\delta=0`$, so $`t=t'`$. $`\square`$

**Claim 3 (density).** $`\rho(E)`$ is dense in $`R`$. Hence $`\rho(M_n(E))`$ is dense in $`M_n(R)\cong R^{n\times n}`$.

*Proof.* $`E`$ has infinitely many finite places, since every rational prime lies below one, and $`T`$ is finite. Choose a finite place $`v_0\notin T`$. For $`w\in V_\infty`$, the extension of $`\Phi_w`$ identifies the completion of $`E`$ at $`w`$ with $`\mathbb C`$ ($`\Phi_w`$ induces $`w`$). Under this identification $`|\cdot|_w`$ is a power of the usual absolute value, so it defines the usual topology. Let $`\alpha\in R`$ and $`\varepsilon>0`$. Apply the [strong approximation theorem](../library/cassels_global_fields/assets/lib_strong_approximation.md) to $`k=E`$, the place $`v_0`$ and the finite set $`P\not\ni v_0`$. It gives $`c\in E`$ with $`|c^{(w)}-\alpha_w|_w<\varepsilon`$ for all $`w\in P`$. The sets $`\prod_{w\in P}\{z:|z-\alpha_w|_w<\varepsilon\}`$ form a neighbourhood basis of $`\alpha`$ in $`R`$, so $`\rho(E)`$ is dense. The matrix statement follows entrywise. $`\square`$

**Claim 4 (rational approximation of local unitary matrices).** Let $`k\in M_n(R)`$ satisfy $`k^{\mathrm H}J_Rk=J_R`$. For every neighbourhood $`N'`$ of $`k`$ in $`M_n(R)`$ there is $`\gamma_0\in U(J)(E)`$ with $`\rho(\gamma_0)\in N'`$.

*Proof.* Taking determinants gives $`\det(k)^*\det(k)=1`$, so $`k`$ is invertible and $`k\in U(J_R)(R)`$.

*Choice of the shift.* For each $`w\in P`$, $`\lambda\mapsto\det(\lambda\cdot1+k_w)`$ is a monic polynomial of degree $`n`$ over the field $`E_w`$, so it has at most $`n`$ roots. The map $`\mu\mapsto\mu^{(w)}`$ is injective, being a field homomorphism. So at most $`n|P|`$ elements $`\mu\in E`$ have $`\det(\mu^{(w)}+k_w)=0`$ for some $`w\in P`$. By Claim 2 we may fix $`\mu\in E`$ with $`\mu\bar\mu=1`$ and $`\det(\mu^{(w)}+k_w)\ne0`$ for all $`w\in P`$. Then $`k+\rho(\mu)`$ is invertible in $`M_n(R)`$, and $`\rho(\mu)^*\rho(\mu)=\rho(\bar\mu\mu)=1`$.

*Local Cayley parameter.* Apply Claim 1(ii) with $`\Lambda=R`$, $`H=J_R`$, $`Z=k`$ and the scalar $`\rho(\mu)`$. The matrix $`Y_k=(k-\rho(\mu))(k+\rho(\mu))^{-1}`$ is $`J_R`$-skew, $`1-Y_k`$ is invertible, and $`C_{\rho(\mu)}(Y_k)=k`$. Put $`B=J_RY_k`$. Then $`B^{\mathrm H}=Y_k^{\mathrm H}J_R=-J_RY_k=-B`$.

*A continuous map onto unitary matrices.* Define the continuous map $`F\colon M_n(R)\to M_n(R)`$, $`F(X)=\tfrac12J_R^{-1}(X-X^{\mathrm H})`$. Then $`F(B)=J_R^{-1}B=Y_k`$. The set $`U_0=\{X:1-F(X)\text{ invertible}\}`$ is open and contains $`B`$. On $`U_0`$ the map $`\Theta(X)=\rho(\mu)(1+F(X))(1-F(X))^{-1}`$ is continuous, and $`\Theta(B)=k`$. Choose an open $`N_0`$ with $`B\in N_0\subseteq U_0`$ and $`\Theta(N_0)\subseteq N'`$.

*Rational point.* By Claim 3 there is $`A\in M_n(E)`$ with $`\rho(A)\in N_0`$. Put $`Y=\tfrac12J^{-1}(A-A^{\mathrm H})\in M_n(E)`$. Since $`J^{\mathrm H}=J`$, $`Y^{\mathrm H}J=(JY)^{\mathrm H}=\tfrac12(A^{\mathrm H}-A)=-JY`$, so $`Y`$ is $`J`$-skew. Moreover $`\rho(Y)=F(\rho(A))`$, so $`\rho(1-Y)=1-F(\rho(A))`$ is invertible. Hence $`\rho(\det(1-Y))\in R^\times`$, so $`\det(1-Y)\ne0`$ and $`1-Y`$ is invertible over $`E`$. By Claim 1(i) with $`\Lambda=E`$, $`H=J`$ and $`\mu`$, $`\gamma_0:=C_\mu(Y)\in U(J)(E)`$. Because $`\rho`$ is a ring homomorphism, $`\rho(\gamma_0)=\Theta(\rho(A))\in N'`$. $`\square`$

**Claim 5 (truncation to the places of $`P`$).** Let $`e\in\mathbb A_{E,f}`$ have component $`1`$ at the places of $`T`$ and $`0`$ at the other finite places. For $`h\in G_f`$ put $`h_T=eh+(1-e)\cdot1`$, so that $`(h_T)_w=h_w`$ for $`w\in T`$ and $`(h_T)_w=1`$ otherwise. This is the [cutoff](../definitions/grh_component_on.md) on $`S\cup\overline S`$. Then $`h_T\in G_f`$. Hence $`\pi(y)=(y_\infty,(y_f)_T)`$ defines a map $`\pi\colon G\to G`$. Moreover there is a continuous map $`\Psi\colon M_n(R)\to M_n(\mathbb A_E)`$ with $`\mathrm{mat}(\pi(y))=\Psi(r(\mathrm{mat}(y)))`$ for all $`y\in G`$.

*Proof.* We have $`e^2=e`$ and $`e(1-e)=0`$. Also $`e^*=e`$, because $`(e^*)_w=\kappa_w(e_{\bar w})`$ and $`\bar w\in T`$ iff $`w\in T`$. Hence $`h_T^{\mathrm H}h_T=(eh^{\mathrm H}+(1-e))(eh+(1-e))=eh^{\mathrm H}h+(1-e)=1`$, so $`h_T`$ is unitary, hence in $`G_f`$. For $`a=(a_w)_{w\in P}\in M_n(R)`$, let $`\Psi(a)`$ have infinite part $`(a_w)_{w\in V_\infty}`$ and finite part $`\sum_{w\in T}s_w(a_w)+(1-e)\cdot1`$. Here $`s_w\colon M_n(E_w)\to M_n(\mathbb A_{E,f})`$ puts its argument at the place $`w`$ and $`0`$ at all other finite places. Each $`s_w`$ is continuous: it takes values in the open subring $`\prod_{v\in T}E_v\times\prod_{v\notin T}\mathcal O_v`$, which carries the product topology. So $`\Psi`$ is continuous. The finite adeles $`\big((y_f)_T\big)`$ and $`\sum_{w\in T}s_w(y_w)+(1-e)`$ have the same component at every finite place, so they are equal. The infinite parts agree by definition. $`\square`$

**Claim 6 (splitting off the part trivial on $`S`$).** Let $`g,x\in G`$ and put $`z=x^{-1}\pi(x)\pi(g)^{-1}g\in G`$. Then $`z=(1,h)`$ with $`h\in G_f^{S}`$, and $`x(1,h)=\pi(x)\pi(g)^{-1}g`$.

*Proof.* $`\pi`$ does not change infinite parts, so $`z_\infty=x_\infty^{-1}x_\infty g_\infty^{-1}g_\infty=1`$. For $`w\in S\subseteq T`$, evaluation at $`w`$ is a ring homomorphism, so it is multiplicative on matrices. Since $`(\pi(y)_f)_w=y_w`$, the $`w`$-component of $`z_f`$ is $`x_w^{-1}x_wg_w^{-1}g_w=1`$. So $`z=(1,h)`$ with $`h=z_f\in G_f^S`$, and $`x(1,h)=xz=\pi(x)\pi(g)^{-1}g`$. $`\square`$

**Conclusion.** Let $`g\in G(E,s)`$ and let $`O`$ be an open neighbourhood of $`g`$. We must find $`\gamma\in\Gamma_V`$ and $`h\in G_f^S`$ with $`\gamma(1,h)\in O`$.

Right translation $`\tau(y)=y\,\pi(g)^{-1}g`$ is a homeomorphism of the topological group $`G`$ with $`\tau(\pi(g))=g`$. So $`O'=\tau^{-1}(O)`$ is an open neighbourhood of $`\pi(g)`$. By Claim 0 there is an open $`W\subseteq M_n(\mathbb A_E)`$ with $`O'=\mathrm{mat}^{-1}(W)`$. Put $`N=\Psi^{-1}(W)`$. It is open in $`M_n(R)`$ and contains $`r(\mathrm{mat}(g))`$, because $`\Psi(r(\mathrm{mat}(g)))=\mathrm{mat}(\pi(g))\in W`$ by Claim 5.

Let $`K=x_V\mathrm{mat}(g)x_V^{-1}`$. By (c) and the Gram relation of $`V`$,

```math
K^{\mathrm H}\iota(J)K=(x_V^{\mathrm H})^{-1}\mathrm{mat}(g)^{\mathrm H}\big(x_V^{\mathrm H}\iota(J)x_V\big)\mathrm{mat}(g)x_V^{-1}=(x_V^{\mathrm H})^{-1}J_{s,\mathbb A}x_V^{-1}=\iota(J).
```

Apply $`r`$ and put $`k=r(K)`$. Since $`r`$ commutes with $`{}^{\mathrm H}`$ and $`r\circ\iota=\rho`$, we get $`k^{\mathrm H}J_Rk=J_R`$. The map $`\psi(Z)=r(x_V)^{-1}Z\,r(x_V)`$ is a homeomorphism of $`M_n(R)`$ with $`\psi(k)=r(\mathrm{mat}(g))`$, so $`N'=\psi^{-1}(N)`$ is a neighbourhood of $`k`$. By Claim 4 there is $`\gamma_0\in U(J)(E)`$ with $`\rho(\gamma_0)\in N'`$.

Let $`\gamma=x_V^{-1}\gamma_0x_V\in G`$ be the image of $`\gamma_0`$ under the [rational embedding](../definitions/grh_rat_embed.md), the inverse of the [change to rational coordinates](../definitions/grh_to_rat_coords.md) applied to $`\iota(\gamma_0)`$. Then $`\gamma\in\Gamma_V`$ by the [definition](../definitions/grh_space_gamma.md) of $`\Gamma_V`$, and $`\mathrm{mat}(\gamma)=x_V^{-1}\iota(\gamma_0)x_V`$. Hence $`r(\mathrm{mat}(\gamma))=r(x_V)^{-1}\rho(\gamma_0)r(x_V)=\psi(\rho(\gamma_0))\in N`$. By Claim 5, $`\mathrm{mat}(\pi(\gamma))=\Psi(r(\mathrm{mat}(\gamma)))\in W`$, so $`\pi(\gamma)\in O'`$. By Claim 6 with $`x=\gamma`$ there is $`h\in G_f^S`$ with

```math
\gamma\,(1,h)=\pi(\gamma)\,\pi(g)^{-1}g=\tau(\pi(\gamma))\in O.
```

Since $`g`$ and $`O`$ were arbitrary, the image of $`(\gamma,h)\mapsto\gamma(1,h)`$ meets every nonempty open subset of $`G(E,s)`$, i.e. it is dense. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Landherr/WeakApprox.lean#L47-L59)

```lean
lemma weak_approximation {S} (hS : S.Finite) : DenseRange fun p : V.Γ × trivialOn n S ↦ p.1.1 * (1,
  p.2.1) :=
```
