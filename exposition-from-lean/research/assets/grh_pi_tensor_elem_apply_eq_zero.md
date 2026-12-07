---
type: lemma
title: "A pure tensor in a product group algebra kills every vector killed by one of its factors"
status: draft
source:
  kind: note
  location: "Appendix A, item A.43 of the paper"
depends_on: [grh_as_algebra_hom_pi_tensor_elem_mul_single, grh_as_algebra_hom_eq_sum]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "piTensorElem_apply_eq_zero"
  module: "Lib.General.Groups.CentralProjections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CentralProjections.lean"
  lines: "37-39"
---

## Statement

Let $`\iota`$ be a finite index type (with decidable equality). For each $`i\in\iota`$ let $`G_i`$ be a finite group, and put $`G=\prod_{j\in\iota}G_j`$. Let $`V`$ be a $`\mathbb C`$-vector space and let $`\rho:G\to \mathrm{End}_{\mathbb C}(V)`$ be a group homomorphism, so $`\rho`$ is a representation of $`G`$ on $`V`$ over $`\mathbb C`$. For a group $`K`$ and a representation $`\sigma`$ of $`K`$ on $`V`$, write $`\tilde\sigma:\mathbb C[K]\to\mathrm{End}_{\mathbb C}(V)`$ for the induced $`\mathbb C`$-algebra homomorphism, so $`\tilde\sigma(g)=\sigma(g)`$ for $`g\in K`$. Let $`\varepsilon_i:G_i\to G`$ be the inclusion with $`1`$ in all other coordinates. Let

```math
\bigotimes_{j\in\iota}^{\mathrm{grp}}:\ \prod_{j}\mathbb C[G_j]\to \mathbb C[G],
```

be the multiplicative map (a monoid homomorphism, for the componentwise product on the left) whose value at $`x=(x_j)_j`$ is the element with coefficient

```math
\prod_{j}x_j(s_j)\quad\text{at } s=(s_j)_j\in G,
```

where $`x_j(g)`$ is the coefficient of $`g`$ in $`x_j`$. Then for every $`x=(x_j)_j\in\prod_j\mathbb C[G_j]`$, every $`i\in\iota`$ and every $`v\in V`$:

```math
\widetilde{\rho\circ\varepsilon_i}(x_i)\,(v)=0
\quad\Longrightarrow\quad
\tilde\rho\big(\bigotimes_{j\in\iota}^{\mathrm{grp}}(x)\big)\,(v)=0 .
```

## Proof

Notation: $`\rho_i=\rho\circ\varepsilon_i`$. Write $`P=\bigotimes_{j\in\iota}^{\mathrm{grp}}`$, $`A=\tilde\rho:\mathbb C[G]\to\mathrm{End}_{\mathbb C}(V)`$, and $`\mathbf 1=(1)_j`$ for the unit of the product monoid $`\prod_j\mathbb C[G_j]`$. For $`y\in\mathbb C[G_i]`$ let $`e_i(y)`$ be the family with $`y`$ in slot $`i`$ and $`1`$ elsewhere.

**Step 1: factor $`x`$ in the product monoid.** Let $`y=x[i\leftarrow 1]`$, where $`x[i\leftarrow a]`$ denotes the family equal to $`x`$ except that slot $`i`$ is replaced by $`a`$. Then

```math
x=y\cdot e_i(x_i).
```

This holds slot by slot. In slot $`i`$ the right side is $`1\cdot x_i=x_i`$. In a slot $`j\neq i`$ it is $`x_j\cdot 1=x_j`$. (Equivalently, componentwise multiplication gives $`(x\cdot\mathbf 1)[i\leftarrow (1\cdot x_i)]=x[i\leftarrow 1]\cdot\mathbf 1[i\leftarrow x_i]`$, whose left side is $`x[i\leftarrow x_i]=x`$.)

**Step 2: the pure tensor supported in slot $`i`$ acts through $`\rho_i`$.** The claim is

```math
A\big(P(e_i(z))\big)=\widetilde{\rho_i}(z)\qquad(z\in\mathbb C[G_i]).
```

The coefficient of $`P(e_i(z))`$ at $`s\in G`$ is

```math
z(s_i)\cdot\prod_{j\ne i}[\,s_j=1\,],
```

because the coefficient of $`1\in\mathbb C[G_j]`$ at $`g`$ is $`1`$ if $`g=1`$ and $`0`$ otherwise. This vanishes unless $`s=\varepsilon_i(s_i)`$, that is, unless $`s`$ lies in the image of $`\varepsilon_i`$. On that image it equals $`z(s_i)`$. Hence

```math
P(e_i(z))=\sum_{g\in G_i}z(g)\,\varepsilon_i(g)\in\mathbb C[G].
```

Here $`\varepsilon_i`$ is injective, and the sum is a finite sum because $`G_i`$ is finite. Applying the algebra map $`A`$, which sends the group element $`\varepsilon_i(g)`$ to $`\rho(\varepsilon_i(g))=\rho_i(g)`$ and is linear, gives

```math
A\big(P(e_i(z))\big)=\sum_{g\in G_i}z(g)\,\rho_i(g)=\widetilde{\rho_i}(z).
```

This identity is the conclusion of [Lemma A.42 on the action of a pure tensor with one distinguished factor](grh_as_algebra_hom_pi_tensor_elem_mul_single.md). Its proof rewrites both sides with [Lemma A.15 on the coefficient-weighted sum for a group algebra action](grh_as_algebra_hom_eq_sum.md) and reindexes the sum over $`G`$ along the injective map $`\varepsilon_i`$, using that all other terms vanish.

**Step 3: combine.** $`P`$ is multiplicative, so Step 1 gives $`P(x)=P(y)\,P(e_i(x_i))`$ in $`\mathbb C[G]`$. $`A`$ is an algebra homomorphism, and multiplication in $`\mathrm{End}_{\mathbb C}(V)`$ is composition. So

```math
A(P(x))(v)=A(P(y))\Big(A\big(P(e_i(x_i))\big)(v)\Big).
```

By Step 2 with $`z=x_i`$ and the hypothesis,

```math
A\big(P(e_i(x_i))\big)(v)=\widetilde{\rho_i}(x_i)(v)=0.
```

Since $`A(P(y))`$ is $`\mathbb C`$-linear, it sends $`0`$ to $`0`$, hence $`A(P(x))(v)=0`$. No commutativity is used. The factor $`e_i(x_i)`$ sits on the right of the product, so it acts on $`v`$ first. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CentralProjections.lean#L37-L39)

```lean
lemma piTensorElem_apply_eq_zero {v} i (h : asAlgebraHom (ρ.comp (.mulSingle G i)) (x i) v = 0) :
    ρ.asAlgebraHom (piTensorElem x) v = 0 := (by simpa [-one_def] using! update_mul x 1 i 1 (x i) :
  x = _ * Pi.mulSingle i _) ▸ by simp_all [asAlgebraHom_piTensorElem_mulSingle]
```
