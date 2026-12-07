---
type: lemma
title: "Inverse cyclotomic character at new places and their conjugate inverses"
status: draft
source:
  kind: note
depends_on: [grh_cyc_char_eq_one_of_mem_inertia_above]
uses_definitions: [grh_is_new_places, grh_coeff_ring, grh_with_conj_inv, grh_id_or_conj_inv, grh_tame_generator, grh_fin_place, grh_inertia_above, grh_cyc_inv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsNewPlaces.cycInv_withConjInv"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "178-185"
  statement_hash: "ff1257a1ffd1"
  proof_hash: "94008f7776ec"
---

## Statement

Let $`\ell`$ be a prime, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E_1`$ be a CM number field with a chosen embedding into $`\Omega`$ that contains a primitive $`5040`$-th root of unity. Write $`G=\mathrm{Gal}(\Omega/E_1)`$, and let $`c\in\mathrm{Gal}(\Omega/\mathbb Q)`$ be the chosen complex conjugation. Let $`J`$ be any index set and $`\nu\in\mathbb N`$. Let $`w:J\to\Sigma_f`$ be a family of finite places of $`E_1`$, viewed as nonzero prime ideals of the ring of integers of $`E_1`$, and let $`\tau,\varphi:J\to G`$. Assume that for every $`j\in J`$, the prime ideal $`w_j`$ does not contain $`\ell`$, the element $`\varphi_j`$ fixes every $`\ell^\nu`$-th root of unity in $`\Omega`$, and there is a valuation subring $`A`$ of $`\Omega`$ lying over $`w_j`$ whose [chosen tame inertia generator](../definitions/grh_tame_generator.md) $`\tau_A`$ has image $`\tau_j`$ in $`G`$.

Let $`O`$ be the ring of integers of any finite Galois extension of $`\mathbb Q_\ell`$ inside the fixed $`\ell`$-adic algebraic closure. Write $`\iota:\mathbb Z_\ell\to O`$ for its structure map and $`\chi:G\to\mathbb Z_\ell^\times`$ for the $`\ell`$-adic cyclotomic character. Let $`\chi_{\ell,O}^{-1}(g)=\iota(\chi(g)^{-1})`$ be the inverse $`\ell`$-adic cyclotomic character with values in $`O`$, viewing the inverse unit as an element of $`\mathbb Z_\ell`$. For a family $`a:J\to G`$ and $`k=(j,b)\in J\times\{\mathrm{false},\mathrm{true}\}`$, set
```math
a_k^*=\begin{cases}
a_j & \text{if }b=\mathrm{true},\\
(ca_jc)^{-1} & \text{if }b=\mathrm{false}.
\end{cases}
```
Then for every such $`k`$,
```math
\chi_{\ell,O}^{-1}(\tau_k^*)=1
\quad\text{and}\quad
\forall e\in\mathbb N,\qquad
(\ell\cdot 1_O)^\nu\mid \chi_{\ell,O}^{-1}(\varphi_k^*)^e-1
\quad\text{in }O.
```

## Proof

Fix $`O`$ and $`k=(j,b)`$. By hypothesis, $`\tau_j`$ is the image in $`G`$ of the chosen tame generator at a valuation subring $`A`$ lying over $`w_j`$. The generator belongs to the inertia group at $`A`$ by definition. Since $`w_j`$ does not contain $`\ell`$, this puts $`\tau_j`$ in the union of the inertia groups $`\bigcup_{A\mid S}I_A`$ above the complement $`S`$ of the set $`\{w\mid\ell\}`$ of finite places of $`E_1`$ dividing $`\ell`$. Since the $`\ell`$-adic cyclotomic character is trivial on inertia at places away from $`\ell`$, $`\chi(\tau_j)=1`$. If $`b=\mathrm{true}`$, then $`\chi(\tau_k^*)=\chi(\tau_j)=1`$. If $`b=\mathrm{false}`$, then the invariance of $`\chi`$ under conjugation by $`c`$ and preservation of inverses give $`\chi(\tau_k^*)=\chi(c\tau_jc)^{-1}=\chi(\tau_j)^{-1}=1`$. Applying $`\iota`$ to the inverse of this unit gives $`\chi_{\ell,O}^{-1}(\tau_k^*)=1`$.

Let $`\chi_\nu:G\to(\mathbb Z/\ell^\nu\mathbb Z)^\times`$ be the cyclotomic character modulo $`\ell^\nu`$. By the reduction of the $`\ell`$-adic cyclotomic character modulo $`\ell^\nu`$, it is the composition of $`\chi`$ with reduction on units. Thus the invariance of $`\chi`$ under conjugation by $`c`$ implies $`\chi_\nu(cgc)=\chi_\nu(g)`$ for every $`g\in G`$. The hypothesis on $`\varphi_j`$ gives $`\chi_\nu(\varphi_j)=1`$. If $`b=\mathrm{true}`$, this is $`\chi_\nu(\varphi_k^*)=1`$. If $`b=\mathrm{false}`$, then $`\chi_\nu(\varphi_k^*)=\chi_\nu(c\varphi_jc)^{-1}=1`$.

Now fix $`e\in\mathbb N`$ and put $`\sigma=((\varphi_k^*)^{-1})^e`$. Since $`\chi_\nu`$ is a homomorphism, $`\chi_\nu(\sigma)=1`$. Applying the divisibility criterion for $`\chi(\sigma)-q`$ by $`\ell^\nu`$ with $`q=1`$ gives $`(\ell\cdot 1_{\mathbb Z_\ell})^\nu\mid\chi(\sigma)-1`$ in $`\mathbb Z_\ell`$, where the character value is viewed in the ring. The homomorphism property of $`\chi`$ gives $`\chi(\sigma)=(\chi(\varphi_k^*)^{-1})^e`$. Applying the ring homomorphism $`\iota`$ to the divisibility relation preserves divisibility and yields the claim, since $`\iota`$ preserves natural numbers, powers, and subtraction. This also covers $`\nu=0`$, when the divisor is $`1`$, and $`e=0`$, when the difference is $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/Corepresentable.lean#L178-L185)

```lean
lemma IsNewPlaces.cycInv_withConjInv {w : J → FinPlace E₁} {τ φ : J → Gal(Ω/E₁)} (hw :
  IsNewPlaces ν w τ φ) (O : CoeffRing ℓ) k : cycInv ℓ _ O (withConjInv τ k) = 1 ∧ ∀ e, (ℓ ^ ν :
  ↑O) ∣ cycInv ℓ _ O (withConjInv φ k) ^ e - 1 := ⟨by
  cases hk : k.2 <;> simp [idOrConjInv, cycInv, hk,
    cycChar_eq_one_of_mem_inertiaAbove (g := τ k.1) (by grind [inertiaAbove, hw k.1])], fun e ↦ by
  simpa using! map_dvd (algebraMap _ O) ((pow_dvd_cycChar_sub_iff (σ := (withConjInv ..)⁻¹ ^ e) ν).2
    (by
      cases hk : k.2 <;> simp_all [idOrConjInv, IsNewPlaces, cycCharMod_prime_pow_eq]))⟩
```
