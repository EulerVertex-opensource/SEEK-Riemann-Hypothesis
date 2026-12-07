---
type: lemma
title: "Two-factor restriction datum for steep parameters"
status: draft
source:
  kind: note
depends_on: [grh_lowest_k_type_neg]
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_is_steep, grh_lowest_k_type, grh_sub_one_pair, grh_u_of, grh_u_inl]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsSteep.exists_isTwoFactor_restriction"
  module: "New.DiscreteSeries.RestrictionLemma"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/RestrictionLemma.lean"
  lines: "200-243"
---

## Statement

Let $`n`$ and $`X`$ be finite index sets, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be signs, write $`\varepsilon\oplus1`$ for the signs on $`n\sqcup\{\ast\}`$ extended by $`+1`$ at $`\ast`$, and let $`B,h\in\mathbb R`$ and $`M\in\mathbb N`$ with $`M`$ even and $`1\le B`$. Let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ and $`l'`$ one for $`\varepsilon\oplus1`$, and let $`e\colon X\sqcup\{0,\ldots,M-1\}\simeq n`$ and $`e'\colon X\sqcup\{0,\ldots,M\}\simeq n\sqcup\{\ast\}`$ be bijections. Assume that $`l`$ is [steep](../definitions/grh_is_steep.md) for $`B`$ and $`e`$, that $`l'`$ is steep for $`B`$ and $`e'`$, and that $`l'`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$.

Then there is $`\omega`$ in the indefinite unitary group $`U(J_{\varepsilon\oplus1})`$ with the following properties, where $`j\colon U(J_\varepsilon)\to U(J_\varepsilon)\times U(J_{\varepsilon\oplus1})`$ is the homomorphism $`j(r)=(r,\ \omega^{-1}(r\oplus1)\omega)`$ and, for $`r\in U(J_\varepsilon)`$, $`(A_r,C_r)=j(r)-1`$ is the [pair with the identity subtracted](../definitions/grh_sub_one_pair.md).

1. $`\lVert\omega\rVert\le(|n|+1)^2(6B)^{2M+1}`$, with the operator norm.
2. With $`\Lambda`$ and $`\Lambda'`$ the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-types of $`l`$ and of $`-l'`$, with $`\iota_L`$ denoting the canonical first-summand injection of $`X`$ into the domain of either bijection, $`\tau=e'\circ\iota_L\colon X\to n\sqcup\{\ast\}`$, and with $`P`$ and $`Q`$ the matrices whose column at $`x\in X`$ is the standard basis vector at $`e(\iota_Lx)`$ and at $`\tau(x)`$ respectively, the following two-factor conditions hold for $`(l,-l',j,\tau,B,e)`$ with zero phase: $`l`$ is steep for $`B`$ and $`e`$; $`\mathrm{tr}(\mathrm{diag}(\Lambda)A_r)-\mathrm{tr}(\mathrm{diag}(\Lambda')C_r)=0`$ and $`\mathrm{tr}(A_r)=\mathrm{tr}(C_r)`$ for every $`r`$; $`(\varepsilon\oplus1)(\tau x)=1`$ and $`\Lambda'(\tau x)=0`$ for every $`x\in X`$; for all indices $`i,i'`$, $`0\le\Lambda'(i)`$, and $`\Lambda'(i)\le3B`$ whenever $`(\varepsilon\oplus1)(i)\ne(\varepsilon\oplus1)(i')`$; and for every unitary matrix $`u`$ indexed by $`X\times X`$ there is $`r`$ with $`(A_r,C_r)=\bigl(P(u-1)P^*,\ Q(u-1)Q^*\bigr)`$.
3. For every $`r\in U(J_\varepsilon)`$,

   $`\displaystyle C_r=\omega^{-1}\begin{pmatrix}A_r&0\\0&0\end{pmatrix}\omega .`$

## Proof

**Notation.** Let $`\iota_R`$ be the canonical second-summand injection into the domain of either bijection. Write $`e_L=e\circ\iota_L`$, $`e_R=e\circ\iota_R`$, $`e'_L=e'\circ\iota_L`$ and $`e'_R=e'\circ\iota_R`$. Put $`\sigma=\varepsilon\oplus1`$ and $`J=J_\sigma=\mathrm{diag}(\sigma)`$. Let $`\Lambda`$ be the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$ and $`\Lambda''`$ that of $`l'`$. Since $`l'`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$ (injective, with the parity condition, and with entries of different sign at least $`2h`$ apart), [the negation lemma for lowest](grh_lowest_k_type_neg.md) $`K`$-types gives $`\Lambda'=\Lambda(-l')=-\Lambda''`$. This is the only use of the gap hypothesis. Steepness of $`l`$ for $`(B,e)`$ and of $`l'`$ for $`(B,e')`$ means:

