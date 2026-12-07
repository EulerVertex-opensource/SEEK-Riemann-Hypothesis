---
type: lemma
title: "Killing Frobenius on the extension lattice by q(X)(X-1)"
status: draft
source:
  kind: note
depends_on: [grh_linear_frob_apply]
uses_definitions: [grh_the_prime, grh_group_over_gp, grh_tame_chart, grh_kummer_chart_coeffs, grh_pairing_side, grh_is_killed_by, grh_linear_frob, grh_ext_lattice, grh_in_class, grh_is_pot_crys, grh_is_crystalline, grh_triv_lattice, grh_dpcris]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.TameChart.aeval_linearFrob_extLattice_eq_zero"
  module: "New.Lift.SparseThickLetters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/SparseThickLetters.lean"
  lines: "67-76"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md), let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$, and let $`d`$ be a [tame Kummer chart](../definitions/grh_tame_chart.md) on $`\Gamma`$ with distinguished element $`s\in\Gamma`$. Let $`O`$ be [coefficient data](../definitions/grh_kummer_chart_coeffs.md) for $`d`$ and let $`S`$ be a [pairing side](../definitions/grh_pairing_side.md) over $`O`$ with kernel lattice $`Y`$ and representation $`\rho_Y`$. Let $`q\in\mathbb Z_p[X]`$, and assume that the image of $`q`$ in $`O[X]`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,0}`$ on $`\rho_Y`$. Let $`L^{\mathrm{ext}}_S`$ be the [extension jump lattice](../definitions/grh_ext_lattice.md) of $`S`$, with underlying lattice $`E=Y\times C`$ and representation $`\rho_E`$, and let $`\beta^{E}_{s,0}`$ be the [linear Frobenius](../definitions/grh_linear_frob.md) of $`\rho_E`$ at $`(s,0)`$. Write $`Q=q\cdot(X-1)=\sum_{k}b_kX^k\in\mathbb Z_p[X]`$. Then

```math
\sum_{k}b_k\,(\beta^{E}_{s,0})^{k}=0\quad\text{in }\mathrm{End}_{B_{\mathrm{cris}}}(B_{\mathrm{cris}}\otimes_{\mathbb Z_p}E),
```

with the coefficients $`b_k`$ acting as scalars.

## Proof

Throughout, $`B=B_{\mathrm{cris}}`$, tensor products are over $`\mathbb Z_p`$, and for a $`\mathbb Z_p`$-linear map $`f`$ we write $`1\otimes f`$ for its $`B`$-linear base change. Put $`V_E=B\otimes E`$, $`V_Y=B\otimes Y`$, $`V_C=B\otimes C`$, and $`\beta=\beta^E_{s,0}`$. Let $`\rho_{\mathrm{triv}}`$ be the trivial representation of $`\Gamma`$ on $`C`$, the representation of the [trivial lattice](../definitions/grh_triv_lattice.md) $`L^{\mathrm{triv}}_S`$, and let $`\beta^C_{s,0}`$ and $`\beta^Y_{s,0}`$ be the [linear Frobenius operators](../definitions/grh_linear_frob.md) of $`\rho_{\mathrm{triv}}`$ on $`V_C`$ and of $`\rho_Y`$ on $`V_Y`$. Consider the $`O`$-linear (hence $`\mathbb Z_p`$-linear) maps

```math
\iota\colon Y\to E,\ y\mapsto(y,0),\qquad \pi\colon E\to C,\ (y,c)\mapsto c,\qquad \pi_Y\colon E\to Y,\ (y,c)\mapsto y,\qquad \iota_C\colon C\to E,\ c\mapsto(0,c).
```

**Step 1: potential crystallinity and the Weil pair.** (a) $`\rho_Y`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md): this is the first clause of the hypothesis that the image of $`q`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,0}`$ on $`\rho_Y`$. (b) $`\rho_E`$ is potentially crystalline. By the definition of the [extension jump lattice](../definitions/grh_ext_lattice.md), $`E`$ [lies in its class](../definitions/grh_in_class.md), whose first clause says that the elements of $`V_E`$ fixed for $`(\mathcal N_\Gamma\vee F)`$-almost every $`g`$ span $`V_E`$ over $`B`$. Every such element is fixed for $`\mathcal N_\Gamma`$-almost every $`g`$, since a set belonging to $`\mathcal N_\Gamma\vee F`$ belongs to $`\mathcal N_\Gamma`$; so it lies in $`D_{\mathrm{pcris}}(\rho_E)`$, and $`D_{\mathrm{pcris}}(\rho_E)`$ spans $`V_E`$. (c) $`\rho_{\mathrm{triv}}`$ is [crystalline](../definitions/grh_is_crystalline.md): for $`c\in C`$ and $`g\in\Gamma`$ we have $`(j(g)\otimes\rho_{\mathrm{triv}}(g))(1\otimes c)=j(g)(1)\otimes c=1\otimes c`$, so every $`1\otimes c`$ is fixed by all of $`\Gamma`$, and these elements span $`V_C`$ over $`B`$ because $`b\otimes c=b\cdot(1\otimes c)`$. In particular $`\rho_{\mathrm{triv}}`$ is also potentially crystalline, as an element fixed by all $`g`$ lies in $`D_{\mathrm{pcris}}`$. (d) By the definition of a [tame Kummer chart](../definitions/grh_tame_chart.md), $`(j(s),0)`$ is a Weil pair.

