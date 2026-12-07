---
type: lemma
title: "Fourier–Cauchy–Schwarz bound for the Θ-mass of singular bilinear specialisations A'ᵀπ(s)A"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "card_mul_sum_det_le"
  module: "New.Heights.OneDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/OneDeterminant.lean"
  lines: "28-54"
  statement_hash: "9033bca8800c"
  proof_hash: "e9995dbc29a3"
---

## Statement

Let $`G`$ be a finite group, $`\mathcal H`$ a complex inner product space, $`k`$ a finite field with $`q=|k|`$, and $`n,m`$ finite index sets. Let $`\pi\colon G\to\mathrm{GL}_n(k)`$ be a group homomorphism. Let $`A'`$ and $`A`$ be $`n\times m`$ matrices over $`k`$ (the members of a family of two matrices indexed by the two Boolean values, $`A'`$ at true and $`A`$ at false). Let $`\Theta\colon G\to\mathbb R`$ satisfy $`\Theta(s)\ge0`$ for all $`s`$, and suppose there is $`u\colon G\to\mathcal H`$ with $`\langle u_a,u_b\rangle=\Theta(a^{-1}b)`$ for all $`a,b\in G`$, so $`\Theta`$ is of positive type. The group $`\mathrm{GL}_n(k)`$ acts on $`k^n`$ by $`g\cdot x=gx`$, the matrix–vector product. Let $`Y\ge0`$ be such that for every nonzero $`v\in k^m`$:

1. $`\sum_{s\in G:\ (\pi(s)^{-1})^{\mathsf T}(A'v)=A'v}\Theta(s)\le Y`$; this case uses the inverse-transpose automorphism $`g\mapsto(g^{-1})^{\mathsf T}`$, the contragredient;
2. $`\sum_{s\in G:\ \pi(s)(Av)=Av}\Theta(s)\le Y`$; this case uses the identity automorphism.

Then

```math
q\sum_{s\in G:\ \det(A'^{\mathsf T}\pi(s)A)=0}\Theta(s)\le 2\sum_{s\in G}\Theta(s)+q^{|m|}\sqrt{q^{|n|}}\,Y.
```

Here $`A'^{\mathsf T}\pi(s)A`$ is an $`m\times m`$ matrix.

## Proof

**Notation.** Put $`S=\sum_s\Theta(s)`$ and $`r=\sqrt{q^{|n|}}>0`$. Write $`\mathbb E_v`$ for the average over $`v\in k^m`$. Fix a primitive additive character $`\psi\colon k\to\mathbb C^\times`$, which exists for every finite field. Then $`|\psi|=1`$, $`\psi(-t)=\overline{\psi(t)}`$, and $`\psi(0)=1`$. Orthogonality: for any finite index set $`a`$ and $`z\in k^a`$, $`\sum_{x\in k^a}\psi(z\cdot x)=q^{|a|}[z=0]`$. This is the orthogonality of a primitive additive character on a finite power.

**Step 1** (group reindexing, the inner product of group-indexed sums with translation-invariant pairings). Suppose $`u,v\colon G\to\mathcal H`$ and $`\langle u_a,v_b\rangle=f(a^{-1}b)`$. Then $`\langle\sum_au_a,\sum_bv_b\rangle=\sum_a\sum_bf(a^{-1}b)`$. For each fixed $`a`$, substitute $`b=as`$ to get $`\sum_a\sum_sf(s)=|G|\sum_sf(s)`$.

**Step 2** (fixer mass as a squared norm). Let $`c\colon k^n\to\mathcal E`$ be an orthonormal family in a complex inner product space $`\mathcal E`$. Let $`\sigma`$ be an automorphism of $`\mathrm{GL}_n(k)`$ and $`x\in k^n`$. Put $`X=\sum_ac(\sigma(\pi(a))x)\otimes u_a\in\mathcal E\otimes_{\mathbb C}\mathcal H`$. Then

```math
\|X\|^2=\sum_{a,b}\langle c(\sigma\pi(a)x),c(\sigma\pi(b)x)\rangle\langle u_a,u_b\rangle=\sum_{a,b}[\sigma\pi(a)x=\sigma\pi(b)x]\,\Theta(a^{-1}b).
```

The map $`\sigma\circ\pi`$ is a homomorphism, so $`\sigma\pi(a)x=\sigma\pi(b)x`$ if and only if $`x=\sigma\pi(a^{-1}b)x`$. The summand therefore equals $`f(a^{-1}b)`$, where $`f(s)=[x=\sigma\pi(s)x]\Theta(s)`$. By Step 1, $`\|X\|^2/|G|=\sum_{s:\ x=\sigma\pi(s)x}\Theta(s)`$.

