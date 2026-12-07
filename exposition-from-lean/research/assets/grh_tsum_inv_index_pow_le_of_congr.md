---
type: lemma
title: "An inverse-index sum bound from column congruences"
status: draft
source:
  kind: note
depends_on: [grh_is_valuation_pair_ohat, grh_submodule_index_dvd_of_le, grh_gap_hermite, grh_exists_first_cols_eq_mul, grh_is_adelic_ohat, grh_submodule_index_col_lattice_int_vectors]
uses_definitions: [grh_stably_unram, grh_gen_index_2, grh_af, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.tsum_inv_index_pow_le_of_congr"
  module: "New.RealPlace.VolumeKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/VolumeKernel.lean"
  lines: "20-48"
  statement_hash: "5caf640074cd"
  proof_hash: "a49d4f6bc169"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and suppose $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), that is, $`E`$ contains a primitive root of unity of order $`5040`$. Write $`A=\mathbb A_{E,f}`$ for its finite adele ring and $`R=\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. For a matrix $`T`$ over $`A`$ with finite column set $`I`$, write $`TR^I`$ for the $`R`$-span of its columns. For $`R`$-submodules $`K,M\subseteq A^\sigma`$, write $`[M:K\cap M]`$ for the additive index, using the natural-number cardinality of the quotient as in item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Let $`\alpha`$ be an arbitrary set, let $`\pi,\sigma,\tau`$ be finite index sets, and let $`x\in[0,\infty]`$. Let $`c\in A^\times`$ have underlying adele in $`R`$, and write $`g(c)=\mathrm{ind}_A(c)`$ for the [generalised index](../definitions/grh_gen_index_2.md), the reciprocal of the additive Haar modulus of multiplication by $`c`$. Let $`B\subseteq\alpha`$, and let $`Y:\alpha\to\mathrm{Mat}_{\sigma\times\pi}(A)`$ have entries in $`R`$ for each $`a\in B`$. Let $`m\in\mathrm{Mat}_{\pi\times\tau}(A)`$ have entries in $`R`$ and admit a left inverse with entries in $`R`$. Let $`s\in\mathbb N`$, let $`e:\tau\sqcup[s]\xrightarrow{\sim}\pi`$ be a bijection, where $`[s]=\{i\in\mathbb N:i< s\}`$, and let $`K`$ be an $`R`$-submodule of $`A^\sigma`$ containing $`cR^\sigma`$.

Let $`n:\alpha\to\mathbb N`$ satisfy $`[M_a:K\cap M_a]\mid n(a)`$ for every $`a\in B`$, where $`M_a=Y(a)m\,R^\tau`$, and let $`\ell\in\mathbb N`$ satisfy $`|\tau|\le\ell`$. Suppose that for every $`D\subseteq B`$ and every $`d_0\in D`$, if $`(Y(a)-Y(b))R^\pi\subseteq K`$ for every $`a,b\in D`$, then $`\sum_{a\in D}1\le x`$. Then

```math
\sum_{a\in B}\big(n(a)^\ell\big)^{-1}
\le \big(g(c)^{|\sigma|}\big)^{|\sigma|+s}\,x.
```

The sums take values in the extended nonnegative reals, so $`\sum_{a\in D}1=\infty`$ for infinite $`D`$. The nonnegative real numbers $`\big(n(a)^\ell\big)^{-1}`$ and $`\big(g(c)^{|\sigma|}\big)^{|\sigma|+s}`$ are viewed as extended nonnegative reals. If $`n(a)=0`$ and $`\ell>0`$, the power is zero, so its real inverse contributes $`0`$ by item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md). If $`\ell=0`$, the power and its inverse are both $`1`$.

## Proof

Put $`d=|\sigma|`$, $`r=|\tau|`$, and $`Q=cR^\sigma`$. Since $`c\in R`$, we have $`Q\subseteq R^\sigma`$. Since $`E`$ is a stably unramified CM field, $`R`$ [is an adelic subring](grh_is_adelic_ohat.md) of $`A`$. The scalar matrix $`cI_\sigma`$ is invertible over $`A`$, has entries in $`R`$, and has column lattice $`Q`$. The [column-lattice index formula](grh_submodule_index_col_lattice_int_vectors.md) therefore gives $`J=[R^\sigma:Q]=g(c^d)=g(c)^d`$ after casting to the reals. This is positive because $`c`$ is a unit and its Haar modulus is positive, so the quotient is finite.

Let $`\iota:\tau\hookrightarrow\pi`$ be the restriction of $`e`$ to the first summand. Since [the everywhere-integral finite adeles form a valuation pair](grh_is_valuation_pair_ohat.md), [Hermite reduction](grh_gap_hermite.md) applied to $`m`$ along $`\iota`$ gives $`V\in\mathrm{GL}_\pi(R)`$ and a square matrix $`D`$ indexed by $`\tau`$ with $`m=V_{*,\iota}D`$. The inverse-row identity $`D=(V^{-1})_{\iota,*}m`$ shows that $`D`$ has entries in $`R`$. For the given integral left inverse $`L`$ of $`m`$, we have $`(LV_{*,\iota})D=I_\tau`$. Taking determinants over $`R`$ shows that $`\det D`$ is a unit, hence $`D\in\mathrm{GL}_\tau(R)`$. Apply the [change of first columns](grh_exists_first_cols_eq_mul.md) to $`V`$ with blocks $`D`$ and $`I_{[s]}`$, both invertible over $`R`$. Right multiplication by $`\mathrm{diag}(D,I_{[s]})`$ in the coordinates given by $`e`$ yields $`U\in\mathrm{GL}_\pi(R)`$ with $`U_{*,\iota}=V_{*,\iota}D=m`$. For each $`a\in B`$ put $`X_a=Y(a)m`$ and let $`Z_a`$ be the matrix of the remaining columns of $`Y(a)U`$, indexed by $`e(i)`$ for $`i\in[s]`$. Thus $`[X_a\ Z_a]`$ is $`Y(a)U`$ with its columns reindexed by $`e`$. Both blocks have entries in $`R`$.

For each $`a\in B`$, apply [the Hermite reduction over a valuation pair](grh_gap_hermite.md) to the matrix with row set $`\tau\sqcup\sigma`$ obtained by stacking $`X_a^{\mathsf T}`$ above a zero block, using the inclusion of $`\sigma`$ into the second summand. If $`\widetilde X_a`$ denotes this stacked matrix and $`j`$ denotes the second inclusion, the two identities from that reduction give $`V_a\in\mathrm{GL}_{\tau\sqcup\sigma}(R)`$ and a square matrix $`D_a`$ indexed by $`\sigma`$ such that

```math
\widetilde X_a=(V_a)_{*,j}D_a,
\qquad
D_a=(V_a^{-1})_{j,*}\widetilde X_a.
```

Let $`P_a`$ be the block of $`V_a`$ with rows in the first summand and columns in the second, and let $`L_a`$ be the block of $`V_a^{-1}`$ with rows in the second summand and columns in the first. The top block of the first identity gives $`X_a^{\mathsf T}=P_aD_a`$. The zero bottom block in the second identity gives $`D_a=L_aX_a^{\mathsf T}`$. Therefore, with $`N_a=D_a^{\mathsf T}`$,

```math
X_a=N_aP_a^{\mathsf T},
\qquad
N_a=X_aL_a^{\mathsf T}.
```

The entries of $`P_a`$ and $`L_a`$ lie in $`R`$. The second equality makes $`N_a`$ integral, and the two equalities express the columns of each matrix as $`R`$-linear combinations of the columns of the other. In particular, $`N_aR^\sigma=X_aR^\tau=M_a`$.

Partition $`B`$ by the residues modulo $`Q`$ of the $`d`$ columns of $`N_a`$ and the $`s`$ columns of $`Z_a`$. These tuples lie in $`(R^\sigma/Q)^{\sigma\sqcup[s]}`$, so there are at most $`J^{d+s}`$ classes. Fix a nonempty class $`C`$, and write $`\rho:A^\sigma\to A^\sigma/K`$ for the quotient map. Because $`Q\subseteq K`$, the corresponding columns of $`N_a`$ have the same image under $`\rho`$ for all $`a\in C`$. Those images generate $`\rho(M_a)`$ as an $`R`$-module, so all $`\rho(M_a)`$ for $`a\in C`$ are one common module $`F_C`$. It is finite because it lies in $`\rho(R^\sigma)`$, which is an image of the finite group $`R^\sigma/Q`$. Write $`k=|F_C|\ge 1`$. For each $`a\in C`$, the restriction of $`\rho`$ to $`M_a`$ has kernel $`K\cap M_a`$ and image $`F_C`$. Hence $`[M_a:K\cap M_a]=k`$, and the divisibility hypothesis gives $`k\mid n(a)`$.

Within $`C`$, partition by the ordered tuple of images under $`\rho`$ of the $`r`$ columns of $`X_a`$. Each entry lies in $`F_C`$, so there are at most $`k^r`$ classes. For $`a,b`$ in any one such class $`D`$, every column of $`X_a-X_b`$ lies in $`K`$. Also, every column of $`Z_a-Z_b`$ lies in $`Q\subseteq K`$ by the first partition. Thus every column of $`(Y(a)-Y(b))U`$ lies in $`K`$. Multiplication on the right by $`U^{-1}`$ expresses each column of $`Y(a)-Y(b)`$ as an $`R`$-linear combination of these columns, so $`(Y(a)-Y(b))R^\pi\subseteq K`$. The hypothesis applied to each nonempty $`D`$ gives $`\sum_{a\in D}1\le x`$. Summing over this finite partition gives $`\sum_{a\in C}1\le k^r x`$. Both partitions use the finite residue-class count of the bound on the total weight from colouring by quotient classes.

If $`n(a)>0`$, divisibility gives $`n(a)\ge k`$, so the weight at $`a`$ is at most $`k^{-\ell}`$. If $`n(a)=0`$, the same bound holds because the weight is $`0`$ for $`\ell>0`$ and is $`1=k^0`$ for $`\ell=0`$. Viewing the positive real powers of $`k`$ as extended nonnegative reals, we obtain

```math
\sum_{a\in C}\big(n(a)^\ell\big)^{-1}
\le k^{-\ell}\sum_{a\in C}1
\le k^{-\ell}k^r x
\le x.
```

The first inequality follows by taking suprema of finite subsums. The last uses $`k\ge1`$ and $`r\le\ell`$, and multiplication by $`x`$ preserves the inequality also when $`x=\infty`$. Finally, sum the bound over the at most $`J^{d+s}`$ nonempty classes of the first partition. Since the real value of $`J^{d+s}`$ is $`(g(c)^d)^{d+s}`$, this is the claimed inequality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/VolumeKernel.lean#L20-L48)

```lean
/-- Let c ∈ Ô be an idele, K ⊇ cÔ^σ, Y(a) integral, m primitive π×τ, |π| = |τ| + s, |τ| ≤ l, and
[M_a : K ∩ M_a] | n(a), M_a = Y(a)mÔ^τ. If every nonempty subset of B on which the columns
of Y agree modulo K has at most x elements, then ∑_B n(a)^(−l) ≤ [Ô : cÔ]^(|σ|(|σ|+s))·x. -/
lemma tsum_inv_index_pow_le_of_congr [StablyUnram E]
    {α π σ τ : Type} {x : ℝ≥0∞} [Fintype σ] [Fintype τ] [Fintype π]
  {c : (𝔸f E)ˣ} (hc : ↑c ∈ Ô E) {B : Set α} (Y : α → Matrix σ π _) (hY : ∀ a ∈ B,
  IsIntMatrix (Ô E) (Y a)) {m : Matrix π τ _} (hm : IsPrimitiveMatrix (Ô E) m) {s} (e :
  τ ⊕ Fin s ≃ π) {K} (hK : c • intVectors .. ≤ K) (n : α → ℕ) (hn : ∀ a ∈ B,
  submoduleIndex K (colLattice (Ô E) (Y a * m)) ∣ n a) l (hl : Fintype.card τ ≤ l) (H : ∀ᵉ (D ⊆ B)
  (_ ∈ D), (∀ᵉ (a ∈ D) (b ∈ D), colLattice _ (Y a - Y b) ≤ K) → ∑' _ : D, 1 ≤ x) : ∑' a : B,
  .ofReal (n a ^ l)⁻¹ ≤ .ofReal ((genIndex c.1 ^ Fintype.card σ) ^ (Fintype.card σ + s)) * x := by
  choose V o u _ q r using fun a ↦ isValuationPair_Ohat.hermite .inr ((Y a * m)ᵀ.fromRows 0)
  have p a j : u a j ∈ colLattice _ (Y a * m) := ⟨_, ((o a).isIntMatrix_inv (.inr j) <| .inl ·), by
    simp [← r, funext_iff, mul_apply, mulVec_eq_sum]⟩
  have i a h j := colLattice_le (L := intVectors ..) ((hY a h).mul hm.1).isInt_transpose (p a j)
  obtain ⟨U, hU, rfl⟩ := (isValuationPair_Ohat.exists_firstCols_iff e).2 hm
  grw [tsum_le_of_colouring (fun _ ↦ _ ⊕ᵥ _) (submoduleIndex_smul_ne_zero hc) (fun a h ↦
    Sum.rec (i a h) (((hY a h).mul hU.isIntMatrix).isInt_transpose <| e <| .inr ·)) (fun a ↦
    .ofReal (n a ^ l)⁻¹) x fun D s _ _ f ↦ ?_]
  simp [submoduleIndex_smul_intVectors hc]
  have z := (ne_zero_and_le_of_dvd (submoduleIndex_smul_ne_zero hc)
    (submoduleIndex_dvd_of_le .id hK ((iSup₂_le (colLattice_le <| i · <| s ·)).trans (by simp)))).1
  choose k y using fun a h ↦
    (submoduleIndex_dvd_of_le 1 le_rfl (iSup₂_le (colLattice_le fun j ↦ mem_sup.2
    ⟨_, ⟨_, p .., rfl⟩, _, hK <| f · · _ h (.inl j), add_sub_cancel ..⟩))).trans (hn a (s h))
  simp [y, ← inv_pow]
  grw [Nat.cast_inv_le_one, tsum_set_const, ← tsum_set_one, tsum_le_of_colouring _ z (fun a k j ↦
    mem_iSup_of_mem a (mem_iSup_of_mem k ⟨_, ((o a).isIntMatrix (.inl j) <| .inr ·),
    (mulVec_transpose ..).trans congr($(q a) _).symm⟩)) (fun _ ↦ 1) _ fun _ t ↦ (H _ (by tauto)
    · · ∘ fun g a k b h ↦ map_le_iff_le_comap.2 fun _ ↦ (colLattice_le (by simpa [reindex_equiv e]
    using ⟨g a k b h, (hK <| f a (t k) b (t h) <| .inr ·)⟩) ⟨_, hU.isIntMatrix_inv.mulVec ·,
    inv_mulVec_eq_vec rfl⟩)), hl, mul_right_comm, ← ofReal_mul] <;> simp [z, ← Nat.not_lt]
```
