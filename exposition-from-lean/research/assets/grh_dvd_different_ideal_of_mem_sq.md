---
type: lemma
title: "An ideal whose square contains a rational prime divides the different"
status: draft
source:
  kind: note
depends_on: [lib_dedekind_different_theorem]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "dvd_differentIdeal_of_mem_sq"
  module: "Lib.General.Analysis.ZpowSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/ZpowSum.lean"
  lines: "47-49"
  statement_hash: "fcc85996c1c4"
  proof_hash: "51e0a6364cea"
---

## Statement

Let $`L`$ be a number field, let $`P`$ be an ideal of its ring of integers $`\mathcal O_L`$, and let $`p\in\mathbb N`$ be prime. If the image of $`p`$ in $`\mathcal O_L`$ belongs to $`P^2`$, then $`P`$ divides the different ideal $`\mathfrak D_{\mathcal O_L/\mathbb Z}`$. That is, there is an ideal $`J`$ of $`\mathcal O_L`$ with $`\mathfrak D_{\mathcal O_L/\mathbb Z}=PJ`$.

## Proof

We use [Dedekind's theorem on the different](../library/neukirch_algebraic_number_theory/assets/lib_dedekind_different_theorem.md) for $`L/\mathbb Q`$: for every nonzero prime $`\mathfrak P`$ of $`\mathcal O_L`$ with ramification index $`e_{\mathfrak P}`$ over $`\mathbb Q`$, the power $`\mathfrak P^{e_{\mathfrak P}-1}`$ divides $`\mathfrak D_{\mathcal O_L/\mathbb Z}`$. The cited result is about a prime ideal; here $`P`$ is an arbitrary ideal, and we compare valuations prime by prime.

The image of $`p`$ in $`\mathcal O_L`$ is nonzero, so $`P\ne0`$. Let $`\mathfrak P`$ be a prime with $`a=\mathrm{ord}_{\mathfrak P}(P)\ge1`$. Since $`p\in P^2\subseteq\mathfrak P`$, the prime $`\mathfrak P`$ lies over $`p`$, and $`P^2\supseteq p\mathcal O_L`$ gives $`2a\le\mathrm{ord}_{\mathfrak P}(p)=e_{\mathfrak P}`$. As $`a\ge1`$, this forces $`e_{\mathfrak P}\ge2`$ and $`a\le e_{\mathfrak P}/2\le e_{\mathfrak P}-1\le\mathrm{ord}_{\mathfrak P}(\mathfrak D_{\mathcal O_L/\mathbb Z})`$. At primes with $`a=0`$ there is nothing to check. So $`\mathrm{ord}_{\mathfrak P}(P)\le\mathrm{ord}_{\mathfrak P}(\mathfrak D_{\mathcal O_L/\mathbb Z})`$ for every $`\mathfrak P`$. By unique factorization of ideals in the Dedekind domain $`\mathcal O_L`$, this means that $`P`$ divides $`\mathfrak D_{\mathcal O_L/\mathbb Z}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/ZpowSum.lean#L47-L49)

```lean
/-- An ideal P of the integers of a number field L whose square contains a rational prime
divides the different of L over ℚ. -/
lemma dvd_differentIdeal_of_mem_sq {P : Ideal (𝓞 L)} {p} [Fact (Nat.Prime p)] (h : ↑p ∈ P ^ 2) :
  P ∣ differentIdeal
  ℤ _ := by simpa [NeZero.ne, h] using pow_sub_one_dvd_differentIdeal ℤ (p := span {↑p}) P 2
```
