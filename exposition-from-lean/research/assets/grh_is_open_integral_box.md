---
type: lemma
title: "Openness of the finite adelic integral box"
status: draft
source:
  kind: note
  location: "Appendix A, item A.253 of the paper"
depends_on: []
uses_definitions: [grh_integral_box_2]
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "isOpen_integralBox"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "64-64"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be a finite index set, and let $`S`$ be any subset of the finite places of $`E`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\widehat{\mathcal O}_E`$ for its subring of integral adeles. Let $`e_S\in\mathbb A_{E,f}`$ have component $`1`$ at places in $`S`$ and $`0`$ elsewhere. Then the additive subgroup

```math
B(n,S)=\{x\in(\mathbb A_{E,f})^n:\ \forall i\in n,\ e_Sx_i\in\widehat{\mathcal O}_E\}
```

is open in the product topology on $`(\mathbb A_{E,f})^n`$. Equivalently, the vectors integral at every place in $`S`$ form an open subgroup. No finiteness condition on $`S`$ is required.

## Proof

Put

```math
L=\{y\in(\mathbb A_{E,f})^n:\ \forall i\in n,\ y_i\in\widehat{\mathcal O}_E\}
=\prod_{i\in n}\widehat{\mathcal O}_E.
```

Since addition and negation in $`(\mathbb A_{E,f})^n`$ are coordinatewise and
$`\widehat{\mathcal O}_E`$ is a subring of $`\mathbb A_{E,f}`$, $`L`$ is an additive subgroup.

Let $`\Sigma_f(E)`$ be the set of finite places of $`E`$. For each $`w\in\Sigma_f(E)`$,
let $`E_w`$ be the completion at $`w`$, with valuation ring $`\mathcal O_{E_w}`$
and evaluation homomorphism
$`\mathrm{ev}_w\colon\mathbb A_{E,f}\to E_w`$, given by $`\mathrm{ev}_w(a)=a_w`$.
By definition of the restricted product
$`\mathbb A_{E,f}=\prod'_w(E_w,\mathcal O_{E_w})`$, the sets

```math
\prod_{w\in F}U_w\times\prod_{w\notin F}\mathcal O_{E_w}
```

form a basis for its topology, where $`F\subseteq\Sigma_f(E)`$ is finite and
$`U_w\subseteq E_w`$ is open for each $`w\in F`$. The equality

```math
\widehat{\mathcal O}_E
=\bigcap_{w\in\Sigma_f(E)}\mathrm{ev}_w^{-1}(\mathcal O_{E_w})
=\prod_{w\in\Sigma_f(E)}\mathcal O_{E_w}
```

holds because membership in the intersection requires $`a_w\in\mathcal O_{E_w}`$
at every finite place. Taking $`F=\varnothing`$, which is finite and imposes
no conditions on the $`U_w`$, exhibits $`\widehat{\mathcal O}_E`$ as a basic open set.
For each $`i\in n`$, the coordinate projection
$`\pi_i\colon(\mathbb A_{E,f})^n\to\mathbb A_{E,f}`$, given by $`\pi_i(x)=x_i`$,
is continuous. Since $`n`$ is finite, $`L=\bigcap_{i\in n}\pi_i^{-1}(\widehat{\mathcal O}_E)`$
is a finite intersection of open sets. When $`n=\varnothing`$, $`L`$ is the
whole singleton space $`(\mathbb A_{E,f})^\varnothing`$, which is open.
Thus $`L`$ is open in the product topology.

Define $`T_S\colon(\mathbb A_{E,f})^n\to(\mathbb A_{E,f})^n`$ by
$`T_S(x)_i=e_S x_i`$. To show that multiplication
$`m_{e_S}\colon\mathbb A_{E,f}\to\mathbb A_{E,f}`$, given by $`m_{e_S}(y)=e_S y`$,
is continuous, take a basic open set
$`U=\prod_{w\in F}U_w\times\prod_{w\notin F}\mathcal O_{E_w}`$
with $`F\subseteq\Sigma_f(E)`$ finite and each $`U_w\subseteq E_w`$ open.
Let $`y\in m_{e_S}^{-1}(U)`$. Since $`y`$ is a finite adele, the set
$`F_1=\{w\in\Sigma_f(E):y_w\notin\mathcal O_{E_w}\}`$ is finite,
so $`F'=F\cup F_1`$ is finite. Set

