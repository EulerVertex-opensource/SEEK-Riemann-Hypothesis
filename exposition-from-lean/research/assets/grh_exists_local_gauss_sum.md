---
type: lemma
title: "Local Gauss sum for a tamely ramified multiplicative character"
status: draft
source:
  kind: note
depends_on: [grh_matrix_gauss_sum]
uses_definitions: [grh_semilocal_field, grh_is_valuation_pair, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_local_gauss_sum"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "123-145"
  statement_hash: "a426f69e2ffc"
  proof_hash: "3a6a2d6ecc9f"
---

## Statement

Let $`F`$ be a commutative topological ring with a Polish, locally compact topology, equipped with its Borel measurable structure and an additive Haar measure $`dx`$. Let $`O\subseteq F`$ be a compact open subring of measure one, and let $`\varpi\in F^\times\cap O`$ be topologically nilpotent. Assume that $`O\subseteq F`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md): for all $`a,b\in F`$ there is an idempotent $`e\in O`$ such that $`Oa+Ob\subseteq O(a-e(a-b))`$.

Let $`\chi`$ be a complex-valued multiplicative character of $`F`$, and let $`\chi^{-1}\mathbf 1_{O^\times}`$ be its reciprocal on integral units, so that $`(\chi^{-1}\mathbf 1_{O^\times})(x)=\chi(x)^{-1}`$ for $`x\in O^\times`$ and $`(\chi^{-1}\mathbf 1_{O^\times})(x)=0`$ otherwise. Suppose that $`\chi`$ is tame, with residue datum $`(R,\pi,\eta)`$: a finite commutative ring $`R`$, a surjective ring homomorphism $`\pi:O\to R`$ with kernel $`\varpi O`$, and a multiplicative character $`\eta`$ of $`R`$ such that $`(\chi^{-1}\mathbf 1_{O^\times})(x)=\eta(\pi(x))`$ for all $`x\in O`$. The character $`\eta`$ is primitive in the sense that for each nonzero $`a\in R`$ there is $`c\in R`$ for which $`\eta(1+ca)`$ is neither $`0`$ nor $`1`$.

Let $`\psi:F\to\mathbb C`$ be a continuous additive character, written multiplicatively in its values. Assume that $`\psi`$ has integral conductor: for every $`u\in F`$, the condition $`\psi(us)=1`$ for every $`s\in O`$ is equivalent to $`u\in O`$. Then there exists $`\gamma\in\mathbb C`$ with $`|\gamma|^2=|R|^{-1}`$ such that for every $`t\in F`$,

```math
\int_O (\chi^{-1}\mathbf 1_{O^\times})(x)\psi(tx)\,dx=\frac{\gamma}{(\chi^{-1}\mathbf 1_{O^\times})(\varpi t)}.
```

Here $`|R|^{-1}`$ is the real reciprocal of the cardinality of $`R`$, and complex division by zero is defined to be zero.

## Proof

Write $`q=|R|`$, which is positive because $`R`$ contains $`0`$. Since $`\ker\pi=\varpi O`$ and $`\varpi\in F^\times`$, an element $`x\in O`$ satisfies $`\pi(x)=0`$ if and only if $`\varpi^{-1}x\in O`$. We define $`\phi:R\to\mathbb C`$ by $`\phi(\pi(x))=\psi(\varpi^{-1}x)`$ for $`x\in O`$, using the surjectivity of $`\pi`$. This is well defined: if $`x,y\in O`$ satisfy $`\pi(x)=\pi(y)`$, then $`\pi(x-y)=0`$, so $`\varpi^{-1}(x-y)\in O`$, and the conductor condition applied to $`\varpi^{-1}(x-y)`$ with $`s=1\in O`$ yields $`\psi(\varpi^{-1}(x-y))=1`$, whence $`\psi(\varpi^{-1}x)=\psi(\varpi^{-1}y)\,\psi(\varpi^{-1}(x-y))=\psi(\varpi^{-1}y)`$. Because $`\pi`$ is a ring homomorphism and $`\psi`$ is an additive character, $`\phi(0)=\phi(\pi(0))=\psi(0)=1`$ and $`\phi(\pi(x)+\pi(y))=\phi(\pi(x+y))=\psi(\varpi^{-1}x+\varpi^{-1}y)=\phi(\pi(x))\phi(\pi(y))`$, so $`\phi`$ is an additive character of $`R`$. To see that $`\phi`$ is primitive, let $`r\in R`$ be nonzero and choose $`x\in O`$ with $`\pi(x)=r`$. Then $`\varpi^{-1}x\notin O`$, so the conductor condition supplies $`s\in O`$ with $`\psi(\varpi^{-1}xs)\ne1`$. Hence $`\phi(r\pi(s))=\phi(\pi(xs))=\psi(\varpi^{-1}xs)\ne1`$, showing that $`b\mapsto\phi(rb)`$ is nontrivial.

