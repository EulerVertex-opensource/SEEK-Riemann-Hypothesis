---
type: lemma
title: "The smear of a right derivative is the right derivative of the smear"
status: draft
source:
  kind: note
depends_on: [grh_has_deriv_at_smear, grh_is_haar_measure_haar_u]
uses_definitions: [grh_smooth_u, grh_haar_u, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "rightDeriv_smear"
  module: "Lib.DiscreteSeries.CuspKernel.BumpConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/BumpConvolution.lean"
  lines: "63-66"
---

## Statement

Let $`n`$ be a finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ a sign vector, $`G=U(J_\varepsilon)`$ with its [Cayley-chart measure](../definitions/grh_haar_u.md) $`dy`$, and $`E`$ a complex normed space. Let $`C^\infty(G,E)`$ be the space of [smooth functions](../definitions/grh_smooth_u.md) on $`G`$ with values in $`E`$, and $`C^\infty_c(G)`$ the subspace of $`C^\infty(G,\mathbb C)`$ of functions with compact support. Let $`dR`$ be the complexified right-derivative action on $`C^\infty(G,E)`$ (and on $`C^\infty(G,\mathbb C)`$): for $`Y\in\mathfrak u(J_\varepsilon)`$, $`(dR(Y)f)(g)=\frac{d}{dt}f(g\exp(tY))|_{t=0}`$, and for $`X=Y_1+iY_2`$ with $`Y_1,Y_2\in\mathfrak u(J_\varepsilon)`$, $`dR(X)=dR(Y_1)+i\,dR(Y_2)`$. For a continuous $`F\colon G\to E`$ and $`\alpha\in C^\infty_c(G)`$ put $`S_F(\alpha)(g)=\int_G\alpha(y^{-1})F(gy)\,dy`$. The integral is totalized as in item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md), with value zero also whenever $`E`$ is incomplete.

Let $`F\colon G\to E`$ be continuous, $`\alpha\in C^\infty_c(G)`$ and $`f\in C^\infty(G,E)`$ with $`S_F(\alpha)=f`$ as functions on $`G`$. Then for every $`X\in M_n(\mathbb C)`$,

```math
S_F\bigl(dR(X)\alpha\bigr)=dR(X)f
```

as functions on $`G`$.

## Proof

Write $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$. It is a real diagonal matrix with entries $`\pm1`$, so $`J^*=J`$ and $`J^2=I`$. Recall $`\mathfrak u(J)=\{Y\in M_n(\mathbb C):Y^*J+JY=0\}`$, and identify elements of $`G`$ with their matrices.

**Step 1: exponential curves.** Let $`Y\in\mathfrak u(J)`$ and $`g\in G`$. From $`Y^*J+JY=0`$ and $`J^2=I`$ we get $`Y^*=-JYJ`$, so $`\exp(sY)^*=\exp(sY^*)=J\exp(-sY)J`$. Hence

```math
\exp(sY)^*J\exp(sY)=J\exp(-sY)\exp(sY)=J ,
```

so $`\exp(sY)\in G`$ and $`\gamma(s)=g\exp(sY)\in G`$ for all $`s\in\mathbb R`$. As a matrix curve, $`\gamma`$ has derivative $`g\exp(sY)Y=\gamma(s)Y`$ at every $`s`$, because $`\frac{d}{ds}\exp(sY)=\exp(sY)Y`$ (the standard derivative of $`s\mapsto\exp(sY)`$ in a Banach algebra) and left multiplication by $`g`$ is linear. Also $`\gamma(0)=g`$.

**Claim A (chain rule along an exponential curve).** Let $`E'`$ be a complex normed space (below $`E'=E`$ or $`E'=\mathbb C`$), $`h\in C^\infty(G,E')`$, $`Y\in\mathfrak u(J)`$, $`g\in G`$, and $`\gamma(s)=g\exp(sY)`$ the curve of Step 1. Then $`s\mapsto h(\gamma(s))`$ has derivative $`(dR(Y)h)(g)`$ at $`s=0`$.

