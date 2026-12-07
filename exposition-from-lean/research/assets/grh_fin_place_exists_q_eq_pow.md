---
type: lemma
title: "Residue degree and Frobenius order at a finite place above $p$"
status: draft
source:
  kind: note
depends_on: [grh_fin_place_char_p_quotient, lib_ideal_lattice_covolume, lib_galois_group_finite_field_zhat]
uses_definitions: [grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "FinPlace.exists_q_eq_pow"
  module: "Lib.General.NumberTheory.QuadFieldSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadFieldSplitting.lean"
  lines: "31-34"
---

## Statement

Let $`F`$ be a number field, $`p`$ a prime, and $`w`$ a [finite place](../definitions/grh_fin_place.md) of $`F`$ with $`(p : \mathcal{O}_F) \in w`$, where $`(p : \mathcal{O}_F)`$ denotes the canonical image of $`p`$ in $`\mathcal{O}_F`$. Then there exists $`f \in \mathbb{N}`$ such that the absolute norm $`q_w = N(w)`$ satisfies $`q_w = p^f`$, and for every $`n \in \mathbb{N}`$,

```math
f \mid n \iff \forall x \in \mathcal{O}_F,\ \bar{x}^{p^n} = \bar{x} \text{ in } \mathcal{O}_F / w,
```

where $`\bar{x}`$ denotes the image of $`x`$ in the quotient field $`\mathcal{O}_F / w`$.

## Proof

The ideal $`w`$ is a nonzero prime of the Dedekind domain $`\mathcal{O}_F`$, hence maximal, so $`k_w=\mathcal{O}_F/w`$ is a field. Since $`p\in w`$, reduction modulo $`w`$ induces a surjection $`\mathcal{O}_F/p\mathcal{O}_F\to k_w`$. Applying the [ideal lattice theorem](../library/neukirch_algebraic_number_theory/assets/lib_ideal_lattice_covolume.md) to the unit ideal gives that $`\mathcal{O}_F`$ is free abelian of rank $`[F:\mathbb{Q}]`$. Thus the source of the surjection has $`p^{[F:\mathbb{Q}]}`$ elements, so $`k_w`$ is finite. As $`p`$ is prime and belongs to $`w`$, [the characteristic of the residue quotient](../assets/grh_fin_place_char_p_quotient.md) gives characteristic $`p`$. Taking $`f=[k_w:\mathbb{F}_p]`$, we obtain $`q_w=|k_w|=p^f`$ by counting coordinates in a basis.

On this degree-$`f`$ extension of $`\mathbb{F}_p`$, the [finite-field Frobenius](../library/neukirch_algebraic_number_theory/assets/lib_galois_group_finite_field_zhat.md) $`y\mapsto y^p`$ has order $`f`$. Hence $`f\mid n`$ if and only if its $`n`$-th iterate $`y\mapsto y^{p^n}`$ is the identity on $`k_w`$. Since $`\mathcal{O}_F \to \mathcal{O}_F / w`$ is surjective, this is equivalent to $`\bar{x}^{p^n} = \bar{x}`$ for all $`x \in \mathcal{O}_F`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadFieldSplitting.lean#L31-L34)

```lean
lemma FinPlace.exists_q_eq_pow (h : ↑p ∈ w.1) : ∃ f, w.q = p ^ f ∧ ∀ n, f ∣ n ↔ ∀ x,
  Ideal.Quotient.mk w.1 x ^ p ^ n = Ideal.Quotient.mk _ x := have := w.charP_quotient h
  ⟨_, .symm (pow_finrank_eq_natCard p (_ ⧸ w.1)), by simp [AlgHom.ext_iff, mk_surjective.forall,
    ← orderOf_frobeniusAlgHom, coe_frobeniusAlgHom, orderOf_dvd_iff_pow_eq_one]⟩
```
