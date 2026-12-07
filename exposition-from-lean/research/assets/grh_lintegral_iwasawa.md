---
type: lemma
title: "Iwasawa integration formula for nonnegative measurable functions"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_has_cutoff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lintegral_iwasawa"
  module: "Lib.Adelic.QuotientMeasure.IwasawaIntegration"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/IwasawaIntegration.lean"
  lines: "24-48"
  statement_hash: "39a4499f9b64"
  proof_hash: "b0960dad8058"
---

## Statement

Let $`G`$ and $`M`$ be locally compact Polish topological groups with their Borel measurable structures. Let $`\mu`$ on $`G`$ and $`\nu`$ on $`M`$ be left Haar measures that are also right invariant. Let $`N`$ be a closed subgroup of $`G`$ and $`K`$ a compact subgroup of $`G`$, both with their induced structures. Let $`\lambda`$ be a left Haar measure on $`N`$ that is also right invariant, and let $`\kappa`$ be a left Haar measure on $`K`$.

Let $`w\colon M\to\mathbb R`$ satisfy $`w(m)>0`$ for every $`m\in M`$, and let $`i\colon M\to G`$ be a continuous group homomorphism. Assume that for every $`x\in G`$ there exist $`n\in N`$, $`m\in M`$, and $`k\in K`$ with $`x=n\,i(m)\,k`$. Assume also that for every $`m\in M`$ and every measurable $`F\colon G\to[0,\infty]`$,

```math
\int_N F\bigl(i(m)n i(m)^{-1}\bigr)\,d\lambda(n)
= w(m)\int_N F(n)\,d\lambda(n).
```

Then there exists $`d\in[0,\infty]`$ such that for every measurable $`f\colon G\to[0,\infty]`$,

```math
\int_K\int_M\int_N f\bigl(i(m)n k\bigr)\,d\lambda(n)\,d\nu(m)\,d\kappa(k)
= d\int_G f(x)\,d\mu(x).
```

All integrals are nonnegative extended-real integrals, and products use the convention $`0\cdot\infty=\infty\cdot 0=0`$.

## Proof

The subgroups $`N`$ and $`K`$ are second countable in their subspace topologies. The closedness of $`N`$ gives local compactness, and $`K`$ is locally compact by compactness. Thus each of the four groups is locally compact and second countable, hence a countable union of compact sets. Their Haar measures are finite on compact sets and therefore sigma-finite. Haar measure on a compact group is right invariant, which gives right invariance of $`\kappa`$. Right invariance then gives inversion invariance of $`\kappa`$. Write $`P=\kappa\otimes(\nu\otimes\lambda)`$ on $`K\times M\times N`$, with coordinates $`(k,m,n)`$.

For measurable $`f\colon G\to[0,\infty]`$ define

```math
J_f(y)=\int_{K\times M\times N} f\bigl(i(m)n y k^{-1}\bigr)\,dP(k,m,n).
```

The integrand is jointly measurable by continuity of the group operations, subgroup inclusions, and $`i`$. Here and below the Borel structures on the finite products agree with the product measurable structures by second countability. Tonelli's theorem gives measurability of $`J_f`$ and identifies the product integral with the corresponding iterated integral.

Fix $`y=n_0i(m_0)k_0`$, using the assumed factorization. Right invariance of each product factor permits the substitutions $`(k,m,n)\mapsto(kk_0,mm_0^{-1},nn_0^{-1})`$ in $`J_f(y)`$. The argument of $`f`$ after substitution is $`i(m)i(m_0)^{-1}n i(m_0)k^{-1}`$. For fixed $`k,m`$, apply the conjugation hypothesis at $`m_0`$ to the measurable function $`z\mapsto f\bigl(i(m)i(m_0)^{-1}z i(m_0)k^{-1}\bigr)`$. Its value at $`i(m_0)n i(m_0)^{-1}`$ is $`f(i(m)n k^{-1})`$. Integrating the resulting identity first over $`M`$ and then over $`K`$ gives

