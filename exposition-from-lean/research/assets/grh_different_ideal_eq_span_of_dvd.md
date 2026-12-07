---
type: lemma
title: "A divisibility criterion for the different and integral power generation"
status: draft
source:
  kind: note
depends_on: [lib_different_conductor_formula]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "differentIdeal_eq_span_of_dvd"
  module: "Lib.General.Analysis.ZpowSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/ZpowSum.lean"
  lines: "15-25"
  statement_hash: "2e8e76d63bd1"
  proof_hash: "f31f517b7a5b"
---

## Statement

Let $`L`$ and $`K`$ be number fields with a specified $`K`$-algebra structure on $`L`$, and put $`B=\mathcal O_L`$. Let $`A`$ be a commutative Dedekind domain of characteristic zero with a specified $`A`$-algebra structure on $`K`$ that makes $`K`$ a fraction field of $`A`$. Suppose $`B`$ and $`L`$ have specified $`A`$-algebra structures, $`B`$ is finite and torsion-free as an $`A`$-module, and the algebra maps in $`A\to K\to L`$ and $`A\to B\to L`$ are compatible with the given $`A`$-algebra structure on $`L`$.

Fix $`x,y\in B`$ and assume $`K[\bar x]=L`$, where $`\bar x`$ is the image of $`x`$ in $`L`$. For every $`f\in A[X]`$, if $`f(x)=0`$, $`f'(x)=y`$, and the principal ideal $`(y)`$ divides the different ideal $`\mathfrak D_{B/A}`$ in the multiplicative monoid of ideals of $`B`$, then $`\mathfrak D_{B/A}=(y)`$ and $`A[x]=B`$.

## Proof

We first place the data in the setting of the [conductor formula for the different](../library/serre_local_fields/assets/lib_different_conductor_formula.md). The extension $`L/K`$ is finite and separable, since the characteristic is zero. The ring $`B=\mathcal O_L`$ is the integral closure of $`A`$ in $`L`$: it is finite, hence integral, over $`A`$; and conversely an element of $`L`$ integral over $`A`$ is integral over $`\mathbb Z`$, because the image of $`A`$ in $`L`$ lies in $`\mathcal O_L`$. Since $`K[\bar x]=L`$, the minimal polynomial $`g`$ of $`x`$ over $`K`$ has degree $`[L:K]`$. Because $`A`$ is integrally closed and $`x`$ is integral over $`A`$, $`g`$ lies in $`A[X]`$; being monic, it divides in $`A[X]`$ every $`f\in A[X]`$ with $`f(x)=0`$. The cited formula reads

```math
g'(x)B=\mathfrak f\cdot\mathfrak D_{B/A},
```

where $`\mathfrak f`$ is the conductor of $`A[x]`$ in $`B`$. In particular $`\mathfrak D_{B/A}`$ divides $`(g'(x))`$.

Now write $`f=gh`$ with $`h\in A[X]`$. Differentiating and using $`g(x)=0`$ gives $`y=f'(x)=g'(x)h(x)`$, so $`(g'(x))`$ divides $`(y)`$. Together with the hypothesis $`(y)\mid\mathfrak D_{B/A}`$ we get the chain of divisibilities

```math
(g'(x))\mid(y)\mid\mathfrak D_{B/A}\mid(g'(x)).
```

All these ideals are nonzero: $`g'(x)\ne0`$ because $`g`$ is separable. In the Dedekind domain $`B`$, ideals that divide each other are equal, so $`\mathfrak D_{B/A}=(y)=(g'(x))`$. Then $`\mathfrak f\,\mathfrak D_{B/A}=\mathfrak D_{B/A}`$, and cancelling the invertible ideal $`\mathfrak D_{B/A}`$ gives $`\mathfrak f=B`$. So $`1\in\mathfrak f`$, that is, $`B\subseteq A[x]`$, and $`A[x]=B`$. Compared with the cited result, $`f`$ is an arbitrary polynomial killing $`x`$ rather than the minimal polynomial; the factorization $`f=gh`$ shows that its derivative at $`x`$ is a multiple of $`g'(x)`$, which is all the argument uses.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/ZpowSum.lean#L15-L25)

```lean
lemma differentIdeal_eq_span_of_dvd K {A} [Field K] [NumberField K] [Algebra K L] [CommRing A]
  [IsDedekindDomain A]
  [Algebra A K] [IsFractionRing A K] [Algebra A (𝓞 L)] [IsTorsionFree A (𝓞 L)] [Module.Finite A (𝓞
  L)] [CharZero A] [Algebra A L] [IsScalarTower A K L] [IsScalarTower A (𝓞 L) L] {x y : 𝓞 L} (hx :
  K[x.val] = ⊤) (f : A[X]) (hf : Polynomial.aeval x f = 0) (e : Polynomial.aeval x f.derivative =
  y) (h : span {y} ∣ differentIdeal A _) : differentIdeal A _ = span {y} ∧ A[x] = ⊤ := by
  obtain ⟨⟨⟩, C⟩ := minpoly.isIntegrallyClosed_dvd (.of_finite ..) hf,
    (conductor_mul_differentIdeal A K L x hx).dvd
  have t H := ((C.trans H).trans h).antisymm
  rw [h.antisymm] <;>
    simp_all [← conductor_eq_top_iff_adjoin_eq_top, differentIdeal_ne_bot, ← e, mul_mem_right]
```
