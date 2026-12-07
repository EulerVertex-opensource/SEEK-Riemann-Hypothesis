---
type: lemma
title: "Schur bound for a convolution of a reproduced equivariant function"
status: draft
source:
  kind: note
depends_on: [grh_continuous_convolve, lib_haar_measure_uniqueness]
uses_definitions: [grh_is_bounded_measurable, grh_orbit_measure, grh_has_cutoff, grh_is_cutoff, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsBoundedMeasurable.lintegral_sq_convolve_convolve_le"
  module: "Lib.DiscreteSeries.CuspKernel.BesselSchurBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/BesselSchurBound.lean"
  lines: "117-137"
---

## Statement

Let $`G`$ be a topological group that is locally compact and Polish, with its Borel $`\sigma`$-algebra and a measure $`da`$ that is a left Haar measure and is right invariant. Let $`E`$ be a complex Hilbert space. For $`H\colon G\to E`$ (or $`H\colon G\to\mathbb C`$) and $`x\colon G\to\mathbb C`$ write

```math
(H*x)(y)=\int_G x(a^{-1})\,H(ya)\,da\qquad(y\in G),
```

a Bochner integral with the convention of item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Let $`S\le G`$ carry its subspace Borel $`\sigma`$-algebra and an s-finite, inversion invariant measure $`\rho`$ such that the action of $`S`$ on $`G`$ by left multiplication [admits a cutoff](../definitions/grh_has_cutoff.md) with respect to $`\rho`$, and let $`\nu`$ be an s-finite measure on $`G`$ equal to the [orbit measure](../definitions/grh_orbit_measure.md) $`\beta_\rho\,da`$. Let $`c\colon G\to\mathbb C`$ with $`|c(s)|=1`$ for every $`s\in G`$. Let $`F\colon G\to E`$ be [boundedly strongly measurable](../definitions/grh_is_bounded_measurable.md), with $`F(sy)=c(s)F(y)`$ for all $`s\in S`$, $`y\in G`$, and integrable for $`\nu`$. Let $`x\colon G\to\mathbb C`$ be integrable. Let $`\psi\colon G\to\mathbb C`$ be continuous and integrable with $`\psi(g^{-1})=\overline{\psi(g)}`$ for every $`g`$, $`\psi(1)\ne0`$, and

```math
\int_G\psi(z)\,\psi\bigl((zx')^{-1}y\bigr)\,dz=\frac{\psi(x'^{-1})}{\psi(1)}\,\psi(y)\qquad(x',y\in G),
```

and assume moreover that $`\psi`$ is boundedly strongly measurable, that $`\psi(1)=d`$ for a real number $`d`$, that $`F*\psi=F`$ and that $`\psi*x=x`$. Then for every integrable $`z\colon G\to\mathbb C`$, writing $`\check z(a)=z(a^{-1})`$,

```math
\int^-_G\bigl\lVert\bigl((F*x)*\check z\bigr)(y)\bigr\rVert^2\,d\nu(y)\le\max\Bigl(\frac{\int_G|x(y)|^2\,dy}{d},0\Bigr)\cdot\Bigl(\max(d^{-1},0)\int^-_G\lVert F(y)\rVert^2\,d\nu(y)\Bigr)\cdot\int^-_G|z(y)|^2\,dy .
```

Here $`\int^-`$ is the extended nonnegative integral, the products are taken in $`[0,\infty]`$ with $`0\cdot\infty=0`$, $`\int_G|x|^2`$ is a Bochner integral, and the inverse uses item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Write $`\mu`$ for the measure $`da`$, $`\lVert u\rVert_1=\int_G|u|\,d\mu`$, and $`\check f(a)=f(a^{-1})`$ for any function $`f`$ on $`G`$. Put

```math
X=\int_G|x(y)|^2\,dy,\qquad Z=\int^-_G|z(y)|^2\,dy,\qquad \Phi^-=\int^-_G\lVert F(y)\rVert^2\,d\nu(y).
```

For real $`p`$ write $`p^+=\max(p,0)\in[0,\infty)\subseteq[0,\infty]`$. Then for real $`p`$ and $`q\ge0`$ we have $`(pq)^+=p^+q`$. Note $`d=\psi(1)\ne0`$.

**Step 0 (standing facts).**

(a) *Topology and measure.* $`G`$ is Polish, so it is metrizable, Hausdorff and second countable. Being locally compact and second countable, it is $`\sigma`$-compact. A Haar measure is finite on compact sets, so $`\mu`$ is $`\sigma`$-finite and Tonelli's and Fubini's theorems apply to $`\mu\otimes\mu`$. Since $`G`$ is second countable, the Borel $`\sigma`$-algebra of $`G\times G`$ is the product $`\sigma`$-algebra. Hence multiplication $`G\times G\to G`$ and inversion $`G\to G`$, being continuous, are measurable.

(b) *Inversion invariance.* Every Borel measure on a second countable locally compact Hausdorff space that is finite on compact sets is regular (Rudin, *Real and Complex Analysis*, Thm. 2.18), so $`\mu`$ is a nonzero Radon measure. Put $`\tilde\mu(A)=\mu(A^{-1})`$, the image of $`\mu`$ under the homeomorphism $`a\mapsto a^{-1}`$. It is again a nonzero Radon measure, and it is left invariant, because the right invariance of $`\mu`$ gives $`\tilde\mu(gA)=\mu(A^{-1}g^{-1})=\mu(A^{-1})=\tilde\mu(A)`$. By [uniqueness of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md), $`\tilde\mu=c'\mu`$ for some $`c'>0`$. Let $`K`$ be a compact neighbourhood of $`1`$. Then $`L=K\cup K^{-1}`$ is compact, satisfies $`L^{-1}=L`$, and contains a nonempty open set, so $`0<\mu(L)<\infty`$. From $`\tilde\mu(L)=\mu(L)`$ we get $`c'=1`$. So inversion preserves $`\mu`$.

(c) *Substitutions.* For fixed $`g\in G`$, each of the maps $`a\mapsto ga`$, $`a\mapsto ag`$ and $`a\mapsto a^{-1}`$ is a homeomorphism of $`G`$ that preserves $`\mu`$, by left invariance, right invariance and (b). Hence, for every $`f\colon G\to E`$, $`f`$ is integrable if and only if $`a\mapsto f(ga)`$ is, and $`\int f(ga)\,da=\int f(a)\,da`$ as Bochner integrals with the totalized convention. The same holds for $`f(ag)`$ and $`f(a^{-1})`$, and for lower integrals of $`[0,\infty]`$-valued functions. In particular $`\check z`$ is integrable with $`\lVert\check z\rVert_1=\lVert z\rVert_1`$.

(d) *Skew products.* The maps $`\Phi_1(a,b)=(a,ba)`$ and $`\Phi_2(a,b)=(a,a^{-1}b)`$ are measurable bijections of $`G\times G`$ with measurable inverses $`(a,c)\mapsto(a,ca^{-1})`$ and $`(a,c)\mapsto(a,ac)`$. They preserve $`\mu\otimes\mu`$. Indeed, for measurable $`A\subseteq G\times G`$ with slices $`A_a=\{c:(a,c)\in A\}`$, Tonelli gives $`(\mu\otimes\mu)(\Phi_1^{-1}A)=\int\mu(A_aa^{-1})\,da=\int\mu(A_a)\,da=(\mu\otimes\mu)(A)`$ by right invariance. In the same way $`(\mu\otimes\mu)(\Phi_2^{-1}A)=\int\mu(aA_a)\,da=(\mu\otimes\mu)(A)`$ by left invariance. Consequently, if $`u`$ is a.e. strongly measurable on $`G`$, then $`(a,b)\mapsto u(ba)`$ and $`(a,b)\mapsto u(a^{-1}b)`$ are a.e. strongly measurable for $`\mu\otimes\mu`$. They are $`(1\otimes u)\circ\Phi_1`$ and $`(1\otimes u)\circ\Phi_2`$, compositions with measure-preserving maps.

**Step 1 ($`L^1*L^1\subseteq L^1`$).** Let $`u,v\colon G\to\mathbb C`$ be integrable. Then $`u*v`$ is integrable. Put $`f(a,b)=v(a^{-1})\,u(ba)`$. Then $`f=(\check v\otimes u)\circ\Phi_1`$ with $`(\check v\otimes u)(a,c)=v(a^{-1})u(c)`$. The function $`\check v\otimes u`$ is integrable for $`\mu\otimes\mu`$, since it is a.e. strongly measurable and $`\iint|v(a^{-1})||u(c)|\,da\,dc=\lVert v\rVert_1\lVert u\rVert_1`$ by Tonelli and (c). By (d), $`f`$ is integrable for $`\mu\otimes\mu`$. Fubini's theorem then shows that $`b\mapsto\int f(a,b)\,da`$ is integrable, and this function is $`(u*v)(b)=\int v(a^{-1})u(ba)\,da`$.

**Step 2 (associativity).** Let $`H\colon G\to E`$ (or $`G\to\mathbb C`$) be boundedly strongly measurable, with $`\lVert H\rVert\le C`$ everywhere, and let $`u,v\colon G\to\mathbb C`$ be integrable. Then $`(H*u)*v=H*(u*v)`$. Fix $`y\in G`$. For each $`b`$, the substitution $`a\mapsto b^{-1}a`$ of (c) gives

```math
(H*u)(yb)=\int u(a^{-1})\,H(yba)\,da=\int u(a^{-1}b)\,H(ya)\,da .
```

Since a scalar factor passes through a Bochner integral unconditionally,

```math
((H*u)*v)(y)=\int_G\Bigl(\int_G g(a,b)\,da\Bigr)db,\qquad g(a,b)=v(b^{-1})\,u(a^{-1}b)\,H(ya).
```

The function $`g`$ is integrable for $`\mu\otimes\mu`$. It is a.e. strongly measurable by (d), since $`(a,b)\mapsto v(b^{-1})`$ is a.e. strongly measurable through the projection and inversion, and $`(a,b)\mapsto H(ya)`$ is strongly measurable. Moreover, by Tonelli and the substitution $`a\mapsto ba`$ followed by inversion,

```math
\iint\lVert g\rVert\le C\int|v(b^{-1})|\Bigl(\int|u(a^{-1}b)|\,da\Bigr)db=C\int|v(b^{-1})|\,\lVert u\rVert_1\,db=C\lVert u\rVert_1\lVert v\rVert_1<\infty .
```

By Fubini we may swap the order of integration. Pulling the vector $`H(ya)`$ out of the scalar integral, which again holds unconditionally, gives

```math
((H*u)*v)(y)=\int_G\Bigl(\int_G v(b^{-1})\,u(a^{-1}b)\,db\Bigr)H(ya)\,da=\int_G(u*v)(a^{-1})\,H(ya)\,da=(H*(u*v))(y).
```

**Step 3 (bounded measurability of a convolution).** Let $`H`$ be as in Step 2 and let $`u`$ be integrable. Then $`H*u`$ is continuous and boundedly strongly measurable, with $`\lVert H*u\rVert\le C\lVert u\rVert_1`$. Here $`C\ge0`$ because $`G\ne\varnothing`$. If the integrand $`a\mapsto u(a^{-1})H(ya)`$ is integrable, then $`\lVert(H*u)(y)\rVert\le\int|u(a^{-1})|\,C\,da=C\lVert u\rVert_1`$. Otherwise the value is $`0`$. [Continuity of the convolution](grh_continuous_convolve.md) shows that $`H*u`$ is continuous; for complex-valued $`H`$ take $`E=\mathbb C`$ there. A continuous map from the second countable metrizable space $`G`$ into a normed space has separable range and is Borel measurable, so it is strongly measurable.

**Step 4 (the function $`w`$).** Put $`w=x*\check z`$. By (c) $`\check z`$ is integrable, so $`w`$ is integrable by Step 1. By Step 2 with $`H=\psi`$, $`u=x`$, $`v=\check z`$, and by $`\psi*x=x`$,

```math
\psi*w=\psi*(x*\check z)=(\psi*x)*\check z=x*\check z=w .
```

Since $`\psi`$ is boundedly strongly measurable, Step 3 applied to $`\psi*w`$ shows that $`w`$ is continuous and bounded, say $`|w|\le C_w`$, and boundedly strongly measurable. Put

```math
N=\int_G|w(a^{-1})|^2\,da=\int_G|w(a)|^2\,da\in[0,\infty),
```

where the two integrals agree by (c). They are finite, since $`|w|^2\le C_w|w|`$ is integrable.

**Step 5 (the function $`v`$).** Define $`v(a)=\overline{w(a^{-1})}`$. Then $`v`$ is continuous, hence strongly measurable as in Step 3, and $`|v|\le C_w`$. So $`v`$ is boundedly strongly measurable. It is integrable, since $`\int|v|=\lVert w\rVert_1`$ by (c). Also $`\int|v|^2=N`$. We claim $`v*\psi=v`$. Let $`y\in G`$. Since conjugation passes through Bochner integrals unconditionally and $`\overline{\psi(b)}=\psi(b^{-1})`$,

```math
v(y)=\overline{w(y^{-1})}=\overline{(\psi*w)(y^{-1})}=\overline{\int w(a^{-1})\,\psi(y^{-1}a)\,da}=\int\overline{w(a^{-1})}\,\psi(a^{-1}y)\,da .
```

The substitution $`a\mapsto ya`$ turns $`a^{-1}y`$ into $`a^{-1}`$ and $`a^{-1}`$ into $`a^{-1}y^{-1}`$. So the right side is $`\int\psi(a^{-1})\,\overline{w(a^{-1}y^{-1})}\,da=\int\psi(a^{-1})\,v(ya)\,da=(v*\psi)(y)`$. This computation uses only $`\psi*w=w`$ and $`\overline{\psi(b)}=\psi(b^{-1})`$.

**Claim S (Schur orthogonality for the convolution).** Let $`\psi`$ and $`d`$ be as in the statement. Let $`E_1`$ be a complex Hilbert space and let $`S_1\le G`$ carry its subspace Borel $`\sigma`$-algebra and an s-finite, inversion invariant measure $`\rho_1`$ such that the action of $`S_1`$ on $`G`$ by left multiplication [admits a cutoff](../definitions/grh_has_cutoff.md) with respect to $`\rho_1`$. Let $`\nu_1`$ be an s-finite measure on $`G`$ equal to the [orbit measure](../definitions/grh_orbit_measure.md) $`\beta_{\rho_1}\,da`$, and let $`c_1\colon G\to\mathbb C`$ satisfy $`|c_1(s)|=1`$ for all $`s`$. Let $`F_1\colon G\to E_1`$ be [boundedly strongly measurable](../definitions/grh_is_bounded_measurable.md) and $`\nu_1`$-integrable, with $`F_1(sy)=c_1(s)F_1(y)`$ for $`s\in S_1`$, $`y\in G`$, and $`F_1*\psi=F_1`$. Let $`u\colon G\to\mathbb C`$ be integrable with $`\psi*u=u`$. Put $`U=\int_G|u(y)|^2\,dy`$ and $`\Psi=\int_G\lVert F_1(y)\rVert^2\,d\nu_1(y)`$ (Bochner integrals). Then

```math
\int^-_G\lVert(F_1*u)(y)\rVert^2\,d\nu_1(y)=\Bigl(\frac Ud\,\Psi\Bigr)^+ .
```

*Proof of Claim S.* Write $`\langle\cdot,\cdot\rangle`$ for the inner product of $`E_1`$, conjugate linear in the first and linear in the second variable.

(S0) *Products with s-finite measures.* Write $`\nu_1=\sum_n\nu_{1,n}`$ with finite $`\nu_{1,n}`$. Then $`\mu\otimes\nu_1=\sum_n\mu\otimes\nu_{1,n}`$, and Tonelli's theorem for $`\mu\otimes\nu_1`$ follows by summing the $`\sigma`$-finite case over $`n`$; $`\mu`$ is $`\sigma`$-finite by 0(a). The same holds for $`\rho_1\otimes\mu`$. For an integrable $`h`$ on $`\mu\otimes\nu_1`$, Fubini's theorem follows likewise. The integral of $`h`$ is $`\sum_n\int h\,d(\mu\otimes\nu_{1,n})`$ by dominated convergence. Each term obeys the $`\sigma`$-finite Fubini theorem. The sum over $`n`$ is exchanged with $`\int\cdot\,da`$ by dominated convergence, with majorant $`\int\lVert h(a,y)\rVert\,d\nu_1(y)`$. By Tonelli, an a.e. strongly measurable $`h`$ on $`\mu\otimes\nu_1`$ is integrable if and only if $`a\mapsto\int^-\lVert h(a,y)\rVert\,d\nu_1(y)`$ has finite integral. In particular this holds if, for $`\mu`$-a.e. $`a`$, $`h(a,\cdot)`$ is $`\nu_1`$-integrable and $`a\mapsto\int\lVert h(a,y)\rVert\,d\nu_1(y)`$ is $`\mu`$-integrable.

(S1) *Right translation for the orbit measure.* Let $`\varphi\colon G\to[0,\infty]`$ be measurable with $`\varphi(sy)=\varphi(y)`$ for $`s\in S_1`$, $`y\in G`$, and let $`g\in G`$. We show $`\int^-\varphi(yg)\,d\nu_1(y)=\int^-\varphi\,d\nu_1`$. A cutoff exists, so by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md) the chosen weight $`\beta`$ is a [cutoff](../definitions/grh_is_cutoff.md). That is, $`\beta`$ is measurable and $`\int^-_{S_1}\beta(sy)\,d\rho_1(s)=1`$ for every $`y`$. Also $`\int^-h\,d\nu_1=\int^-h\beta\,d\mu`$ for measurable $`h`$. The inclusion $`\iota:S_1\hookrightarrow G`$ is measurable for the subspace Borel $`\sigma`$-algebra. Thus $`(s,y)\mapsto sy`$ is jointly measurable as the composition of $`\iota\times\mathrm{id}_G`$ with the measurable multiplication from 0(a). Inversion on $`S_1`$ is continuous in the subspace topology, hence Borel measurable. We use right invariance of $`\mu`$, insertion of $`1=\int^-_{S_1}\beta(sy)\,d\rho_1(s)`$ and Tonelli. Then we substitute $`y\mapsto s^{-1}y`$ (left invariance), use $`\varphi(s^{-1}y)=\varphi(y)`$, apply Tonelli again, and use inversion invariance of $`\rho_1`$:

```math
\begin{aligned}
\int^-\varphi(yg)\beta(y)\,d\mu(y)&=\int^-\varphi(y)\beta(yg^{-1})\,d\mu(y)=\int^-_{S_1}\int^-_G\varphi(y)\beta(yg^{-1})\beta(sy)\,d\mu(y)\,d\rho_1(s)\\
&=\int^-_{S_1}\int^-_G\varphi(y)\beta(s^{-1}yg^{-1})\beta(y)\,d\mu(y)\,d\rho_1(s)=\int^-_G\varphi(y)\beta(y)\int^-_{S_1}\beta(s^{-1}yg^{-1})\,d\rho_1(s)\,d\mu(y)\\
&=\int^-_G\varphi(y)\beta(y)\int^-_{S_1}\beta(s\,yg^{-1})\,d\rho_1(s)\,d\mu(y)=\int^-\varphi(y)\beta(y)\,d\mu(y).
\end{aligned}
```

Consequently, let $`f\colon G\to\mathbb C`$ be measurable with $`f(sy)=f(y)`$ for $`s\in S_1`$. Apply this to $`|f|`$ and to the positive and negative parts of $`\mathrm{Re}f`$ and $`\mathrm{Im}f`$. Then $`y\mapsto f(yg)`$ is $`\nu_1`$-integrable if and only if $`f`$ is, $`\int|f(yg)|\,d\nu_1=\int|f|\,d\nu_1`$, and $`\int f(yg)\,d\nu_1(y)=\int f\,d\nu_1`$. When neither is integrable, both integrals are $`0`$.

