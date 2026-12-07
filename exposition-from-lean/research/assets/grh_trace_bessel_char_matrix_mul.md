---
type: lemma
title: "Trace of the chain matrix against an isometry"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_shape_2, grh_shape_form, grh_bessel_index, grh_split_gram, grh_bessel_frame, grh_e_star, grh_simple_root_sum]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.trace_besselCharMatrix_mul"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "93-97"
---

## Statement

Let $`A`$ be a commutative ring with involution $`r\mapsto\overline r`$, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), and let $`T`$ be a [square matrix](../definitions/grh_shape_form.md) over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. With $`[\varrho]=\{a\in\mathbb N:a<\varrho\}`$, write $`I_{\mathrm{Bessel}}=[\varrho]\sqcup(\kappa\sqcup\{z\})\sqcup[\varrho]`$ for the [Bessel index set](../definitions/grh_bessel_index.md), with $`e_a`$ the index $`a`$ of the first block and $`e^*_a`$ the [index](../definitions/grh_e_star.md) $`a`$ of the last block, let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$, and let $`G=U(J_T)=\{g\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(A):g^{\mathrm H}J_Tg=J_T\}`$. Let $`f\colon\{0,\dots,\varrho\}\to I_{\mathrm{Bessel}}`$ be the [Bessel frame](../definitions/grh_bessel_frame.md), $`f(a)=e_a`$ for $`a<\varrho`$ and $`f(\varrho)=z`$, and let $`\sigma_T`$ be the [simple-root sum](../definitions/grh_simple_root_sum.md).

Define the chain matrix $`C_T\in\mathrm{Mat}_{I_{\mathrm{Bessel}}}(A)`$ by

```math
(C_T)_{y,x}=\sum_{a=0}^{\varrho-1}\Bigl([x=e_a]\,[y=f(a+1)]+[y=e^*_a]\,(J_T)_{f(a+1),x}\Bigr)\qquad(x,y\in I_{\mathrm{Bessel}}),
```

where $`[\,\cdot\,]`$ is $`1`$ if the condition holds and $`0`$ otherwise, $`y`$ is the row index and $`x`$ the column index. Then for every $`u\in G`$,

```math
\mathrm{tr}(C_T\,u)=\sigma_T(u)+\overline{\sigma_T(u^{-1})}.
```

## Proof