**Step 2: equivariance of $`\iota`$ and $`\pi`$.** For all $`g\in\Gamma`$, $`y\in Y`$ and $`(y,c)\in E`$, the formula for $`\rho_E`$ gives

```math
\rho_E(g)(\iota y)=\bigl(\rho_Y(g)y+\alpha(0)(g),\,0\bigr)=\iota(\rho_Y(g)y),\qquad \pi\bigl(\rho_E(g)(y,c)\bigr)=c=\rho_{\mathrm{triv}}(g)\,\pi(y,c),
```

using $`\alpha(0)=0`$ (the zero cocycle) because $`\alpha`$ is linear. So both maps are equivariant for every $`g\in\Gamma`$; in particular for $`g=s`$ and for all $`g\in j^{-1}(U)`$ with $`U=G_p`$.

For a representation $`\sigma`$ of $`\Gamma`$ on a lattice $`T\in\{Y,E,C\}`$ write $`A^{\sigma}_{s,0}`$ for the $`\mathbb Z_p`$-linear endomorphism of $`B\otimes T`$ given on pure tensors by $`A^{\sigma}_{s,0}(b\otimes t)=j(s)(b)\otimes\sigma(s)(t)`$ (the operator $`A_{s,m}`$ of the [linear Frobenius](../definitions/grh_linear_frob.md) with $`m=0`$, where $`\varphi^0=\mathrm{id}`$). The two claims below rest on [the agreement lemma](grh_linear_frob_apply.md): if $`\sigma`$ is potentially crystalline and $`(j(s),0)`$ is a Weil pair, then $`\beta^{\sigma}_{s,0}(d)=A^{\sigma}_{s,0}(d)`$ for every $`d`$ in the set $`D_{\mathrm{pcris}}(\sigma)`$ of [potentially crystalline periods](../definitions/grh_dpcris.md). We also use that two $`B`$-linear maps out of a $`B`$-module agree as soon as they agree on a set spanning it over $`B`$.

**Claim 1 (equivariant maps intertwine the linear Frobenius).** Let $`(T,\sigma)`$ and $`(T',\sigma')`$ be two of $`(Y,\rho_Y)`$, $`(E,\rho_E)`$, $`(C,\rho_{\mathrm{triv}})`$, both potentially crystalline, and let $`f\colon T\to T'`$ be $`\mathbb Z_p`$-linear with $`f(\sigma(g)t)=\sigma'(g)f(t)`$ for all $`g\in\Gamma`$ and $`t\in T`$. Then $`(1\otimes f)\circ\beta^{\sigma}_{s,0}=\beta^{\sigma'}_{s,0}\circ(1\otimes f)`$ on $`B\otimes T`$.