- $`\varepsilon(e_Lx)=1`$, $`\varepsilon(e_Rk)=(-1)^k`$, $`\Lambda(e_Lx)=0`$, and $`k\mapsto\Lambda(e_Rk)`$ is strictly decreasing on $`\{0,\dots,M-1\}`$ with values in $`[-3B,-B]`$;
- $`\sigma(e'_Lx)=1`$, $`\sigma(e'_Ra)=(-1)^a`$, $`\Lambda''(e'_Lx)=0`$, and $`a\mapsto\Lambda''(e'_Ra)`$ is strictly decreasing on $`\{0,\dots,M\}`$ with values in $`[-3B,-B]`$.

**Step 1 (one decreasing sequence of weights).** Let $`N=2M+1`$ and define integers $`x_0,\dots,x_{2M}`$ by

```math
x_i=-\Lambda''(e'_R(M-i))\quad(0\le i\le M),\qquad x_{M+1+k}=\Lambda(e_Rk)\quad(0\le k\le M-1).
```

For $`i< i'\le M`$ we have $`M-i>M-i'`$, so $`\Lambda''(e'_R(M-i))<\Lambda''(e'_R(M-i'))`$ and hence $`x_i>x_{i'}`$. The first block lies in $`[B,3B]`$. The second block is strictly decreasing and lies in $`[-3B,-B]`$. Since $`B\ge1>0`$, every entry of the first block exceeds every entry of the second. So $`x_0>x_1>\dots>x_{2M}`$, and all $`x_i`$ lie in $`[-3B,3B]`$, so $`|x_i-x_j|\le6B`$ for all $`i,j`$. In this notation,

```math
\Lambda'(e'_Lx)=0,\quad \Lambda'(e'_Ra)=x_{M-a},\quad \Lambda(e_Lx)=0,\quad \Lambda(e_Rk)=x_{M+1+k}.
```

**Claim 1 (Lagrange weights).** For $`0\le y\le 2M`$ put $`\pi_y=\prod_{j\ne y}(x_y-x_j)`$. Then $`(-1)^y\pi_y\ge1`$. Put $`c_y=\sqrt{(-1)^y\pi_y}`$, so $`c_y\ge1`$, $`c_y^2=(-1)^y\pi_y`$ and $`1/\pi_y=(-1)^y/c_y^2`$. Moreover, every real polynomial $`P`$ of degree $`< N`$ satisfies

```math
[t^{2M}]P=\sum_{y=0}^{2M}(-1)^y\frac{P(x_y)}{c_y^2}.
```

*Proof.* The $`x_j`$ are distinct integers, so $`\pi_y`$ is a nonzero integer. Its factors with $`j< y`$ are negative ($`y`$ of them) and those with $`j>y`$ are positive, so $`(-1)^y\pi_y=|\pi_y|\ge1`$. By Lagrange interpolation, $`P=\sum_yP(x_y)\prod_{j\ne y}(t-x_j)/\pi_y`$, because both sides have degree $`< N`$ and agree at the $`N`$ distinct points $`x_y`$. Comparing coefficients of $`t^{N-1}=t^{2M}`$ gives $`[t^{2M}]P=\sum_yP(x_y)/\pi_y=\sum_y(-1)^yP(x_y)/c_y^2`$. $`\square`$

**Step 2 (construction of $`\omega`$).** For $`a\in\{0,\dots,M\}`$ and $`y\in\{0,\dots,2M\}`$ put

```math
d_a=(-1)^a\,\frac{\prod_{k=0}^{M-1}(x_a-x_{M+1+k})}{c_a},\qquad R(y,a)=d_a\,\frac{\prod_{b\in\{0,\dots,M\}\setminus\{a\}}(x_y-x_b)}{c_y}.
```

*Claim 2.* For $`a,b\in\{0,\dots,M\}`$, $`R(b,a)=\delta_{ab}`$. *Proof.* If $`b\ne a`$, the product contains the factor $`x_b-x_b=0`$. If $`b=a`$, then $`R(a,a)=(-1)^a\prod_{j\ne a}(x_a-x_j)/c_a^2=(-1)^a\pi_a/c_a^2=1`$ by Claim 1. $`\square`$

