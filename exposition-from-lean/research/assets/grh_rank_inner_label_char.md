---
type: lemma
title: "Orthonormality of Green’s label characters"
status: draft
source:
  kind: note
depends_on: [grh_rank_inner_mul_eq_rank_inner_skew, grh_skew_green_tau_label_char_eq_zero, grh_is_cuspidal_green_tau, grh_skew_mul, grh_gap_rank_inner_green_tau]
uses_definitions: [grh_label_char, grh_green_tau, grh_hall_skew]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "rankInner_labelChar"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "453-459"
  statement_hash: "da2f1bcb81ec"
  proof_hash: "e2f4b2925d4c"
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be a field equipped with a $`k`$-algebra structure, and let $`r\in\mathbb N`$. Let $`T:K\to\mathbb C`$ be a multiplicative character, with $`T(0)=0`$. Assume that $`K`$ is algebraically closed and that $`T`$ is injective. Let $`c\in k[X]`$ be monic and squarefree of degree $`r`$, with $`c(0)\ne 0`$. Then for every $`c'\in k[X]`$ that is monic and squarefree of degree $`r`$ with $`c'(0)\ne 0`$,

```math
\frac{1}{|\mathrm{GL}_r(k)|}\sum_{g\in\mathrm{GL}_r(k)}\overline{\Xi_{c}(g)}\,\Xi_{c'}(g)
=\begin{cases}1&\text{if }c=c',\\0&\text{if }c\ne c'.\end{cases}
```

Here $`\Xi_{f}`$ is the [label character](../definitions/grh_label_char.md) of $`f`$ attached to $`T`$, the Hall product of [Green’s functions](../definitions/grh_green_tau.md) $`\tau_P`$ (attached to $`T`$) over the monic irreducible factors $`P`$ of a nonzero $`f`$, counted with multiplicity. Its value at $`g`$ is its value on the similarity class of $`g`$. At $`r=0`$, the empty Hall product is the Hall unit and $`\mathrm{GL}_0(k)`$ consists of the unique automorphism of the zero vector space.

## Proof

Write $`\langle F,H\rangle_m`$ for the rank-$`m`$ Hermitian pairing, the average of $`\overline{F(g)}H(g)`$ over $`g\in\mathrm{GL}_m(k)`$. Hall multiplication is parabolic induction, given on the class of an endomorphism $`g`$ of $`V`$ by summing $`F(g|_W)H(g|_{V/W})`$ over the $`g`$-stable subspaces $`W\subseteq V`$. Its unit $`1_{\mathrm{Hall}}`$ takes value $`1`$ on the zero-dimensional class and vanishes in positive dimensions. The map $`f\mapsto\Xi_f`$ is multiplicative and sends $`1`$ to $`1_{\mathrm{Hall}}`$ and $`0`$ to $`0`$.

Induct on the number of distinct monic irreducible factors in $`k[X]`$ of the first label $`a`$. The induction assertion is that $`\langle\Xi_{a},\Xi_{b}\rangle_n=\mathbf 1_{\{a=b\}}`$ for every degree-$`n`$ label $`b`$, where a label is a monic squarefree polynomial with nonzero constant term. The base pair is $`(n,a)=(0,1)`$. A monic polynomial of degree zero is $`1`$, so $`b=1`$. Both Hall functions take value $`1`$ on the sole element of $`\mathrm{GL}_0(k)`$, and their inner product is $`1`$.

For the induction step, write the nonunit label as $`Pa`$, where $`P\in k[X]`$ is a monic irreducible factor. Since $`Pa`$ is monic and squarefree, $`a`$ is monic and squarefree and $`P\nmid a`$. Since $`(Pa)(0)\ne0`$, both $`P(0)`$ and $`a(0)`$ are nonzero. Thus $`a`$ is a label with one fewer irreducible factor, so the induction hypothesis applies to $`(n,a)`$ with $`n=\deg a`$. Since $`d=\deg P>0`$ and $`K`$ is algebraically closed, choose a root of $`P`$ in $`K`$. Let $`b'`$ be any label of degree $`d+n`$. By the label character of a monic irreducible polynomial and multiplicativity, $`\Xi_{Pa}=\tau_P\Xi_{a}`$. Define $`D_P(F)=\tau_P{}^{\perp}_dF`$, the rank-$`d`$ [skew](../definitions/grh_hall_skew.md) of $`F`$ by $`\tau_P`$. Since $`\tau_P`$ vanishes on similarity classes of dimension different from $`d`$, the [rank pairing for Hall multiplication by a function supported in one dimension](grh_rank_inner_mul_eq_rank_inner_skew.md) gives

