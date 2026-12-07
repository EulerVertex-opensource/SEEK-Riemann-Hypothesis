---
type: lemma
title: "A common scalar outside a prime puts the module in the span of fixed vectors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_tame_at_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTameAtLevel.exists_smul_mem_span_fixedPoints"
  module: "Lib.GaloisRep.Hilbert90.TameDescent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Hilbert90/TameDescent.lean"
  lines: "104-112"
  statement_hash: "8d8b5b16322e"
  proof_hash: "3c05d31b4237"
---

## Statement

Let $`R`$ be a commutative ring, let $`V`$ be an $`R`$-module, let $`\sigma\colon R\to R`$ be a ring endomorphism, and let $`p\in\mathbb N`$ and $`m\in R`$. Assume that $`\sigma`$ is [tame](../definitions/grh_is_tame_at_level.md) of order $`p`$ at level $`m`$: $`\sigma(m)=m`$, there is an $`e\in R`$ such that $`m\mid\bigl(\sum_{i=0}^{p-1}\sigma^i(e)-1\bigr)`$, $`\sigma^p=\mathrm{id}_R`$, $`p>0`$, and for every integer index $`i\in\mathbb N`$ with $`0< i< p`$ and every prime ideal $`Q\subseteq R`$, if $`\sigma^i(a)-a\in Q`$ for all $`a\in R`$, then $`m\in Q`$. Here powers of $`\sigma`$ denote composition, with $`\sigma^0=\mathrm{id}_R`$.

Let $`\tau\colon V\to V`$ be a $`\sigma`$-semilinear map and suppose that $`\tau^p(v)=v`$ for every $`v\in V`$, where powers of $`\tau`$ denote iteration. For every prime ideal $`P\subseteq R`$ with $`m\notin P`$, there exists $`r\in R\setminus P`$ such that for every $`v\in V`$,

```math
r v\in\mathrm{span}_R\{w\in V:\tau(w)=w\}.
```

## Proof

Fix a prime ideal $`P`$ with $`m\notin P`$, and put $`I=\{i\in\mathbb N:0< i< p\}`$. For each $`i\in I`$, the prime-ideal clause of tameness gives an element $`u_i\in R`$ with $`\sigma^i(u_i)-u_i\notin P`$. Indeed, if every such difference belonged to $`P`$, that clause would give $`m\in P`$.

For $`0\le j< p`$, set

```math
c_j=\prod_{i\in I}\bigl(\sigma^i(u_i)-\sigma^j(u_i)\bigr),\qquad r=c_0.
```

Every factor of $`r`$ lies outside $`P`$, since $`\sigma^0=\mathrm{id}_R`$. Primality makes $`R\setminus P`$ closed under multiplication, and the properness of $`P`$ gives $`1\notin P`$ for the empty product. Thus $`r\notin P`$. For each $`0< j< p`$, the factor indexed by $`i=j`$ gives $`c_j=0`$.

For each subset $`S\subseteq I`$, define

```math
a_S=(-1)^{|S|}\prod_{i\in I\setminus S}\sigma^i(u_i),\qquad b_S=\prod_{i\in S}u_i.
```

Expanding the product defining $`c_j`$ amounts to choosing the second term in precisely the factors indexed by $`S`$. Since $`\sigma^j`$ preserves multiplication and the unit, this yields

```math
c_j=\sum_{S\subseteq I}a_S\,\sigma^j(b_S).
```

Now fix $`v\in V`$. For each $`S\subseteq I`$, the vector

```math
w_S(v)=\sum_{j=0}^{p-1}\tau^j(b_S v)
```

is fixed by $`\tau`$. Additivity shifts the summation indices from $`0,\ldots,p-1`$ to $`1,\ldots,p`$, and the new last term $`\tau^p(b_S v)`$ equals the original first term $`b_S v`$. Induction using semilinearity gives $`\tau^j(bv)=\sigma^j(b)\tau^j(v)`$ for every $`j\in\mathbb N`$, $`b\in R`$ and $`v\in V`$. Consequently,

```math
\sum_{S\subseteq I}a_S w_S(v)
=\sum_{j=0}^{p-1}\left(\sum_{S\subseteq I}a_S\sigma^j(b_S)\right)\tau^j(v)
=\sum_{j=0}^{p-1}c_j\tau^j(v)
=r v.
```

The final equality uses $`p>0`$, $`\tau^0(v)=v`$, and the vanishing of every $`c_j`$ with $`0< j< p`$. The left-hand side is an $`R`$-linear combination of fixed vectors. The scalar $`r`$ was chosen before $`v`$, so it works for all of $`V`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Hilbert90/TameDescent.lean#L104-L112)

```lean
/-- Galois descent at a prime: if σ is tame at level m and τ is σ-semilinear on V with τ^p = 1,
then for each prime P not containing m some r ∉ P multiplies V into the span of the τ-fixed
vectors. -/
lemma exists_smul_mem_span_fixedPoints (hτ : ∀ v, τ^[p] v = v) P [i : IsPrime P] (hm : m ∉ P) :
    ∃ r ∉ P, ∀ v, r • v ∈ Submodule.span R (fixedPoints τ) := by
  choose! u w using (not_forall.1 <| hm ∘ t.2.2.2.2 · · P)
  refine ⟨_, ?_, fun v ↦ ((∑ z ∈ range p, (LinearMap.proj z).smulRight (τ^[z] v)).map_span_le ..).2
    ?_ ⟨_, (adjoin_eq_span ..).le (prod_mem (by aesop) : ∏ x ∈ Ioo 0 p, ((σ ^ x) (u x) • 1 - (σ ^ ·
    <| u x)) ∈ adjoin R (RingHom.pi (σ ^ ·)).range), (LinearMap.sum_apply ..).trans (sum_eq_single 0
    (by simp_all [prod_eq_zero (i := ·), zero_lt_iff]) ?_)⟩⟩ <;> simp_all [IsTameAtLevel,
    i.prod_mem_iff]
  exact fun _ ↦ Submodule.subset_span (fixed_sum (τ : V →+ V) _ (by aesop))
```
