---
type: lemma
title: "A diagonal frame Gram entry is invariant under multiplication by Q_{b+1} ∩ H_b"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_shape_2, grh_shape_n, grh_split_gram, grh_form_frame_gram, grh_agree_with_one_on, grh_floor_of, grh_fi_level, grh_bessel_frame]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "frameGram_diag_mul"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "92-97"
---

## Statement

Let $`A`$ be a commutative ring with involution, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a [shape](../definitions/grh_shape_2.md) with $`n=\varrho+1`$ the [frame length](../definitions/grh_shape_n.md), and $`T`$ any square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$, with [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$; write $`G=U(J_T)=\{u\in\mathrm{GL}(A):u^*J_Tu=J_T\}`$. For $`\ell\in\mathbb N`$ let $`H_\ell\le G`$ be the subgroup fixing every basis vector of [floor](../definitions/grh_floor_of.md) below $`\ell`$, and let $`Q_\ell\le G`$ be the subgroup unitriangular on the first $`\ell`$ frame vectors (both are subgroups of the form $`\mathrm{GL}(A)_r`$ [↗](../definitions/grh_agree_with_one_on.md) intersected with $`G`$). Let $`Z_T`$ be the [frame Gram matrix](../definitions/grh_form_frame_gram.md).

Let $`b\in\{0,\ldots,\varrho\}`$ and $`x\in Q_{b+1}\cap H_b`$. Then for every $`y\in G`$,

```math
Z_T(xy)_{bb}=Z_T(y)_{bb}\qquad\text{and}\qquad Z_T(yx)_{bb}=Z_T(y)_{bb}.
```

## Proof

Write $`I`$ for the Bessel index set, $`J=J_T`$, $`c=f_{\mathfrak s}(b)\in I`$ for the [Bessel frame](../definitions/grh_bessel_frame.md) index of $`b`$, and $`f_b\in A^I`$ for the vector with coordinate $`1`$ at $`c`$ and $`0`$ elsewhere. Elements of $`G`$ are identified with their underlying matrices, and the product in $`G`$ is the matrix product. Entrywise, with $`\mathrm{fl}`$ the [floor](../definitions/grh_floor_of.md) and $`\mathrm{lev}`$ the [level](../definitions/grh_fi_level.md) on $`I`$: $`g\in G`$ lies in $`H_b`$ iff $`g_{ij}=\delta_{ij}`$ for all $`i,j\in I`$ with $`\mathrm{fl}(j)< b`$, and $`g\in G`$ lies in $`Q_{b+1}`$ iff $`g_{ij}=\delta_{ij}`$ for all $`i,j\in I`$ with $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$ and ($`\max\{\mathrm{fl}(j),\mathrm{lev}(j)\}< b+1`$ or $`n< b+1`$).

**Step 1: $`x`$ fixes $`f_b`$.**

*Claim 1.* $`xf_b=f_b`$, that is, $`x_{ic}=\delta_{ic}`$ for every $`i\in I`$.

*Proof of Claim 1.* First, $`\mathrm{fl}(c)=\mathrm{lev}(c)=b`$: if $`b<\varrho`$ then $`c`$ is the index $`b`$ of the first block, of floor $`b`$ and level $`b`$; if $`b=\varrho`$ then $`c=z`$ is the singleton index of the middle block, of floor $`\varrho`$ and level $`\varrho`$. Since $`xf_b`$ is the $`c`$-th column of $`x`$, the claim is that $`x_{ic}=\delta_{ic}`$ for all $`i\in I`$. Fix $`i\in I`$.

*Case $`\mathrm{lev}(i)\ge b`$.* Then $`\mathrm{lev}(c)=b\le\mathrm{lev}(i)`$ and $`\max\{\mathrm{fl}(c),\mathrm{lev}(c)\}=b< b+1`$, so $`x\in Q_{b+1}`$ gives $`x_{ic}=\delta_{ic}`$.

*Case $`\mathrm{lev}(i)< b`$.* Every index of the middle block has level $`\varrho\ge b`$ and every index of the last block has level in $`\{\varrho+1,\ldots,2\varrho\}`$, so $`i`$ is the index $`a`$ of the first block for some $`a=\mathrm{lev}(i)< b`$. In particular $`i\ne c`$ (as $`\mathrm{lev}(c)=b`$), and we must show $`x_{ic}=0`$. Let $`i'`$ be the index $`a`$ of the last block; then $`\mathrm{fl}(i')=a< b`$, so $`x\in H_b`$ gives $`x_{ki'}=\delta_{ki'}`$ for all $`k\in I`$, and hence $`\overline{x_{ki'}}=\delta_{ki'}`$ since the involution fixes $`0`$ and $`1`$. By the block form of the [split Gram matrix](../definitions/grh_split_gram.md), the row $`i'`$ of $`J`$ has entry $`1`$ in column $`i`$ and $`0`$ elsewhere: $`J_{i'm}=\delta_{mi}`$ for $`m\in I`$. Taking the $`(i',c)`$ entry of $`x^*Jx=J`$ therefore gives

```math
J_{i'c}=\sum_{k,m\in I}\overline{x_{ki'}}\,J_{km}\,x_{mc}=\sum_{m\in I}J_{i'm}\,x_{mc}=x_{ic}.
```

Finally $`J_{i'c}=\delta_{ci}=0`$ because $`i\ne c`$. Hence $`x_{ic}=0=\delta_{ic}`$.

The two cases cover all $`i\in I`$, which proves Claim 1. $`\square`$

By Claim 1,

```math
xf_b=f_b.
```

**Step 2: invariance of the form.** For $`g\in G`$ and $`u,v\in A^I`$ we have, writing $`u^*`$ for the conjugate transpose of a column vector,

```math
(gu)^*J(gv)=u^*g^*Jgv=u^*Jv,
```

because $`(gu)^*=u^*g^*`$ (the involution is a ring anti-automorphism of the commutative ring $`A`$, hence a ring automorphism, so conjugate transposition reverses products) and $`g^*Jg=J`$ by definition of $`G=U(J)`$.

**Step 3: the diagonal entry as a form value.** By definition of the [frame Gram matrix](../definitions/grh_form_frame_gram.md), for every $`I\times I`$ matrix $`\gamma`$,

```math
Z_T(\gamma)_{bb}=(J\gamma)_{cc}=f_b^*\,J\,(\gamma f_b).
```

Indeed $`\gamma f_b`$ is the $`c`$-th column of $`\gamma`$, so $`J(\gamma f_b)`$ is the $`c`$-th column of $`J\gamma`$; and since the involution fixes $`0`$ and $`1`$, $`f_b^*`$ is the row vector with $`1`$ at $`c`$ and $`0`$ elsewhere, so $`f_b^*w=w_c`$ for every $`w\in A^I`$.

**Step 4: left multiplication.** By Step 3, then Step 1 (rewriting $`f_b=xf_b`$ in the first factor), then Step 2 with $`g=x`$, $`u=f_b`$, $`v=yf_b`$, and Step 3 again,

```math
Z_T(xy)_{bb}=f_b^*J\,x(yf_b)=(xf_b)^*J\,x(yf_b)=f_b^*J(yf_b)=Z_T(y)_{bb}.
```

**Step 5: right multiplication.** By Step 3 and Step 1,

```math
Z_T(yx)_{bb}=f_b^*J\,y(xf_b)=f_b^*J(yf_b)=Z_T(y)_{bb}.
```

Steps 4 and 5 are the two claimed identities, for every $`y\in G`$. $`\blacksquare`$

## Formalization

```lean
lemma frameGram_diag_mul {b : Fin 𝔰.n} (h : x ∈ unitriGroup (b + 1) ⊓ GT b) y :
    T.frameGram (x * y).1.1 b b = T.frameGram y b b ∧ T.frameGram (y * x).1.1 b b =
  T.frameGram y b b :=
```
