---
type: lemma
title: "Arithmetic Frobenius outside two open subgroups at a prime congruent to one"
status: draft
source:
  kind: note
depends_on: [lib_chebotarev_density, grh_chebotarev]
uses_definitions: [grh_is_pro_galois, grh_is_frob_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_frob_notMem"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "321-326"
  statement_hash: "4ce25ad78107"
  proof_hash: "6efb69c94ec7"
---

## Statement

Let $`\Omega`$ be a fixed algebraic closure of $`\mathbb Q`$, and give $`G=\mathrm{Gal}(\Omega/\mathbb Q)`$ its profinite topology. For a nonzero natural number $`m`$, let $`H_m=\mathrm{Gal}(\Omega/\mathbb Q(\zeta_m))`$ be the subgroup of $`G`$ fixing every $`m`$-th root of unity. Let $`U`$ be an open subgroup of $`G`$ with $`H_m\nsubseteq U`$. Let $`V`$ be an open subgroup of $`G`$ with $`H_m\nsubseteq V`$, with $`V=U`$ as the default when $`V`$ is omitted.

There exists a prime natural number $`q\equiv 1\pmod m`$ for which there are a valuation subring $`A\subseteq\Omega`$ and an element $`\sigma\in G`$ such that $`\lvert q\rvert_A<1`$, $`\sigma`$ is an arithmetic Frobenius at $`A`$ with exponent $`q`$, and $`\sigma\notin U`$ and $`\sigma\notin V`$. Here $`\lvert\cdot\rvert_A`$ is the multiplicative valuation associated to $`A`$, and $`\lvert q\rvert_A`$ uses the image of $`q`$ in $`\Omega`$. The arithmetic Frobenius condition means that $`\sigma(A)=A`$ and $`\lvert\sigma(x)-x^q\rvert_A<1`$ for every $`x\in\Omega`$ with $`\lvert x\rvert_A\le 1`$.

## Proof

The subgroup $`H_m`$ is open in $`G`$, being the set of elements that fix the finitely many $`m`$-th roots of unity. The open subgroups $`U`$ and $`V`$ are also closed, so $`W=H_m\setminus(U\cup V)`$ is open. It is nonempty: by hypothesis $`H_m\cap U`$ and $`H_m\cap V`$ are proper subgroups of $`H_m`$, and a group is never the union of two proper subgroups. Let $`T`$ be the finite set of finite places of $`\mathbb Q`$ dividing $`m`$. By [the Chebotarev density theorem for valuation subrings](grh_chebotarev.md) of $`\Omega`$, applied with $`K=\mathbb Q`$, there are a finite place $`v\notin T`$ whose norm $`q=q_v`$ is prime, a valuation subring $`A`$ of $`\Omega`$ lying over $`v`$, and an element $`\sigma\in W`$ that is a $`q`$-Frobenius at $`A`$. Then $`\sigma\notin U`$ and $`\sigma\notin V`$, and $`|q|_A<1`$ because $`q\in\mathfrak p_v`$.

It remains to show that $`q\equiv1\pmod m`$. Since $`v\notin T`$, $`q\nmid m`$, so $`|m|_A=1`$ by the valuation of natural numbers at a place over $`v`$. Let $`\zeta\in\Omega`$ be a primitive $`m`$-th root of unity; it lies in $`A`$. Since $`\sigma\in H_m`$, we have $`\sigma(\zeta)=\zeta`$, and the Frobenius condition gives $`|\zeta-\zeta^q|_A=|1-\zeta^{q-1}|_A<1`$. If $`\eta=\zeta^{q-1}\ne1`$, then $`1-\eta`$ divides $`m=\prod_{\eta'}(1-\eta')`$, the product over the $`m`$-th roots of unity $`\eta'\ne1`$, in the ring of algebraic integers, so $`1-\eta`$ is a unit of $`A`$, a contradiction. Hence $`\zeta^{q-1}=1`$ and $`m\mid q-1`$.

The linked statement is [Chebotarev's theorem](../library/neukirch_algebraic_number_theory/assets/lib_chebotarev_density.md) in the normalization of this project: it is applied to a finite Galois extension cut out by an open normal subgroup, with Frobenius elements expressed through valuation subrings of $`\Omega`$, and the congruence $`q\equiv1\pmod m`$ reflects that the Frobenius element lies in $`H_m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/ComponentBound.lean#L321-L326)

```lean
lemma exists_frob_notMem m [NeZero m] (U : {U : OpenSubgroup Gal(Ω/ℚ) // ¬cycloGalGroup m ≤ U}) (V :
  _ := U) : ∃ q : Nat.Primes, q ≡ 1 [MOD m] ∧ ∃ A σ, A (q : Ω) < 1 ∧ IsFrob A q σ ∧ σ ∉ U.1 ∧
  σ ∉ V.1 := (chebotarev (isOpen_ker_cycCharMod.1.sdiff (U.1.isClosed.union V.1.isClosed))
  (Set.not_subset.1 (SubgroupClass.subset_union.1 · |>.rec U.2 V.2)) (finite_natCast_mem _)).rec
  fun v ⟨hv, p, B, hB, σ, H, F, _⟩ ↦ ⟨⟨_, p⟩, (F.mem_ker_cycCharMod_iff
  (hB.valuation_natCast_eq_one_iff.2 hv)).1 H.1, B, σ, hB.valuation_q_lt_one, by aesop⟩
```
