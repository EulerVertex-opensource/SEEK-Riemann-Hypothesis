---
type: definition
title: "Having a product label at a split finite place"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_char_name, grh_has_label_2, grh_label_char, grh_green_tau, grh_hall_green_cuspidal]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasProductLabel"
  module: "Lib.GaloisRep.LocalGlobal.ParahoricTypeLabel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/ParahoricTypeLabel.lean"
  lines: "24-26"
  statement_hash: "5f67009ef4d6"
  proof_hash: "e6613831adde"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite index set, and $`M`$ an arbitrary set. Let $`w`$ be a finite place of $`E`$, write $`E_w`$ for its completion and $`\mathcal O_w`$ for the ring of integers of $`E_w`$, and let $`k_w`$ be its residue field. Let $`K`$ be a field with a specified $`k_w`$-algebra structure. Write $`G_f(E,n)`$ for the [group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of invertible $`n\times n`$ matrices over the finite adeles of $`E`$ satisfying $`g^\dagger g=1`$, where $`\dagger`$ is conjugate transpose for the CM involution.

Take $`s\in\mathbb N`$, a function $`f:G_f(E,n)\times M\to\mathbb C`$, and assume $`\bar w\ne w`$, where $`\bar w`$ is the conjugate place. Let $`T:K\to\mathbb C`$ be a multiplicative character, and assume that $`T`$ is a faithful multiplicative character of the algebraically closed field $`K`$: $`K`$ is algebraically closed and $`T`$ is injective. Take $`d\in\mathbb N`$, $`c\in k_w[X]`$, a family $`(\chi_l)_{l\in I_s}`$ of complex-valued multiplicative characters of $`k_w`$, and a family $`(t_l)_{l\in I_s}`$ of natural numbers, where $`I_s=\{0,\ldots,s-1\}`$. Multiplicative characters of fields here are characters on the unit groups extended by zero at zero.

For a character $`\chi`$ of $`k_w`$, let $`x_\chi=\mathrm{name}_T(\chi)\in k_w^\times`$ be its [name](grh_char_name.md). This is the inverse of the isomorphism that sends $`a\in k_w^\times`$ to the restriction to $`k_w`$ of $`\theta_{T,|k_w|,a}`$, using the image of $`a`$ in $`K`$. In the instances used here, $`\theta_{T,Q,x}=T^e`$ for the chosen natural number $`e`$ satisfying $`T(x)=\exp(2\pi i/(Q-1))^e`$, with the power taken in the group of multiplicative characters.

Use the Hall algebra of complex-valued functions on similarity classes of endomorphisms of finite-dimensional $`k_w`$-vector spaces, including dimension zero. For such functions $`A`$ and $`B`$, their product is given by

```math
(A*B)([u])=\sum_{\substack{W\le V\\u(W)\subseteq W}} A([u|_W])\,B([\bar u_{V/W}]),\qquad u\in\mathrm{End}_{k_w}(V),
```

where $`\bar u_{V/W}`$ is the induced endomorphism of $`V/W`$. Let $`D_{\chi,t}`$ be the Hall function that has value $`(\chi\circ\det)(u)=\chi(\det u)`$, the determinant character, in dimension $`t`$ and value zero in every other dimension. Here $`\det u=(-1)^{\dim V}\mathrm{charpoly}(u)(0)`$. For the monic polynomial $`c`$ with nonzero constant term in the conditions below, the [label character](grh_label_char.md) $`\Xi_c`$ is the Hall product of the [Green class functions](grh_green_tau.md) $`\tau_P`$ over its monic irreducible factors $`P`$, counted with multiplicity. For each such $`P`$ of degree $`r`$, $`\tau_P`$ is $`(-1)^r`$ times the rank-$`r`$ part of the [Green cuspidal class function](grh_hall_green_cuspidal.md) $`C_\eta`$ for $`\eta=\theta_{T,|k_w|^r,x}`$, where $`x`$ is a chosen root of $`P`$ in $`K`$. The rank-$`r`$ part keeps the values in dimension $`r`$ and is zero in all other dimensions. The general convention for the label character is $`\Xi_0=0`$. An empty Hall product is the function with value $`1`$ in dimension zero and value $`0`$ elsewhere.

We say that $`f`$ has a product label $`(c,\chi,t)`$ at $`w`$ exactly when all four conditions below hold.

1. The polynomial $`c`$ is monic and squarefree, has degree $`d`$, and satisfies $`c(0)\ne 0`$.
2. The polynomial $`c\prod_{l\in I_s}(X-x_{\chi_l})`$ is separable over $`k_w`$, with each $`x_{\chi_l}`$ viewed as an element of $`k_w`$ in its linear factor.
3. The ranks satisfy $`d+\sum_{l\in I_s}t_l=|n|`$.
4. The function $`f`$ [has the following label](grh_has_label_2.md) at $`w`$. Form the Hall product and evaluate it on the similarity class of each $`g\in\mathrm{GL}_n(k_w)`$ to get

   $`\displaystyle \Xi(g)=\left(\Xi_c * \mathop{\prod}_{l\in I_s}^{*}D_{\chi_l,t_l}\right)([g]).`$

   Let $`\mathrm{red}_w:\mathrm{GL}_n(\mathcal O_w)\to\mathrm{GL}_n(k_w)`$ be the reduction homomorphism and let $`\iota_w:\mathrm{GL}_n(E_w)\to G_f(E,n)`$ be the homomorphism at the split place $`w`$, defined since $`\bar w\ne w`$. Its component at $`w`$ is the input matrix and its components away from $`w,\bar w`$ are the identity. For $`h\in G_f(E,n)`$ write $`(R(h)f)(a,m)=f(ah,m)`$. Then $`R(\iota_w(b))f=f`$ for every $`b\in\mathrm{GL}_n(\mathcal O_w)`$ with $`\mathrm{red}_w(b)=1`$, and, for the lifts $`\widetilde g`$ chosen by the right inverse of the surjective map $`\mathrm{red}_w`$, one has

   $`\displaystyle \sum_{g\in\mathrm{GL}_n(k_w)}\overline{\Xi(g)}\,R(\iota_w(\widetilde g))f\ne 0`$

   as a function on $`G_f(E,n)\times M`$.

The index set $`I_s`$ may be empty. In that case its rank sum is zero and its polynomial product is $`1`$. The parameters $`d`$ and $`t_l`$ may also be zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/ParahoricTypeLabel.lean#L24-L26)

```lean
/-- c is monic squarefree of degree d, c(0) ≠ 0, c∏(X − x_{χ_l}) is separable, d + Σt_l = n, and
f has label Ξ_c * ∏(χ_l∘det on GL_{t_l}) at w. -/
def HasProductLabel (f : Gf E n → M → ℂ) hw T [IsFaithfulMulChar K T] d (c : (ResField w)[X])
  (χ : _ → _) (t : Fin s → ℕ) := IsLabel d c ∧ Separable (c * ∏ l, (X - C (charName T (χ l)).1)) ∧
  d + ∑ l, t l = card n ∧ HasLabel f hw (labelChar T c * ∏ l, (detChar (χ l)).rankPart (t l)).evalGL
```