Throughout, $`u`$ also denotes the underlying matrix of $`u\in G`$, and $`u^{-1}`$ its inverse in $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(A)`$, which is the two-sided inverse matrix. For a square matrix $`M`$ over $`A`$, $`M^{\mathrm H}`$ is the conjugate transpose, $`(M^{\mathrm H})_{i,j}=\overline{M_{j,i}}`$. Since $`A`$ is commutative and the involution is additive and multiplicative, $`(MN)^{\mathrm H}=N^{\mathrm H}M^{\mathrm H}`$ and $`1^{\mathrm H}=1`$. All sums below are finite, so they may be reordered freely. By the definition of the [Bessel frame](../definitions/grh_bessel_frame.md), $`f(a)=e_a`$ for every $`a\in\{0,\dots,\varrho-1\}`$, so the [simple-root sum](../definitions/grh_simple_root_sum.md) is

```math
\sigma_T(s)=\sum_{a=0}^{\varrho-1}s_{e_a,f(a+1)}\qquad(s\in G).
```

**Claim 1 (expansion of the trace).**

```math
\mathrm{tr}(C_Tu)=\sigma_T(u)+\sum_{a=0}^{\varrho-1}(J_Tu)_{f(a+1),e^*_a}.
```

*Proof.* By definition of the trace and of the matrix product,

```math
\mathrm{tr}(C_Tu)=\sum_{y}(C_Tu)_{y,y}=\sum_{y}\sum_{x}(C_T)_{y,x}\,u_{x,y},
```

with $`x,y`$ ranging over $`I_{\mathrm{Bessel}}`$. Inserting the definition of $`C_T`$ and moving the sum over $`a`$ outside gives $`\mathrm{tr}(C_Tu)=\sum_{a=0}^{\varrho-1}(P_a+Q_a)`$ with

```math
P_a=\sum_{y}\sum_{x}[x=e_a]\,[y=f(a+1)]\,u_{x,y},\qquad Q_a=\sum_{y}\sum_{x}[y=e^*_a]\,(J_T)_{f(a+1),x}\,u_{x,y}.
```

In $`P_a`$ only the term $`x=e_a`$, $`y=f(a+1)`$ survives, so $`P_a=u_{e_a,f(a+1)}`$, and $`\sum_aP_a=\sigma_T(u)`$ by the formula above. In $`Q_a`$ only $`y=e^*_a`$ survives, so $`Q_a=\sum_x(J_T)_{f(a+1),x}u_{x,e^*_a}=(J_Tu)_{f(a+1),e^*_a}`$. $`\square`$

**Claim 2.** $`u^{-1}\in G`$, and $`J_Tu=(u^{-1})^{\mathrm H}J_T`$.

*Proof.* Since $`u\in G`$, $`u^{\mathrm H}J_Tu=J_T`$. Also $`(u^{-1})^{\mathrm H}u^{\mathrm H}=(uu^{-1})^{\mathrm H}=1^{\mathrm H}=1`$. Hence

```math
(u^{-1})^{\mathrm H}J_T=(u^{-1})^{\mathrm H}\,u^{\mathrm H}J_Tu=J_Tu.
```

Multiplying this identity on the right by $`u^{-1}`$ gives $`(u^{-1})^{\mathrm H}J_Tu^{-1}=J_T`$, so $`u^{-1}\in G`$; in particular $`\sigma_T(u^{-1})`$ is defined. $`\square`$

**Claim 3 (the column $`e^*_a`$ of $`J_T`$).** For $`a\in\{0,\dots,\varrho-1\}`$ and $`k\in I_{\mathrm{Bessel}}`$, $`(J_T)_{k,e^*_a}=[k=e_a]`$.

*Proof.* The column index $`e^*_a`$ lies in the last block. By the block formula of the [split Gram matrix](../definitions/grh_split_gram.md), in the last block column the rows of the first block carry the identity block $`I_\varrho`$, and the rows of the middle and last blocks carry zero blocks. So $`(J_T)_{e_j,e^*_a}=[j=a]`$ for $`j\in\{0,\dots,\varrho-1\}`$, and $`(J_T)_{k,e^*_a}=0`$ for $`k`$ in the middle or last block. This is $`[k=e_a]`$. $`\square`$

**Claim 4.** For $`a\in\{0,\dots,\varrho-1\}`$, $`(J_Tu)_{f(a+1),e^*_a}=\overline{(u^{-1})_{e_a,f(a+1)}}`$.

*Proof.* By Claim 2 and Claim 3,

```math
(J_Tu)_{f(a+1),e^*_a}=\bigl((u^{-1})^{\mathrm H}J_T\bigr)_{f(a+1),e^*_a}=\sum_k\overline{(u^{-1})_{k,f(a+1)}}\,(J_T)_{k,e^*_a}=\sum_k\overline{(u^{-1})_{k,f(a+1)}}\,[k=e_a]=\overline{(u^{-1})_{e_a,f(a+1)}}.
```

$`\square`$

**Conclusion.** By Claims 1 and 4, and additivity of the involution,

```math
\mathrm{tr}(C_Tu)=\sigma_T(u)+\sum_{a=0}^{\varrho-1}\overline{(u^{-1})_{e_a,f(a+1)}}=\sigma_T(u)+\overline{\sum_{a=0}^{\varrho-1}(u^{-1})_{e_a,f(a+1)}}=\sigma_T(u)+\overline{\sigma_T(u^{-1})},
```

where the last step is the formula for $`\sigma_T`$ applied to $`s=u^{-1}\in G`$ (Claim 2). When $`\varrho=0`$ every sum over $`a`$ is empty and both sides are $`0`$, consistent with the computation. $`\blacksquare`$

## Formalization

```lean
def besselCharMatrix := of fun y x ↦ ∑ a, (ite (.inl a = x) (ite (𝔰.besselFrame a.succ = y) 1 0) 0 +
  ite (eStar a = y) (T.splitGram (𝔰.besselFrame a.succ) x) 0)

lemma trace_besselCharMatrix_mul : (besselCharMatrix T * u.1.1).trace =
  simpleRootSum u + star (simpleRootSum u⁻¹) :=
```
