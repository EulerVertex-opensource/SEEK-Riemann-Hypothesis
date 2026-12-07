---
type: lemma
title: "Equality of scaling indices for nested finite-index submodules"
status: draft
source:
  kind: note
depends_on: [grh_g_idele_mem]
uses_definitions: [grh_g_idele, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.submoduleIndex_gIdele_smul"
  module: "New.Filling.BlockBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BlockBound.lean"
  lines: "222-226"
  statement_hash: "f1687d5cb56d"
  proof_hash: "c93be95d4917"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape and let $`S`$ be a filling datum for $`E`$ and $`\mathfrak s`$. Write $`A=\mathbb A_{E,f}`$ for the finite adele ring and $`R=\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Let $`g\in A^\times`$ be the [diagonal image of the product of the two level primes](../definitions/grh_g_idele.md) of $`S`$.

Let $`I`$ be an arbitrary index set and let $`M,N`$ be $`R`$-submodules of the full product $`A^I`$. For submodules $`U,V`$, write $`[V:U\cap V]`$ for the number of additive cosets of $`U\cap V`$ in $`V`$, with value $`0`$ when there are infinitely many cosets. Assume $`1\leq [M:N\cap M]`$ and $`N\subseteq M`$. Then, with $`gU`$ denoting the image under coordinatewise multiplication by $`g`$,

```math
[M:gM\cap M]=[N:gN\cap N].
```

## Proof

By [the integrality of the level-prime product at every finite place](grh_g_idele_mem.md), the underlying adele of $`g`$ belongs to $`R`$. Thus $`gM\subseteq M`$ and $`gN\subseteq N`$ by closure under $`R`$-scalar multiplication. Multiplication by $`g`$ is an $`R`$-linear automorphism of $`A^I`$, with inverse given by coordinatewise multiplication by $`g^{-1}`$. It sends $`N\subseteq M`$ to $`gN\subseteq gM`$ and induces a bijection of additive coset sets $`M/N\to gM/gN`$. Consequently $`[gM:gN\cap gM]=[M:N\cap M]`$.

For a chain of additive subgroups $`H\subseteq K\subseteq L`$, the map $`L/H\to L/K`$ is surjective, and translation by a representative of a coset of $`K`$ identifies the fiber over that coset with $`K/H`$. Thus when both $`L/K`$ and $`K/H`$ are finite their sizes multiply to give the size of $`L/H`$. If either is infinite, the surjection or the fiber over the zero coset shows that $`L/H`$ is infinite. This proves the product formula for relative indices, with the stated zero convention.

Apply the formula to $`gN\subseteq gM\subseteq M`$ and $`gN\subseteq N\subseteq M`$. With $`d=[M:N\cap M]`$, the two products give

```math
[M:gM\cap M]\,d
=[M:gN\cap M]
=[N:gN\cap N]\,d.
```

Since $`d\geq 1`$, cancellation in the natural numbers gives the asserted equality. The same product formula covers the case of infinite scaling indices.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BlockBound.lean#L222-L226)

```lean
lemma submoduleIndex_gIdele_smul {n} {M N : Submodule (Ô E) (n → 𝔸f E)} (h : 1 ≤ submoduleIndex N M)
  (i : N ≤ M) : submoduleIndex (S.gIdele • M) M = submoduleIndex (S.gIdele • N) N :=
  Nat.eq_of_mul_eq_mul_right h (by erw [relIndex_mul_relIndex (hKL := i), mul_comm, submoduleIndex,
  ← relIndex_pointwise_smul S.gIdele, relIndex_mul_relIndex (hHK := smul_set_mono
  i)] <;> first | rfl | apply smul_le_self_of_tower (⟨_, S.gIdele_mem⟩ : Ô E))
```
