---
type: lemma
title: "Existence of a Jacobi family with Stickelberger orders"
status: draft
source:
  kind: note
depends_on: [grh_smul_gauss_sum, grh_stickelberger, grh_is_of_fin_order_of_norm_eq_one, grh_sum_floor_diff]
uses_definitions: [grh_ord_rat, grh_floor_diff, grh_of_ne_zero, grh_root_pow_hom, grh_closure_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_jacobi_family"
  module: "Lib.Cyclotomic.Stickelberger.GaussSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Stickelberger/GaussSums.lean"
  lines: "96-138"
  statement_hash: "fd044137d237"
  proof_hash: "ed36f0115522"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$. For a valuation subring $`A`$ of $`\Omega`$, write $`\lvert\cdot\rvert_A`$ for its multiplicative valuation and $`\mathfrak m_A`$ for its maximal ideal. Let $`p`$ be a natural prime, let $`B`$ be a valuation subring of $`\Omega`$ with $`\lvert p\rvert_B<1`$, and let $`c\in\mathbb N`$. Write $`\mathrm{ord}_B`$ for the [rational-valued order](../definitions/grh_ord_rat.md) at $`B`$ normalized over $`\mathbb Q`$, so that $`\mathrm{ord}_B(p)=1`$. For $`x\in\mathbb Q/\mathbb Z`$, let $`\{x\}`$ be its unique rational representative in $`[0,1)`$ and write $`D_c(x)`$ for the [difference of floors](../definitions/grh_floor_diff.md)

```math
D_c(x)=\lfloor c\{x\}\rfloor-\lfloor c\{-x\}\rfloor.
```

For each positive natural number $`d`$, write $`\iota_d:\mathbb Z/d\mathbb Z\to\mathbb Q/\mathbb Z`$ for the embedding $`\bar k\mapsto k/d+\mathbb Z`$, and let $`\bar\chi_d`$ denote the cyclotomic character modulo $`d`$ of $`\mathrm{Gal}(\Omega/\mathbb Q)`$, which gives the action on the $`d`$-th roots of unity.

There exists a function $`J:\mathbb Q/\mathbb Z\to\Omega^\times`$ such that for every positive natural number $`M`$ with $`p\equiv1\pmod M`$ and every $`x\in\mathbb Q/\mathbb Z`$ with $`Mx=0`$, all of the following hold.

1. For every positive natural number $`r`$ with $`r\mid M`$ and $`\gcd(c,r)=1`$, the element

   $`\displaystyle \frac{\displaystyle\prod_{b\in\mathbb Z/r\mathbb Z}J(x+\iota_r(b))}{J(rx)}`$

   is a root of unity.
2. For every $`\sigma\in\mathrm{Gal}(\Omega/\mathbb Q)`$ and $`a\in\mathbb N`$ whose residue class modulo $`M`$ is the underlying class of $`\bar\chi_M(\sigma)`$, one has $`\sigma(J(x))=J(ax)`$.
3. For every valuation subring $`A`$ of $`\Omega`$ with $`\lvert p\rvert_A=1`$, one has $`\lvert J(x)\rvert_A=1`$.
4. One has $`\mathrm{ord}_B(J(x))=D_c(x)`$, with the integer on the right viewed as a rational number.
5. For every field embedding $`\tau:\Omega\to\mathbb C`$, one has $`|\tau(J(x))|=1`$.
6. For every natural prime $`q`$, every valuation subring $`A`$ of $`\Omega`$, and every $`b\in\mathbb Q/\mathbb Z`$, if $`qb=0`$, $`q\mid p-1`$, and $`\lvert q\rvert_A<1`$, then $`J(x+b)/J(x)\in1+\mathfrak m_A`$.

## Proof

Put $`n=p-1`$, which is positive, and let $`T_n`$ be the subgroup of $`\mathbb Q/\mathbb Z`$ killed by $`n`$. Choose primitive roots of unity of orders $`p`$ and $`n`$ in $`\Omega`$. The first gives a primitive additive character $`\psi`$ of $`\mathbb F_p`$. Choose a multiplicative character of order $`n`$ on $`\mathbb F_p^\times`$. Concretely, if $`\gamma`$ generates the cyclic group $`\mathbb F_p^\times`$ and $`\zeta_n`$ is the chosen primitive $`n`$-th root, use $`\gamma^k\mapsto\zeta_n^k`$. Denote its $`t`$-th power by $`\lambda_t`$ for $`t\in\mathbb Z/n\mathbb Z`$, extending each character by zero at zero, including the trivial character. The map $`t\mapsto\lambda_t`$ is an additive character into the multiplicative character group, with the group law there given by multiplication. It is primitive because for every nonzero $`t`$, the shifted character $`s\mapsto\lambda_{ts}`$ takes the nonidentity value $`\lambda_t`$ at $`s=1`$.

For each $`t\in\mathbb Z/n\mathbb Z`$, set

```math
G(t)=\sum_{u\in\mathbb F_p^\times}\lambda_t(u)\psi(u).
```

This is an algebraic integer since its summands are roots of unity. The sum of $`\psi`$ over $`\mathbb F_p`$ is zero, since translating by an element where $`\psi`$ is different from $`1`$ multiplies the sum by that value while leaving it unchanged. Thus $`G(0)=-1`$. For $`t\ne0`$, multiply $`G(t)`$ by the algebraic integer $`\sum_{v\in\mathbb F_p^\times}\lambda_t(v)^{-1}\psi(-v)`$. Substituting $`u=wv`$ in the double sum gives

```math
\sum_{w\in\mathbb F_p^\times}\lambda_t(w)\sum_{v\in\mathbb F_p^\times}\psi((w-1)v).
```

The inner sum is $`p-1`$ at $`w=1`$ and $`-1`$ elsewhere, by the additive character sum just proved. The sum of $`\lambda_t`$ over $`\mathbb F_p^\times`$ is zero, since multiplication by an element where $`\lambda_t`$ is different from $`1`$ leaves the sum unchanged and multiplies it by that value. The displayed expression is therefore $`p`$. This proves that every $`G(t)`$ is nonzero and divides $`p`$ in the ring of algebraic integers. Algebraic integers belong to every valuation subring of $`\Omega`$, since images of ring-of-integers elements lie in every valuation subring. If $`\lvert p\rvert_A=1`$, both factors in the divisibility relation have valuation at most $`1`$, and their product has valuation $`1`$. Hence $`\lvert G(t)\rvert_A=1`$ for every $`t`$ at such an $`A`$.

Apply the [weak Stickelberger theorem](grh_stickelberger.md) at $`B`$ to these Gauss sums. Its coprimality hypothesis holds because $`\gcd(p,n)=1`$. It gives an injective additive map $`S:\mathbb Z/n\mathbb Z\to\mathbb Q/\mathbb Z`$ satisfying $`\mathrm{ord}_B(G(t))=\{S(t)\}`$ for every $`t`$. Its image lies in $`T_n`$ and has $`n`$ elements. Since the elements of $`T_n`$ are exactly the classes of $`k/n`$ for $`0\le k< n`$, $`S`$ is a bijection onto $`T_n`$. Define

```math
F(t)=\frac{G(t)^c}{G(ct)},\qquad J(S(t))=\frac{F(t)}{F(-t)},
```

and set $`J(x)=1`$ off $`T_n`$. Every $`M`$ in the statement divides $`n`$, so each $`x`$ killed by such an $`M`$ lies in $`T_n`$. The valuation identity for $`G(t)`$ at places with $`\lvert p\rvert_A=1`$ gives the same identity for $`F(t)`$ and $`J(x)`$. At $`B`$, additivity of the order and the identity $`S(ct)=cS(t)`$ give

```math
\mathrm{ord}_B(F(t))=c\{S(t)\}-\{cS(t)\}=\lfloor c\{S(t)\}\rfloor.
```

Indeed, $`\{cS(t)\}`$ is the fractional part of $`c\{S(t)\}`$. Subtracting this order formula at $`-t`$ proves $`\mathrm{ord}_B(J(x))=D_c(x)`$.

For a Galois automorphism $`\sigma`$, let $`u`$ be the underlying residue class of $`\bar\chi_n(\sigma)`$. By the [Galois action on a family of nonzero Gauss sums](grh_smul_gauss_sum.md) there is a homomorphism $`K_\sigma:\mathbb Z/n\mathbb Z\to\Omega^\times`$ satisfying $`\sigma(G(t))=K_\sigma(t)G(ut)`$. Since $`K_\sigma(ct)=K_\sigma(t)^c`$, these factors cancel in the quotient defining $`F`$, giving $`\sigma(F(t))=F(ut)`$ and then $`\sigma(J(S(t)))=J(S(ut))`$. If $`M\mid n`$, an integer representing $`u`$ acts on the $`M`$-th roots of unity by the same power as any representative $`a`$ of $`\bar\chi_M(\sigma)`$. Evaluation on a primitive $`M`$-th root shows that the representatives agree modulo $`M`$. They therefore act identically on an $`x`$ killed by $`M`$. This proves the claimed equivariance.

Fix an embedding $`\tau:\Omega\to\mathbb C`$. Since embeddings that agree on the base field differ by a Galois action, applied to $`\tau`$ and its complex conjugate, there is a Galois automorphism $`g`$ with $`\tau(gz)=\overline{\tau(z)}`$ for every $`z\in\Omega`$. The two embeddings agree on $`\mathbb Q`$, as required there. Since the cyclotomic character sends complex conjugation to minus one, the cyclotomic class of $`g`$ modulo $`n`$ is $`-1`$. The transformation formula for $`F`$ gives $`\tau(F(-t))=\overline{\tau(F(t))}`$. Their quotient has absolute value $`1`$, as desired.

For the principal-unit assertion, suppose $`q`$ is prime, $`qb=0`$, $`q\mid n`$, and $`\lvert q\rvert_A<1`$. Then $`b=S(s)`$ for a unique $`s\in\mathbb Z/n\mathbb Z`$, and injectivity of $`S`$ gives $`qs=0`$. Since $`q`$ is coprime to $`p`$, we get $`\lvert p\rvert_A=1`$. For every $`u\in\mathbb F_p^\times`$, one has $`\lambda_s(u)^q=1`$, so $`\lambda_s(u)`$ reduces to $`1`$ at $`A`$ by the reduction of a $`q`$th root of unity at a valuation above $`q`$. The identity $`\lambda_{t+s}(u)=\lambda_t(u)\lambda_s(u)`$ now gives $`G(t+s)\equiv G(t)\pmod{\mathfrak m_A}`$ term by term. Both Gauss sums are units of $`A`$, so $`G(t+s)/G(t)`$ belongs to $`1+\mathfrak m_A`$. The same argument applies at any base index with any shift killed by $`q`$, in particular with shifts $`cs`$, $`-s`$, and $`-cs`$. Applying these congruences to the quotients defining $`F`$ and $`J`$ gives $`J(x+b)/J(x)\in1+\mathfrak m_A`$, since the principal units form a subgroup.

Finally, take $`r\mid M`$ with $`r>0`$ and $`\gcd(c,r)=1`$, and denote the product quotient in assertion 1 by $`P`$. Each argument of $`J`$ in $`P`$ is killed by $`M`$, so all complex embeddings send $`P`$ to elements of absolute value $`1`$. Also $`\lvert P\rvert_A=1`$ whenever $`\lvert p\rvert_A=1`$. For any remaining valuation subring $`A`$, the algebraic integer $`p`$ has $`\lvert p\rvert_A<1`$. By the description of the finite place of $`\mathbb Q`$ associated to $`p`$, both $`A`$ and $`B`$ lie over the rational prime place at $`p`$. By Galois transitivity on valuation subrings above a finite place, there is a Galois automorphism $`g`$ with $`A=gB`$. To identify the [rational-valued order](../definitions/grh_ord_rat.md) at any valuation subring $`C`$ of $`\Omega`$ with $`\lvert p\rvert_C<1`$, take $`z\in\Omega^\times`$ and choose a number field $`L\subseteq\Omega`$ containing $`z`$. Since $`C`$ contains $`\mathbb Z`$ and is integrally closed in $`\Omega`$, we have $`\mathcal O_L\subseteq C\cap L`$, and $`\mathfrak w=\mathfrak m_C\cap\mathcal O_L`$ is a nonzero prime ideal of $`\mathcal O_L`$ containing $`p`$, so $`C\cap L=\mathcal O_{L,\mathfrak w}`$. Let $`v_{\mathfrak w}\colon L^\times\to\mathbb Z`$ be the normalized $`\mathfrak w`$-adic additive valuation on $`L^\times`$, and set $`f_C(z)=v_{\mathfrak w}(z)/v_{\mathfrak w}(p)\in\mathbb Q`$ (where $`v_{\mathfrak w}(p)=e(\mathfrak w/p)\ge1`$). Passing to a larger number field $`L'\subseteq\Omega`$ with $`\mathfrak w'=\mathfrak m_C\cap\mathcal O_{L'}`$ multiplies both numerator and denominator by the ramification index $`e(\mathfrak w'/\mathfrak w)\ge1`$, so comparing two choices inside their compositum shows that $`f_C(z)`$ is independent of $`L`$. Computing products in a common number field shows that $`f_C\colon\Omega^\times\to\mathbb Q`$ is an additive homomorphism. Moreover, $`C\cap\mathbb Q=\mathbb Z_{(p)}`$, so an element $`\pi\in\mathbb Q^\times`$ is a uniformiser for $`C`$ if and only if $`\lvert\pi\rvert_C=\lvert p\rvert_C`$. Writing $`z`$ and $`p`$ in terms of a uniformiser $`\varpi_{\mathfrak w}`$ of $`\mathcal O_{L,\mathfrak w}`$ (which satisfies $`\lvert\varpi_{\mathfrak w}\rvert_C<1`$) shows that for every such $`\pi`$, $`n\in\mathbb N`$, and $`a\in\mathbb Z`$, $`\lvert z\rvert_C^n=\lvert\pi\rvert_C^a`$ holds if and only if $`n\,v_{\mathfrak w}(z)=a\,v_{\mathfrak w}(p)`$, i.e. $`n\,f_C(z)=a`$. Hence $`f_C`$ witnesses the defining condition of $`\mathrm{ord}_C`$. Conversely, taking $`\pi=p`$ and $`n=v_{\mathfrak w}(p)`$ in that condition forces $`v_{\mathfrak w}(p)\mathrm{ord}_C(z)=v_{\mathfrak w}(z)`$, so $`\mathrm{ord}_C=f_C`$. In particular, because $`v_{\mathfrak w}(p)>0`$, we have $`\mathrm{ord}_C(z)\ge0`$ if and only if $`v_{\mathfrak w}(z)\ge0`$, which holds if and only if $`z\in\mathcal O_{L,\mathfrak w}=C\cap L`$, i.e. $`z\in C`$. Furthermore, for $`A=gB`$, the isomorphism $`g^{-1}\colon L\to g^{-1}(L)`$ carries $`\mathcal O_L`$ onto $`\mathcal O_{g^{-1}(L)}`$ and $`\mathfrak m_A\cap\mathcal O_L`$ onto $`\mathfrak m_B\cap\mathcal O_{g^{-1}(L)}`$ while fixing $`p`$, so it preserves the numerator and denominator valuations and yields $`\mathrm{ord}_A(z)=\mathrm{ord}_B(g^{-1}(z))`$ for all $`z\in\Omega^\times`$; in particular, $`\mathrm{ord}_A(P)=\mathrm{ord}_B(g^{-1}P)`$.

Choose a natural representative $`a`$ of the cyclotomic class of $`g^{-1}`$ modulo $`M`$. Since $`r\mid M`$, its reduction $`\bar a`$ modulo $`r`$ is a unit. Equivariance sends the numerator arguments to $`ax+\iota_r(\bar a b)`$ and the denominator argument to $`r(ax)`$. Hence

```math
\mathrm{ord}_B(g^{-1}P)=\sum_{b\in\mathbb Z/r\mathbb Z}D_c\bigl(ax+\iota_r(\bar a b)\bigr)-D_c\bigl(r(ax)\bigr)=0,
```

where the last equality is the [distribution of the floor difference over residue classes](grh_sum_floor_diff.md), using $`\gcd(c,r)=1`$ and the unit $`\bar a`$. Since the rational order at $`A`$ is nonnegative exactly on $`A`$, this implies $`P\in A`$. Thus $`P`$ belongs to every valuation subring of $`\Omega`$ and has absolute value $`1`$ in every complex embedding. [Kronecker's theorem for the algebraic closure of the rationals](grh_is_of_fin_order_of_norm_eq_one.md) therefore gives finite multiplicative order for $`P`$, which means that $`P`$ is a root of unity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Stickelberger/GaussSums.lean#L96-L138)

```lean
/-- Stickelberger: for B above p, some J : ℚ/ℤ → ℚ̄^× satisfies, if M ∣ p−1 and Mx = 0: σJ(x) =
J(cyc_M(σ)x); J(x) is a unit off p, of order `floorDiff` c x at B, of absolute value 1 in
all complex embeddings; J(x+b)/J(x) ≡ 1 above primes q ∣ p−1 if qb = 0; ∏_{b mod r}
J(x+b/r)/J(rx) is a root of unity for r ∣ M prime to c.

Known result: Stickelberger's factorisation of Gauss sums; Davenport–Hasse product relation. -/
lemma exists_jacobi_family : ∃ J : _ → _, ∀ {M} [NeZero M], p ≡ 1 [MOD M] → ∀ ⦃x⦄, M • x = 0 →
  (∀ r [NeZero r], r ∣ M → c.Coprime r → IsOfFinAddOrder (∑ b, J (x + ofZMod r b) - J (r • x))) ∧
  (∀ σ (a : ℕ), (cycCharMod Ω M σ).1 = a → galUnitsRep σ (J x) = J (a • x)) ∧ (∀ A : ClosurePlace,
  A.valuation p = 1 → A.valuation (J x).toMul.1 = 1) ∧ ordRat ℚ B (J x) = floorDiff c x ∧ (∀ τ :
  Ω →+* ℂ, ‖τ (J x).toMul.1‖ = 1) ∧ ∀ q [Fact q.Prime] A b, q • b = 0 → q ∣ p - 1 →
  A.valuation q < 1 → J (x + b) - J x ∈ principalUnits A := by
  let n := p.pred; have := of_pos hp.1.pred_pos
  have {m} [NeZero m] := (@HasEnoughRootsOfUnity.prim Ω _ m).choose_spec.toInteger_isPrimitiveRoot
  obtain ⟨hψ, ⟨χ, w⟩, cp, _, _, _, R⟩ := zmodChar_primitive_of_primitive_root p this, PSigma.mk _
    (zmodChar_primitive_of_primitive_root n (.iff_orderOf.2 (exists_mulChar_orderOf (ZMod p)
    (by aesop) this).choose_spec)), n.coprime_of_lt_prime out (p.pred_lt out) Fact.out,
    exists_rat_place_of_prime hp.1
  have := gaussSum_one_left (@hψ 1 out)
  have gn t := by_cases (by aesop) (Dvd.intro _ <| gaussSum_mul_gaussSum_eq_card (χ := χ t) · hψ)
  let G t := DiscreteUnits.ofNeZero _ (RingOfIntegers.ext.mt (ne_zero_of_dvd_ne_zero out (gn t)))
  have {A} h t : valuation A (G t).toMul.1 = 1 := (valuation_eq_one_iff ..).1
    (by_contra (h ∘ mem_centrePrime.1 ∘ (centrePrime ..).mem_of_dvd (gn t)))
  obtain ⟨⟨K, H⟩, S, hS, L⟩ := smul_gaussSum G (by tauto), stickelberger hB G (by tauto) hψ w cp
  have {x m} h d : x ∈ S.range := ((bijective_ofZMod_comp (by simp)).2 S).rec (fun _ e ↦ e ▸
    (·.of_comp (f := ofZMod _).bijective_of_finite.2.exists.1
    (exists_ofZMod (Submodule.torsionBy_le_torsionBy_of_dvd m _ d h)))) hS
  let j := c • G - G ∘ (c • ·)
  use (⇑S).extend (j - j ∘ (-·)) 0, fun hM ↦ forall₂_and.2 ((fun E ↦ ⟨?_, E⟩) fun _ h ↦ ?_)
  obtain ⟨t, ⟨⟩⟩ := this h hM.symm.dvd'
  simp_rw [← map_nsmul, hS.extend_apply]
  and_intros <;> intros; simp [j, H, (rootPowHom ..).2.1 ((map_cycCharMod_mul _ _ t).trans
    (by rw [cycCharMod_eq_iff_unitsRep.1 ‹_› (by simp_all), map_nsmul])), -nsmul_eq_mul]
  simp [*, j, valuationVia]; simp [floorDiff, map_nsmul, ← nsmul_eq_mul, ← L, j]
  obtain ⟨g, e⟩ := exists_smul_emb_eq Gal(Ω/ℚ) ‹_› (star ‹_›) (by bound)
  simp [e, -AlgEquiv.smul_def, (by simp [j, H, IsComplexConj.cycCharMod_eq_neg_one ⟨_, e⟩] :
    j (-t) = galUnitsRep g (j t))]
  obtain ⟨_, ⟨⟩⟩ := this ‹_› ‹_›
  have (t) s (_ : ‹ℕ› • s = 0) : G (t + s) - G t ∈ principalUnits ‹_› := show valuation _ _ < 1 by
    simp [*, valuationVia, (cp.symm.of_dvd_left ‹_›).valuation_eq_one]; exact mem_centrePrime (x :=
    (_ - _ : 𝓞 Ω)).1 (by simp [gaussSum, residue_eq_one_of_pow_prime_eq_one ‹_›, *,
      sum_eq_add_sum_units])
  simp_all [← map_add, ← eq_iff_sub_mem, add_comm, mul_add, mul_right_comm, j]
  rintro x _ r _ ⟨_, ⟨⟩⟩ k
  apply Units.isOfFinOrder_val.1 (isOfFinOrder_of_norm_eq_one (fun A ↦ (A.valuation_le_one
    p).eq_or_lt.rec ?_ ((fun h ↦ (h.ordRat_nonneg_iff _).1 ((h.exists_smul Gal(Ω/ℚ) (R B hB)).rec
    (by simp +contextual [← h.ordRat_smul ·, (E ..).1 _ _ zmod_eq_natCast_val, isUnit_cast_of_dvd,
    smul_comm (r * _), *, smul_comm r, sum_floorDiff k]))) ∘ R A)) ?_) <;> erw
    [toMul_sub] <;> simp +contextual [*, smul_comm]
```