Every row index in $`n\sqcup\{\ast\}`$ is exactly one of $`e(\iota_Lx)`$, $`e(\iota_Rk)`$ or $`\ast`$, and every column index is exactly one of $`e'(\iota_Lx)`$ or $`e'(\iota_Ra)`$. Define the real matrix $`\omega`$ on $`(n\sqcup\{\ast\})\times(n\sqcup\{\ast\})`$ by

```math
\omega_{e(\iota_Lx),\,e'(\iota_Lx')}=\delta_{xx'},\qquad \omega_{e(\iota_Lx),\,e'(\iota_Ra)}=0,
```

```math
\omega_{e(\iota_Rk),\,e'(\iota_Lx)}=0,\qquad \omega_{e(\iota_Rk),\,e'(\iota_Ra)}=R(M+1+k,\,M-a),
```

```math
\omega_{\ast,\,e'(\iota_Lx)}=0,\qquad \omega_{\ast,\,e'(\iota_Ra)}=d_{M-a}.
```

In particular, the column of $`\omega`$ at $`e'(\iota_Lx)`$ is the standard basis vector at $`e(\iota_Lx)`$, and the columns at $`e'(\iota_Ra)`$ vanish in the rows $`e(\iota_Lx)`$. Equivalently, the row of $`\omega`$ at $`e(\iota_Lx)`$ is the standard basis row vector at $`e'(\iota_Lx)`$.

*Claim 3.* $`\omega^*J\omega=J`$. *Proof.* Since $`\omega`$ is real, $`(\omega^*J\omega)_{pq}=\sum_i\sigma(i)\omega_{ip}\omega_{iq}`$, with $`\sigma(e(\iota_Lx))=1`$, $`\sigma(e(\iota_Rk))=(-1)^k`$ and $`\sigma(\ast)=1`$.
- If $`p=e'(\iota_Lx)`$ and $`q=e'(\iota_Lx')`$, the sum is $`\delta_{xx'}=\sigma(e'_Lx)\delta_{pq}=J_{pq}`$.
- If $`p=e'(\iota_Lx)`$ and $`q=e'(\iota_Ra)`$, or the reverse, the sum is $`\sigma(e(\iota_Lx))\,\omega_{e(\iota_Lx),e'(\iota_Ra)}=0=J_{pq}`$.
- Let $`p=e'(\iota_Ra)`$ and $`q=e'(\iota_Rb)`$, and put $`a'=M-a`$, $`b'=M-b`$. The sum is $`S=\sum_{k=0}^{M-1}(-1)^kR(M+1+k,a')R(M+1+k,b')+d_{a'}d_{b'}`$. Let $`P(t)=\prod_{c\le M,\,c\ne a'}(t-x_c)\prod_{c\le M,\,c\ne b'}(t-x_c)`$. This is monic of degree $`2M< N`$, and $`R(y,a')R(y,b')=d_{a'}d_{b'}P(x_y)/c_y^2`$. Claim 1 gives $`\sum_{y=0}^{2M}(-1)^yR(y,a')R(y,b')=d_{a'}d_{b'}`$. Split the sum. For $`y\le M`$, Claim 2 makes the terms $`(-1)^y\delta_{ya'}\delta_{yb'}`$, so they contribute $`(-1)^{a'}\delta_{a'b'}`$. For $`y=M+1+k`$, $`(-1)^y=-(-1)^k`$ because $`M`$ is even. Hence $`(-1)^{a'}\delta_{a'b'}-(S-d_{a'}d_{b'})=d_{a'}d_{b'}`$, that is, $`S=(-1)^{a'}\delta_{a'b'}=(-1)^a\delta_{ab}`$ (again because $`M`$ is even). This equals $`\sigma(e'_Ra)\delta_{ab}=J_{pq}`$. $`\square`$

Since $`J^2=1`$, $`J`$ is invertible. So $`\omega^*J\omega=J`$ makes $`\omega`$ invertible, and by [the construction of unitary elements from matrices](../definitions/grh_u_of.md) $`\omega\in U(J_{\varepsilon\oplus1})`$.

