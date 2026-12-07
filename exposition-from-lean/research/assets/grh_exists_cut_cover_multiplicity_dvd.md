---
type: lemma
title: "A finite stable coset set with covering multiplicities dividing powers of q"
status: draft
source:
  kind: note
depends_on: [grh_cover_multiplicity_smul]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_cover_multiplicity, grh_is_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_cut_coverMultiplicity_dvd"
  module: "New.Seesaw.IntegralAsCosetSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IntegralAsCosetSum.lean"
  lines: "26-51"
  statement_hash: "088104aec3b0"
  proof_hash: "bec658a596be"
---

## Statement

Let $`E`$ be a CM number field equipped, at each infinite place, with a complex embedding inducing that place. Let $`\iota`$ be a finite index set and let $`G=G_f(E,\iota)`$ be the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the group of invertible $`\iota\times\iota`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$, where $`g^*`$ is the conjugate transpose for the CM involution. Let $`S,A,J\le G`$, with $`A`$ and $`J`$ level subgroups, meaning open subgroups contained in $`G\cap\mathrm{GL}_{\iota}(\widehat{\mathcal O}_E)`$. Assume $`J\le A`$.

Let $`D\subseteq G`$, let $`q\in\mathbb N`$, and let $`B\le G`$. Assume $`D`$ is compact. Let $`W\subseteq G`$ and assume $`A\le B`$. Suppose that for every $`x\in D`$, one has $`x\in B`$ and there exists $`n\in\mathbb N`$ such that $`(xux^{-1})^{q^n}\in A`$ for every $`u\in J`$. Suppose also that for every $`y\in W`$ there exists $`r\in S`$ with $`ry\in D`$.

For a finite subset $`T\subseteq G/J`$ and $`t\in G/J`$, write $`m_T(t)=\mathrm{mult}_{S,A}(T,t)`$ for the [cover multiplicity](../definitions/grh_cover_multiplicity.md), the natural cardinality of $`\{r(S\cap A):r\in S,\ r^{-1}t\in T\}`$, with value zero if this set is infinite. Here $`G/J`$ is the set of left cosets, with the action by left multiplication.

There exists a finite subset $`T\subseteq G/J`$ such that for every $`p\in S\cap A`$ and every $`t\in G/J`$, one has $`t\in T`$ if and only if $`pt\in T`$. For every $`x\in G`$ with $`xJ\in T`$, one has $`x\in B`$. For every $`y\in G`$ with $`yJ\in T`$ or $`y\in W`$, there exists $`j\in\mathbb N`$ such that $`m_T(yJ)\mid q^j`$ in $`\mathbb N`$.

## Proof

Let $`\pi:G\to G/J`$ be the coset map and put $`K=S\cap A`$. Choose a subset $`C\subseteq\pi(D)`$ containing exactly one point from each $`S`$-orbit that meets $`\pi(D)`$. Set $`T=KC`$, the set of all $`kc`$ with $`k\in K`$ and $`c\in C`$. Each such $`c`$ has the form $`dJ`$ for some $`d\in D`$, so $`T\subseteq\pi(AD)`$. The level $`A`$ is compact by compactness of level subgroups, and continuity of multiplication makes $`AD`$ compact. Since $`J`$ is open, a compact set meets only finitely many cosets of an open subgroup, so $`\pi(AD)`$ is finite. Thus $`T`$ is finite. Left multiplication by any $`p\in K`$ maps $`T`$ onto itself because $`pK=K`$. If $`yJ\in T`$, then $`yJ=kdJ`$ for some $`k\in K`$ and $`d\in D`$, so $`y=kdu`$ for some $`u\in J`$. All three factors lie in $`B`$, by $`K\le A\le B`$, the hypothesis on $`D`$, and $`J\le A`$. Hence $`y\in B`$.