(S2) *Preliminaries.* By Step 3 with $`H=\psi`$, $`u=\psi*u`$ is continuous and boundedly strongly measurable, say $`|u|\le C_u`$. By Step 3 with $`H=F_1`$, $`A:=F_1*u`$ is continuous and boundedly strongly measurable, say $`\lVert A\rVert\le C_A`$. A scalar passes through a Bochner integral unconditionally, so $`F_1(sya)=c_1(s)F_1(ya)`$ gives $`A(sy)=c_1(s)A(y)`$ for $`s\in S_1`$. Put $`u^*(b)=\overline{u(b^{-1})}`$. It is continuous and bounded by $`C_u`$, hence boundedly strongly measurable, and it is integrable by (c).

(S3) $`u^**\psi=u^*`$. This is the computation of Step 5 with $`u`$ in place of $`w`$, since $`\psi*u=u`$.

(S4) $`u*u^*=\frac Ud\,\psi`$. Put $`w_1=u*u^*`$, which is integrable by Step 1. By Step 2 with $`H=u`$ (bounded by (S2)) and by (S3), $`w_1*\psi=u*(u^**\psi)=w_1`$. By Step 2 with $`H=\psi`$, $`\psi*w_1=(\psi*u)*u^*=w_1`$. Hence $`w_1=(\psi*w_1)*\psi`$. Fix $`g\in G`$. Then

