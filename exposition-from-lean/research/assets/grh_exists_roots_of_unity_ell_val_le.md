---
type: lemma
title: "Powers of one tuple of l-power roots of unity keep polynomial valuations low"
status: draft
source:
  kind: note
depends_on: [grh_exists_root_of_unity_eval_large]
uses_definitions: [grh_the_prime, grh_coeff_ring, grh_ell_val]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_roots_of_unity_ellVal_le"
  module: "New.Selmer.RootsOfUnityPoints"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RootsOfUnityPoints.lean"
  lines: "72-105"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md), write $`v_\ell^+`$ for the [truncated](../definitions/grh_ell_val.md) $`\ell`$-adic valuation on $`\overline{\mathbb Q}_\ell`$, and order the [coefficient rings](../definitions/grh_coeff_ring.md) for $`\ell`$ by inclusion; elements of a coefficient ring are viewed in $`\overline{\mathbb Q}_\ell`$. Let $`\kappa`$ be a finite set, $`\delta>0`$ a real number, $`m,L,a,q\in\mathbb N`$, and $`B\colon\kappa\to[0,\infty)`$.

Then there is $`N_0\in\mathbb N`$ such that for every $`N\ge N_0`$ there is a coefficient ring $`O_0`$ such that for every coefficient ring $`O\supseteq O_0`$ the following holds. Let $`\sigma`$ and $`T`$ be finite sets with $`|\sigma|\le q`$, let $`(D_t)_{t\in T}`$ be monic polynomials in $`O[X]`$ with $`\sum_{t\in T}\deg D_t\le L`$, let $`(F_{k,d})`$, indexed by $`k\in\kappa`$ and $`d\in\mathbb N`$ with $`1\le d\le m`$, be polynomials in $`O[X_s:s\in\sigma]`$, and let $`u_{k,d}\in O^\sigma`$ be points such that
```math
\ell\mid(u_{k,d,s}-1)^a\ \text{in }O\quad\text{for all }k,d,s,\qquad v_\ell^+\bigl(F_{k,d}(u_{k,d})\bigr)\le B_k\quad\text{for all }k,d .
```
Then there is $`\zeta\in O^\sigma`$ such that
```math
v_\ell^+\Bigl(F_{k,d}\bigl((\zeta_s^{\,d})_{s\in\sigma}\bigr)\Bigr)\le\delta+B_k\quad\text{for all }k\in\kappa,\ 1\le d\le m,
```
and, for every $`s\in\sigma`$, $`\zeta_s^{\ell^N}=1`$ and $`v_\ell^+\bigl(D_t(\zeta_s)\bigr)\le\delta`$ for all $`t\in T`$.

## Proof

We use the lemma [one root of unity keeps finitely many polynomials large near 1](grh_exists_root_of_unity_eval_large.md). The coordinates of the tuple $`\zeta`$ are chosen one at a time. At each stage the lemma is applied to one-variable polynomials obtained by freezing all coordinates but one.

**Conventions and standard facts.** Write $`\|\cdot\|`$ for the norm on $`\overline{\mathbb Q}_\ell`$. We use the following basic facts about it.

- (N1) It is a nonarchimedean absolute value: $`\|xy\|=\|x\|\,\|y\|`$, $`\|1\|=1`$, $`\|x\|=0`$ only for $`x=0`$, and $`\|x+y\|\le\max(\|x\|,\|y\|)`$. By induction on the number of terms, a sum over a nonempty finite index set $`I`$ satisfies $`\bigl\|\sum_{i\in I}x_i\bigr\|\le\|x_{i_0}\|`$ for some $`i_0\in I`$.
- (N2) It extends the $`\ell`$-adic absolute value of $`\mathbb Q_\ell`$, so $`\|\ell\|=\ell^{-1}<1`$. This is also the normalization $`v_\ell^+(\ell)=1`$ of the [truncated valuation](../definitions/grh_ell_val.md).
- (N3) $`\overline{\mathbb Q}_\ell`$ is algebraically closed.

A [coefficient ring](../definitions/grh_coeff_ring.md) is a subring of $`\overline{\mathbb Q}_\ell`$ of the form $`\mathcal O_K=\{x\in K:\|x\|\le1\}`$, with $`K\subseteq\overline{\mathbb Q}_\ell`$ a finite Galois extension of $`\mathbb Q_\ell`$. In particular $`\|x\|\le1`$ for all $`x\in\mathcal O_K`$. Since $`\ell`$ is prime, $`\ell\ge2`$ as a real number.