For $`v\in R`$, put

```math
G(v)=\sum_{r\in R}\eta(r)\phi(vr).
```

Apply [the Fourier transform and Gauss sum identity for determinant-equivariant matrix functions](grh_matrix_gauss_sum.md) to matrices indexed by a singleton, using the function $`S(A)=\eta(\det A)`$. The required equivariance $`S(gA)=\eta(\det g)S(A)`$ follows from determinant multiplicativity and the character law. Under the identification of one-by-one matrices with $`R`$, the determinant is the sole entry and the trace pairing is ordinary multiplication. The Fourier transform in that lemma is therefore $`G`$. Its two conclusions give

```math
G(v)=\eta(v)^{-1}G(1),\qquad \overline{G(1)}G(1)=q.
```

For the first identity, the inverse character agrees with the pointwise reciprocal, including at nonunits where both values are zero by item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md). In the second identity $`S(1)=1`$, and there are $`q`$ one-by-one matrices. Set $`\gamma=G(1)/q`$. Taking the squared modulus gives $`|\gamma|^2=q/q^2=q^{-1}`$.

First observe that $`\chi^{-1}\mathbf 1_{O^\times}`$ is invariant under translation by $`\varpi O`$: for any $`s\in O`$ and $`x\in F`$, we have $`\varpi s\in O`$, so if $`x\in O`$ then $`\varpi s+x\in O`$ and $`\pi(\varpi s)=0`$, giving $`(\chi^{-1}\mathbf 1_{O^\times})(\varpi s+x)=\eta(\pi(\varpi s+x))=\eta(\pi(x))=(\chi^{-1}\mathbf 1_{O^\times})(x)`$, whereas if $`x\notin O`$ then $`\varpi s+x\notin O`$ and both values vanish. Since $`O`$ is open and multiplication by $`\varpi^{-1}`$ is continuous in the topological ring $`F`$, the set $`\varpi O=\{y\in F:\varpi^{-1}y\in O\}`$ is an open neighborhood of $`0`$; hence $`\chi^{-1}\mathbf 1_{O^\times}`$ is constant on $`x+\varpi O`$ for every $`x\in F`$, so it is locally constant and therefore continuous.

Fix $`t\in F`$ and write $`J_t(x)=(\chi^{-1}\mathbf 1_{O^\times})(x)\psi(tx)`$ and $`I_t=\int_O J_t(x)\,dx`$. Since $`\chi^{-1}\mathbf 1_{O^\times}`$, $`\psi`$, and multiplication by $`t`$ are continuous, $`J_t`$ and every translate $`x\mapsto J_t(y+x)`$ are continuous. Because $`O`$ is compact and has measure one, these functions are integrable on $`O`$. Since $`O`$ is an additive subgroup of $`F`$, translation invariance of the additive Haar measure $`dx`$ shows that for each $`y\in O`$ the integral of $`x\mapsto J_t(y+x)`$ over $`O`$ equals $`I_t`$.

First suppose $`b=\varpi t\in O`$. Choose a lift $`s_r\in O`$ of each $`r\in R`$. Sum the translation identities for the shifts $`s_r`$ and use linearity of the integral to obtain

```math
qI_t=\int_O\sum_{r\in R}J_t(s_r+x)\,dx.
```

For $`x\in O`$, we have $`b(s_r+x)\in O`$ and $`t(s_r+x)=\varpi^{-1}b(s_r+x)`$. The identities for $`\chi^{-1}\mathbf 1_{O^\times}`$ and $`\phi`$ therefore give

```math
J_t(s_r+x)=\eta(r+\pi(x))\,\phi\bigl(\pi(b)(r+\pi(x))\bigr).
```