**Step 3 (part 1, the norm bound).** For a complex matrix $`A`$ indexed by an $`m`$-element set, write $`A=\sum_{i,j}A_{ij}E_{ij}`$. Each matrix unit $`E_{ij}`$ has operator norm $`1`$: it sends the $`j`$-th basis vector to the $`i`$-th and kills the others. So the triangle inequality gives $`\|A\|\le\sum_{i,j}|A_{ij}|\le m^2\max_{i,j}|A_{ij}|`$. Here $`m=|n|+1`$. For any $`y`$ and any set $`S`$ of $`s`$ indices, $`\bigl|\prod_{b\in S}(x_y-x_b)/c_y\bigr|\le(6B)^s`$, since each factor is at most $`6B`$ in modulus and $`c_y\ge1`$. Hence $`|d_a|\le(6B)^M`$ and $`|R(y,a)|\le|d_a|(6B)^M\le(6B)^{2M}`$. Since $`6B\ge1`$, every entry of $`\omega`$ (namely $`0`$, $`1`$, some $`d_a`$, or some $`R(y,a)`$) has modulus at most $`(6B)^{2M+1}`$. Therefore $`\|\omega\|\le(|n|+1)^2(6B)^{2M+1}`$.

**Step 4 (part 3).** The map $`j`$ is a homomorphism. Its first component is the identity, and its second is the [first-block embedding](../definitions/grh_u_inl.md) $`r\mapsto r\oplus1`$ followed by conjugation $`g\mapsto\omega^{-1}g\omega`$. For $`r\in U(J_\varepsilon)`$, $`A_r=r-1`$ and

```math
C_r=\omega^{-1}(r\oplus1)\omega-1=\omega^{-1}\bigl((r\oplus1)-1\bigr)\omega=\omega^{-1}\begin{pmatrix}A_r&0\\0&0\end{pmatrix}\omega .
```

**Step 5 (part 2, the two-factor conditions).**

(a) $`l`$ is steep for $`B`$ and $`e`$ by hypothesis.

(b) Traces: by Step 4, $`\mathrm{tr}C_r=\mathrm{tr}\begin{pmatrix}A_r&0\\0&0\end{pmatrix}=\mathrm{tr}A_r`$.

(c) For $`x\in X`$, $`\tau(x)=e'_Lx`$, so $`\sigma(\tau x)=1`$ and $`\Lambda'(\tau x)=-\Lambda''(e'_Lx)=0`$.

(d) For every $`i\in n\sqcup\{\ast\}`$, either $`i=e'(\iota_Lx)`$ and $`\Lambda'(i)=0`$, or $`i=e'(\iota_Ra)`$ and $`\Lambda'(i)=x_{M-a}\in[B,3B]`$. So $`0\le\Lambda'(i)\le3B`$ for all $`i`$, which is more than required.

(e) Zero phase. *Claim 4.* Define $`v\in\mathbb R^n`$ by $`v_{e(\iota_Lx)}=0`$ and $`v_{e(\iota_Rk)}=-\prod_{b=0}^{M}(x_{M+1+k}-x_b)/c_{M+1+k}`$. Then for all $`i\in n`$ and $`q\in n\sqcup\{\ast\}`$,

```math
\omega_{iq}\Lambda'(q)=\Lambda(i)\,\omega_{iq}+v_i\,\omega_{\ast q}.
```

*Proof.* If $`i=e(\iota_Lx)`$, then $`\omega_{iq}`$ vanishes unless $`q=e'(\iota_Lx)`$, where $`\Lambda'(q)=0`$. So the left side is $`0`$, and so is the right, since $`\Lambda(i)=v_i=0`$. If $`i=e(\iota_Rk)`$ and $`q=e'(\iota_Lx)`$, then $`\omega_{iq}=\omega_{\ast q}=0`$. If $`i=e(\iota_Rk)`$ and $`q=e'(\iota_Ra)`$, put $`y=M+1+k`$ and $`a'=M-a`$. The claim reads $`R(y,a')x_{a'}=x_yR(y,a')+v_id_{a'}`$, and it holds because

```math
R(y,a')(x_{a'}-x_y)=-d_{a'}\frac{(x_y-x_{a'})\prod_{b\le M,\,b\ne a'}(x_y-x_b)}{c_y}=-d_{a'}\frac{\prod_{b=0}^{M}(x_y-x_b)}{c_y}=d_{a'}v_i.\qquad\square
```

Let $`D=\mathrm{diag}(\Lambda)`$, $`D'=\mathrm{diag}(\Lambda')`$ and $`Y=\omega D'\omega^{-1}`$. Claim 4 says that for $`i\in n`$ the row of $`\omega D'`$ at $`i`$ is $`\Lambda(i)\omega_{i\cdot}+v_i\omega_{\ast\cdot}`$. Multiplying on the right by $`\omega^{-1}`$ gives $`Y_{iq}=\Lambda(i)\delta_{iq}+v_i\delta_{\ast q}`$, so $`Y_{ii'}=\Lambda(i)\delta_{ii'}`$ for $`i,i'\in n`$. By Step 4 and cyclicity of the trace,