```math
w_1(g)=((\psi*w_1)*\psi)(g)=\int_G\psi(a^{-1})\int_G w_1(b^{-1})\,\psi(gab)\,db\,da .
```

Let $`C_\psi`$ bound $`|\psi|`$. The function $`(a,b)\mapsto\psi(a^{-1})w_1(b^{-1})\psi(gab)`$ is a.e. strongly measurable for $`\mu\otimes\mu`$, because $`\psi`$ is continuous and $`w_1\circ\mathrm{inv}`$ composed with the second projection is a.e. strongly measurable. It is bounded by $`C_\psi|\psi(a^{-1})||w_1(b^{-1})|`$, whose double integral is $`C_\psi\lVert\psi\rVert_1\lVert w_1\rVert_1`$ by Tonelli and (c). So Fubini applies:

```math
w_1(g)=\int_G w_1(b^{-1})\Bigl(\int_G\psi(a^{-1})\psi(gab)\,da\Bigr)db .
```

Take $`x'=g^{-1}`$ in the kernel identity of the statement. Since $`(zg^{-1})^{-1}b=gz^{-1}b`$, it gives $`\int\psi(z)\psi(gz^{-1}b)\,dz=\psi(g)\psi(b)/d`$, and the substitution $`z=a^{-1}`$ of (c) turns this into $`\int\psi(a^{-1})\psi(gab)\,da=\psi(g)\psi(b)/d`$. Hence $`w_1(g)=\frac{\psi(g)}d\int w_1(b^{-1})\psi(b)\,db=\frac{\psi(g)}d(\psi*w_1)(1)=\frac{\psi(g)}d\,w_1(1)`$. Finally, $`w_1(1)=\int u^*(a^{-1})u(a)\,da=\int\overline{u(a)}u(a)\,da=U`$. This is the complex integral of the real function $`|u|^2`$, which is integrable because $`|u|^2\le C_u|u|`$.

