---
type: lemma
title: "Preservation of the trace-ideal conditions under adjoining conjugate inverses"
status: draft
source:
  kind: note
depends_on: [grh_cyc_inv_with_conj_inv]
uses_definitions: [grh_is_new_places, grh_is_conj_self_dual, grh_is_trace_ideal, grh_with_conj_inv, grh_conj_gal_2, grh_id_or_conj_inv, grh_parameters_2, grh_data_2, grh_tame_generator]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isTraceIdeal_withConjInv"
  module: "New.Selmer.RibetElement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RibetElement.lean"
  lines: "55-70"
  statement_hash: "60e27d09dec5"
  proof_hash: "073a265bafd9"
---

## Statement

Let $`\ell`$ be a prime, let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E`$ be the CM field of $`D`$, with its specified embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, and put $`G=\mathrm{Gal}(\Omega/E)`$ and $`L=\overline{\mathbb Q}_\ell`$. For the chosen complex conjugation $`\mathsf c`$, write $`g^{\mathsf c}=\mathsf cg\mathsf c`$ for [conjugation](../definitions/grh_conj_gal_2.md) by $`\mathsf c`$ and $`g^\flat=(g^{\mathsf c})^{-1}`$. Let $`K,Y`$ be sets and $`n`$ a finite index set. Fix $`t,\nu\in\mathbb N`$, a family of finite places $`w\colon K\to\Sigma_f`$ (the finite places of $`E`$), families $`\tau,\phi\colon K\to G`$, and group homomorphisms $`u_x\colon G\to\mathrm{GL}_n(L)`$ indexed by $`x\in Y`$. Write $`R_x(g)`$ for the underlying matrix of $`u_x(g)`$. Let $`O\subseteq L`$ be the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside $`L`$, put $`p=\ell^\nu\in O`$, and write $`\alpha\colon G\to O^\times`$ for the inverse $`\ell`$-adic cyclotomic character with values in $`O^\times`$.

Assume that $`(w,\tau,\phi)`$ is a family of [new places](../definitions/grh_is_new_places.md) of level $`\nu`$. For each $`j\in K`$, the place $`w_j`$ does not lie above $`\ell`$, the element $`\phi_j`$ fixes the $`\ell^\nu`$-th roots of unity in $`\Omega`$, and there exists a place $`A`$ of $`\Omega`$ above $`w_j`$ for which the [chosen tame inertia generator](../definitions/grh_tame_generator.md) $`\tau_A`$ is $`\tau_j`$.

Let $`B=(L[X_j\mid j\in K])^Y`$ with pointwise operations, let $`S\subseteq B`$ be an $`O`$-subalgebra, let $`\mathcal J\subseteq B`$ be an $`S`$-submodule, and let $`e_j\in O[Z]`$ for $`j\in K`$. Suppose that for every $`x\in Y`$, $`u_x`$ is continuous, its trace form on the $`L`$-span of the matrices $`R_x(g)`$ is nondegenerate, and, for every $`g\in G`$,

```math
\mathrm{tr}R_x(g^{\mathsf c})=\alpha(g)^m\mathrm{tr}R_x(g^{-1}),\qquad m=\max(t-1,0).
```

Here nondegeneracy means that a matrix $`M`$ in that span is zero whenever $`\mathrm{tr}(M R_x(g))=0`$ for every $`g\in G`$. Regard each $`X_j`$ as a constant family in $`B`$, and write $`T(g)`$ for the family $`x\mapsto\mathrm{tr}R_x(g)`$ viewed as constant polynomials. Put $`Q_j(Z)=(Z-1)e_j(Z)`$. For $`a,b,g\in G`$ and $`j\in K`$, define $`\Delta_j(a,b;g)\in B`$ by

```math
\Delta_j(a,b;g)(x)=\mathrm{tr}\bigl((R_x(a)-I)R_x(g)\bigr)-X_j\mathrm{tr}\bigl(Q_j(R_x(b))R_x(g)\bigr),
```

where the trace values are embedded as constant polynomials and $`Q_j`$ is evaluated on the matrix via $`O\subseteq L`$. Assume that $`X_j\in S`$ for every $`j\in K`$, that the constant-polynomial family $`x\mapsto[Z^k]\det(ZI-R_x(g))`$ belongs to $`S`$ for every $`g\in G`$ and $`k\in\mathbb N`$, and that for every $`g\in G`$ one has $`pT(g)\in\mathcal J`$ and, for every $`j\in K`$, $`\Delta_j(\tau_j,\phi_j;g)\in\mathcal J`$.

Then the same trace-ideal conditions hold for the families $`\widetilde\tau,\widetilde\phi\colon K\times\{\mathrm{true},\mathrm{false}\}\to G`$ given by the original pair $`(\tau_j,\phi_j)`$ at $`(j,\mathrm{true})`$ and the pair $`(\tau_j^\flat,\phi_j^\flat)`$ at $`(j,\mathrm{false})`$. The variable and polynomial attached to either index $`(j,b)`$ are $`X_j`$ and $`e_j`$, via the projection $`(j,b)\mapsto j`$. In particular, for every $`g\in G`$ and $`(j,b)`$, $`\Delta_j(\widetilde\tau_{(j,b)},\widetilde\phi_{(j,b)};g)\in\mathcal J`$.

## Proof

The variable, characteristic-polynomial and $`pT(g)`$ memberships carry over directly because their formulas are independent of the two families of group elements. At $`(j,\mathrm{true})`$ the required local membership is the original one. Fix $`g\in G`$ and $`j\in K`$ for the false index, and put $`g_*=(g^{\mathsf c})^{-1}`$ and $`\lambda(h)=\alpha(h)^m`$ for $`h\in G`$. The map $`\lambda`$ is multiplicative. The invariance of the cyclotomic character under conjugation by $`\mathsf c`$ implies $`\lambda(h^{\mathsf c})=\lambda(h)`$.

For $`a\in G`$ and $`i\in\mathbb N`$, set $`z=a^{-i}g^{\mathsf c}`$. Since $`h\mapsto h^{\mathsf c}`$ is a group homomorphism and is involutive, we have $`z^{\mathsf c}=(a^\flat)^i g`$ and $`z^{-1}=g_*a^i`$. Apply the conjugate self-duality trace identity displayed above to $`z`$ for each $`x`$. Multiplicativity of $`R_x`$ and cyclicity of the matrix trace give $`\mathrm{tr}R_x(g_*a^i)=\mathrm{tr}R_x(a^i g_*)`$. Also, $`\lambda(z)=\lambda(z^{\mathsf c})=\lambda(g)\lambda(a^\flat)^i`$. Thus in $`B`$,

```math
T((a^\flat)^i g)=\lambda(g)\lambda(a^\flat)^i T(a^i g_*).
```

This includes $`T(g)=\lambda(g)T(g_*)`$ at $`i=0`$. Let $`c_i=[Z^i]Q_j(Z)`$ and sum over the finite support of $`Q_j`$. Expanding the matrix polynomial and using linearity of trace and $`R_x(b)^iR_x(h)=R_x(b^ih)`$ gives, for all $`a,b,h\in G`$,

```math
\Delta_j(a,b;h)=T(ah)-T(h)-X_j\sum_i c_iT(b^i h).
```

[The value of the inverse cyclotomic character at new places and their conjugate inverses](grh_cyc_inv_with_conj_inv.md) at $`(j,\mathrm{false})`$ gives $`\alpha(\tau_j^\flat)=1`$ and $`p\mid \alpha(\phi_j^\flat)^r-1`$ in $`O`$ for every $`r\in\mathbb N`$. Taking $`r=mi`$, choose $`d_i\in O`$ with $`\lambda(\phi_j^\flat)^i-1=p d_i`$. In the expansion of $`\Delta_j(\tau_j^\flat,\phi_j^\flat;g)`$, the trace identity contributes the common scalar $`\lambda(g)`$ to every term. The additional scalar for $`T(\tau_jg_*)`$ is $`\lambda(\tau_j^\flat)=1`$, and the additional scalar for $`T(\phi_j^i g_*)`$ is $`1+p d_i`$. Substitution and distribution therefore give

```math
\Delta_j(\tau_j^\flat,\phi_j^\flat;g)
=\lambda(g)\left(\Delta_j(\tau_j,\phi_j;g_*)-X_j\sum_i c_id_i\,pT(\phi_j^i g_*)\right).
```

The first term in parentheses lies in $`\mathcal J`$ by hypothesis at $`g_*`$. Each $`pT(\phi_j^i g_*)`$ lies in $`\mathcal J`$ by the hypothesis at $`\phi_j^i g_*`$. The coefficients $`c_i d_i`$ act through $`O\to S`$, so the finite sum belongs to $`\mathcal J`$. Multiplication by $`X_j`$ preserves membership since $`X_j\in S`$. Closure under subtraction and multiplication by the scalar $`\lambda(g)\in O`$ gives the required membership for the false index. This proves the local condition for every $`g`$ and both Boolean indices.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RibetElement.lean#L55-L70)

```lean
/-- Let τ_j, φ_j satisfy `IsNewPlaces` at level ℓ^ν and the u_x be conjugate self-dual
(`IsConjSelfDual`). If `IsTraceIdeal` holds for u, ℓ^ν, τ, φ, it still holds after
adding τ_j^{−c}, φ_j^{−c}, with the same variable for both copies of j. -/
lemma isTraceIdeal_withConjInv (hw : IsNewPlaces ν w τ φ) {S 𝒥 e} (hu : ∀ x, IsConjSelfDual t (u x))
  (h : IsTraceIdeal (S := S) (L := PadicAlgCl ℓ) 𝒥 (u · · |>.1) (ℓ ^ ν : ↑O) τ φ id e) :
  IsTraceIdeal 𝒥 (u · · |>.1) (ℓ ^ ν) (withConjInv τ) (withConjInv φ) (·.1) e :=
  h.imp_right (.imp_right fun k g ↦ (k g).imp_right fun a (j, b) ↦ b.rec (by
  have H h i x : (u x (withConjInv h (j, false) ^ i * g)).1.trace = cycInv ℓ _ O (withConjInv h (j,
    false) ^ i * g) ^ (t - 1) • (u x (h j ^ i * (conjGal g)⁻¹)).1.trace := by
    simpa [idOrConjInv, cycInv, trace_mul_comm _⁻¹, O.1.smul_def] using
      (hu x).trace_conj ((h j)⁻¹ ^ i * conjGal g)
  choose d hd using (hw.cycInv_withConjInv O (j, false)).2
  convert 𝒥.smul_of_tower_mem (cycInv ℓ _ O g ^ (t - 1))
    (sub_mem ((k (conjGal g)⁻¹).2 j) (𝒥.smul_mem ⟨_, h.1 j⟩ (sum_mem fun i _ ↦ 𝒥.smul_of_tower_mem
    (d ((t - 1) * i) * ((X - 1) * e j).coeff i) (k (φ j ^ i * (conjGal g)⁻¹)).1)))
  simp [*, Subalgebra.smul_def, ↓aeval_eq_sum_range, sum_mul, sub_mul, mul_sum, mul_sub,
    eq_add_of_sub_eq' (hd _), sub_sub, add_mul, mul_add, MvPolynomial.smul_eq_C_mul,
    by simpa [hw.cycInv_withConjInv, mul_pow, ← pow_mul'] using And.intro H (H τ <| Bool.toNat ·)]
  ac_rfl) (a j))
```
