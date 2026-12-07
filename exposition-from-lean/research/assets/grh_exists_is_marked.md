---
type: lemma
title: "Existence of a full marking for a served prime below the cutoff"
status: draft
source:
  kind: note
depends_on: [grh_induced_place_mul, grh_induced_place_neg_pow_mul_of_odd, grh_place_of_int_mul_mem_tops_iff, grh_gap_m_dvd_order_of]
uses_definitions: [grh_data_2, grh_data_x1, grh_is_served, grh_is_full_mark, grh_data_e, grh_tops, grh_data_place_of_int, grh_is_small_nonsplit, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_isMarked"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "57-62"
  statement_hash: "472d757697f9"
  proof_hash: "a59744b9823a"
---

## Statement

Let $`P`$ be a parameter object, let $`p\in\mathbb N`$ be prime, fix a ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$, and let $`D`$ be [admissible data](../definitions/grh_data_2.md) over $`P`$. Write $`x_1=\exp(\log x_1)`$ for the [scale](../definitions/grh_data_x1.md) $`x_1`$, let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, and write $`w^*`$ for complex conjugation on the finite places of $`E`$, viewed as nonzero prime ideals of $`\mathcal O_E`$. Let $`\mathrm{Tops}`$ be the finite set of [infinite places whose class modulo](../definitions/grh_tops.md) $`N_0`$ is $`1`$, where $`N_0`$ is the modulus of $`P`$. For $`\tau\in \mathrm{Tops}`$, write $`\mathfrak P_\tau`$ for the prime above $`p`$ induced by $`\iota_p\circ\Phi_\tau`$, where $`\Phi_\tau:E\to\mathbb C`$ is the chosen embedding over $`K=\mathbb Q(\sqrt{-d})`$ and $`d`$ is the prime of $`P`$.

Assume $`p< x_1`$, with $`p`$ viewed as a real number, and suppose $`p`$ [is served](../definitions/grh_is_served.md). Explicitly, $`\chi_K(p)=-1`$, neither $`p-1`$ nor $`p+1`$ is divisible by the number $`m`$ of theta lifts of $`D`$, and $`o_0=o_0(p)`$ is odd and at most the least $`n\in\mathbb N`$ for which $`m\le p^n`$. Here $`o_0`$ is the order of the class modulo $`N_0`$ of the place $`\sigma_{-p}`$, which is the [infinite place named](../definitions/grh_data_place_of_int.md) by $`-p`$ modulo $`N_1=N_1(s)`$, $`s`$ the exponent of $`D`$, when $`p`$ is coprime to $`N_1`$, and the identity place otherwise.

There exists a finite set $`\Lambda`$ of finite places of $`E`$ such that

- For every $`w\in\Lambda`$, one has $`w^*\notin\Lambda`$.
- If $`\Lambda\ne\varnothing`$, then $`p`$ is served.
- For every $`w\in\Lambda`$, there exists $`\tau\in \mathrm{Tops}`$ with $`\mathfrak P_\tau=w`$.
- One has $`p< x_1`$ and $`\chi_K(p)\ne1`$.
- For every $`\tau\in \mathrm{Tops}`$, one has $`\mathfrak P_\tau\in\Lambda`$ or $`\mathfrak P_\tau^*\in\Lambda`$.

## Proof

Put $`g=\sigma_{-p}`$ in the group of infinite places of $`E`$. [Since](grh_gap_m_dvd_order_of.md) $`p`$ is served, $`m\mid\mathrm{ord}(g)`$. The power condition in the definition of admissible data gives $`m=2^{a+1}`$ for some $`a\in\mathbb N`$, so $`\mathrm{ord}(g)`$ is even. If $`p\mid N_1`$, the convention for $`\sigma_\nu`$ gives $`g=1`$, whose order is $`1`$. Thus $`p\nmid N_1`$ and $`g`$ corresponds to the unit class of $`-p`$ modulo $`N_1`$.

Suppose a prime $`w`$ of $`E`$ above $`p`$ satisfies $`w=w^*`$. Complex conjugation then induces an automorphism of the finite residue field $`k_w=\mathcal O_E/w`$ over $`\mathbb F_p`$. Every such automorphism is a power of Frobenius, so it acts by $`z\mapsto z^{p^j}`$ for some $`j\ge0`$. The parameter conditions give $`16\mid N_0`$ and $`N_0\mid 2(d+1)`$, hence $`d\equiv7\pmod 8`$. Since $`2\mid N_1`$ and $`p\nmid N_1`$, the prime $`p`$ is odd. The equality $`\chi_K(p)=(p/d)=-1`$ gives $`p\ne d`$ and, by quadratic reciprocity, $`(-d/p)=-1`$. Consequently the reduction of the algebraic integer $`\sqrt{-d}`$ is a root of the irreducible polynomial $`X^2+d`$ over $`\mathbb F_p`$. Frobenius exchanges its two roots, and complex conjugation also sends this root to its negative. Therefore $`j`$ is odd.

Let $`\zeta`$ be the primitive $`N_1`$-th root of unity defining $`E=K(\zeta)`$. Its reduction at $`w`$ has order $`N_1`$. Indeed, the factorization of $`X^{N_1}-1`$ into the linear factors with roots $`\zeta^a`$ for $`0\le a< N_1`$ reduces to a factorization with distinct roots, since $`p\nmid N_1`$ and the polynomial is separable in characteristic $`p`$. Complex conjugation sends $`\zeta`$ to $`\zeta^{-1}`$, so its action on the residue field gives $`p^j\equiv-1\pmod{N_1}`$. Since $`j`$ is odd, this yields $`(-p)^j\equiv1\pmod{N_1}`$, or $`g^j=1`$. The order of $`g`$ then divides the odd integer $`j`$, contradicting its evenness. Thus every prime above $`p`$ differs from its conjugate.

Set $`S=\{\mathfrak P_\tau:\tau\in \mathrm{Tops}\}`$. To show that $`S`$ is closed under conjugation, take $`e=o_0`$. The served hypothesis makes $`e`$ odd. For each $`\tau\in \mathrm{Tops}`$, put $`\tau'=\sigma_{-(p^e)}\,\tau`$. By the [preservation of top places under odd powers](grh_place_of_int_mul_mem_tops_iff.md), $`\tau'`$ belongs to $`\mathrm{Tops}`$ because $`o_0\mid e`$. By the [conjugation of the induced prime by an odd power of the class of an inert prime's negative](grh_induced_place_neg_pow_mul_of_odd.md), applied with $`\chi_K(p)=-1`$, we have $`\mathfrak P_{\tau'}=\mathfrak P_\tau^*`$. Hence $`w^*\in S`$ for every $`w\in S`$.

Choose a strict total order $`<`$ on the finite set $`S`$ and define

```math
\Lambda=\{w\in S:w< w^*\}.
```

If $`w\in\Lambda`$, then $`w^*\notin\Lambda`$, since involutivity would require $`w^*< w`$ for membership of $`w^*`$ in $`\Lambda`$. Every member of $`\Lambda`$ is induced by a top because $`\Lambda\subseteq S`$. The served condition already holds by hypothesis. By the definition of [small nonsplit](../definitions/grh_is_small_nonsplit.md) numbers, the nonsplit condition is exactly $`p< x_1`$ and $`\chi_K(p)\ne1`$, and the latter inequality follows from $`\chi_K(p)=-1`$. Finally, for each $`\tau\in \mathrm{Tops}`$, the distinct elements $`\mathfrak P_\tau`$ and $`\mathfrak P_\tau^*`$ both lie in $`S`$. If $`\mathfrak P_\tau<\mathfrak P_\tau^*`$, then $`\mathfrak P_\tau\in\Lambda`$. If $`\mathfrak P_\tau^*<\mathfrak P_\tau`$, then $`\mathfrak P_\tau^*\in\Lambda`$ by involutivity. These are the marking and covering conditions in the definition of a [fully marked](../definitions/grh_is_full_mark.md) set.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/JetExponentBound.lean#L57-L62)

```lean
/-- For a served prime p < x₁ there is a marked set Λ (`Data.IsMarked`) such that every top
induces a prime in Λ or the conjugate of one. -/
lemma Data.exists_isMarked (D : Data P) (hp : p < D.x₁) (h : D.IsServed p) : ∃ Λ,
  D.IsFullMark Λ := by
  cases exists_wellFoundedLT (FinPlace D.E)
  use {l ∈ D.tops.image inducedPlace | l < star l}, by grind, fun τ a ↦ by grind [h.m_dvd_orderOf, →
    Even.trans_dvd, D.inducedPlace_mul τ 1, orderOf_dvd_of_pow_eq_one,
    inducedPlace_neg_pow_mul_of_odd, (D.placeOfInt_mul_mem_tops_iff h.2.2.1 τ a).2 dvd_rfl]
```