**Claim 1 (valuation test).** For $`x\in\overline{\mathbb Q}_\ell`$ and a real number $`c\ge0`$, we have $`v_\ell^+(x)\le c`$ if and only if $`\ell^{-c}\le\|x\|`$.

*Proof.* If $`\|x\|=0`$, then $`v_\ell^+(x)=+\infty>c`$ and $`\ell^{-c}>0=\|x\|`$, so both sides are false. If $`\|x\|>0`$, then $`v_\ell^+(x)=\max\{0,-\log_\ell\|x\|\}`$. Since $`c\ge0`$, this is $`\le c`$ exactly when $`-\log_\ell\|x\|\le c`$, that is, when $`\log_\ell\|x\|\ge-c`$. Because $`\ell>1`$, the map $`t\mapsto\ell^t`$ is strictly increasing, so this holds exactly when $`\|x\|\ge\ell^{-c}`$. $`\square`$

**Claim 2 (divisibility bounds norms).** Let $`O`$ be a coefficient ring and $`x,y\in O`$ with $`x\mid y`$ in $`O`$. Then $`\|y\|\le\|x\|`$.

*Proof.* Write $`y=xc`$ with $`c\in O`$. Then $`\|c\|\le1`$, so $`\|y\|=\|x\|\,\|c\|\le\|x\|`$ by (N1). $`\square`$

**Claim 3 (coefficient rings are directed).** Finitely many coefficient rings $`O_1,\dots,O_p`$ (with $`p\ge0`$) are all contained in one coefficient ring.

*Proof.* Write $`O_i=\mathcal O_{K_i}`$ with $`K_i`$ finite Galois over $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$. Let $`K`$ be the compositum $`K_1\cdots K_p`$ inside $`\overline{\mathbb Q}_\ell`$, and $`K=\mathbb Q_\ell`$ if $`p=0`$. By standard Galois theory, a compositum of finitely many finite Galois extensions is finite Galois, so $`\mathcal O_K`$ is a coefficient ring. Since $`K_i\subseteq K`$, we get $`O_i=\{x\in K_i:\|x\|\le1\}\subseteq\{x\in K:\|x\|\le1\}=\mathcal O_K`$. $`\square`$

**Claim 4 (freezing all coordinates but one).** Let $`O`$ be a coefficient ring, $`\sigma`$ a finite set, $`j\in\sigma`$, $`d\in\mathbb N`$ and $`y\in O^\sigma`$. For $`G\in O[X_s:s\in\sigma]`$, let $`G^{[j,d,y]}\in O[X]`$ be the image of $`G`$ under the $`O`$-algebra homomorphism $`O[X_s:s\in\sigma]\to O[X]`$ with $`X_j\mapsto(1+X)^d`$ and $`X_s\mapsto y_s`$ for $`s\ne j`$. This polynomial depends on $`y`$ only through the coordinates $`y_s`$ with $`s\ne j`$. If $`x\in\overline{\mathbb Q}_\ell`$ satisfies $`x^d=y_j`$, then
```math
G(y)=G^{[j,d,y]}(x-1)\quad\text{in }\overline{\mathbb Q}_\ell .
```

*Proof.* The first assertion is clear from the definition. For the second, consider $`G\mapsto G(y)`$ and $`G\mapsto G^{[j,d,y]}(x-1)`$. Both are $`O`$-algebra homomorphisms $`O[X_s:s\in\sigma]\to\overline{\mathbb Q}_\ell`$; the second is the composite of the substitution with evaluation at $`x-1`$. They agree on the variables. At $`X_j`$ the values are $`y_j`$ and $`(1+(x-1))^d=x^d=y_j`$. At $`X_s`$ with $`s\ne j`$ both values are $`y_s`$. An $`O`$-algebra homomorphism out of a polynomial ring is determined by its values on the variables, so the two maps coincide. $`\square`$

**Claim 5 (a $`d`$-th root close to $`1`$).** Let $`O`$ be a coefficient ring, $`u\in O`$, $`d\ge1`$ and $`a\ge0`$ integers, and $`\rho>0`$ real. Assume $`\ell\mid(u-1)^a`$ in $`O`$ and $`\|\ell\|<\rho^{da}`$. Then there is $`w\in\overline{\mathbb Q}_\ell`$ with $`w^d=u`$ and $`\|w-1\|<\rho`$.