```math
\langle\Xi_{Pa},\Xi_{b'}\rangle_{d+n}=\langle\Xi_{a},D_P(\Xi_{b'})\rangle_n.
```

The polynomial $`P`$ is itself a degree-$`d`$ label, since an irreducible polynomial over a field is squarefree. If $`P\nmid b'`$, the [vanishing of the Green skew of a label character](grh_skew_green_tau_label_char_eq_zero.md) therefore gives $`D_P(\Xi_{b'})=0`$. The inner product is zero, and $`Pa\ne b'`$ since $`P\mid Pa`$.

If $`P\mid b'`$, write $`b'=Pb`$. The polynomial $`b`$ is nonzero because $`b'`$ is monic. The leading coefficient identity and monicity of $`P`$ and $`b'`$ give that $`b`$ is monic. The identity $`b'(0)=P(0)b(0)\ne0`$ gives $`b(0)\ne0`$, and degree additivity gives $`\deg b=n`$. Every irreducible factor of $`b`$ occurs with multiplicity at most one because $`b'`$ is squarefree. Moreover, $`P\nmid b`$, since otherwise $`P^2\mid b'`$. Thus $`b`$ is a degree-$`n`$ label, and the [vanishing of the Green skew of a label character](grh_skew_green_tau_label_char_eq_zero.md) gives $`D_P(\Xi_{b})=0`$.

By the [cuspidality of Green’s class function](grh_is_cuspidal_green_tau.md), $`\tau_P`$ is cuspidal. Since $`d>0`$, the skew of a cuspidal function by itself gives $`D_P(\tau_P)=\langle\tau_P,\tau_P\rangle_d\,1_{\mathrm{Hall}}`$. The [first part of the orthonormality of Green's class functions](grh_gap_rank_inner_green_tau.md), applied with $`S=P`$, gives $`\langle\tau_P,\tau_P\rangle_d=1`$, using the monicity, irreducibility and nonzero constant term of $`P`$ and the hypothesis on $`T`$. Hence the [Leibniz rule for skewing by a cuspidal function](grh_skew_mul.md) yields

```math
\begin{aligned}
D_P(\Xi_{b'})
&=D_P(\tau_P\Xi_{b})\\
&=D_P(\tau_P)\Xi_{b}+\tau_P D_P(\Xi_{b})\\
&=\Xi_{b}.
\end{aligned}
```

The inner product is now $`\langle\Xi_{a},\Xi_{b}\rangle_n=\mathbf 1_{\{a=b\}}`$ by the induction hypothesis. Since $`P\ne0`$ and $`k[X]`$ is an integral domain, $`a=b`$ is equivalent to $`Pa=Pb=b'`$. This proves the induction step in both cases and gives the claimed identity for $`c`$ and every degree-$`r`$ label $`c'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L453-L459)

```lean
/-- Orthonormality: for T injective and labels c, c' of degree r, the inner product in dimension
r of Ξ_c and Ξ_{c'} is 1 if c = c' and 0 otherwise.

Known result: Green's characters of GL_n(F_q) and the parabolic-induction ring. -/
lemma rankInner_labelChar : ∀ c', IsLabel r c' → rankInner r (labelChar T c) (labelChar T c') =
  ite (c = c') 1 0 := hc.induction_irreducible_mul K
  (by simp_all [rankInner]) fun P _ _ _ _ i _ _ _ c' ↦ by
  obtain _ | ⟨_, rfl⟩ := em' (P ∣ c') <;> simp_all [rankInner_mul_eq_rankInner_skew
    greenTau_eq_zero_of_dim_ne, skew_greenTau_labelChar_eq_zero, squarefree_mul_iff,
    i.ne_zero, i.isRelPrime_iff_not_dvd, natDegree_mul']
  simp [rankInner]; tauto
```
