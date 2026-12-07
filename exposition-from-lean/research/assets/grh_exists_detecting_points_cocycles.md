---
type: lemma
title: "A uniform finite detecting set for Tate-twisted cocycles unramified outside a prime"
status: draft
source:
  kind: note
depends_on: [grh_index_pow_at_places_le, grh_exists_detecting_points_hom, grh_class_number_le, grh_mem_selmer_module_iff]
uses_definitions: [grh_embedded_number_field, grh_the_prime, grh_cyclo_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_detecting_points_cocycles"
  module: "Lib.Cyclotomic.OddSha.OddShaBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/OddSha/OddShaBound.lean"
  lines: "19-57"
  statement_hash: "46e33e8cbcee"
  proof_hash: "2065ced6b9c4"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`N`$ be a nonzero natural number, and let $`E`$ be a number field with a specified embedding into $`\Omega`$ whose image is contained in $`\mathbb Q(\zeta_N)`$. Let $`\ell`$ be a prime and put $`G_E=\mathrm{Gal}(\Omega/E)`$, using the given embedding. There exists a finite subset $`s\subseteq G_E`$ such that for every $`y\in\mathbb N`$ with $`N\le y`$ and $`\ell\le y^2`$, one has $`|s|\le y^{20}`$.

The same $`s`$ has the following property. Let $`O`$ be a commutative discrete valuation ring of characteristic zero with a specified $`\mathbb Z_\ell`$-algebra structure, finite free over $`\mathbb Z_\ell`$ and with finite quotients by nonzero ideals. Let $`n,e\in\mathbb N`$ and set $`B=O/(\ell^nO)`$. Give $`B`$ the $`G_E`$-action by multiplication by the image of $`\chi_\ell(g)^{-e}`$, where $`\chi_\ell`$ is the $`\ell`$-adic cyclotomic character. Suppose $`z\colon G_E\to B`$ is locally constant for the Krull topology and satisfies

```math
z(gh)=z(g)+\chi_\ell(g)^{-e}z(h)\qquad(g,h\in G_E).
```

Assume also that for every finite place $`v`$ of $`E`$ with $`\ell\notin v`$, the function $`z`$ vanishes on the inertia subgroup associated with every valuation subring of $`\Omega`$ lying over $`v`$. If $`z(g)=0`$ for every $`g\in s`$, then $`z=0`$ as a function. Here the finite places are the nonzero prime ideals of the ring of integers, and $`B`$ is regarded as a rank-one coefficient module. The case $`n=0`$ uses the zero quotient $`O/O`$, and $`e=0`$ gives the trivial action.

## Proof

Put $`M=N\ell^2`$ and $`K=\mathbb Q(\zeta_M)`$. Since $`M\ge4`$, every embedding of $`K`$ into $`\mathbb C`$ sends $`\zeta_M`$ to a primitive $`M`$-th root of unity, which cannot be real. Thus $`K`$ is totally complex. Write $`H=\mathrm{Gal}(\Omega/K)`$, with its Krull topology, and let $`S`$ be the finite set of places of $`K`$ dividing $`\ell`$. The inclusion of the embedded image of $`E`$ in $`K`$ gives a homomorphism $`r\colon H\to G_E`$ that keeps the underlying automorphism of $`\Omega`$ unchanged. It is continuous by the continuity of a map intertwining Galois actions through a field embedding, applied to the identity embedding of $`\Omega`$. If $`f\colon G_E\to(\mathbb Z/M\mathbb Z)^\times`$ is the cyclotomic character modulo $`M`$, then $`r(H)=\ker f`$, since acting trivially on the $`M`$-th roots of unity is equivalent to fixing $`K`$.

Let $`d=[K:\mathbb Q]`$, let $`h_K`$ be the class number, and let $`J`$ be the index in the finite ideles of $`K`$ of the subgroup whose component at every $`w\in S`$ is an $`M`$-th power in $`K_w^\times`$. By the [index bound for finite ideles that are powers at specified places](grh_index_pow_at_places_le.md), $`J`$ is positive and $`J\le M^{2|S|+d}`$. The [existence of finite detecting points for locally constant Galois homomorphisms](grh_exists_detecting_points_hom.md), applied to $`H,K,S,M`$, supplies a finite index set $`I`$, elements $`b_i\in H`$, and integers $`m_i\ge2`$ with $`\prod_{i\in I}m_i\mid h_KJ`$. Its detection property says that a locally constant homomorphism from $`H`$ to an additive abelian group, killed pointwise by $`M`$ and vanishing on inertia at the chosen place of $`\Omega`$ above each finite place of $`K`$ outside $`S`$, is zero if it vanishes at every $`b_i`$.

For each $`u`$ in the image of $`f`$, choose $`a_u\in G_E`$ with $`f(a_u)=u`$. Take $`s`$ to be the union of these representatives and the elements $`r(b_i)`$ for $`i\in I`$. The representatives contribute at most $`\varphi(M)`$ elements. The cyclotomic degree formula gives $`d=\varphi(M)\le M`$. The degree identity $`\sum_{w\mid\ell}e(w/\ell)f(w/\ell)=d`$ gives $`|S|\le d`$ because every ramification index and residue degree in this sum is positive. The cyclotomic discriminant formula gives $`|\mathrm{disc}K|\le M^d`$ by dropping the denominator. Hence the [class number bound in terms of degree and discriminant](grh_class_number_le.md) and $`M\le2^M`$ give

```math
h_KJ\le (2^d M^d)^{d+1}M^{2|S|+d}
\le 2^{(M+1)d(d+1)+M(2|S|+d)}.
```

Since $`h_KJ>0`$, divisibility and $`m_i\ge2`$ give $`2^{|I|}\le\prod_{i\in I}m_i\le h_KJ`$. Comparing exponents yields

```math
|s|\le \varphi(M)+|I|
\le M+(M+1)M(M+1)+3M^2
= M^3+5M^2+2M\le M^4.
```

For the last inequality, $`2M\le M^2`$ and $`M+6\le M^2`$ for $`M\ge4`$. If $`N\le y`$ and $`\ell\le y^2`$, then $`M\le y^5`$, so $`|s|\le y^{20}`$.

Fix $`O,n,e`$ and consider the cocycles in the statement that vanish on $`s`$. Under the rank-one identification, the [description of membership in the Selmer module](grh_mem_selmer_module_iff.md) gives precisely the cocycle, inertia, and local constancy conditions used here, with the additional relation set empty. We prove by induction on $`k\in\mathbb N`$ that any such cocycle killed pointwise by $`\ell^k`$ is zero. This gives the assertion at $`k=n`$, since $`\ell^n`$ kills $`B`$. For $`k=0`$ the assertion follows because $`\ell^0=1`$. Suppose now that $`\ell^{k+1}z=0`$. The pointwise multiple $`Mz`$ satisfies the same cocycle, local constancy, inertia, and evaluation conditions. Since $`M`$ is divisible by $`\ell`$, we have $`\ell^k(Mz)=(M/\ell)\ell^{k+1}z=0`$. The induction hypothesis therefore gives $`Mz=0`$.

For every $`h\in H`$, the action of $`r(h)`$ on $`B`$ fixes every element killed by $`M`$. Indeed, write $`M=\ell^j u`$ with $`j\in\mathbb N`$ and $`\ell\nmid u`$ (which is possible since $`M=N\ell^2>0`$). Since $`h\in H`$, its inverse $`h^{-1}`$ also lies in $`H`$ and fixes the $`M`$-th roots of unity, hence also the $`\ell^j`$-th roots of unity because $`\ell^j\mid M`$. Therefore $`\chi_\ell(r(h))^{-1}=\chi_\ell(r(h^{-1}))\equiv 1\pmod{\ell^j}`$ in $`\mathbb Z_\ell`$. Since $`\chi_\ell(r(h))^{-1}-1`$ divides $`\chi_\ell(r(h))^{-e}-1`$, we have $`\ell^j\mid \chi_\ell(r(h))^{-e}-1`$ in $`\mathbb Z_\ell`$. Because $`\ell\nmid u`$, the integer $`u`$ is a unit in $`\mathbb Z_\ell`$, so $`M=\ell^j u`$ divides $`\ell^j`$ in $`\mathbb Z_\ell`$ and hence divides $`\chi_\ell(r(h))^{-e}-1`$ in $`\mathbb Z_\ell`$ and in $`O`$ via the $`\mathbb Z_\ell`$-algebra structure. Writing $`\chi_\ell(r(h))^{-e}-1=Mc`$ in $`O`$ with $`c\in O`$, any $`b\in B`$ with $`Mb=0`$ satisfies $`(\chi_\ell(r(h))^{-e}-1)b=c(Mb)=0`$, so $`\chi_\ell(r(h))^{-e}b=b`$. Since $`Mz=0`$, the cocycle identity now gives

```math
z(r(h_1h_2))=z(r(h_1))+z(r(h_2))\qquad(h_1,h_2\in H).
```

Thus $`z\circ r`$ is a locally constant homomorphism killed by $`M`$.

To check its inertia condition, take $`w\notin S`$ and the chosen valuation subring $`A`$ of $`\Omega`$ over $`w`$. The valuation of $`\ell`$ at $`A`$ is not less than $`1`$, since $`\ell\notin w`$. Since a valuation subring lies over the induced place on the base field, $`A`$ lies over the rational place below $`w`$, and by the finite place of the intermediate field below a valuation subring it lies over a finite place $`v`$ of $`E`$ above that rational place. The same valuation criterion, valuation below one for natural numbers at a finite place, gives $`\ell\notin v`$. An element of the inertia group of $`A`$ in $`H`$ maps under $`r`$ into the inertia group of $`A`$ in $`G_E`$, because the underlying automorphism of $`\Omega`$, and hence its action on $`A`$ and the residue field, is unchanged. Therefore $`z\circ r`$ vanishes on the required inertia group. It also vanishes at each $`b_i`$ by the choice of $`s`$. The detection property of $`I`$ gives $`z\circ r=0`$.

Finally, given $`g\in G_E`$, put $`a=a_{f(g)}`$. Then $`ga^{-1}\in\ker f=r(H)`$, so $`z(ga^{-1})=0`$. Also $`z(a)=0`$ since $`a\in s`$. Applying the cocycle identity to $`g=(ga^{-1})a`$ gives $`z(g)=0`$. This completes the induction and proves detection by the same set $`s`$ for all the indicated coefficients and twists.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/OddSha/OddShaBound.lean#L19-L57)

```lean
/-- For E ⊆ ℚ(ζ_N) and l prime, some finite s ⊆ G_E, with #s ≤ y²⁰ whenever N ≤ y and l ≤ y²,
detects the locally constant O/lⁿ(−e)-valued cocycles unramified off l, for all n, e and O
with `PadicIntegerRing` O l. -/
lemma exists_detecting_points_cocycles {N E} [NeZero N] [Field E] [EmbeddedNumberField E] (h : ∀ x,
  algebraMap E Ω x ∈ cycloField N) l [ThePrime l] : ∃ s : Finset _, (∀ y, N ≤ y → l ≤ y ^ 2 →
  s.card ≤ y ^ 20) ∧ ∀ {O} [CommRing O] [PadicIntegerRing O l] {n e}, ∀ z ∈ selmerModule (tateTwist
  l E O e) (placesDividing E l) ∅ (QuotSpan (l ^ n : O)), (∀ g ∈ s, z g = 0) → z = 0 := by
  set M := N * l ^ 2 with hM
  let r (g : cycloGalGroup M) :=
    {g.1 with commutes' := (h · ⟨_, cycCharMod_eq_one_of_dvd ⟨_, hM⟩ g.2⟩)}
  let f := cycCharMod (Γ := Gal(Ω/E)) Ω M
  have : 2 < M := by nlinarith [pos N, (Fact.out : 1 < l)]
  obtain ⟨⟨i, j⟩, _⟩ := index_pow_at_places_le M (placesDividing (cycloField M) l),
    isTotallyComplex (cycloField M) this
  choose ι _ b m hm hh H using exists_detecting_points_hom (cycloGalGroup M) _ M i
  refine ⟨.image (Sum.elim (invFun f) (r ∘ b)) .univ, fun y a c ↦ Finset.card_image_le.trans ?_,
    @fun O _ _ n _ z s t ↦
    (fun k (h : l ^ k • z = 0) ↦ ?_) n (funext₂ (by simp [↓nsmul_quot_eq_zero]))⟩
  · have d {p : Ideal ℤ} [p.IsMaximal] (h : p ≠ ⊥) : (IsDedekindDomain.primesOverFinset p
        (NumberField.RingOfIntegers (cycloField M))).card ≤ Module.finrank ℚ (cycloField M) := by
      rw [← NumberField.RingOfIntegers.rank, ← sum_ramification_inertia_eq_finrank p,
        ← Set.ncard_coe_finset, IsDedekindDomain.coe_primesOverFinset h, ← Nat.card_coe_set_eq,
        Nat.card_eq_fintype_card, Fintype.card_eq_sum_ones]
      exact Finset.sum_le_sum fun q _ ↦ mul_pos (ramificationIdx_pos ..) (inertiaDeg_pos ..)
    apply Nat.le_of_dvd at hh
    grw [classNumber_le, j, natAbs_discr M, Nat.div_le_self, M.lt_two_pow_self.le, ← hm,
      Set.ncard_congr' (.trans (.subtypeEquivRight (by simp [placesDividing]))
      (equivPrimesOver _ (p := span {(l : ℤ)}) _)), ← IsDedekindDomain.coe_primesOverFinset] at hh
    simp [← pow_mul, ← pow_add, pow_le_pow_iff_right₀] at *
    grw [d, finrank M, Nat.totient_le, hM, a, c] at *
    nlinarith [Nat.zero_le (y ^ 15)]
    all_goals first | omega | simp [ne, NumberField.classNumber, Ne.pos, i]
  induction' k with _ ih generalizing z <;> ext1 g; simp [↓← h]
  replace h := ih _ (nsmul_mem s M) (by simp [t · ·]) (by grind)
  obtain ⟨A, u, -, c⟩ := (mem_selmerModule_iff.1 s).imp_left fun m x y ↦ (m (r x) y).trans (congrArg
    _ (by simpa [cycPowDirichlet, tateTwist, -map_inv] using! (cycPowDirichlet_smul_eq_self (O :=
    O) (ψ := 1) (cycCharMod_eq_one_of_dvd (one_mul M).dvd x⁻¹.2) congr($h y)).1))
  erw [← div_mul_cancel g, A ⟨(g / _).restrictScalars _, f.div_mem_ker_iff.2 _⟩, t (invFun f (f g)),
    congrFun ((@H _ _ (z <| r ·) (c.comp_continuous (continuous_of_equivariant_emb 1)) (A · <| r ·)
    congr($h ∘ r) (FinPlace.isPlaceOver_placeOver · |> fun o k y a ↦ u (r y) (o.isPlaceOver_below
    (K := ℚ).exists_above.imp fun w ⟨p, _⟩ ↦ ⟨k ∘ o.valuation_natCast_lt_one_iff.1 ∘
    p.valuation_natCast_lt_one_iff.2, _, p, a⟩))).2 (by simp [t]))] <;> simp [invFun_eq]
```