*Proof of Claim 1.* For every $`g\in\Gamma`$, the $`\mathbb Z_p`$-linear maps $`(j(g)\otimes\sigma'(g))\circ(1\otimes f)`$ and $`(1\otimes f)\circ(j(g)\otimes\sigma(g))`$ agree on pure tensors, both sending $`b\otimes t`$ to $`j(g)(b)\otimes f(\sigma(g)t)=j(g)(b)\otimes\sigma'(g)f(t)`$; since pure tensors generate $`B\otimes T`$ additively, they are equal. Taking $`g=s`$ gives $`A^{\sigma'}_{s,0}\circ(1\otimes f)=(1\otimes f)\circ A^{\sigma}_{s,0}`$. Taking $`g`$ arbitrary shows that $`1\otimes f`$ maps $`D_{\mathrm{pcris}}(\sigma)`$ into $`D_{\mathrm{pcris}}(\sigma')`$: if $`d`$ is fixed by $`j(g)\otimes\sigma(g)`$ for all $`g`$ with $`j(g)\in U`$, then $`(j(g)\otimes\sigma'(g))((1\otimes f)d)=(1\otimes f)(d)`$ for the same $`g`$. Now let $`d\in D_{\mathrm{pcris}}(\sigma)`$. By the agreement lemma for $`\sigma`$ and for $`\sigma'`$ (both potentially crystalline, $`(j(s),0)`$ a Weil pair by Step 1(d)),

```math
(1\otimes f)\bigl(\beta^{\sigma}_{s,0}d\bigr)=(1\otimes f)\bigl(A^{\sigma}_{s,0}d\bigr)=A^{\sigma'}_{s,0}\bigl((1\otimes f)d\bigr)=\beta^{\sigma'}_{s,0}\bigl((1\otimes f)d\bigr).
```

Both sides of the claimed identity are $`B`$-linear ($`1\otimes f`$ is the $`B`$-linear base change, and the linear Frobenius operators are $`B`$-linear by definition), and $`D_{\mathrm{pcris}}(\sigma)`$ spans $`B\otimes T`$ over $`B`$ because $`\sigma`$ is potentially crystalline. Hence they agree. $`\square`$

**Claim 2 (the linear Frobenius of the trivial representation is the identity).** $`\beta^C_{s,0}=\mathrm{id}_{V_C}`$.

*Proof of Claim 2.* By Step 1(c), the set $`F_C`$ of elements of $`V_C`$ fixed by $`j(g)\otimes\rho_{\mathrm{triv}}(g)`$ for all $`g\in\Gamma`$ spans $`V_C`$ over $`B`$. Let $`d\in F_C`$. Then $`d\in D_{\mathrm{pcris}}(\rho_{\mathrm{triv}})`$ (take the neighbourhood $`U=G_p`$), so by the agreement lemma for $`\rho_{\mathrm{triv}}`$ (potentially crystalline by Step 1(c)) and the Weil pair $`(j(s),0)`$, $`\beta^C_{s,0}(d)=A^{\rho_{\mathrm{triv}}}_{s,0}(d)=(j(s)\otimes\rho_{\mathrm{triv}}(s))(d)=d`$, the last equality because $`d`$ is fixed by $`s`$. So the $`B`$-linear maps $`\beta^C_{s,0}`$ and $`\mathrm{id}_{V_C}`$ agree on the spanning set $`F_C`$, hence are equal. $`\square`$

**Step 3: $`\beta-\mathrm{id}`$ maps $`V_E`$ into the image of $`1\otimes\iota`$.** Apply Claim 1 to $`f=\pi\colon E\to C`$, with $`\sigma=\rho_E`$ and $`\sigma'=\rho_{\mathrm{triv}}`$, potentially crystalline by Step 1(b),(c), and the equivariance of Step 2. It gives $`(1\otimes\pi)\circ\beta=\beta^C_{s,0}\circ(1\otimes\pi)`$. By Claim 2, $`\beta^C_{s,0}=\mathrm{id}_{V_C}`$. Hence for every $`v\in V_E`$,

```math
(1\otimes\pi)\bigl(\beta(v)-v\bigr)=0.
```

The maps above satisfy $`\iota\circ\pi_Y+\iota_C\circ\pi=\mathrm{id}_E`$. Base change is functorial and additive, so $`(1\otimes\iota)(1\otimes\pi_Y)+(1\otimes\iota_C)(1\otimes\pi)=\mathrm{id}_{V_E}`$. Applying this to $`w=\beta(v)-v`$ and using $`(1\otimes\pi)w=0`$, we get