*Proof of Claim A.* By the [definition of smooth functions](../definitions/grh_smooth_u.md) there is a map $`H\colon M_n(\mathbb C)\to E'`$, $`C^\infty`$ over $`\mathbb R`$, with $`h(x)=H(x)`$ for all $`x\in G`$. A $`C^\infty`$ map is Fréchet differentiable over $`\mathbb R`$ at every point; let $`DH(g)`$ be its derivative at $`g`$. By Step 1 the matrix curve $`\gamma`$ has derivative $`\gamma(0)Y=gY`$ at $`s=0`$. By the chain rule for a Fréchet differentiable map composed with a differentiable curve, $`s\mapsto H(\gamma(s))=h(\gamma(s))`$ has derivative $`DH(g)(gY)`$ at $`s=0`$. In particular the derivative $`\frac{d}{ds}h(g\exp(sY))|_{s=0}`$ exists, and it is the value $`(dR(Y)h)(g)`$ given by the definition of $`dR`$ on $`\mathfrak u(J)`$. This agrees with the complexified definition: $`Y=Y+i\cdot0`$ with $`Y,0\in\mathfrak u(J)`$, and $`dR(0)h=0`$ because $`s\mapsto h(g\exp(0))=h(g)`$ is constant (the decomposition is unique by Step 3). Explicitly, with $`P`$ as in Step 3, $`Y^*=-JYJ`$ gives $`JY^*J=-Y`$, so $`P(Y)=Y`$ and $`P(-iY)=\tfrac12(-iY-iJY^*J)=0`$; thus both readings give $`DH(g)(gY)`$. $`\square`$

**Step 2: real directions.** Let $`Y\in\mathfrak u(J)`$ and $`g\in G`$, and let $`\gamma`$ be the curve of Step 1. Its derivative at $`0`$ is $`\gamma(0)Y`$. By the support argument in Step 4, $`dR(Y)\alpha\in C^\infty_c(G)`$.

- If $`E`$ is complete, apply [derivatives of a smear falling on the test function](grh_has_deriv_at_smear.md) to the continuous $`F`$, the compactly supported smooth test function $`\alpha`$, and the curve $`\gamma`$ with derivative $`\gamma(0)Y`$ at $`0`$. Then $`s\mapsto S_F(\alpha)(\gamma(s))`$ has derivative $`S_F(dR(Y)\alpha)(g)`$ at $`s=0`$.
- If $`E`$ is incomplete, both $`S_F(\alpha)`$ and $`S_F(dR(Y)\alpha)`$ are identically zero by the definition of the totalized integral. The derivative of $`s\mapsto S_F(\alpha)(\gamma(s))`$ at $`0`$ is therefore again $`S_F(dR(Y)\alpha)(g)=0`$.
- By Claim A, applied to $`E'=E`$, $`h=f\in C^\infty(G,E)`$, $`Y`$ and $`g`$, the function $`s\mapsto f(\gamma(s))`$ has derivative $`(dR(Y)f)(g)`$ at $`s=0`$.

Since $`S_F(\alpha)=f`$ as functions on $`G`$, the two functions of $`s`$ coincide. A function $`\mathbb R\to E`$ into a normed space has at most one derivative at a point. Hence

```math
S_F\bigl(dR(Y)\alpha\bigr)(g)=\bigl(dR(Y)f\bigr)(g)\qquad(Y\in\mathfrak u(J),\ g\in G). \qquad\text{(1)}
```

**Step 3: decomposition of $`X`$.** For $`M\in M_n(\mathbb C)`$ put $`P(M)=\tfrac12(M-JM^*J)`$. Then $`P(M)\in\mathfrak u(J)`$: using $`J^2=I`$,

```math
P(M)^*J+JP(M)=\tfrac12(M^*J-JM)+\tfrac12(JM-M^*J)=0 .
```

Let $`X\in M_n(\mathbb C)`$ and set $`Y_1=P(X)`$ and $`Y_2=P(-iX)`$. Since $`(-iX)^*=iX^*`$, we have $`Y_2=\tfrac12(-iX-iJX^*J)`$, so $`iY_2=\tfrac12(X+JX^*J)`$ and

```math
Y_1+iY_2=\tfrac12(X-JX^*J)+\tfrac12(X+JX^*J)=X .
```

This decomposition is unique: if $`Z\in\mathfrak u(J)`$ and $`Z=iW`$ with $`W\in\mathfrak u(J)`$, then $`0=Z^*J+JZ=-i(W^*J-JW)`$, so $`W^*J=JW`$, and together with $`W^*J+JW=0`$ this gives $`JW=0`$, hence $`W=0`$ and $`Z=0`$. So any two decompositions $`X=Y_1+iY_2=Y_1'+iY_2'`$ with entries in $`\mathfrak u(J)`$ have $`Y_1-Y_1'=i(Y_2'-Y_2)\in\mathfrak u(J)\cap i\,\mathfrak u(J)=0`$. By the definition of the complexified action in the statement, therefore,