```math
J_f(1)=w(m_0)J_f(y).
```

This identity holds for every measurable $`f`$ and every chosen factorization of $`y`$.

Choose a nonempty open neighborhood $`U`$ of $`1`$ in $`G`$ with compact closure. The Haar measure satisfies $`0<\mu(U)<\infty`$, so $`\beta(y)=\mathbf 1_U(y)/\mu(U)`$ is a measurable function with $`\int_G\beta\,d\mu=1`$. We construct a single measurable $`q\colon G\to[0,\infty]`$ such that for every $`y`$ and every measurable $`f`$,

```math
q(y)J_f(y)=\beta(y)J_f(1).
```

If $`J_f(y)=J_f(1)`$ for all such $`y,f`$, take $`q=\beta`$. Otherwise choose a measurable $`F`$ and a point $`y_0`$ for which $`J_F(y_0)\ne J_F(1)`$. The scaling identity and the strict positivity and finiteness of $`w(m_0)`$ show that $`J_F(1)`$ is strictly positive and finite. Indeed, a positive finite multiplier preserves both $`0`$ and $`\infty`$, so either of those values would force equality at $`y_0`$. The same identity at every $`y`$ shows that $`J_F(y)`$ is strictly positive and finite. Consequently $`q(y)=\beta(y)\bigl(J_F(1)/J_F(y)\bigr)`$ is measurable. In any factorization $`y=n_0i(m_0)k_0`$, the ratio equals $`w(m_0)`$, so the scaling identity for $`f`$ proves the required equation for $`q`$. This construction uses no measurability of the factorization choices.

Integrating the equation for $`q`$ against $`\mu`$ gives $`J_f(1)=\int_G q(y)J_f(y)\,d\mu(y)`$. Expand $`J_f`$ and apply Tonelli. For fixed $`(k,m,n)`$, the map $`y\mapsto x=i(m)n y k^{-1}`$ preserves $`\mu`$ by left and right invariance. Its inverse sends $`x`$ to $`(i(m)n)^{-1}xk`$. Applying this change of variables and Tonelli again yields

```math
J_f(1)=\int_G f(x)D(x)\,d\mu(x),\qquad
D(x)=\int_{K\times M\times N}q\bigl((i(m)n)^{-1}xk\bigr)\,dP(k,m,n).
```

All applications of Tonelli here are to jointly measurable nonnegative functions. Extracting factors independent of the integration variable is valid for extended-real nonnegative integrals, including when the factor or the integral is infinite.

To prove that $`D`$ is constant, fix $`x=n_0i(m_0)k_0`$. By left invariance of $`\kappa`$ and $`\nu`$, substitute $`k\mapsto k_0 k`$ and $`m\mapsto m_0^{-1}m`$ in the integral defining $`D(1)`$. With $`b=i(m_0)k_0k`$, the resulting integrand is $`q(n^{-1}i(m)^{-1}b)`$, while the integrand defining $`D(x)`$ is $`q(n^{-1}i(m)^{-1}n_0 b)`$. For fixed $`m`$ and any $`c\in G`$, apply the conjugation hypothesis at $`m`$ to $`z\mapsto q(i(m)^{-1}z^{-1}c)`$. This gives

```math
\int_N q\bigl(n^{-1}i(m)^{-1}c\bigr)\,d\lambda(n)
=w(m)\int_N q\bigl(i(m)^{-1}n^{-1}c\bigr)\,d\lambda(n).
```

On the right, the integrals for $`c=b`$ and $`c=n_0 b`$ agree by the left translation $`n\mapsto n_0 n`$ in the latter integral, since $`(n_0n)^{-1}n_0 b=n^{-1}b`$. Thus the inner integrals defining $`D(1)`$ and $`D(x)`$ agree for each $`k,m`$. Integrating over $`M`$ and $`K`$ proves $`D(x)=D(1)`$.