```math
\beta(v)-v=(1\otimes\iota)(x),\qquad x:=(1\otimes\pi_Y)\bigl(\beta(v)-v\bigr)\in V_Y.
```

(This is the exactness of $`V_Y\to V_E\to V_C\to0`$.)

**Step 4: $`1\otimes\iota`$ intertwines the Frobenius operators of $`Y`$ and $`E`$.** Apply Claim 1 to $`f=\iota\colon Y\to E`$, with $`\sigma=\rho_Y`$ and $`\sigma'=\rho_E`$, potentially crystalline by Step 1(a),(b), and the equivariance of Step 2. It gives $`(1\otimes\iota)\circ\beta^Y_{s,0}=\beta\circ(1\otimes\iota)`$. By induction on $`k`$,

```math
(1\otimes\iota)\circ(\beta^Y_{s,0})^k=\beta^k\circ(1\otimes\iota)\qquad(k\in\mathbb N),
```

the case $`k=0`$ being trivial and the step being $`(1\otimes\iota)(\beta^Y_{s,0})^{k+1}=\beta^k(1\otimes\iota)\beta^Y_{s,0}=\beta^{k+1}(1\otimes\iota)`$.

**Step 5: the hypothesis on $`Y`$ with scalar coefficients.** Write $`q=\sum_{k=0}^{N}a_kX^k`$ with $`a_k\in\mathbb Z_p`$. Its image in $`O[X]`$ is $`\sum_k\bar a_kX^k`$ with $`\bar a_k`$ the image of $`a_k`$ in $`O`$. In the definition of killing, $`\bar a_k`$ acts on $`V_Y`$ by $`L_{\bar a_k}(b\otimes y)=b\otimes(\bar a_k y)`$. By the scalar tower $`\mathbb Z_p\to O\to Y`$, $`\bar a_ky=a_ky`$, and since the tensor product is over $`\mathbb Z_p`$, $`b\otimes(a_ky)=(a_kb)\otimes y`$. So $`L_{\bar a_k}`$ is multiplication by the scalar $`a_k`$ on $`V_Y`$, and the second clause of the hypothesis reads

```math
\sum_{k=0}^{N}a_k\,(\beta^Y_{s,0})^k=0\qquad\text{in }\mathrm{End}_B(V_Y).
```

**Step 6: conclusion.** Evaluation $`P\mapsto P(\beta)=\sum_k c_k\beta^k`$ (for $`P=\sum_kc_kX^k\in\mathbb Z_p[X]`$, coefficients acting as scalars) is a ring homomorphism $`\mathbb Z_p[X]\to\mathrm{End}_B(V_E)`$: scalar multiplication by an element of $`\mathbb Z_p`$ is multiplication by its image in $`B`$, which commutes with every $`B`$-linear endomorphism, and $`\beta`$ commutes with its own powers. Since $`Q=q\cdot(X-1)`$, we get $`\sum_kb_k\beta^k=Q(\beta)=q(\beta)\circ(\beta-\mathrm{id})`$. Let $`v\in V_E`$ and take $`x`$ from Step 3. Using Step 3, Step 4, the $`\mathbb Z_p`$-linearity of $`1\otimes\iota`$, and Step 5,

```math
Q(\beta)(v)=q(\beta)\bigl((1\otimes\iota)x\bigr)=\sum_{k=0}^Na_k\,\beta^k(1\otimes\iota)(x)=(1\otimes\iota)\Bigl(\sum_{k=0}^Na_k(\beta^Y_{s,0})^k(x)\Bigr)=(1\otimes\iota)(0)=0.
```

As $`v`$ was arbitrary, $`\sum_kb_k(\beta^E_{s,0})^k=0`$ in $`\mathrm{End}_B(V_E)`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/SparseThickLetters.lean#L67-L76)

```lean
lemma aeval_linearFrob_extLattice_eq_zero :
  aeval (linearFrob S.extLattice.ρ d.tameGen 0) (q * (X - 1)) = 0 := LinearMap.ext fun y ↦ by
```
