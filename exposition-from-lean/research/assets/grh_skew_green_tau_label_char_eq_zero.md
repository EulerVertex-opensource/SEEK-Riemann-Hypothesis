---
type: lemma
title: "Vanishing of the Green skew of a label character when the irreducible polynomial does not divide the label"
status: draft
source:
  kind: note
depends_on: [grh_skew_mul, grh_is_cuspidal_green_tau, grh_gap_rank_inner_green_tau]
uses_definitions: [grh_hall_skew, grh_green_tau, grh_label_char, grh_block_average]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "skew_greenTau_labelChar_eq_zero"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "441-443"
  statement_hash: "36c0a3fb5ef9"
  proof_hash: "89040ee0bd71"
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be an algebraically closed field equipped with a $`k`$-algebra structure, and let $`T:K\to\mathbb C`$ be an injective multiplicative character, with $`T(0)=0`$. Fix $`r\in\mathbb N`$ and $`c,P\in k[X]`$. Assume that $`c`$ is a label of degree $`r`$, meaning that it is monic and squarefree, has degree $`r`$, and has nonzero constant term. For $`d,e\in\mathbb N`$, assume that $`P`$ is irreducible, that $`P`$ is a label of degree $`e`$, that $`e=d`$, and that $`P\nmid c`$. Then

```math
\tau_P{}^{\perp}_d\,\Xi_c=0.
```

Here $`\tau_A`$ is [Green’s class function](../definitions/grh_green_tau.md) attached to $`T`$ and $`A`$, and $`\Xi_c`$, the [label character](../definitions/grh_label_char.md) of $`c`$ attached to $`T`$, is the Hall induction product of the $`\tau_Q`$ over the monic irreducible factors $`Q`$ of $`c`$, with the empty product equal to the Hall unit. The equality holds in $`\mathrm{Hall}(k)`$, the space of complex functions on similarity classes of square matrices over $`k`$ of all sizes. For such functions $`F,H`$, the value of the rank-$`d`$ [skew](../definitions/grh_hall_skew.md) $`F^{\perp}_dH`$ at a class $`a`$ is the average over $`g\in\mathrm{GL}_d(k)`$ of $`\overline{F([g])}`$ times the average of $`H`$ over block upper triangular matrices with diagonal blocks representing $`a`$ and $`[g]`$ and with arbitrary upper-right block.

## Proof

Since $`P`$ is a label of degree $`e`$ and $`e=d`$, the polynomial $`P`$ is monic, has nonzero constant term, and has degree $`d`$. Irreducibility gives $`d>0`$. Define $`D(H)=\tau_P{}^{\perp}_dH`$ on $`\mathrm{Hall}(k)`$. By the [cuspidality of Green’s class function](grh_is_cuspidal_green_tau.md), $`\tau_P`$ is cuspidal. Since $`d\ne 0`$, the [Leibniz rule for skewing by a cuspidal function](grh_skew_mul.md) gives, for the Hall product $`*`$,

```math
D(F*H)=D(F)*H+F*D(H).
```

We apply induction on labels by multiplying monic irreducible factors to the predicate $`P\nmid A\Longrightarrow D(\Xi_A)=0`$ on a degree and a polynomial $`A`$. The predicate is independent of the degree. In the degree-zero case $`A=1`$, the monoid homomorphism $`A\mapsto\Xi_A`$ gives $`\Xi_1=1_{\mathrm{Hall}}`$. Applying the product rule to the Hall unit multiplied by itself gives $`D(1_{\mathrm{Hall}})=D(1_{\mathrm{Hall}})+D(1_{\mathrm{Hall}})`$, so cancellation gives $`D(\Xi_1)=0`$.

For the induction step, let $`Q`$ be the monic irreducible factor with nonzero constant term furnished by the induction principle. Assume the predicate for $`A`$ and suppose that $`P\nmid QA`$. If $`P`$ divided either $`Q`$ or $`A`$, it would divide $`QA`$. Thus $`P\nmid Q`$ and $`P\nmid A`$, so $`Q\ne P`$ and the induction hypothesis gives $`D(\Xi_A)=0`$.