As $`r`$ runs over $`R`$, so does $`r+\pi(x)`$. The sum inside the integral is consequently the constant $`G(\pi(b))`$. Since $`O`$ has measure one, dividing by $`q>0`$ and substituting $`G(\pi(b))=\eta(\pi(b))^{-1}G(1)`$ and $`\gamma=G(1)/q`$ (using items 1 and 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md) when $`\eta(\pi(b))=0`$) gives

```math
I_t=\frac{G(\pi(b))}{q}=\frac{\gamma}{\eta(\pi(b))}=\frac{\gamma}{(\chi^{-1}\mathbf 1_{O^\times})(b)}.
```

Now suppose $`b\notin O`$. For every $`a\in O`$, the shift $`\varpi a`$ belongs to $`O`$, and the $`\varpi O`$-translation invariance proved above gives $`(\chi^{-1}\mathbf 1_{O^\times})(\varpi a+x)=(\chi^{-1}\mathbf 1_{O^\times})(x)`$. By the additive character law,

```math
J_t(\varpi a+x)=\psi(ba)J_t(x).
```

Translation invariance and linearity give $`I_t=\psi(ba)I_t`$ for every $`a\in O`$. If $`I_t\ne0`$, cancellation gives $`\psi(ba)=1`$ for every $`a\in O`$. The conductor condition would then give $`b\in O`$, a contradiction. Thus $`I_t=0`$. Since $`b\notin O`$, we also have $`(\chi^{-1}\mathbf 1_{O^\times})(b)=0`$, and item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md) gives $`\gamma/(\chi^{-1}\mathbf 1_{O^\times})(b)=0`$. The same $`\gamma`$ works for every $`t`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L123-L145)

```lean
/-- Gauss sums: for ψ continuous, unitary, of conductor O and χ tamely ramified at each factor,
the integral of χ⁻¹(x)ψ(tx) over O^× is γχ(ϖt) if ϖt is a unit and 0 otherwise, with |γ|² =
vol(ϖO).

Known result: Gauss sums of a character of the determinant over matrix rings. -/
lemma exists_local_gauss_sum (hχ : TameLocalChar χ) {ψ} (hψ : HasIntegralConductor ψ) :
  ∃ γ, ‖γ‖ ^ 2 = (Nat.card hχ.ResidueRing : ℝ)⁻¹ ∧ ∀ t : F, ∫ x in ‹SemilocalField F›.O,
  invOnUnits χ x * ψ (t * x) = γ / invOnUnits χ (ϖ.1 * t) := by
  obtain ⟨⟨φ, p, e⟩, _, r, d⟩ := exists_primitive_residue_addChar hχ.reduction_spec hψ.2,
    hχ.isLocallyConstant_invOnUnits.continuous, hχ.resChar_spec
  obtain ⟨⟨E, N⟩, _, w⟩ :=
    matrix_gauss_sum (a := Unit) p r (hχ.resChar ·.det) (by simp [↓det_mul]), hψ
  use ?_ / card hχ.ResidueRing, by simpa [card_congr uniqueEquiv, field] using congr(‖$N‖),
    fun t ↦ ?_
  have T (s : O.toAddSubgroup) := setIntegral_add_mem (ν :=
    volume) (invOnUnits χ * (ψ <| t * ·)) s.2
  by_cases k : ϖ.1 * t ∈ O
  simpa [← d, hχ.resChar.inv_apply_eq_inv', field, volume_O, Measure.real, mul_comm] using
    ((integral_finsetSum _ fun r _ ↦ isCompact_O.integrableOn _).trans
    congr(∑ r, $(T (hχ.reduction_spec.1 r).choose))).symm.trans (setIntegral_congr_fun
    isCompact_O.measurableSet fun x hx ↦
    .trans (sum_equiv (.trans (.addRight (hχ.reduction ⟨x, hx⟩)) uniqueEquiv.symm) _ _ fun r ↦ by
    nth_rw 3 4 [← (hχ.reduction_spec.1 r).choose_spec]
    simp [trace, ← map_add, ← map_mul, e, ← d, mul_assoc]) (E (hχ.reduction ⟨_, k⟩ • 1)))
  refine (by_contra fun h ↦ k ((w _).1 fun s a ↦
    (mul_eq_right₀ h).1 ?_)).trans (by grind [invOnUnits])
  simpa [hχ.invOnUnits_unif_mul_add a, mul_add, ψ.map_add_eq_mul, ← integral_const_mul,
    mul_left_comm, mul_assoc] using T ⟨_, O.mul_mem ϖ_mem a⟩
```