(S5) *Pointwise identities.* Put $`f(a,y)=\langle A(ya),u(a)F_1(y)\rangle=u(a)\langle A(ya),F_1(y)\rangle`$.
- For every $`y`$, $`\int_G f(a,ya^{-1})\,da=\lVert A(y)\rVert^2`$. Indeed $`f(a,ya^{-1})=\langle A(y),u(a)F_1(ya^{-1})\rangle`$. By inversion (c) the integral is $`\int\langle A(y),u(a^{-1})F_1(ya)\rangle\,da`$. The integrand $`a\mapsto u(a^{-1})F_1(ya)`$ is integrable, since $`u\circ\mathrm{inv}`$ is integrable and $`F_1`$ is bounded and strongly measurable. So the continuous linear map $`\langle A(y),\cdot\rangle`$ passes through, giving $`\langle A(y),(F_1*u)(y)\rangle=\lVert A(y)\rVert^2`$.
- For every $`y`$, $`\int_G f(a,y)\,da=\frac Ud\lVert F_1(y)\rVert^2`$. Indeed $`u^*(a^{-1})=\overline{u(a)}`$, so $`f(a,y)=\overline{\langle F_1(y),u^*(a^{-1})A(ya)\rangle}`$. The integrand $`a\mapsto u^*(a^{-1})A(ya)`$ is integrable, and conjugation passes through Bochner integrals unconditionally. So $`\int f(a,y)\,da=\overline{\langle F_1(y),(A*u^*)(y)\rangle}`$. By Step 2 (with $`H=F_1`$, $`u`$, $`v=u^*`$) and (S4), $`A*u^*=F_1*(u*u^*)=F_1*(\frac Ud\psi)=\frac Ud(F_1*\psi)=\frac Ud F_1`$. Hence $`\int f(a,y)\,da=\overline{\frac Ud\lVert F_1(y)\rVert^2}=\frac Ud\lVert F_1(y)\rVert^2`$, as $`U/d`$ is real.
- For every $`a`$, $`y\mapsto f(a,y)`$ is strongly measurable and $`S_1`$-invariant: $`f(a,sy)=\langle c_1(s)A(ya),u(a)c_1(s)F_1(y)\rangle=|c_1(s)|^2f(a,y)=f(a,y)`$.