*Proof.* By (N3) the monic polynomial $`X^d-u`$ of degree $`d\ge1`$ factors as $`\prod_{i=1}^d(X-w_i)`$ with $`w_i\in\overline{\mathbb Q}_\ell`$, and each $`w_i`$ satisfies $`w_i^d=u`$. Evaluating at $`1`$ gives $`1-u=\prod_{i=1}^d(1-w_i)`$. Suppose $`\|1-w_i\|\ge\rho`$ for every $`i`$. Then by (N1)
```math
\|(u-1)^a\|=\prod_{i=1}^d\|1-w_i\|^a\ge\rho^{da}.
```
On the other hand, Claim 2 applied to $`\ell\mid(u-1)^a`$ gives $`\|(u-1)^a\|\le\|\ell\|<\rho^{da}`$, a contradiction. Hence some $`w=w_i`$ has $`\|w-1\|=\|1-w_i\|<\rho`$. $`\square`$

**Step 1 (constants).** Put $`x_0=\max(\|\ell\|,\ell^{-\delta})`$. Then $`x_0<1`$, because $`\|\ell\|<1`$ by (N2) and $`\ell^{-\delta}<1`$ since $`\ell\ge2`$ and $`\delta>0`$. Put $`n_0=q+L+\ell+ma+1\ge1`$. Choose a real $`t`$ with $`x_0< t<1`$ and set $`r=t^{1/n_0}`$. Then $`0< r<1`$ and $`r^{n_0}=t>x_0`$. Because $`0< r<1`$, we have $`r^n\ge r^{n_0}`$ for $`n\le n_0`$, hence
```math
\|\ell\|< r^n\quad\text{and}\quad\ell^{-\delta}< r^n\qquad\text{for all integers }0\le n\le n_0. \qquad\text{(1.1)}
```
In particular $`\|\ell\|< r^{\ell-1}`$, as $`\ell-1\le n_0`$. Let $`\Lambda=\{*\}\sqcup(\kappa\times\{1,\dots,m\})`$, a finite set. For each integer $`0\le n\le q`$ define $`y^{(n)}\colon\Lambda\to\mathbb R`$ by
```math
y^{(n)}_*=r^L,\qquad y^{(n)}_{(k,d)}=\ell^{-B_k}r^n .
```
All these values are positive. Note that $`r`$ and the $`y^{(n)}`$ depend only on $`\ell,\delta,m,L,a,q,B`$.

**Step 2 (choice of $`N_0`$ and $`O_0`$).** For each $`n\in\{0,\dots,q\}`$, apply [that lemma](grh_exists_root_of_unity_eval_large.md) to the finite set $`\Lambda`$, the function $`y^{(n)}`$ and the number $`r`$. Its hypotheses $`y^{(n)}>0`$, $`0< r<1`$ and $`\|\ell\|< r^{\ell-1}`$ hold by Step 1. It yields $`N_0^{(n)}`$, and we put $`N_0=\max_{0\le n\le q}N_0^{(n)}`$. Fix $`N\ge N_0`$. For each $`n`$, the lemma then yields a coefficient ring $`O_0^{(n)}`$, and by Claim 3 some coefficient ring $`O_0`$ contains $`O_0^{(0)},\dots,O_0^{(q)}`$. Fix a coefficient ring $`O\supseteq O_0`$. Then $`O\supseteq O_0^{(n)}`$ for every $`n`$, so the lemma gives the following.

(2.1) For every integer $`0\le n\le q`$ and every family $`(G_\lambda)_{\lambda\in\Lambda}`$ in $`O[X]`$ such that each $`G_\lambda`$ has some $`i\in\mathbb N`$ with $`y^{(n)}_\lambda\le\|c_i(G_\lambda)\|\,r^i`$, there is $`z\in O`$ with $`z^{\ell^N}=1`$ and $`r\,y^{(n)}_\lambda\le\|G_\lambda(z-1)\|`$ for all $`\lambda\in\Lambda`$. Here $`c_i`$ denotes the coefficient of $`X^i`$.

Now let $`\sigma,T,(D_t),(F_{k,d}),(u_{k,d})`$ be as in the statement. It remains to produce $`\zeta`$.

Put $`P=\prod_{t\in T}D_t\in O[X]`$. A product of monic polynomials is monic, because the leading coefficients multiply to $`1\neq0`$, and its degree is the sum of the degrees. So $`P`$ is monic of degree $`e=\sum_t\deg D_t\le L`$ (with $`P=1`$, $`e=0`$ if $`T=\varnothing`$). Let $`P^\sharp(X)=P(X+1)\in O[X]`$. Expanding each $`(X+1)^i`$ shows that $`P^\sharp`$ is again monic of degree $`e`$, so $`c_e(P^\sharp)=1`$. Since $`e\le L`$ and $`0< r<1`$,
```math
y^{(n)}_*=r^L\le r^e=\|c_e(P^\sharp)\|\,r^e\qquad\text{for every }n. \qquad\text{(2.2)}
```