```math
dR(X)=dR(Y_1)+i\,dR(Y_2)\quad\text{on }C^\infty(G,E)\text{ and on }C^\infty(G,\mathbb C). \qquad\text{(2)}
```

**Step 4: the smear on $`dR(Y)\alpha`$, and linearity of $`S_F`$.**

*Support.* Let $`Y\in\mathfrak u(J)`$. Then $`dR(Y)\alpha\in C^\infty(G,\mathbb C)`$, since $`dR`$ acts on $`C^\infty(G,\mathbb C)`$. It vanishes outside the compact set $`\mathrm{tsupp}\alpha`$, where $`\mathrm{tsupp}\varphi`$ is the closure in $`G`$ of $`\{x\in G:\varphi(x)\ne0\}`$. Indeed, if $`g\notin\mathrm{tsupp}\alpha`$, there is an open neighbourhood $`V`$ of $`g`$ in $`G`$ on which $`\alpha=0`$. The curve $`s\mapsto g\exp(sY)`$ is continuous into $`G`$, which carries the subspace topology of $`M_n(\mathbb C)`$, so it stays in $`V`$ for $`s`$ near $`0`$. Thus $`s\mapsto\alpha(g\exp(sY))`$ vanishes near $`0`$, and its derivative at $`0`$, which is $`(dR(Y)\alpha)(g)`$ by Claim A (with $`E'=\mathbb C`$ and $`h=\alpha`$), is $`0`$. So $`dR(Y)\alpha`$ has support in $`\mathrm{tsupp}\alpha`$ and lies in $`C^\infty_c(G)`$. By (2), $`dR(X)\alpha=dR(Y_1)\alpha+i\,dR(Y_2)\alpha`$ also lies in $`C^\infty_c(G)`$. So all smears below are defined.

*Integrability.* Let $`\beta\in C^\infty_c(G)`$ and $`g\in G`$. The integrand $`y\mapsto\beta(y^{-1})F(gy)`$ is continuous: $`\beta`$ is the restriction of a $`C^\infty`$ map on $`M_n(\mathbb C)`$ by the [definition of smooth functions](../definitions/grh_smooth_u.md), inversion $`y\mapsto Jy^*J`$ is continuous on $`G`$, and $`F`$ is continuous. It vanishes outside $`(\mathrm{tsupp}\beta)^{-1}`$, which is compact as the continuous image of a compact set. $`G`$ is a closed subset of $`M_n(\mathbb C)`$ (the relation $`g^*Jg=J`$ forces $`|\det g|=1`$), so it is second countable and continuous functions on it are strongly measurable. Since $`J=J_\varepsilon`$ is a Hermitian involution and $`dy`$ is its Cayley-chart measure on $`G`$, part 1 of [the Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md) gives finite measure to $`(\mathrm{tsupp}\beta)^{-1}`$. The norm of the integrand is bounded on that compact set and vanishes off it, so its norm has finite integral.

*Linearity.* If $`E`$ is complete, the strong measurability and finite norm integrals above allow the use of Bochner integral linearity. If $`E`$ is incomplete, every smear is identically zero by the totalization. In either case, for $`\beta_1,\beta_2\in C^\infty_c(G)`$ and $`c\in\mathbb C`$,

```math
S_F(\beta_1+c\beta_2)(g)=\int_G\bigl(\beta_1(y^{-1})+c\,\beta_2(y^{-1})\bigr)F(gy)\,dy=S_F(\beta_1)(g)+c\,S_F(\beta_2)(g). \qquad\text{(3)}
```

**Step 5: conclusion.** Let $`X\in M_n(\mathbb C)`$ with $`Y_1,Y_2`$ as in Step 3. For every $`g\in G`$, by (2) for $`\alpha`$, then (3), then (1) for $`Y_1`$ and $`Y_2`$, then (2) for $`f`$,

```math
S_F\bigl(dR(X)\alpha\bigr)(g)=S_F\bigl(dR(Y_1)\alpha\bigr)(g)+i\,S_F\bigl(dR(Y_2)\alpha\bigr)(g)=\bigl(dR(Y_1)f\bigr)(g)+i\,\bigl(dR(Y_2)f\bigr)(g)=\bigl(dR(X)f\bigr)(g).
```

So $`S_F(dR(X)\alpha)=dR(X)f`$ as functions on $`G`$. $`\blacksquare`$

## Formalization

```lean
lemma rightDeriv_smear {α f} (e : smear F hF α = f.1) X : smear F hF (bumpDeriv X α) =
  (rightDeriv ε E X f).1 := have k Y g :=
```