(S6) *Integrability.* The function $`f`$ is integrable on $`\mu\otimes\nu_1`$. It is a.e. strongly measurable, since $`A`$ is continuous, $`F_1`$ is strongly measurable and $`u`$ composed with the first projection is a.e. strongly measurable. Also $`|f(a,y)|\le C_A|u(a)|\lVert F_1(y)\rVert`$, and by Tonelli the double integral of the right side is $`C_A\lVert u\rVert_1\int\lVert F_1\rVert\,d\nu_1<\infty`$. Next put $`h(a,y)=f(a,ya^{-1})=\langle A(y),u(a)F_1(ya^{-1})\rangle`$. It is a.e. strongly measurable on $`\mu\otimes\nu_1`$, because $`(a,y)\mapsto ya^{-1}`$ is measurable. For each $`a`$, apply the consequence of (S1) to $`f(a,\cdot)`$ with $`g=a^{-1}`$. It shows that $`h(a,\cdot)`$ is $`\nu_1`$-integrable if and only if $`f(a,\cdot)`$ is, with $`\int|h(a,y)|\,d\nu_1=\int|f(a,y)|\,d\nu_1`$ and $`\int h(a,y)\,d\nu_1=\int f(a,y)\,d\nu_1`$. Since $`f`$ is integrable, by (S0) $`f(a,\cdot)`$ is integrable for $`\mu`$-a.e. $`a`$, and $`a\mapsto\int|f(a,y)|\,d\nu_1`$ is integrable. So the same holds for $`h`$, and $`h`$ is integrable on $`\mu\otimes\nu_1`$ by (S0).