For $`s\subseteq\sigma`$, $`\zeta\in O^\sigma`$ and $`(k,d)\in\kappa\times\{1,\dots,m\}`$, let $`\pi_s(\zeta;k,d)\in O^\sigma`$ be the point with coordinates $`\zeta_i^{\,d}`$ for $`i\in s`$ and $`u_{k,d,i}`$ for $`i\notin s`$. Say that $`(s,\zeta)`$ has *property A* if both of the following hold.

- (A1) For all $`k\in\kappa`$ and $`1\le d\le m`$: $`\ell^{-B_k}r^{|s|}\le\|F_{k,d}(\pi_s(\zeta;k,d))\|`$.
- (A2) For all $`i\in s`$: $`\zeta_i^{\ell^N}=1`$, and $`v_\ell^+(D_t(\zeta_i))\le\delta`$ for all $`t\in T`$.

**Step 3 (adding coordinates one at a time).** Enumerate $`\sigma=\{j_1,\dots,j_p\}`$ with $`p=|\sigma|\le q`$, and put $`s_h=\{j_1,\dots,j_h\}`$ for $`0\le h\le p`$. We show by induction on $`h`$ that some $`\zeta\in O^\sigma`$ makes $`(s_h,\zeta)`$ have property A.

*Base $`h=0`$.* Take $`\zeta_i=1`$ for all $`i`$. Then $`\pi_\varnothing(\zeta;k,d)=u_{k,d}`$ and $`r^0=1`$. Claim 1 applied to the hypothesis $`v_\ell^+(F_{k,d}(u_{k,d}))\le B_k`$ (with $`c=B_k\ge0`$) gives $`\ell^{-B_k}\le\|F_{k,d}(u_{k,d})\|`$, which is (A1). (A2) is vacuous.

*Inductive step.* Let $`h< p`$ and let $`(s,\zeta)`$, with $`s=s_h`$, have property A. Put $`j=j_{h+1}\notin s`$ and $`n=|s|=h`$, so $`n\le q`$. For each $`(k,d)`$ write $`y^{k,d}=\pi_s(\zeta;k,d)`$. Since $`j\notin s`$, we have $`y^{k,d}_j=u_{k,d,j}`$. Define a family in $`O[X]`$ indexed by $`\Lambda`$:
```math
G_*=P^\sharp,\qquad G_{(k,d)}=F_{k,d}^{[j,d,y^{k,d}]}\quad(\text{notation of Claim 4}).
```
We check the coefficient hypothesis of (2.1) for this $`n`$. For $`\lambda=*`$ it is (2.2). For $`\lambda=(k,d)`$, apply Claim 5 to $`u=u_{k,d,j}\in O`$, the integers $`d\ge1`$ and $`a`$, and $`\rho=r`$. The hypothesis $`\ell\mid(u_{k,d,j}-1)^a`$ is given. Also $`\|\ell\|< r^{da}`$ by (1.1), because $`da\le ma\le n_0`$. This gives $`w\in\overline{\mathbb Q}_\ell`$ with $`w^d=u_{k,d,j}=y^{k,d}_j`$ and $`\|w-1\|< r`$. By Claim 4 with $`x=w`$, and writing $`E=\deg G_{(k,d)}`$ (or $`E=0`$ if $`G_{(k,d)}=0`$),
```math
F_{k,d}(y^{k,d})=G_{(k,d)}(w-1)=\sum_{i=0}^{E}c_i(G_{(k,d)})\,(w-1)^i .
```
By (N1) there is $`i\le E`$ with $`\|F_{k,d}(y^{k,d})\|\le\|c_i(G_{(k,d)})\|\,\|w-1\|^i\le\|c_i(G_{(k,d)})\|\,r^i`$. Combined with (A1) for $`(s,\zeta)`$, this gives
```math
y^{(n)}_{(k,d)}=\ell^{-B_k}r^n\le\|F_{k,d}(y^{k,d})\|\le\|c_i(G_{(k,d)})\|\,r^i .
```
So (2.1) provides $`z\in O`$ with $`z^{\ell^N}=1`$ and
```math
r^{L+1}=r\,y^{(n)}_*\le\|P^\sharp(z-1)\|=\|P(z)\|,\qquad \ell^{-B_k}r^{n+1}=r\,y^{(n)}_{(k,d)}\le\|G_{(k,d)}(z-1)\|. \qquad\text{(3.1)}
```
Let $`\zeta'\in O^\sigma`$ agree with $`\zeta`$ except that $`\zeta'_j=z`$, and let $`s'=s\cup\{j\}=s_{h+1}`$, so $`|s'|=n+1`$. We check property A for $`(s',\zeta')`$.