By the label character of a monic irreducible polynomial, $`\Xi_Q=\tau_Q`$. The [first part of the orthonormality of Green's class functions](grh_gap_rank_inner_green_tau.md) applies to $`P`$ and $`Q`$ because both are monic irreducibles with nonzero constant term, $`T`$ satisfies the faithful-character hypothesis, and $`d=\deg P`$. It gives $`\langle\tau_P,\tau_Q\rangle_d=0`$ because $`P\ne Q`$, where $`\langle\cdot,\cdot\rangle_d`$ is the rank-$`d`$ pairing. The function $`\tau_Q`$ is cuspidal by [cuspidality of Green’s class function](grh_is_cuspidal_green_tau.md). We evaluate $`D(\Xi_Q)=\tau_P{}^{\perp}_d\,\tau_Q`$ at an arbitrary similarity class $`a`$. By the definition of the rank-$`d`$ [skew](../definitions/grh_hall_skew.md),

```math
(\tau_P{}^{\perp}_d\,\tau_Q)(a)
=\frac{1}{|\mathrm{GL}_d(k)|}\sum_{g\in\mathrm{GL}_d(k)}\overline{\tau_P([g])}\,\mathrm{Av}\tau_Q(a,[g]),
```

where $`\mathrm{Av}\tau_Q(a,[g])`$ is the [block average](../definitions/grh_block_average.md) of $`\tau_Q`$ over $`X\in\mathrm{Hom}_k(k^d,k^{\dim a})`$. If $`\dim a>0`$, then both $`a`$ and $`[g]`$ have nonzero dimension for every $`g\in\mathrm{GL}_d(k)`$ since $`d>0`$, so cuspidality of $`\tau_Q`$ gives $`\mathrm{Av}\tau_Q(a,[g])=0`$ for every $`g\in\mathrm{GL}_d(k)`$, and hence $`(\tau_P{}^{\perp}_d\,\tau_Q)(a)=0`$. If $`\dim a=0`$, then $`k^{\dim a}`$ is the zero vector space, so $`\mathrm{Hom}_k(k^d,k^0)`$ consists solely of the zero map; the projection $`k^d\times k^0\to k^d`$ is a $`k`$-linear isomorphism intertwining the resulting block endomorphism with the chosen representative of $`[g]`$, so the single-term block average satisfies $`\mathrm{Av}\tau_Q(a,[g])=\tau_Q([g])`$. In this case the outer average is

```math
(\tau_P{}^{\perp}_d\,\tau_Q)(a)
=\frac{1}{|\mathrm{GL}_d(k)|}\sum_{g\in\mathrm{GL}_d(k)}\overline{\tau_P([g])}\,\tau_Q([g])
=\langle\tau_P,\tau_Q\rangle_d.
```

Since $`1_{\mathrm{Hall}}(a)`$ equals $`1`$ when $`\dim a=0`$ and $`0`$ when $`\dim a>0`$, these two cases give

```math
D(\Xi_Q)=\tau_P{}^{\perp}_d\,\tau_Q
=\langle\tau_P,\tau_Q\rangle_d\,1_{\mathrm{Hall}}=0.
```

Multiplicativity of $`A\mapsto\Xi_A`$ gives $`\Xi_{QA}=\Xi_Q*\Xi_A`$. The product rule and the two vanishing identities now give $`D(\Xi_{QA})=0`$. This proves the induction step. Applying the resulting predicate to the label $`c`$ and using $`P\nmid c`$ yields the claimed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L441-L443)

```lean
lemma skew_greenTau_labelChar_eq_zero {d e} (i : Irreducible P) : IsLabel e P → e = d → ¬P ∣ c →
    skew d (greenTau T P) (labelChar T c) = 0 := hc.induction_irreducible_mul K (by grind [skew_mul
  (F := 1), isCuspidal_greenTau, i.natDegree_pos, IsLabel]) (by aesop (add simp i.prime.dvd_mul))
```