(S7) *Conclusion.* By Fubini for $`h`$ and the first identity of (S5), $`y\mapsto\lVert A(y)\rVert^2=\int h(a,y)\,da`$ is $`\nu_1`$-integrable. Moreover, in $`\mathbb C`$,

```math
\int\lVert A(y)\rVert^2\,d\nu_1=\int_G\!\int_G h\,da\,d\nu_1=\int_G\!\int_G h\,d\nu_1\,da=\int_G\!\int_G f\,d\nu_1\,da=\int_G\!\int_G f\,da\,d\nu_1=\int\frac Ud\lVert F_1(y)\rVert^2\,d\nu_1=\frac Ud\,\Psi .
```

The second equality is Fubini for $`h`$ and the third is (S6) for every $`a`$. The fourth is Fubini for $`f`$ and the fifth is (S5). The last holds because a real scalar passes through the integral and the complex integral of a real function is its real integral. So the real integral $`R=\int\lVert A\rVert^2\,d\nu_1`$ equals $`\frac Ud\Psi`$. Since $`\lVert A\rVert^2\ge0`$ is $`\nu_1`$-integrable, its lower integral is $`R^+=(\frac Ud\Psi)^+`$. This proves Claim S.

**Step 6 (Schur orthogonality on the trivial subgroup).** Apply Claim S with $`u=x`$, $`E_1=\mathbb C`$, $`F_1=v`$, $`S_1=\{1\}`$, $`\rho_1`$ the counting measure on $`S_1`$, $`c_1\equiv1`$ and $`\nu_1=\mu`$. We check its hypotheses.
- $`\rho_1`$ is finite, hence s-finite. Inversion is the identity on $`S_1`$, so $`\rho_1`$ is inversion invariant.
- The constant $`\beta\equiv1`$ is measurable and satisfies $`\int^-_{S_1}\beta(sy)\,d\rho_1(s)=\beta(y)=1`$ for every $`y`$. So the action [admits a cutoff](../definitions/grh_has_cutoff.md). By the definition of the [orbit measure](../definitions/grh_orbit_measure.md), its chosen function $`\beta_0`$ is then a cutoff, so $`1=\int^-_{S_1}\beta_0(sy)\,d\rho_1(s)=\beta_0(y)`$ for every $`y`$. Hence $`\beta_0\equiv1`$, and the orbit measure is $`\mu`$, which is s-finite by 0(a).
- $`|c_1|=1`$. $`v`$ is boundedly strongly measurable and integrable (Step 5). For $`s\in S_1`$ we have $`s=1`$, so $`v(sy)=v(y)=c_1(s)v(y)`$.
- $`x`$ is integrable. $`\psi`$ has all the stated kernel properties, $`\psi(1)=d`$, $`\psi`$ is boundedly strongly measurable, and $`\psi*x=x`$. Finally $`v*\psi=v`$ by Step 5.

The conclusion, with $`\int|v|^2\,d\mu=N\ge0`$, is

```math
\int^-_G|(v*x)(y)|^2\,dy=\Bigl(\frac Xd\,N\Bigr)^+=\Bigl(\frac Xd\Bigr)^+N. \qquad\text{(6.1)}
```

**Step 7 (Cauchy-Schwarz).** Put $`q=v*x`$. It is continuous by Step 3 (with $`H=v`$, $`u=x`$), hence measurable, and $`z`$ is a.e. strongly measurable. By the Cauchy-Schwarz (Hölder with both exponents $`2`$) inequality for nonnegative a.e. measurable functions (Rudin, *Real and Complex Analysis*, Thm. 3.5), $`\int^-|z|\,|q|\le Z^{1/2}\bigl(\int^-|q|^2\bigr)^{1/2}`$ in $`[0,\infty]`$. Squaring and using (6.1),

