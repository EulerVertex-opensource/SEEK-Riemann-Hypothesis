---
type: lemma
title: "Positivity and exact doubling of the naive p-adic height"
status: draft
source:
  kind: note
depends_on: [grh_sigma_two_mul_sq, grh_phi_theta_cube_sq_add, grh_norm_disc_eq_one, grh_norm_a1_le_one, grh_gap_two_mul, grh_theta_eq_zero_iff]
uses_definitions: [grh_naive_height, grh_phi_theta_cube, grh_cm_lattice_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.naiveHeight_spec"
  module: "Lib.CM.LocalHeight.IntegralParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/LocalHeight/IntegralParameter.lean"
  lines: "160-176"
  statement_hash: "e7b85bbdf83b"
  proof_hash: "fd4f36b00c53"
---

## Statement

Let $`d\in\mathbb N`$ be a prime congruent to $`7`$ modulo $`8`$, and let $`C`$ be a CM lattice datum of parameter $`d`$. Let $`p\in\mathbb N`$ be prime and let $`\iota_p\colon\mathbb C\to\mathbb C_p`$ be the unital ring homomorphism specified by a $`p`$-adic place. Write $`|\cdot|_p`$ for the norm on $`\mathbb C_p`$, and write $`\sigma_C`$ and $`\theta_C`$ for the sigma function and the [normalized theta function](../definitions/grh_cm_lattice_theta.md) of $`C`$. For $`z\in\mathbb C`$, consider the [naive](../definitions/grh_naive_height.md) $`p`$-adic height $`h_{C,\iota_p}`$ and the [sigma–theta expression](../definitions/grh_phi_theta_cube.md) $`G_C`$,

```math
h_{C,\iota_p}(z)=\max\bigl(|\iota_p(\sigma_C(z))|_p,|\iota_p(\theta_C(z))|_p\bigr),\qquad
G_C(z)=\sigma_C(z)\left(\sigma_C'(z)\theta_C(z)-\sigma_C(z)\left(\theta_C'(z)+\tfrac{a_1}{2}\theta_C(z)\right)\right),
```

where $`a_1`$ is the invariant $`a_1`$ of $`C`$. Then for every $`w\in\mathbb C`$,

```math
0< h_{C,\iota_p}(w),\qquad h_{C,\iota_p}(2w)=h_{C,\iota_p}(w)^4,\qquad |\iota_p(G_C(w))|_p\le h_{C,\iota_p}(w)^3.
```

## Proof

Let $`\Lambda`$ and $`t`$ be the period lattice and the marked point of $`C`$. Since the sigma function vanishes exactly on the period lattice and by the description of the [zeros of the normalized theta function](grh_theta_eq_zero_iff.md), simultaneous vanishing of $`\sigma_C(w)`$ and $`\theta_C(w)`$ would give $`w,w+t\in\Lambda`$, hence $`t\in\Lambda`$, contrary to the requirement $`t\notin\Lambda`$ on $`C`$. The map $`\iota_p`$ is injective because it is a unital homomorphism from a field to a field. Thus the two images cannot both vanish, and $`h_{C,\iota_p}(w)>0`$.

Choose $`c`$ to be one of $`\iota_p(\sigma_C(w))`$ and $`\iota_p(\theta_C(w))`$ whose norm equals $`h_{C,\iota_p}(w)`$. Since $`c\ne0`$, we may put

```math
a=\frac{\iota_p(\sigma_C(w))}{c},\qquad b=\frac{\iota_p(\theta_C(w))}{c},\qquad g=\frac{\iota_p(G_C(w))}{c^3},\qquad x=\frac{\iota_p(\sigma_C(2w))}{c^4},\qquad y=\frac{\iota_p(\theta_C(2w))}{c^4},\qquad A=\iota_p(a_1).
```

Here $`|a|_p,|b|_p\le1`$, and at least one of $`a,b`$ equals $`1`$. Since [the invariant](grh_norm_a1_le_one.md) $`a_1`$ is $`p`$-adically integral and [the CM discriminant has](grh_norm_disc_eq_one.md) $`p`$-adic norm one, we have $`|A|_p\le1`$ and $`|A^4-64|_p=1`$. Applying $`\iota_p`$ to the [squared duplication formula](grh_sigma_two_mul_sq.md) for $`\sigma_C`$, to the [duplication formula](grh_gap_two_mul.md) $`\theta_C(2w)=\theta_C(w)^4-\sigma_C(w)^4`$, and to the [Weierstrass cubic after clearing theta denominators](grh_phi_theta_cube_sq_add.md), and dividing by $`c^8,c^4,c^6`$, respectively, gives, with $`q=(ab)^2`$,

```math
x^2=q\bigl(4(a^4+b^4)+A^2q\bigr),\qquad y=b^4-a^4,\qquad g^2+Aa^2bg=a^6+a^2b^4.
```

Every integer in $`\mathbb C_p`$ has norm at most $`1`$ by the ultrametric inequality. The first two identities therefore give $`|x|_p^2\le1`$ and $`|y|_p\le1`$. The third gives $`|g|_p\le1`$. Indeed, if $`|g|_p>1`$, rearranging it as $`g^2=a^6+a^2b^4-Aa^2bg`$ would give $`|g|_p^2\le\max(1,|g|_p)=|g|_p`$, a contradiction.

To obtain exact doubling, suppose that both $`|x|_p`$ and $`|y|_p`$ are strictly less than $`1`$. Since one of $`a,b`$ equals $`1`$, we have $`a^4+b^4=1+q^2`$, and $`y`$ equals either $`1-q^2`$ or its negative. Put $`B=A^2-8q`$ and $`D=B(B+12q)-64`$. Then $`|q|_p\le1`$, so $`|B|_p,|D|_p\le1`$. The formula for $`x^2`$ now gives

```math
\begin{aligned}
Bx^2+D(1-q^2)
&=Bq\bigl(4(1+q^2)+(B+8q)q\bigr)+(B^2+12Bq-64)(1-q^2)\\
&=B^2+16Bq+64q^2-64\\
&=(B+8q)^2-64=A^4-64.
\end{aligned}
```

Because $`|x^2|_p<1`$ and $`|1-q^2|_p=|y|_p<1`$, the left-hand side has norm strictly less than $`1`$ by the ultrametric inequality, as in the norm bound for a sum of two products. This contradicts $`|A^4-64|_p=1`$. Consequently $`\max(|x|_p,|y|_p)=1`$. Multiplicativity of the norm now gives $`h_{C,\iota_p}(2w)=|c|_p^4\max(|x|_p,|y|_p)=h_{C,\iota_p}(w)^4`$ and $`|\iota_p(G_C(w))|_p=|c|_p^3|g|_p\le h_{C,\iota_p}(w)^3`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/LocalHeight/IntegralParameter.lean#L160-L176)

```lean
lemma CMLattice.naiveHeight_spec : 0 < C.naiveHeight w ∧ C.naiveHeight (2 * w) =
  C.naiveHeight w ^ 4 ∧ ‖ιₚ (C.phiThetaCube w)‖ ≤ C.naiveHeight w ^ 3 := by
  obtain ⟨c, e, h⟩ : ∃ c ∈ [ιₚ (C.σ w), ιₚ (C.θ w)], C.naiveHeight w ≤ ‖c‖ := by grind
  have : c ≠ 0 := by aesop
  have D n x : c ^ n ∣ ιₚ x := by aesop
  obtain ⟨⟨a, _⟩, ⟨b, _⟩, ⟨g, _⟩, ⟨x, _⟩, u, v⟩ := D 1 (C.σ w), D 1 (C.θ w), D 3 (C.phiThetaCube w),
    D 4 (C.σ (2 * w)), congr(ιₚ $(C.σ_two_mul_sq w)), congr(ιₚ $(C.phiThetaCube_sq_add w))
  rw [h.antisymm (by aesop)]; simp [naiveHeight, *, field, ← mul_max_of_nonneg, mul_pow,
    ← mul_sub] at *
  refine ⟨eq_of_le_of_not_lt ?_ (mt max_lt_iff.1 fun _ ↦
    (norm_lt_one_of_eq_mul_add_mul ?_ ?_ (.refl ((a * b) ^ 2 |> fun
    w ↦ ιₚ C.a₁ ^ 2 - 8 * w |> fun B ↦ B * x * x + (B * (B + 12 * w) - 64) * (1 - w ^ 2))) ?_
    (by grind [norm_sub_rev])).ne (by grind [C.norm_disc_eq_one ιₚ])), by_contra (· ?_)⟩
  rw [max_le_iff, ← sq_le_one_iff₀, ← norm_pow, u]
  any_goals rw [eq_sub_of_add_eq ((eq_inv_mul_iff_mul_eq₀ (by bound)).2 v)]
  repeat' rw [← Valued.integer.mem_iff]
  repeat bound [(norm_inv g).trans_le (c := 1), C.norm_a₁_le_one]
```