```math
\mathrm{tr}(D'C_r)=\mathrm{tr}\Bigl(Y\begin{pmatrix}A_r&0\\0&0\end{pmatrix}\Bigr)=\sum_{i,i'\in n}Y_{ii'}(A_r)_{i'i}=\sum_{i\in n}\Lambda(i)(A_r)_{ii}=\mathrm{tr}(DA_r).
```

Hence $`\mathrm{tr}(\mathrm{diag}(\Lambda)A_r)-\mathrm{tr}(\mathrm{diag}(\Lambda')C_r)=0`$ for every $`r`$.

(f) The diagonal copy of $`U(X)`$. Let $`u`$ be unitary on $`X`$ and put $`N=u-1`$. *Claim 5.* $`g=1+PNP^*`$ lies in $`U(J_\varepsilon)`$. *Proof.* $`PNP^*`$ has entry $`N_{xx'}`$ at $`(e_Lx,e_Lx')`$ and $`0`$ elsewhere. So with respect to $`n=e_L(X)\sqcup(n\setminus e_L(X))`$, $`g`$ is block diagonal with blocks $`u`$ and $`1`$. $`J_\varepsilon`$ is block diagonal with blocks $`1`$ (because $`\varepsilon(e_Lx)=1`$) and $`J_{\mathrm{rest}}`$. Hence $`g^*J_\varepsilon g`$ is block diagonal with blocks $`u^*u=1`$ and $`J_{\mathrm{rest}}`$, so $`g^*J_\varepsilon g=J_\varepsilon`$. By [the construction of unitary elements from matrices](../definitions/grh_u_of.md), $`g`$ gives an element $`r\in U(J_\varepsilon)`$. $`\square`$

For this $`r`$, $`A_r=PNP^*=P(u-1)P^*`$. By Step 4, $`C_r=QNQ^*`$ is equivalent to $`\begin{pmatrix}PNP^*&0\\0&0\end{pmatrix}\omega=\omega\,QNQ^*`$. For a fixed entry $`(i,q)`$, the left-hand formula uses the unique $`x\in X`$ with $`e_L(x)=i`$, and the right-hand formula uses the unique $`x''\in X`$ with $`e'_L(x'')=q`$. Each entry is zero if its corresponding preimage does not exist. The left side has entry at $`(i,q)`$ equal to $`\sum_{x'}[i=e(\iota_Lx)]N_{xx'}\,\omega_{e(\iota_Lx'),q}`$. Since the row of $`\omega`$ at $`e(\iota_Lx')`$ is the standard basis row at $`e'(\iota_Lx')`$, this equals $`N_{xx''}`$ when $`(i,q)=(e(\iota_Lx),e'(\iota_Lx''))`$ and $`0`$ otherwise. $`QNQ^*`$ has entry $`N_{xx''}`$ at $`(e'_Lx,e'_Lx'')`$ and $`0`$ elsewhere, so the right side has entry $`\sum_x\omega_{i,e'(\iota_Lx)}[q=e'(\iota_Lx'')]N_{xx''}`$. Since the column of $`\omega`$ at $`e'(\iota_Lx)`$ is the standard basis vector at $`e(\iota_Lx)`$, this is again $`N_{xx''}`$ at $`(e(\iota_Lx),e'(\iota_Lx''))`$ and $`0`$ otherwise. So $`(A_r,C_r)=(P(u-1)P^*,Q(u-1)Q^*)`$.

Steps 3, 4 and 5 give properties 1, 3 and 2 respectively. $`\blacksquare`$

## Formalization

```lean
lemma IsSteep.exists_isTwoFactor_restriction {n X} [Fintype n] [Fintype X] {ε B h l l' M} {e :
  X ⊕ Fin M ≃ n} {e' : X ⊕ Fin (M + 1) ≃ n ⊕ Unit} (hM : Even M) (H : IsSteep l B e) (H' :
  IsSteep l' B e') (hg : l'.HasGap h) (hB : 1 ≤ B) : ∃ ω : USign (ε ⊕ᵥ 1),
  let j := (MonoidHom.id _).prod ((MulAut.conj ω).symm.toMonoidHom.comp (U.inl ..))
  ‖ω.1.1‖ ≤ card (n ⊕ Unit) ^ 2 * (6 * B) ^ (M + (M + 1)) ∧ IsTwoFactor l (-l') j (e' ∘ .inl) B
    e 0 ∧ ∀ s, (subOnePair j s).2 = ω⁻¹.1.1 * (subOnePair j s).1.fromBlocks 0 0 0 * ω.1.1 :=
```