Now fix $`y`$ with $`yJ\in T`$ or $`y\in W`$. In the first case $`yJ`$ lies in the orbit of a point of $`C`$. In the second case some $`r\in S`$ satisfies $`ry\in D`$, so the orbit of $`yJ`$ meets $`\pi(D)`$ and therefore contains a point of $`C`$. Write the unique point of $`C`$ in this orbit as $`t=xJ`$ with $`x\in D`$. For $`s\in S`$, the bijection $`rK\mapsto srK`$ carries the set counted by $`m_T(t)`$ onto the set counted by $`m_T(st)`$, since $`(sr)^{-1}(st)=r^{-1}t`$. This is the [invariance of cover multiplicity under left translation](grh_cover_multiplicity_smul.md). In particular, $`m_T(yJ)=m_T(t)`$.

Let $`H=\mathrm{Stab}_S(t)=S\cap xJx^{-1}`$ and $`L=H\cap K=H\cap A`$. The cosets counted by $`m_T(t)`$ are exactly the cosets $`hK`$ with $`h\in H`$. Indeed, if $`r^{-1}t=kc`$ with $`k\in K`$ and $`c\in C`$, then $`c`$ lies in the $`S`$-orbit of $`t`$, so $`c=t`$. It follows that $`rk\in H`$ and $`rK=(rk)K`$. Conversely, if $`h\in H`$, then $`h^{-1}t=t\in T`$. Two elements $`h,h'\in H`$ give the same coset modulo $`K`$ exactly when $`h^{-1}h'\in L`$. Thus the set being counted is in bijection with $`H/L`$.

The coset map $`hL\mapsto hA`$ injects $`H/L`$ into the image of $`xAx^{-1}`$ in $`G/A`$. Indeed, $`H\subseteq xAx^{-1}`$ by $`J\le A`$, and for $`h,h'\in H`$ equality of their cosets modulo $`A`$ is equivalent to $`h^{-1}h'\in H\cap A=L`$. The conjugate $`xAx^{-1}`$ is compact, and $`A`$ is open. Applying the finiteness of cosets met by a compact set again shows that $`H/L`$ is finite. Consequently $`m_T(t)=[H:L]`$ as an ordinary finite index.

Let $`N`$ be the kernel of the left action of $`H`$ on $`H/L`$. This is the normal core of $`L`$ in $`H`$, since it is the intersection of the stabilizers of all cosets $`hL`$. In particular $`N\le L`$, the stabilizer of $`L`$. The quotient $`Q=H/N`$ is finite because it embeds in the permutation group of the finite set $`H/L`$. Choose the exponent $`n`$ supplied by the hypothesis at $`x`$. For any $`h,c\in H`$, the element $`chc^{-1}`$ belongs to $`H\subseteq xJx^{-1}`$, so it has the form $`xux^{-1}`$ with $`u\in J`$. Hence $`ch^{q^n}c^{-1}=(chc^{-1})^{q^n}\in A`$. This power also belongs to $`H`$, so it lies in $`L`$. As this holds for every $`c\in H`$, one has $`h^{q^n}\in N`$. Thus every element of $`Q`$ has order dividing $`q^n`$.

For $`q\ge1`$, every prime $`\ell`$ dividing $`|Q|`$ is the order of an element of $`Q`$ by Cauchy's theorem. Then $`\ell\mid q^n`$, so $`\ell\mid q`$. If $`|Q|=1`$, take $`j=0`$. Otherwise, take $`j`$ to be the largest exponent in the prime factorization of $`|Q|`$. Each prime in that factorization occurs in $`q^j`$ with at least the required exponent, giving $`|Q|\mid q^j`$. For $`q=0`$, take $`j=1`$, since every natural number divides $`0=q^1`$. Finally, each fiber of the map $`H/N\to H/L`$, $`hN\mapsto hL`$, has cardinality $`[L:N]`$, by left translation from the fiber over $`L`$. Therefore $`[H:L]\mid |Q|`$. Combining the two divisibilities gives $`m_T(yJ)=m_T(t)=[H:L]\mid q^j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IntegralAsCosetSum.lean#L26-L51)

