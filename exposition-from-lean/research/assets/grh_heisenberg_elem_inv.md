---
type: lemma
title: "Inverse of a Heisenberg element"
status: draft
source:
  kind: note
depends_on: [grh_heisenberg_elem_mul_vec]
uses_definitions: [grh_heisenberg_elem, grh_split_gram, grh_floor_of, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heisenbergElem_inv"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "211-213"
  statement_hash: "a63a08cfb354"
  proof_hash: "220f46bf24e5"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix $`\tau\in A`$ with $`\tau+\bar\tau=1`$. Let $`T`$ be an $`A`$-matrix indexed by $`\kappa\sqcup\{z\}`$ and let $`a\in\{0,\ldots,\varrho-1\}`$. Write $`I`$ for the full basis index set, consisting of the middle indices $`\kappa\sqcup\{z\}`$ and the two hyperbolic blocks indexed by $`e_{j+1}`$ and $`e^*_{j+1}`$ for $`0\le j<\varrho`$. Assume the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Its middle block is $`T`$, and the two hyperbolic blocks pair by identity matrices. Write $`h(v,w)=\bar v^{\mathsf T}J_Tw`$.

The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ takes value $`j`$ on both $`e_{j+1}`$ and $`e^*_{j+1}`$, value $`\varrho`$ on $`z`$, and value $`\varrho+1`$ on $`\kappa`$. Put $`I_a=\{i\in I:a+1\le\mathrm{fl}(i)\}`$ and write $`\iota_a:A^{I_a}\to A^I`$ for extension by zero. For $`t\in A`$, its skew part is $`t-\bar t`$. Let $`\nu_a(f,\beta)`$ denote the [Heisenberg element](../definitions/grh_heisenberg_elem.md) for $`f\in A^{I_a}`$ and $`\beta\in A`$ with $`\bar\beta=-\beta`$. With $`v=\iota_a f`$ and $`x=e_{a+1}`$, this is the element of $`U(J_T)=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$ given by the Eichler map $`w\mapsto w+h(-v,w)x-h(x,w)(-v+(\tau h(v,v)-\beta)x)`$, where $`g^*`$ is the conjugate transpose. Then for every such pair $`(f,\beta)`$, the following equality holds in $`U(J_T)`$.

```math
\nu_a(f,\beta)^{-1}=\nu_a\bigl(-f,\tau h(v,v)-\overline{\tau h(v,v)}-\beta\bigr).
```

## Proof

With $`S=\tau h(v,v)-\overline{\tau h(v,v)}`$, the parameter $`\gamma=S-\beta`$ satisfies $`\bar\gamma=-\gamma`$, so $`\nu_a(-f,\gamma)`$ is defined. To compute the product, take a second pair $`(g,\delta)`$ on the same floor, with $`u=\iota_a g`$ and $`\bar\delta=-\delta`$. Write $`c(v,\beta)=\beta-\tau h(v,v)`$ and let $`t`$ be the $`e^*_{a+1}`$-coordinate of $`w`$. Since $`J_T`$ is Hermitian and invertible and both central parameters are skew, the [vector action formula](grh_heisenberg_elem_mul_vec.md) applies to both factors. The second factor sends $`w`$ to $`w+tu+(c(u,\delta)t-h(u,w))x`$. This preserves $`t`$ because $`u`$ and $`x`$ have zero $`e^*_{a+1}`$-coordinate. Also $`h(v,x)=0`$ by the split Gram matrix and the support of $`v`$. Applying the first factor therefore gives
```math
w+t(v+u)+\bigl((c(v,\beta)+c(u,\delta)-h(v,u))t-h(v+u,w)\bigr)x.
```
To express this as a Heisenberg element with vector $`v+u`$, add $`\tau h(v+u,v+u)`$ to the coefficient of $`t`$ inside the parentheses. Using $`\tau+\bar\tau=1`$ and $`h(v,u)=\overline{h(u,v)}`$, the resulting central parameter is
```math
\beta+\delta+\tau h(u,v)-\overline{\tau h(u,v)}.
```
For $`(g,\delta)=(-f,\gamma)`$ the vector sum is zero and the skew part of $`\tau h(-v,v)`$ is $`-S`$. Thus the product is $`\nu_a(0,\beta+\gamma-S)=\nu_a(0,0)`$, which fixes every vector. This proves that $`\nu_a(-f,\gamma)`$ is the inverse.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L211-L213)

```lean
lemma heisenbergElem_inv : (heisenbergElem (T := T) a p)⁻¹ = heisenbergElem a (-p.1,
  skewPart (τ * star (inclMatrix A (↑) *ᵥ p.1) ⬝ᵥ T.splitGram *ᵥ inclMatrix A (↑) *ᵥ p.1) - p.2) :=
  inv_eq_of_mul_eq_one_right (by ext; simp [↓heisenbergElem_mul, heisenbergElem])
```