```math
V=\prod_{w\in F'}V_w\times\prod_{w\notin F'}\mathcal O_{E_w},
\qquad
V_w=\begin{cases}
U_w,&w\in F\cap S,\\
E_w,&w\in F'\setminus(F\cap S).
\end{cases}
```

Each $`V_w`$ is open in $`E_w`$, so $`V`$ is a basic open set.
Ring operations in $`\mathbb A_{E,f}`$ are componentwise, and $`(e_S)_w`$
equals $`1`$ on $`S`$ and $`0`$ elsewhere. Thus $`(e_S a)_w=a_w`$ for $`w\in S`$
and $`(e_S a)_w=0`$ for $`w\notin S`$. If $`w\in F\cap S`$, then
$`y_w=(e_S y)_w\in U_w=V_w`$. If $`w\in F'\setminus(F\cap S)`$, then
$`y_w\in E_w=V_w`$. If $`w\notin F'`$, then $`w\notin F_1`$,
so $`y_w\in\mathcal O_{E_w}`$. Hence $`y\in V`$.

For $`z\in V`$, the conditions for $`e_S z\in U`$ follow place by place.

- If $`w\in F\cap S`$, then $`(e_S z)_w=z_w\in V_w=U_w`$.
- If $`w\in F\setminus S`$, then $`(e_S z)_w=0=(e_S y)_w\in U_w`$.
- If $`w\notin F`$ and $`w\notin S`$, then $`(e_S z)_w=0\in\mathcal O_{E_w}`$
  since $`\mathcal O_{E_w}`$ is a subring of $`E_w`$.
- If $`w\notin F`$ and $`w\in S`$, then $`y_w=(e_S y)_w\in\mathcal O_{E_w}`$
  because $`e_S y\in U`$. Thus $`w\notin F_1`$ and hence $`w\notin F'`$,
  so $`(e_S z)_w=z_w\in\mathcal O_{E_w}`$.

Therefore $`e_S z\in U`$ and $`y\in V\subseteq m_{e_S}^{-1}(U)`$.
Every point of $`m_{e_S}^{-1}(U)`$ has such an open neighborhood,
so the preimage of every basic open set is open. This proves that $`m_{e_S}`$
is continuous. For each $`i\in n`$, the coordinate map
$`x\mapsto T_S(x)_i=m_{e_S}(\pi_i(x))`$ is continuous as a composition.
By the universal property of the product topology, $`T_S`$ is continuous.
When $`n=\varnothing`$, the coordinate condition is vacuous.

By the definition of the integral box ([Integral box of finite adelic vectors (Definition A.252)](../definitions/grh_integral_box_2.md)),

```math
B(n,S)=T_S^{-1}(L).
```

Since $`T_S`$ is continuous and $`L`$ is open, $`B(n,S)`$ is open in
$`(\mathbb A_{E,f})^n`$. Componentwise distributivity gives
$`T_S(x+x')_i=e_S x_i+e_S x'_i=T_S(x)_i+T_S(x')_i`$.
Thus $`T_S`$ is an additive homomorphism, and $`B(n,S)=T_S^{-1}(L)`$ is an
additive subgroup.

At each $`w\in S`$, multiplication by $`(e_S)_w=1`$ preserves $`(x_i)_w`$.
At each $`w\notin S`$, multiplication by $`(e_S)_w=0`$ replaces $`(x_i)_w`$
by $`0\in\mathcal O_{E_w}`$. Since $`a\in\widehat{\mathcal O}_E`$ if and only if
$`a_w\in\mathcal O_{E_w}`$ for all $`w\in\Sigma_f(E)`$, the condition
$`e_S x_i\in\widehat{\mathcal O}_E`$ is equivalent to
$`(x_i)_w\in\mathcal O_{E_w}`$ for every $`w\in S`$.
This gives the stated interpretation of $`B(n,S)`$ for any subset $`S`$
of the finite places.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L64-L64)

```lean
lemma isOpen_integralBox : (integralBox n S).IsOpen := isOpen_stdLattice.preimage (by continuity)
```
