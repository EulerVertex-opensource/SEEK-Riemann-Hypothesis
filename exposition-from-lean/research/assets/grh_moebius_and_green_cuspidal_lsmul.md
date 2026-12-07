---
type: lemma
title: "Hall Möbius and Green cuspidal values for scalar multiplication"
status: draft
source:
  kind: note
depends_on: [grh_green_cuspidal_mul_const_one]
uses_definitions: [grh_moebius, grh_hall_green_cuspidal, grh_brauer_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "moebius_and_greenCuspidal_lsmul"
  module: "Lib.LocalGL.Green.CuspidalAtScalars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalAtScalars.lean"
  lines: "28-53"
  statement_hash: "7b0a0a1f5980"
  proof_hash: "223dd845403b"
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be a field with a $`k`$-algebra structure, and let $`F`$ be a finite field with a $`k`$-algebra structure. Fix a power basis of $`F`$ over $`k`$ with generator $`a`$. Let $`V`$ have compatible $`k`$- and $`F`$-vector space structures, with the $`k`$-action obtained by restriction of scalars, and assume that $`V`$ is finite-dimensional over both fields. For any function $`\eta:K\to\mathbb C`$, write $`\mu`$ for the [Möbius function of the Hall induction product](../definitions/grh_moebius.md) and $`C_\eta`$ for [Green's cuspidal class function](../definitions/grh_hall_green_cuspidal.md) attached to $`\eta`$.

Set $`Q=|F|`$, $`m=\dim_F V`$, and let $`g`$ be the $`k`$-linear endomorphism $`v\mapsto av`$. Write $`[g]`$ for its similarity class and let $`p\in k[X]`$ be the minimal polynomial of $`a`$ over $`k`$. Define

```math
N(X)=\prod_{i=0}^{m-1}(X-Q^i)\in\mathbb C[X],
```

Then both identities hold:

```math
\mu([g])=N(0),\qquad C_\eta([g])=-\left(\sum_{r\in\mathrm{Roots}_K(p)}\eta(r)\right)N'(1).
```

Here $`\mathrm{Roots}_K(p)`$ is the multiset of roots in $`K`$ of the image of $`p`$ under coefficient extension from $`k`$ to $`K`$, counted with multiplicity. The empty product is $`1`$ and the empty sum is $`0`$.

## Proof

A $`k`$-subspace stable under $`g`$ is stable under every polynomial in $`g`$, since it is closed under addition and multiplication by elements of $`k`$. The power basis expresses each element of $`F`$ as a polynomial in $`a`$ with coefficients in $`k`$. Multiplication by any such element is therefore a polynomial in $`g`$, so every $`g`$-stable $`k`$-subspace is an $`F`$-subspace. Conversely, every $`F`$-subspace is stable under $`g`$.

For each $`F`$-subspace $`W\le V`$, let $`g|_W`$ be the restriction to $`W`$, let $`\bar g_{V/W}`$ be the induced endomorphism on $`V/W`$, and put $`d_W=\dim_F W`$. Consider

```math
B(X)=\sum_{W\le_F V}\mu([\bar g_{V/W}])X^{d_W}.
```

This is a finite sum because $`V`$ is finite. The only summand of degree $`m`$ comes from $`W=V`$. Its coefficient is $`1`$, since $`\mu`$ takes the value $`1`$ on the zero-dimensional class of the endomorphism on $`V/V`$. Thus $`B`$ is monic of degree $`m`$, as is $`N`$.

Fix an integer $`j`$ with $`0\le j< m`$. The scalar $`Q^{j d_W}`$ counts the ordered $`j`$-tuples in $`W`$, because an $`F`$-basis of $`W`$ gives $`|W|=Q^{d_W}`$. For a tuple $`v\in V^j`$, let $`U(v)`$ be the $`F`$-span of its entries. Reordering the finite sum gives

```math
B(Q^j)=\sum_{v\in V^j}\ \sum_{U(v)\le W\le_F V}\mu([\bar g_{V/W}]).
```

For each tuple, put $`U=U(v)`$. Its dimension is at most $`j< m`$. The quotient map $`V\to V/U`$ intertwines the endomorphisms and gives a bijection from the $`F`$-subspaces $`W`$ containing $`U`$ to the $`F`$-subspaces $`T=W/U`$ of $`V/U`$. These are exactly the stable $`k`$-subspaces of $`\bar g_{V/U}`$ by the same power-basis argument. The canonical isomorphism $`(V/U)/T\cong V/W`$ intertwines the induced endomorphisms, so their similarity classes agree. This is the similarity of quotient endomorphisms under a surjective intertwining map. By the expression of the Hall product as a sum over invariant subspaces, the inner sum is consequently

```math
(\mathbf 1*\mu)([\bar g_{V/U}]),
```

where $`*`$ is the Hall induction product and $`\mathbf 1`$ is the constant-one function. The Hall ring is commutative and the Möbius function times the constant-one function is the induction identity: $`\mu*\mathbf 1=1_{\mathrm{Hall}}`$. The unit $`1_{\mathrm{Hall}}`$ is the constant-one function restricted to classes of dimension zero, so this evaluation vanishes because $`U`$ is proper. Hence $`B(Q^j)=0=N(Q^j)`$.

Since $`Q\ge2`$, the $`m`$ nodes $`Q^j`$ are distinct. If $`m>0`$, the leading terms of $`B`$ and $`N`$ cancel, so a nonzero $`B-N`$ would have degree at most $`m-1`$ and at least $`m`$ distinct roots. Thus $`B=N`$. If $`m=0`$, both polynomials are monic constants and the same equality holds. Evaluating at zero leaves only the term for $`W=0`$, which proves $`\mu([g])=N(0)`$.

Let $`s=\sum_{r\in\mathrm{Roots}_K(p)}\eta(r)`$ and let $`\beta_\eta`$ denote the [Brauer lift](../definitions/grh_brauer_lift.md). For every $`W`$, the restriction $`g|_W`$ is multiplication by $`a`$. Polynomial evaluation at $`g|_W`$ acts by multiplication by the corresponding polynomial evaluated at $`a`$, so $`p(g|_W)=0`$. The element $`a`$ is integral over $`k`$, and its minimal polynomial is monic and irreducible. Its degree is $`[F:k]>0`$ because $`a`$ generates $`F`$ over $`k`$. Writing $`\chi_{g|_W}\in k[X]`$ for the characteristic polynomial of $`g|_W`$ and applying the characteristic polynomial formula for an endomorphism with a nilpotent polynomial evaluation to $`p(g|_W)=0`$ gives

```math
\chi_{g|_W}=p^{d_W},
```

since $`\dim_k W=[F:k]d_W`$. Coefficient extension to $`K`$ preserves this power, and each root multiplicity is multiplied by $`d_W`$. For $`d_W=0`$ the characteristic polynomial is $`1`$ and the root multiset is empty. By the characteristic polynomial of the similarity class and the definition of the Brauer lift, $`\beta_\eta([g|_W])=d_Ws`$ in all cases.

The [induction product of the Green cuspidal function with the constant-one function](grh_green_cuspidal_mul_const_one.md) is $`C_\eta*\mathbf 1=-\beta_\eta`$. Multiplying on the right by $`\mu`$ and using $`\mathbf 1*\mu=1_{\mathrm{Hall}}`$ gives $`C_\eta=(-\beta_\eta)*\mu`$. Expanding this product at $`[g]`$ as a sum over invariant subspaces yields

```math
C_\eta([g])=-s\sum_{W\le_F V}d_W\mu([\bar g_{V/W}])=-s B'(1)=-s N'(1).
```

The derivative equality follows term by term because the derivative of $`X^{d_W}`$ at $`1`$ is $`d_W`$, including the constant case.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalAtScalars.lean#L28-L53)

```lean
/-- Let F = k[z] have Q elements, g be multiplication by z on an F-space V of dimension m, and N
= ∏_{i<m}(X − Q^i). Then 𝟙⁻¹(g) = N(0), and C_η(g) (`Hall.greenCuspidal`) is −N'(1) times the
sum of η over the roots in K of the minimal polynomial of z. -/
lemma moebius_and_greenCuspidal_lsmul η : let N : ℂ[X] := nodal (range (finrank F V)) fun x ↦
    ↑(Nat.card F ^ x)
  let g := lsmul k k V z.gen; moebius (simClassOf g) = N.eval 0 ∧ greenCuspidal k η (simClassOf g) =
  -(((minpoly k z.gen).aroots K).map η).sum * N.derivative.eval 1 := by
  intro N g; have := @finite_of_finite k V
  let S (W : StableSubspace g) : Submodule F V := ⟨W.1.1, fun c _ ↦ (z.exists_eq_aeval'
    c).choose_spec ▸ (aeval_apply_smul_mem_of_le_comap' · _ _ W.2)⟩
  rw [← one_mul moebius, (eq_of_degree_sub_lt_of_eval_index_eq _ (Nat.cast_injective.comp
    (Nat.pow_right_injective Finite.one_lt_card)).injOn ((degree_lt_iff_coeff_zero ..).2
    fun n h ↦ ?_) fun j h ↦ (eval_nodal_at_node h).trans ?_ : N = ∑ W, monomial (finrank F (S W))
    (moebius (simClassOf W.endOnQuot)))]
  simp [(by grind [mu_mul_constOne, greenCuspidal_mul_constOne η] : greenCuspidal k η = -brauerLift
    k η * moebius), z.finrank, ← finrank_mul_finrank k F, z.dim_pos.ne', zero_pow_eq, mul_sum,
    derivative_monomial, fun W ↦ show simClassOf W.endOnSub = simClassOf
    (lsmul k k (S W) z.gen) from rfl, monic z.isIntegral_gen, charpoly_eq_pow_of_isNilpotent
    (irreducible z.isIntegral_gen), Multiset.map_nsmul, Multiset.sum_nsmul]; ac_rfl
  erw [coeff_sub, ← (isMonicOfDegree_monomial_one _).coeff_eq ⟨by simp, nodal_monic⟩ h,
    finsetSum_coeff, Fintype.sum_eq_single ⟨⊤, by simp⟩, finrank_top] <;> simp_all
    [coeff_monomial]; intro a b n; bound [(S ⟨a, b⟩).finrank_lt (n <| top_unique ·.ge)]
  simp; simp_rw [pow_right_comm _ j, ← Nat.cast_pow, ← card_eq_pow_finrank, Nat.cast_pow,
    Fintype.card_subtype, ← sum_boole, Fintype.sum_pow, Fintype.prod_boole, mul_sum,
    ← SetLike.mem_coe, ← Set.range_subset_iff, ← span_le]; rw [sum_comm, sum_eq_zero]
  intro v _; let U : StableSubspace g := ⟨(span F (.range v)).restrictScalars k, by aesop⟩
  simpa [sum_filter, U, mt finrank_le_of_span_eq_top, mem_range.1 h, sum_inverse_constOne] using!
    ((StableSubspace.sum_comap U.1.mkQ (g' := U.endOnQuot) (by bound) _).trans
    (by simp)).trans congr($(mul_comm constOne moebius) (simClassOf U.endOnQuot))
```