(A1): The point $`\pi'=\pi_{s'}(\zeta';k,d)`$ has coordinates $`\zeta_i^{\,d}`$ for $`i\in s`$ (where $`i\ne j`$), $`z^d`$ at $`i=j`$, and $`u_{k,d,i}`$ for $`i\notin s'`$. So it agrees with $`y^{k,d}`$ at every coordinate other than $`j`$. By the first assertion of Claim 4, $`F_{k,d}^{[j,d,\pi']}=F_{k,d}^{[j,d,y^{k,d}]}=G_{(k,d)}`$. Since $`\pi'_j=z^d`$, Claim 4 with $`x=z`$ gives $`F_{k,d}(\pi')=G_{(k,d)}(z-1)`$. By (3.1), $`\ell^{-B_k}r^{|s'|}\le\|F_{k,d}(\pi')\|`$.

(A2): For $`i\in s`$ we have $`\zeta'_i=\zeta_i`$, and (A2) for $`(s,\zeta)`$ applies. For $`i=j`$ we have $`z^{\ell^N}=1`$. Let $`t\in T`$. In $`O[X]`$, $`P=D_t\cdot\prod_{t'\ne t}D_{t'}`$, and evaluation at $`z\in O`$ is a ring homomorphism $`O[X]\to O`$. Hence $`D_t(z)\mid P(z)`$ in $`O`$, and Claim 2 gives $`\|P(z)\|\le\|D_t(z)\|`$. By (1.1) with $`L+1\le n_0`$ and by (3.1),
```math
\ell^{-\delta}< r^{L+1}\le\|P(z)\|\le\|D_t(z)\|,
```
so $`v_\ell^+(D_t(z))\le\delta`$ by Claim 1. This completes the induction.

**Step 4 (conclusion).** Take $`h=p`$: some $`\zeta\in O^\sigma`$ makes $`(\sigma,\zeta)`$ have property A. By (A2), for every $`s\in\sigma`$ we have $`\zeta_s^{\ell^N}=1`$ and $`v_\ell^+(D_t(\zeta_s))\le\delta`$ for all $`t\in T`$. Moreover $`\pi_\sigma(\zeta;k,d)=(\zeta_s^{\,d})_{s\in\sigma}`$. Since $`|\sigma|\le q\le n_0`$, (1.1) gives $`\ell^{-\delta}< r^{|\sigma|}`$, and then (A1) gives
```math
\ell^{-(\delta+B_k)}=\ell^{-B_k}\ell^{-\delta}\le\ell^{-B_k}r^{|\sigma|}\le\Bigl\|F_{k,d}\bigl((\zeta_s^{\,d})_{s\in\sigma}\bigr)\Bigr\| .
```
By Claim 1 with $`c=\delta+B_k\ge0`$, $`v_\ell^+\bigl(F_{k,d}((\zeta_s^{\,d})_{s\in\sigma})\bigr)\le\delta+B_k`$ for all $`k\in\kappa`$ and $`1\le d\le m`$. Here $`N\ge N_0`$ and $`O\supseteq O_0`$ were arbitrary, and $`N_0`$ and $`O_0`$ were chosen before $`\sigma,T,D,F,u`$. This proves the statement. $`\blacksquare`$

## Formalization

```lean
lemma exists_roots_of_unity_ellVal_le [Finite κ] {δ : NNReal} (hδ : 0 < δ) (m L a q : ℕ) (B : κ →
  NNReal) : ∀ᶠ N in atTop, ∀ᶠ O : CoeffRing ℓ in atTop, ∀ (σ T : Type) [Fintype σ] [Fintype T],
  Fintype.card σ ≤ q → ∀ (D : T → O.1[X]) (F : κ × Set.Icc 1 m → MvPolynomial σ _) (u : _ → _ → ↑O),
  (∀ n, (D n).Monic) → ∑ n, (D n).natDegree ≤ L → (∀ k j, ↑ℓ ∣ (u k j - 1) ^ a) → (∀ k,
  ellVal ((F k).eval (u k)).1 ≤ B k.1) → ∃ ζ : σ → ↑O, (∀ k, ellVal ((F k).eval (ζ · ^ k.2.1)).1 ≤
  ↑(δ + B k.1)) ∧ ∀ j, ζ j ^ ℓ ^ N = 1 ∧ ∀ n, ellVal ((D n).eval (ζ j)).1 ≤ δ := by
```

The file's variables supply `{ℓ} [p : ThePrime ℓ] {κ : Type}`.