```math
\Bigl(\int^-_G|z(y)\,q(y)|\,dy\Bigr)^2\le Z\cdot\Bigl(\frac Xd\Bigr)^+N. \qquad\text{(7.1)}
```

**Step 8 (bounding $`N`$).** Let $`I=\int_G z(a)\,q(a)\,da`$ (Bochner). The norm of a Bochner integral is at most the lower integral of the norm; this holds unconditionally, since $`I=0`$ when the integrand is not integrable. So $`|I|\le\int^-|z\,q|`$. On the other hand, by the definition of the convolution, Step 2 (with $`H=v`$, $`u=x`$, $`v=\check z`$) and the definition of $`v`$,

```math
I=\int_G\check z(a^{-1})\,q(1\cdot a)\,da=((v*x)*\check z)(1)=(v*(x*\check z))(1)=(v*w)(1)=\int_G w(a^{-1})\,\overline{w(a^{-1})}\,da=\int_G|w(a^{-1})|^2\,da=N .
```

The second-to-last integral is the complex integral of the real integrable function $`|w(a^{-1})|^2`$, so it equals the real number $`N`$. Hence $`N\le\int^-|z\,q|`$, and by (7.1), in $`[0,\infty]`$,

```math
N\cdot N\le Z\cdot\Bigl(\frac Xd\Bigr)^+\cdot N .
```

If $`N=0`$, then trivially $`N\le(X/d)^+Z`$. Otherwise $`N\in(0,\infty)`$, and cancelling this finite nonzero factor gives

```math
N\le\Bigl(\frac Xd\Bigr)^+Z . \qquad\text{(8.1)}
```

**Step 9 (the main estimate).** By Step 2 (with $`H=F`$, $`u=x`$, $`v=\check z`$), $`(F*x)*\check z=F*(x*\check z)=F*w`$. Now apply Claim S with $`(E_1,S_1,\rho_1,\nu_1,c_1,F_1)=(E,S,\rho,\nu,c,F)`$ and $`u=w`$. All of its hypotheses are hypotheses of the present statement, except the ones on $`w`$: $`w`$ is integrable and $`\psi*w=w`$, by Step 4. With $`\int|w|^2=N`$, it gives

```math
\int^-_G\bigl\lVert((F*x)*\check z)(y)\bigr\rVert^2\,d\nu(y)=\Bigl(\frac Nd\,\Phi\Bigr)^+,\qquad \Phi=\int_G\lVert F(y)\rVert^2\,d\nu(y).
```

Here $`\lVert F\rVert^2\le C_F\lVert F\rVert`$ for a bound $`C_F`$ of $`\lVert F\rVert`$, so $`\lVert F\rVert^2`$ is $`\nu`$-integrable and nonnegative. Hence $`\Phi\ge0`$ and $`\Phi=\Phi^-`$, since the integral of a nonnegative integrable function equals its lower integral. As $`\Phi\ge0`$, $`N\ge0`$ and $`N/d=N\,d^{-1}`$,

```math
\Bigl(\frac Nd\,\Phi\Bigr)^+=\Bigl(\frac Nd\Bigr)^+\Phi^-=N\,(d^{-1})^+\,\Phi^- .
```

By (8.1) and monotonicity of multiplication in $`[0,\infty]`$,

```math
\int^-_G\bigl\lVert((F*x)*\check z)(y)\bigr\rVert^2\,d\nu(y)\le\Bigl(\frac Xd\Bigr)^+Z\,(d^{-1})^+\,\Phi^-=\max\Bigl(\frac Xd,0\Bigr)\cdot\bigl(\max(d^{-1},0)\,\Phi^-\bigr)\cdot Z,
```

which is the claim. $`\blacksquare`$

## Formalization

```lean
/-- Under the hypotheses of `IsBoundedMeasurable.lintegral_sq_convolve`, for integrable φ the
function y ↦ ∫φ(a)(F*x)(ya)da has squared L²(ν) norm at most (‖x‖₂²/d)·(‖F‖²_ν/d)·‖φ‖₂². -/
lemma lintegral_sq_convolve_convolve_le (j :
  Integrable z) : ∫⁻ y, ‖convolve (convolve F x) (z ·⁻¹) y‖ₑ ^ 2 ∂ν ≤ .ofReal
  ((∫ y, ‖x y‖ ^ 2) / d) * (.ofReal d⁻¹ * ∫⁻ y, ‖F y‖ₑ ^ 2 ∂ν) * ∫⁻ y, ‖z y‖ₑ ^ 2 := by
```