Set $`d=D(1)`$. Inversion invariance of $`\kappa`$, applied to the outer $`K`$ integral in $`J_f(1)`$, replaces $`k^{-1}`$ by $`k`$. Hence $`J_f(1)`$ is the iterated integral in the statement, and the identity with $`D(x)=d`$ gives the asserted formula for every measurable $`f`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/IwasawaIntegration.lean#L24-L48)

```lean
/-- Iwasawa integration formula. Let G = N·i(M)·K with G, M, N unimodular, N closed, K compact,
conjugation by i(m) scaling integrals over N by w(m) > 0. Then ∫∫∫ f(i(m)nk) dn dm dk = d∫f
for some d in [0, ∞] and all measurable f ≥ 0. -/
lemma lintegral_iwasawa [IsMulRightInvariant lam] : ∃ d, ∀ f, Measurable f →
    ∫⁻ k, ∫⁻ m, ∫⁻ n, f (i m * n * k) ∂lam ∂ν ∂κ = d * ∫⁻ g, f g ∂μ := by
  have ⟨_, β, _, b⟩ : SFinite ν ∧ HasCutoff μ G := ⟨inferInstance, inferInstance⟩
  choose n m k t using H
  let J (f : G → _) y := ∫⁻ h, f (i h.2.1 * h.2.2 * y * h.1⁻¹) ∂κ.prod (ν.prod lam)
  have e y f (_ : Measurable f) : .ofReal (w (m y)) * J f y = J f 1 := by
    nth_rw 2 [t y]; unfold J; rw [← lintegral_mul_right_eq_self _ (k y, (m y, n y)⁻¹)]
    simp (disch := fun_prop) [lintegral_prod, ← mul_assoc, ← lintegral_const_mul' _ _ ofReal_ne_top,
      ↓← fun a b c ↦ L (m y) (f <| a * · * b * c)]
  have ⟨g, _, r⟩ : ∃ g, Measurable g ∧ ∀ y f, Measurable f → g y * J f y = β y * J f 1 := by_contra
    fun h ↦ h ⟨β, ‹_›, fun y f u ↦ congrArg _ (by_contra fun n ↦ h ⟨β * (J f 1 / J f ·), by
    fun_prop, fun x φ v ↦ by rw [Pi.mul_apply, ← e x f u, ENNReal.mul_div_cancel_right, mul_assoc,
      e x φ v] <;> exact n ∘ (by simpa [← e x f u, ·, (h₀ _).not_ge, mul_eq_top] using e y f u)⟩)⟩
  use ∫⁻ h, g ((i h.2.1 * h.2.2)⁻¹ * h.1) ∂κ.prod (ν.prod lam), fun f u ↦ ?_
  rw [← lintegral_inv_eq_self]
  trans ∫⁻ y, g y * J f y ∂μ
  simp (disch := fun_prop) [↓r, lintegral_mul_const, J, lintegral_prod, by simpa using b 1]
  simp (disch := fun_prop) [J, ← lintegral_const_mul]
  rw [lintegral_lintegral_swap, ← funext fun h ↦ (lintegral_mul_right_eq_self _
    h.1).trans (lintegral_mul_left_eq_self _ (i h.2.1 * h.2.2)⁻¹), lintegral_lintegral_swap]
  congr with x; any_goals fun_prop
  rw [t x, eq_comm, ← lintegral_mul_left_eq_self _ (k x, (m x)⁻¹, 1)]
  simp (disch := fun_prop) [mul_assoc, lintegral_prod, lintegral_mul_const, fun a b ↦ by
    simpa [mul_assoc] using L a (g <| (i a)⁻¹ * ·⁻¹ * b), ← fun a b ↦
    lintegral_mul_left_eq_self (μ := lam) (fun y ↦ g (a * (y.1⁻¹ * (n x * b)))) (n x)]
```
