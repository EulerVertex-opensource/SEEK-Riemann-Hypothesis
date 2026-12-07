---
type: lemma
title: "A tame type criterion from a multiset of roots of unity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_tame_type]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isTameType_of_roots"
  module: "New.Selmer.RowBalanced"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RowBalanced.lean"
  lines: "22-32"
  statement_hash: "7f4ad3585f52"
  proof_hash: "e5c81b13ed11"
---

## Statement

Let $`\ell`$ be a prime, and let $`O`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$. Let $`N,r\in\mathbb N`$, let $`K`$ be a predicate on $`O[X]`$, and let $`M`$ be a finite multiset in $`\overline{\mathbb Q}_\ell`$ of cardinality at most $`N`$, counted with multiplicity. Suppose that for every $`y\in M`$ there exists $`a\in\mathbb N`$ with $`1\le a\le r`$ and $`y^{\ell^a-1}=1`$. Suppose also that for every $`Q\in O[X]`$, if $`Q(y)=0`$ for all $`y\in M`$ under the inclusion $`O\hookrightarrow\overline{\mathbb Q}_\ell`$, then $`K(Q)`$ holds.

Then $`K`$ is of [tame type](../definitions/grh_is_tame_type.md) $`(r,Nr)`$ at $`\ell`$. Explicitly, set $`L=\mathrm{lcm}\{\ell^j-1:j\in\mathbb N,\ 1\le j\le r\}`$, with the empty least common multiple equal to $`1`$. Then $`K(X^L-1)`$ holds, and there exists a monic $`q\in\mathbb Z_\ell[X]`$ of degree at most $`Nr`$ such that $`K(q_O)`$ holds, where $`q_O`$ is obtained from $`q`$ by applying the canonical map $`\mathbb Z_\ell\to O`$ to its coefficients.

## Proof

For each $`y\in M`$, choose $`a`$ as in the hypothesis. The integer $`\ell^a-1`$ divides $`L`$, so $`L=c(\ell^a-1)`$ for some $`c\in\mathbb N`$. Hence $`y^L=(y^{\ell^a-1})^c=1`$. Thus $`X^L-1`$ vanishes on $`M`$, and the hypothesis on $`K`$ gives $`K(X^L-1)`$.

Fix $`y\in M`$ and a corresponding $`a`$. Write $`W_a=W(\mathbb F_{\ell^a})`$ for the ring of Witt vectors of $`\mathbb F_{\ell^a}`$. Since $`a\ge 1`$, it is a valid positive-degree parameter for the existence of Teichmüller representatives for roots in a field receiving Witt vectors. Applying that result to $`y`$ and the ring homomorphism underlying the embedding $`\theta\colon W(\mathbb F_{\ell^a})\hookrightarrow\overline{\mathbb Q}_\ell`$ gives a Teichmüller lift $`t\in W_a`$ with $`\iota_a(t)=y`$, where $`\iota_a=\theta\colon W_a\hookrightarrow\overline{\mathbb Q}_\ell`$ is an injective $`\mathbb Z_\ell`$-algebra homomorphism by the injectivity of this lift.

The module $`W_a`$ is finite over $`\mathbb Z_\ell`$. The embedding $`\iota_a`$ makes it torsion-free over $`\mathbb Z_\ell`$, since every nonzero scalar from $`\mathbb Z_\ell`$ acts injectively in $`\overline{\mathbb Q}_\ell`$. A finite torsion-free module over the principal ideal domain $`\mathbb Z_\ell`$ is free. Its rank is $`a`$ by the rank of Witt vectors over the $`\ell`$-adic integers. Multiplication by $`t`$ is an endomorphism of this free module, so its characteristic polynomial is monic of degree $`a`$. By Cayley–Hamilton, applying this polynomial in the endomorphism to $`1\in W_a`$ shows that the polynomial annihilates $`t`$. Applying $`\iota_a`$ shows that it annihilates $`y`$ as well. Consequently the minimal polynomial $`m_y`$ of $`y`$ over $`\mathbb Z_\ell`$ is monic and has degree at most $`a\le r`$.

Take $`q=\prod_{y\in M}m_y`$, with each occurrence in the multiset contributing a factor. The product is monic and

```math
\deg q=\sum_{y\in M}\deg m_y\le |M|r\le Nr.
```

Evaluation after mapping coefficients to $`O`$ agrees with evaluation over $`\mathbb Z_\ell`$ in $`\overline{\mathbb Q}_\ell`$. At every $`y\in M`$, the factor $`m_y`$ vanishes, so $`q_O(y)=0`$. The hypothesis on $`K`$ now gives $`K(q_O)`$. If $`M`$ is empty, the product is $`1`$ of degree $`0`$ and both vanishing conditions are vacuous. In particular, this covers $`r=0`$, when the exponent hypothesis forces $`M`$ to be empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RowBalanced.lean#L22-L32)

```lean
/-- Let M consist of at most N elements of ℚ̄_ℓ, each killed by y^(ℓ^a − 1) − 1 for some 1 ≤ a ≤
r. A class of polynomials over O containing all those vanishing on M is tame
(`Lift.IsTameType`) for r and degree Nr. -/
lemma isTameType_of_roots {N r K M} (b : card M ≤ N) (k : ∀ y ∈ M, ∃ a ∈ Set.Icc 1 r,
  y ^ (ℓ ^ a - 1) = 1) (h : ∀ Q : O[X], (∀ y ∈ M, Q.aeval (y : PadicAlgCl ℓ) = 0) → K Q) :
  Lift.IsTameType ℓ r (N * r) K :=
  have H y c : (minpoly _ y).Monic ∧ (minpoly ℤ_[ℓ] y).natDegree ≤ r := by
    choose f hf hx using k y c
    obtain ⟨a, rfl : wittToQpBar _ = _⟩ := exists_flatFq_root (f := f.toPNat hf.1) _ _ fun _ ↦ hx
    grw [algHom_eq _ wittToQpBar_injective, natDegree_le,
      KummerChart.JumpLattice.finrank_wittFq]; use monic (.of_finite ..), hf.2
  ⟨h _ (k · · |>.elim fun a h ↦ by rw [(Finset.dvd_lcm (mem_Icc.2 h.1)).choose_spec]; simp [pow_mul,
    h]), _, monic_multiset_prod_of_monic _ _ (H · · |>.1), by grw [natDegree_multiset_prod_le,
    sum_le_card_nsmul, ← b] <;> aesop, h _ (by aesop (add simp map_multiset_prod))⟩
```