```lean
/-- Let J ≤ A be levels, A ≤ B, D ⊆ B compact, W ⊆ SD; each x ∈ D has n with (xux⁻¹)^{qⁿ} ∈ A
for all u ∈ J. Some finite (S ∩ A)-stable T ⊆ B/J has `coverMultiplicity` dividing a power of
q on T and on W. -/
lemma exists_cut_coverMultiplicity_dvd {S A J : Subgroup (Gf E ι)} [k : IsLevel A] [o : IsLevel J]
  (l : J ≤ A) {D q B} (cD : IsCompact D) {W : _ → _} (b : A ≤ B) (hD : ∀ x ∈ D, x ∈ B ∧ ∃ n,
  ∀ u ∈ J, (x * u * x⁻¹) ^ q ^ n ∈ A) (hW : ∀ x, W x → ∃ r ∈ S, r * x ∈ D) : ∃ T : Finset (_ ⧸ J),
  (∀ p : S, ↑p ∈ A → ∀ t, t ∈ T ↔ p • t ∈ T) ∧ (∀ ⦃x⦄, ↑x ∈ T → x ∈ B) ∧ ∀ x, ↑x ∈ T ∨ W x → ∃ j,
  coverMultiplicity S A T x ∣ q ^ j := ((mk '' D).exists_subset_bijOn (orbit S)).elim fun C ⟨hC, _,
  i, u⟩ ↦ (Finite.exists_finset (s := {t | ∃ p : S, ↑p ∈ A ∧ p⁻¹ • t ∈ C})
  ((finite_quotient_image_of_isCompact o.2 (k.isCompact.mul cD)).subset fun t ⟨p, h,
  a⟩ ↦ (hC a).elim fun d e ↦ ⟨_, ⟨p, h, d, e.1, rfl⟩, eq_inv_smul_iff.1 e.2⟩)).imp fun T m ↦ by
  simp_rw [m]
  use fun p _ _ ↦ (toPerm p).exists_congr (by simp_all [mul_mem_cancel_left, mul_smul]), fun x
    ⟨r, hr, h⟩ ↦ (hC h).elim fun d ⟨h, e⟩ ↦ by
    simpa [mul_mem_cancel_left, b hr, *] using b (l (QuotientGroup.eq.1 e)), fun y h ↦ ?_
  let ⟨_, ht, e⟩ := h.elim (fun ⟨r, h⟩ ↦ ⟨_, h.2, by simp⟩)
    (hW y · |>.elim fun r h ↦ u ⟨_, ⟨_, h.2, rfl⟩, orbit_smul (⟨r, h.1⟩ : S) (mk y)⟩)
  obtain ⟨⟨r, e⟩, x, hx, rfl⟩ := orbit_eq_iff.1 e.symm, hC ht
  have := FiniteIndex.mk (relIndex_comap_ne_zero S.subtype ((k.isCompact.smul (ConjAct.toConjAct
    x)).relIndex_ne_zero (K := MulAut.conj x • A) k.2) ∘ relIndex_eq_zero_of_le_right
    (K := stabilizer S (mk x)) fun r h ↦ ⟨_, l (QuotientGroup.eq.1 h.symm), by simp⟩)
  erw [← e, coverMultiplicity_smul, coverMultiplicity,
    (image_subset_iff.2 fun r h ↦ ?_).antisymm (b := orbit (stabilizer S
    (mk x)) (mk 1)) fun _ ⟨r, e⟩ ↦ ⟨_, (r * 1)⁻¹.2.symm.subst ((m _).2 ⟨1, by simpa⟩), e⟩,
    ← index_stabilizer, congr(($(stabilizer_quotient (A.comap _)).subgroupOf _).index)]
  exacts [.imp (fun _ ↦ (index_dvd_of_le (normalCore_le _)).trans) (isPGroup_iff_card_dvd_pow.1
    (Quot.ind fun b ↦ (hD x hx).2.imp fun n h ↦ (eq_one_iff _).2 fun c ↦ by
    simpa using! h _ (QuotientGroup.eq.1 (c * b * c⁻¹).2.symm))), ((m _).1 h).elim fun p ⟨_, e⟩ ↦
      ⟨⟨_, i (by rwa [mul_smul]) ht (by simp)⟩⁻¹, QuotientGroup.eq.2 (by simpa)⟩]
```
