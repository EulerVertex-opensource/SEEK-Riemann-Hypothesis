---
type: definition
title: "Naming multiplicative characters by units of a finite field"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "charName"
  module: "Lib.LocalGL.Green.CuspidalInnerProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalInnerProduct.lean"
  lines: "55-62"
  statement_hash: "cd1f75e73956"
  proof_hash: "d51af0420c85"
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be an algebraically closed field with a $`k`$-algebra structure, and write $`\iota\colon k\to K`$ for the structure map. Let $`T\colon K\to\mathbb C`$ be a multiplicative character that is injective as a function on $`K`$ (a faithful multiplicative character of $`K`$). For a field $`F`$, write $`\widehat{F^\times}`$ for the group of complex-valued characters of $`F^\times`$ extended by zero at $`0`$, that is, the multiplicative characters of $`F`$ with values in $`\mathbb C`$. Multiplication is pointwise, and the identity character is $`1`$ on $`F^\times`$ and $`0`$ at $`0`$.

Set $`q=|k|`$ and $`\zeta=\exp(2\pi i/(q-1))`$. For each $`a\in k^\times`$, choose a natural number $`e_a`$ satisfying $`T(\iota(a))=\zeta^{e_a}`$, as in the definition of $`\theta_{\iota(a)}`$ with parameter $`q`$. Such an exponent exists because $`\iota(a)^{q-1}=1`$. The bijective homomorphism $`\Phi\colon k^\times\to\widehat{k^\times}`$ sends $`a`$ to the restriction of $`\theta_{\iota(a)}=T^{e_a}`$ along $`\iota`$. Its complete pointwise formula is

```math
\Phi(a)(b)=
\begin{cases}
T(\iota(b))^{e_a}, & b\in k^\times,\\
0, & b=0.
\end{cases}
```

The value at zero also applies when $`e_a=0`$, since the zeroth power is taken in the character group.

We write $`\mathrm{name}_T\colon\widehat{k^\times}\simeq k^\times`$ for the inverse multiplicative equivalence. It sends $`\chi`$ to the unique $`a\in k^\times`$ with $`\Phi(a)=\chi`$, and its inverse is $`\Phi`$. Thus $`\Phi(\mathrm{name}_T(\chi))=\chi`$ for every $`\chi`$ and $`\mathrm{name}_T(\Phi(a))=a`$ for every $`a\in k^\times`$. It is multiplicative: $`\mathrm{name}_T(\chi\psi)=\mathrm{name}_T(\chi)\mathrm{name}_T(\psi)`$ for all $`\chi,\psi\in\widehat{k^\times}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalInnerProduct.lean#L55-L62)

```lean
/-- For T injective, the group isomorphism χ ↦ x_χ from the multiplicative characters of k to
k^×, inverse to a ↦ θ_a restricted to k, with θ_a taken for Q = |k|. -/
noncomputable def charName : MulChar k ℂ ≃* kˣ := .symm (.ofBijective (F := _ →* _)
    (.mk' (fun a ↦ ⟨(thetaChar T (.card k) (algebraMap k K a)).comp (algebraMap k K), by simp⟩) (by
    simp [MulChar.ext_iff, thetaChar_mul T Finite.one_lt_card])) (((injective_iff_map_eq_one
  _).2 fun a h ↦ (thetaChar_spec T Finite.one_lt_card (algebraMap_pow_card_pred_eq_one a)).elim
  fun e ⟨p, q⟩ ↦ by rw [← Nat.card_units, ← IsCyclic.exponent_eq_card, ((isPrimitiveRoot_exp _
  NeZero.out).pow_eq_one_iff_dvd e).2 (Monoid.exponent_dvd_of_forall_pow_eq_one _)] at q <;> cases e
  <;> simp_all [pow_apply', ← map_pow, IsFaithfulMulChar.injective, map_eq_one_iff, MulChar.ext_iff,
  ← val_eq_one]).bijective_of_nat_card_le (card_eq_card_units_of_hasEnoughRootsOfUnity ..).le))
```