**Step 3** (Fourier detection of singularity). Put $`M_s=A'^{\mathsf T}\pi(s)A`$. For $`y,v\in k^m`$ set $`W(y,v,s)=\psi(y^{\mathsf T}M_sv)\Theta(s)`$. By orthogonality in $`v`$, $`\mathbb E_v\psi((y^{\mathsf T}M_s)\cdot v)=[y^{\mathsf T}M_s=0]`$. Hence

```math
\sum_y\mathbb E_v\mathrm{Re}\sum_sW(y,v,s)=\sum_s\Theta(s)N_s,\qquad N_s=\#\{y:y^{\mathsf T}M_s=0\}.
```

Always $`N_s\ge1`$, because $`y=0`$ qualifies. If $`\det M_s=0`$, there is $`y_0\ne0`$ with $`y_0^{\mathsf T}M_s=0`$, since a square matrix over a field is singular exactly when it has a nonzero left null vector. The map $`c\mapsto cy_0`$ from $`k`$ into this left kernel is injective, so $`N_s\ge q`$. Since $`\Theta\ge0`$,

```math
q\sum_{\det M_s=0}\Theta(s)\le\sum_s\Theta(s)N_s=\sum_y\mathbb E_v\mathrm{Re}\sum_sW(y,v,s).\qquad(\star)
```

**Step 4** (pointwise bound). Claim: for all $`y,v`$, $`\mathrm{Re}\sum_sW(y,v,s)\le[y=0]S+[v=0]S+rY`$.

- If $`y=0`$ or $`v=0`$, then $`W(y,v,s)=\Theta(s)`$, so the left side equals $`S`$. The right side is at least $`S`$ because $`S\ge0`$ and $`rY\ge0`$.
- Suppose $`y\ne0`$ and $`v\ne0`$. Put $`x=A'y`$ and $`z=Av`$. Then $`y^{\mathsf T}M_sv=x^{\mathsf T}\pi(s)z`$.
  - Let $`\mathcal E=\mathbb C^{k^n}`$. Define $`c_1(w)=(\zeta\mapsto\psi(-w\cdot\zeta)/r)`$. This family is orthonormal: $`\langle c_1(w),c_1(w')\rangle=q^{-|n|}\sum_\zeta\psi((w-w')\cdot\zeta)=[w=w']`$, using $`r^2=q^{|n|}`$ and orthogonality.
  - Let $`c_2(w)=e_w`$ be the standard basis, which is orthonormal.
  - Put $`U=\sum_ac_1((\pi(a)^{-1})^{\mathsf T}x)\otimes u_a`$ and $`V=\sum_be_{\pi(b)z}\otimes u_b`$.
  - Step 2 with $`\sigma`$ the inverse-transpose automorphism gives $`\|U\|^2/|G|=F'_x`$, the mass in (1) for $`y`$. Step 2 with $`\sigma=1`$ gives $`\|V\|^2/|G|=F_z`$, the mass in (2) for $`v`$. By hypothesis $`F'_x\le Y`$ and $`F_z\le Y`$.
  - Inner products: $`\langle c_1(w),e_\zeta\rangle=\overline{\psi(-w\cdot\zeta)}/r=\psi(w\cdot\zeta)/r`$. Also $`((\pi(a)^{-1})^{\mathsf T}x)\cdot(\pi(b)z)=x^{\mathsf T}\pi(a)^{-1}\pi(b)z=x^{\mathsf T}\pi(a^{-1}b)z`$. So $`\langle U,V\rangle=\sum_{a,b}\psi(x^{\mathsf T}\pi(a^{-1}b)z)\Theta(a^{-1}b)/r`$, and Step 1 gives $`\langle U,V\rangle=|G|\sum_sW(y,v,s)/r`$.
  - Therefore $`\mathrm{Re}\sum_sW=r\mathrm{Re}\langle U,V\rangle/|G|\le r\|U\|\|V\|/|G|\le r(\|U\|^2+\|V\|^2)/(2|G|)=(r/2)(F'_x+F_z)\le rY`$. This uses Cauchy–Schwarz and $`2ab\le a^2+b^2`$.

**Step 5** (summation). Sum the bound from Step 4 over $`y`$ and average over $`v`$:

```math
\sum_y\mathbb E_v[y=0]S=S,\qquad
\sum_y\mathbb E_v[v=0]S=q^{|m|}q^{-|m|}S=S,\qquad
\sum_y\mathbb E_v\,rY=q^{|m|}rY.
```

Combined with $`(\star)`$, $`q\sum_{\det M_s=0}\Theta(s)\le2S+q^{|m|}\sqrt{q^{|n|}}\,Y`$.

The edge case $`m=\varnothing`$ is covered: $`k^m=\{0\}`$, the determinant of the empty matrix is $`1`$, and the argument above applies verbatim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/OneDeterminant.lean#L28-L54)

```lean
/-- Let π represent a finite group on 𝔽_q^n, π' be contragredient, A, A' n × m matrices, Θ ≥ 0
of positive type. If the fixers of Av, A'v (v ≠ 0) have Θ-mass ≤ Y, then q·Θ{det A'ᵀπ(s)A =
0} ≤ 2Θ(G) + q^(m+n/2) Y. -/
lemma card_mul_sum_det_le [Fintype k] (π : G →* GL n k) (A : _ → Matrix n m k) {Θ} (h0 : ∀ s, 0 ≤ Θ
  s) (hu : ∀ a b, ⟪u a, u b⟫_ℂ = Θ (a⁻¹ * b)) Y (hY : 0 ≤ Y) (h : ∀ b, ∀ v ≠ 0, ∑ s with A b *ᵥ v =
  cond b invTransposeGL 1 (π s) • A b *ᵥ v, Θ s ≤ Y) : card k * ∑ s with ((A true)ᵀ *
  (π s).1 * A false).det = 0, Θ s ≤ 2 * univ.sum Θ + card k ^ card m * √(card k ^ card n) * Y := by
  set r := √_
  obtain ⟨ψ, p⟩ : ∃ _, _ := ⟨_, FiniteField.primitiveChar_to_Complex_isPrimitive k⟩
  have N {c : (n → k) → EuclideanSpace ℂ (n → k)} (h : Orthonormal ℂ c) {σ : MulAut _} x :
      ∑ s with x = σ (π s) • x, Θ s = ‖∑ a, c (σ (π a) • x) ⊗ₜ[ℂ] u a‖ ^ 2 / card G
  rw [@norm_sq_eq_re_inner ℂ, inner_sum_sum_eq_card_mul (ofReal ∘ _)]
  simpa using sum_filter ..
  simp [*, orthonormal_iff_ite.1, apply_ite ofReal, mul_smul, eq_inv_smul_iff]
  let W y v s := ψ (y ᵥ* (A true)ᵀ ᵥ* π s ᵥ* A false ⬝ᵥ v) * Θ s
  apply ((sum_mono fun y ↦ univ.expect_le_expect fun v _ ↦ (?_ : re (∑ s, W y v s) ≤
    ite (y = 0) (∑ s, Θ s) 0 + ite (v = 0) (∑ s, Θ s) 0 + r * Y)).trans _).trans'
  simp [W, -ite_mul, sum_comm, mul_sum, sum_filter, apply_ite, ↓← re_expect, ← sum_mul, ← mul_assoc,
    expect, NNRat.smul_def, sum_addChar_dotProduct p]
  gcongr; repeat' split
  cases exists_vecMul_eq_zero_iff.2 ‹_›
  grw [← card_univ, card_le_card_of_injOn _ _ (smul_left_injective _ (by tauto)).injOn]
  on_goal -1 => apply flip id (add_le_add (h true y _) (h false v _))
                grw [@N fun x ↦ toLp 2 fun ζ ↦ ψ (-x ⬝ᵥ ζ) / r, N orthonormal_single, ← add_div,
    ← two_mul_le_add_sq, mul_assoc, ← @re_inner_le_norm ℂ, inner_sum_sum_eq_card_mul (W y v · / r)]
  all_goals simp [*, smul_vecMul, mul_nonneg, expect_add_distrib, NNRat.smul_def, W, r, add_nonneg,
    sum_nonneg', inner, field, vecMul_mulVec, ← Matrix.mul_assoc, orthonormal_iff_ite, two_mul,
    invTransposeGL, dotProduct_mulVec, div_mul_div_comm, ← map_neg_eq_conj, ← map_add_eq_mul,
    ← ofReal_mul, transposeGL,
    add_assoc, ← sum_div, neg_add_eq_sub, ← sub_dotProduct, sum_addChar_dotProduct, Units.smul_def]
```
