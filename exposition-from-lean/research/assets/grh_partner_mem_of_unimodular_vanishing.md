---
type: lemma
title: "A stable space contains every partner datum once coefficients at unimodular indices vanish"
status: draft
source:
  kind: note
depends_on: [grh_partner_mem_of_std_col_datum, grh_matrix_gauss_sum, grh_blocks_spec]
uses_definitions: [grh_semilocal_field, grh_integral_frame, grh_is_partner, grh_std_col_datum, grh_is_schwartz_bruhat_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralFrame.partner_mem_of_unimodular_vanishing"
  module: "New.Exchange.StableSpaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/StableSpaces.lean"
  lines: "57-88"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with compact open subring $`O`$ and distinguished topologically nilpotent unit $`\varpi\in O`$. Let $`a,b,m,n`$ be finite index sets, and write $`M_{i,j}(R)`$ for matrices over $`R`$ with rows indexed by $`i`$ and columns indexed by $`j`$. Let $`\chi`$ be a complex-valued multiplicative character of $`F`$ which is tame: there are a finite commutative ring $`R`$, a surjective ring homomorphism $`\pi\colon O\to R`$ with $`\pi(x)=0`$ exactly when $`\varpi^{-1}x\in O`$, and a multiplicative character $`\eta`$ of $`R`$ such that for every nonzero $`q\in R`$ some $`c\in R`$ has $`\eta(1+cq)\notin\{0,1\}`$, and such that for every $`x\in O`$, $`\eta(\pi(x))`$ equals $`\chi(x)^{-1}`$ if $`x\in O^\times`$ and $`0`$ otherwise.

Let $`P`$ be a complex linear subspace of the functions $`M_{n,b}(F)\to\mathbb C`$, let $`U\subseteq M_{n,b}(F)`$, let $`e\colon b\sqcup a\to n`$ be a bijection, and let $`\Phi\colon M_{a,n}(F)\to\mathbb C`$ and $`\Psi\colon M_{n,b}(F)\to\mathbb C`$. Assume:

1. for every $`g\in\mathrm{GL}_n(F)`$ and every $`f\in P`$, the function $`y\mapsto f(gy)`$ lies in $`P`$;
2. every $`f\in P`$ is locally constant, has compact support, and vanishes outside $`U`$;
3. $`\Psi`$ is locally constant;
4. $`\Phi`$ and $`\Psi`$ are [partners](../definitions/grh_is_partner.md) for $`(O,e,\chi)`$.

Let $`A\in\mathrm{Fr}_O(n;m,b)`$ be an [integral frame](../definitions/grh_integral_frame.md) with blocks $`K,L\in M_{n,b}(F)`$, $`I\in M_{n,m}(F)`$, $`K',L'\in M_{b,n}(F)`$, $`I'\in M_{m,n}(F)`$. Let $`\psi\colon F\to\mathbb C`$ be an additive character with integral conductor: $`\psi`$ is continuous and, for every $`t\in F`$, $`\psi(ts)=1`$ for all $`s\in O`$ if and only if $`t\in O`$. Let $`\mathcal M`$ be a complex linear subspace of the functions $`M_{n,b}(F)\to\mathbb C`$. For $`z\in M_{b,b}(F)`$ define

```math
S_z(y)=\phi^{\mathrm{col}}_{\chi,K'}\bigl(y+L\,z\,K'y\bigr)\qquad(y\in M_{n,b}(F)),
```

with $`\phi^{\mathrm{col}}`$ the [standard column datum](../definitions/grh_std_col_datum.md); thus $`S_0=\phi^{\mathrm{col}}_{\chi,K'}`$. Call $`T\in M_{b,b}(F)`$ primitive if its entries lie in $`O`$ and $`L_0T=1`$ for some $`L_0\in M_{b,b}(F)`$ with entries in $`O`$. Assume:

(a) $`S_z\in\mathcal M`$ for every $`z\in M_{b,b}(F)`$;

(b) for every $`\Psi'\in\mathcal M`$ the following implication holds. Suppose that $`\Lambda(\Psi')=0`$ for every $`T\in M_{b,b}(F)`$ and every complex-linear functional $`\Lambda`$ on the space of all functions $`M_{n,b}(F)\to\mathbb C`$ such that $`\Lambda(S_z)=\psi(\mathrm{tr}(Tz))\,\Lambda(S_0)`$ for all $`z\in M_{b,b}(F)`$ and such that $`\Lambda(S_0)=0`$ whenever $`T`$ is primitive. Then $`\Psi'\in P`$.

Then $`\Psi\in P`$.

## Proof

Throughout, for $`x\in F`$ put $`\iota(x)=\chi(x)^{-1}`$ if $`x\in O^\times`$ and $`\iota(x)=0`$ otherwise. By the definition of the [standard column datum](../definitions/grh_std_col_datum.md), for every $`s\in M_{b,n}(F)`$ and $`y\in M_{n,b}(F)`$,

```math
\phi^{\mathrm{col}}_{\chi,s}(y)=\begin{cases}\iota(\det(sy)) & \text{if } y\in M_{n,b}(O),\\ 0 & \text{otherwise.}\end{cases}
```

The tameness hypothesis says $`\iota(x)=\eta(\pi(x))`$ for every $`x\in O`$. Here $`\eta`$ is a multiplicative character of the finite ring $`R`$ in the usual sense: $`\eta(qq')=\eta(q)\eta(q')`$, $`\eta(1)=1`$, and $`\eta`$ vanishes on the nonunits of $`R`$. We apply $`\pi`$ entrywise to matrices over $`O`$. Since $`\pi`$ is a ring homomorphism, it commutes with matrix products, traces and determinants. Its kernel is $`\{x\in O:\varpi^{-1}x\in O\}=\varpi O`$, so $`\pi(\varpi X)=0`$ for every matrix $`X`$ over $`O`$.

**Claim 0 (the frame).** By [the block identities of an integral frame](grh_blocks_spec.md), the matrices $`K,L,K',L'`$ have entries in $`O`$, and

```math
K'K=1_b,\qquad K'L=0,\qquad L'K=0,\qquad L'L=1_b.
```

**Claim 1 (a primitive additive character of $`R`$).** There is an additive character $`\varphi\colon R\to\mathbb C^\times`$ with $`\varphi(\pi(x))=\psi(\varpi^{-1}x)`$ for all $`x\in O`$, and $`\varphi`$ is primitive: for every $`q\ne0`$ in $`R`$, the character $`q'\mapsto\varphi(qq')`$ is nontrivial.

*Proof.* If $`x,x'\in O`$ and $`\pi(x)=\pi(x')`$, then $`t=\varpi^{-1}(x-x')\in O`$. By the conductor hypothesis (direction $`t\in O\Rightarrow\psi(tO)=1`$, used with $`s=1`$) we get $`\psi(t)=1`$. Hence $`\psi(\varpi^{-1}x)=\psi(\varpi^{-1}x')`$. As $`\pi`$ is surjective, $`\varphi(\pi(x)):=\psi(\varpi^{-1}x)`$ is a well-defined function on $`R`$. It is additive because $`\pi`$ and $`x\mapsto\psi(\varpi^{-1}x)`$ are. Let $`q=\pi(x)\ne0`$. Then $`\varpi^{-1}x\notin O`$, so by the conductor hypothesis (direction $`\psi(tO)=1\Rightarrow t\in O`$) some $`s\in O`$ has $`\psi(\varpi^{-1}xs)\ne1`$. That is, $`\varphi(q\,\pi(s))\ne1`$. $`\square`$

**Claim 2 (the test function).** For each $`r\in M_{b,b}(R)`$ choose $`l_r\in M_{b,b}(O)`$ with $`\pi(l_r)=r`$, taking $`l_{1}=1_b`$. This is possible because $`\pi`$ is surjective. Put $`z_r=\varpi^{-1}l_r\in M_{b,b}(F)`$ and

```math
\Psi_0=\sum_{r\in M_{b,b}(R)}\eta(\det r)\,S_{z_r}.
```

The sum is finite, and by (a) each $`S_{z_r}`$ lies in $`\mathcal M`$. As $`\mathcal M`$ is a complex subspace, $`\Psi_0\in\mathcal M`$.

**Claim 3 ($`S_z=S_0`$ for integral $`z`$).** Let $`z\in M_{b,b}(O)`$ and $`y\in M_{n,b}(F)`$, and put $`w=y+LzK'y`$. Since $`K'L=0`$, we have $`K'w=K'y`$. If $`y`$ is integral, so is $`w`$, because $`L,z,K'`$ are integral. Conversely, if $`w`$ is integral, then $`K'y=K'w`$ is integral and $`y=w-Lz(K'w)`$ is integral. Thus $`w`$ is integral exactly when $`y`$ is, and $`\det(K'w)=\det(K'y)`$. Hence $`S_z(y)=S_0(y)`$.

**Claim 4 ($`\Psi_0\in P`$).** We apply (b) to $`\Psi'=\Psi_0\in\mathcal M`$. Let $`T\in M_{b,b}(F)`$ and let $`\Lambda`$ be a linear functional with $`\Lambda(S_z)=\psi(\mathrm{tr}(Tz))\Lambda(S_0)`$ for all $`z`$, and with $`\Lambda(S_0)=0`$ if $`T`$ is primitive. We must show $`\Lambda(\Psi_0)=0`$. Suppose instead $`\Lambda(\Psi_0)\ne0`$. By linearity,

```math
\Lambda(\Psi_0)=\Lambda(S_0)\cdot G,\qquad G=\sum_{r}\eta(\det r)\,\psi(\mathrm{tr}(Tz_r)),
```

so $`\Lambda(S_0)\ne0`$ and $`G\ne0`$.

(4a) *$`T`$ is integral.* Fix indices $`i,j\in b`$ and $`s\in O`$, and let $`z\in M_{b,b}(O)`$ have entry $`s`$ at position $`(j,i)`$ and zeros elsewhere. Then $`\mathrm{tr}(Tz)=\sum_{k,l}T_{kl}z_{lk}=T_{ij}s`$. By Claim 3, $`\Lambda(S_0)=\Lambda(S_z)=\psi(T_{ij}s)\Lambda(S_0)`$. Since $`\Lambda(S_0)\ne0`$, $`\psi(T_{ij}s)=1`$. This holds for all $`s\in O`$, so the conductor hypothesis gives $`T_{ij}\in O`$.

(4b) *$`G`$ is a finite Fourier transform.* Put $`\tau=\pi(T)\in M_{b,b}(R)`$. For each $`r`$, $`\mathrm{tr}(Tz_r)=\varpi^{-1}\mathrm{tr}(Tl_r)`$ with $`\mathrm{tr}(Tl_r)\in O`$ and $`\pi(\mathrm{tr}(Tl_r))=\mathrm{tr}(\tau r)`$. By Claim 1, $`\psi(\mathrm{tr}(Tz_r))=\varphi(\mathrm{tr}(\tau r))`$. With $`D(d)=\eta(\det d)`$ on $`M_{b,b}(R)`$ and $`\widehat D(y)=\sum_dD(d)\varphi(\mathrm{tr}(yd))`$, this gives $`G=\widehat D(\tau)`$.

(4c) *$`T`$ is primitive.* The function $`D`$ satisfies $`D(gd)=\eta(\det g)D(d)`$ for $`g\in\mathrm{GL}_b(R)`$, by multiplicativity of $`\det`$ and $`\eta`$. Also $`\varphi`$ is primitive by Claim 1, and $`\eta`$ is primitive by tameness. So [the matrix Gauss sum identity](grh_matrix_gauss_sum.md), with the finite ring $`R`$, index set $`b`$, additive character $`\varphi`$, multiplicative character $`\eta`$ and $`S=D`$, gives

```math
G=\widehat D(\tau)=\eta^{-1}(\det\tau)\,\widehat D(1_b).
```

As $`G\ne0`$, $`\eta^{-1}(\det\tau)\ne0`$, so $`\det\tau`$ is a unit of $`R`$, and then $`\eta(\det\tau)\ne0`$ because $`\eta(\det\tau)\eta((\det\tau)^{-1})=\eta(1)=1`$. Now $`\det T\in O`$ and $`\pi(\det T)=\det\tau`$, so tameness gives $`\iota(\det T)=\eta(\det\tau)\ne0`$. Hence $`\det T\in O^\times`$. The matrix $`L_0=(\det T)^{-1}\mathrm{adj}(T)`$ then has entries in $`O`$ and satisfies $`L_0T=1_b`$. So $`T`$ is primitive, and by hypothesis $`\Lambda(S_0)=0`$. This is a contradiction. Therefore $`\Lambda(\Psi_0)=0`$ for all such $`T,\Lambda`$, and (b) gives $`\Psi_0\in P`$.

**Claim 5 (the rescaled function).** Let $`g_0=-\varpi^{-1}1_n\in\mathrm{GL}_n(F)`$; it is invertible because $`\varpi`$ is a unit of $`F`$. By hypothesis 1 and Claim 4, the function $`p(y)=\Psi_0(g_0y)=\Psi_0(-\varpi^{-1}y)`$ lies in $`P`$. Write $`p=\sum_r\sigma_r`$ with

```math
\sigma_r(y)=\eta(\det r)\,S_{z_r}(-\varpi^{-1}y)\qquad(y\in M_{n,b}(F)).
```

**Claim 6 (each nonzero term is the standard datum of $`L'`$).** For all $`r`$ and $`y`$: if $`\sigma_r(y)\ne0`$, then $`\sigma_r(y)=\phi^{\mathrm{col}}_{\chi,L'}(y)`$.

*Proof.* Put $`y'=-\varpi^{-1}y`$ and $`w=y'+Lz_rK'y'`$, so that $`\sigma_r(y)=\eta(\det r)\phi^{\mathrm{col}}_{\chi,K'}(w)`$. If $`\sigma_r(y)\ne0`$, then $`w`$ is integral and $`\sigma_r(y)=\eta(\det r)\iota(\det(K'w))`$. Put $`u=\varpi^{-1}K'y`$. Since $`K'L=0`$, we get $`K'w=K'y'=-u`$, so $`u=-K'w`$ is integral. Next,

```math
w=-\varpi^{-1}y+\varpi^{-1}Ll_r(K'y')=-\varpi^{-1}(y+Ll_ru),
```

so $`y=-\varpi w-Ll_ru`$ is integral. Using $`L'L=1_b`$, we get $`L'y=-l_ru-\varpi L'w`$, a matrix over $`O`$ with $`\pi(L'y)=-r\,\pi(u)`$. Writing $`\beta=|b|`$ and applying tameness to $`\det(L'y)\in O`$ and $`\det(K'w)=\det(-u)\in O`$,

```math
\iota(\det(L'y))=\eta\bigl((-1)^\beta\det r\,\det\pi(u)\bigr)=\eta(\det r)\,\eta\bigl(\det(-\pi(u))\bigr)=\eta(\det r)\,\iota(\det(K'w))=\sigma_r(y).
```

Since $`y`$ is integral, the left side is $`\phi^{\mathrm{col}}_{\chi,L'}(y)`$. $`\square`$

Define $`\rho(y)\in\mathbb N`$ as the number of $`r\in M_{b,b}(R)`$ with $`\sigma_r(y)\ne0`$. Dropping the vanishing terms and applying Claim 6 to the rest gives, for every $`y`$,

```math
p(y)=\sum_{r:\ \sigma_r(y)\ne0}\sigma_r(y)=\rho(y)\,\phi^{\mathrm{col}}_{\chi,L'}(y).
```

**Claim 7 ($`\rho(x)\ne0`$ at $`x=L-\varpi K`$).** The matrix $`x`$ is integral and $`L'x=L'L-\varpi L'K=1_b`$ by Claim 0. For $`r=1`$ we have $`l_1=1_b`$ and $`z_1=\varpi^{-1}1_b`$. Then $`y'=-\varpi^{-1}x=K-\varpi^{-1}L`$ and $`K'y'=K'K-\varpi^{-1}K'L=1_b`$, so

```math
w=y'+\varpi^{-1}LK'y'=K-\varpi^{-1}L+\varpi^{-1}L=K.
```

This $`w`$ is integral and $`\det(K'K)=1\in O^\times`$. Hence $`\sigma_1(x)=\eta(1)\chi(1)^{-1}=1\ne0`$, and $`\rho(x)\ge1`$.

**Conclusion.** Apply [the weighted standard datum lemma](grh_partner_mem_of_std_col_datum.md) to $`p\in P`$ (Claim 5), the integral matrices $`x=L-\varpi K`$ and $`s=L'`$ with $`sx=1_b`$ (Claims 0 and 7), and the weight $`\rho\colon M_{n,b}(F)\to\mathbb N`$. Its standard function $`D_{\chi,L'}`$ is $`\phi^{\mathrm{col}}_{\chi,L'}`$. We have $`p=\rho\,D_{\chi,L'}`$ (Claim 6) and $`\rho(x)\ne0`$ (Claim 7). Its remaining hypotheses are hypotheses 1 to 4 together with tameness of $`\chi`$: the partner relation in that lemma is the definition of [partners](../definitions/grh_is_partner.md) for $`(O,e,\chi)`$, and the kernel of $`\pi`$ is $`\varpi O`$. The lemma gives $`\Psi\in P`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/StableSpaces.lean#L57-L88)

```lean
variable {F a b m n} [V : SemilocalField F] [Fintype a] [Fintype b] [Fintype m] [Fintype n]
  {χ P Φ Ψ} [hχ : TameLocalChar χ] {e : b ⊕ a ≃ n} {U : Set (Matrix n b F)} (hP : ∀ g : GL n F,
  ∀ f ∈ P, (f <| g.1 * ·) ∈ P) (hS : P ≤ schwartzBruhat U) (hΨ : IsLocallyConstant Ψ) (Q :
  IsPartner V.O e χ Φ Ψ) (A : IntegralFrame F n m b)

lemma IntegralFrame.partner_mem_of_unimodular_vanishing {ψ} {M : Submodule ℂ _} (hψ :
  HasIntegralConductor ψ) :
  let S (z : Matrix b b F) y := stdColDatum χ A.K' (y + A.L * z * (A.K' * y))
  (∀ z, S z ∈ M) →
    (∀ Ψ ∈ M, (∀ T (Λ : _ →ₗ[ℂ] ℂ), (∀ z, Λ (S z) = ψ (T * z).trace • Λ (stdColDatum χ
  A.K')) → (IsPrimitiveMatrix O T → Λ (stdColDatum χ A.K') = 0) → Λ Ψ = 0) → Ψ ∈ P) → Ψ ∈ P := by
```
