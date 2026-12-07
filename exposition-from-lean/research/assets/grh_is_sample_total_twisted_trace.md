---
type: lemma
title: "Twisted trace as a weighted sample sum on a definite unitary group"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_compact_finite_part, grh_trace_eq_weighted_sum, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_cm_type_2, grh_space_2, grh_emb_fin, grh_weight_rep, grh_is_sample_total, grh_has_finite_type, grh_space_gamma_f, grh_space_forms, grh_smooth_form, grh_class_sum, grh_weight_2, grh_weyl_index, grh_std_tableau, grh_conj_weyl_rep, grh_is_level_2, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.isSampleTotal_twisted_trace"
  module: "Lib.GaloisRep.BaseChange.TwistedTraceSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/TwistedTraceSum.lean"
  lines: "85-117"
  statement_hash: "ed1dc888b50e"
  proof_hash: "f11d0185e9cd"
---

## Statement

Let $`E`$ be a CM number field equipped, at each infinite place, with a chosen complex embedding inducing that place. Let $`n`$ be a finite index set and let $`V=(J,u)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for the constant sign vector $`1`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`u\in\mathrm{GL}_n(\mathbb A_E)`$, and $`u^*J_{\mathbb A}u`$ is the identity at the infinite and finite places, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$. Write $`G=G_f(E,n)`$ for the unitary group of the identity matrix over the finite adeles and $`K_0=G\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ for its [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Let $`Q=U(J)(E)`$ and let $`j\colon Q\to G`$ send $`\gamma`$ to the [finite component](../definitions/grh_emb_fin.md) $`(u^{-1}\gamma u)_f`$ of $`u^{-1}\gamma u`$.

Let $`\kappa=(k,e)`$ be a [weight](../definitions/grh_weight_2.md), with $`k\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e\colon V_E^\infty\to\mathbb Z`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. Put $`W=\mathbb C^{I_{n,k}}`$, where the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n,k}`$ is the product over the infinite places $`v`$ of the [chosen standard tableau sets](../definitions/grh_std_tableau.md) $`\mathcal T^{\mathrm{std}}(n,|n|,k(v))`$ with row index set $`n`$, heights below $`|n|`$, and column multiplicities $`k(v,-)`$. Let $`\rho=\rho^{V}_{k,e}`$ be the [weight representation](../definitions/grh_weight_rep.md) of $`Q`$ on $`W`$, obtained from the infinite components of $`u^{-1}\gamma u`$ via the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) $`\overline\rho_{k,e}`$. Let $`\mathcal A`$ be the space of functions $`\psi\colon G\to W`$ satisfying $`\psi(j(\gamma)x)=\rho(\gamma)\psi(x)`$ for all $`\gamma\in Q`$ and $`x\in G`$ and having open right stabilizer. Write $`R(t)\psi(x)=\psi(xt)`$ for right translation.

Let $`K,L\leq G`$ satisfy $`L\leq K\leq K_0`$, with $`L`$ open in $`G`$. Let $`\sigma\colon G\to G`$ be a group automorphism with continuous inverse and $`\sigma^{-1}(L)=L`$. Let $`\tau\colon Q\to Q`$ be a group automorphism and suppose $`j(\tau(\gamma))=\sigma(j(\gamma))`$ for every $`\gamma\in Q`$. For every complex-linear endomorphism $`s`$ of $`W`$ satisfying $`s\rho(\gamma)=\rho(\tau(\gamma))s`$ for all $`\gamma\in Q`$, there exist $`c\in\mathbb C`$ with $`c\ne 0`$ and preservation assertions for the map

```math
(B\psi)(x)=s\bigl(\psi(\sigma^{-1}(x))\bigr)
```

first on $`\mathcal A`$ and then, after restriction, on its $`L`$-fixed subspace $`\mathcal A_L`$. For every $`\phi\colon G\to\mathbb C`$ and every $`T\in\mathrm{End}_{\mathbb C}(\mathcal A_L)`$ such that $`\phi`$ realizes the operator $`T`$ for right translation at level $`L`$, the trace of $`T\circ B|_{\mathcal A_L}`$ is a [sample total](../definitions/grh_is_sample_total.md) of $`F`$ for $`M`$ with constant $`c`$, for the $`F`$ and $`M`$ defined below. Here realizing $`T`$ means that there is a finite group algebra element $`a=\sum_t a_t[t]\in\mathbb C[G]`$ for which $`\phi(x)=\sum_{t\in xL}a_t`$ for all $`x\in G`$ and $`T\psi=\sum_t a_tR(t)\psi`$ for all $`\psi\in\mathcal A_L`$.

More explicitly, on $`P=G\times Q`$ set

```math
\begin{aligned}
M(p,q)&=\{g\in Q:q_1^{-1}j(g)p_1\in K,\quad g^{-1}q_2\tau(g)=p_2\},\\
F(x,\gamma)&=\phi\bigl(x^{-1}j(\gamma)\sigma(x)\bigr)\mathrm{tr}_W\bigl(\rho(\gamma)s\bigr).
\end{aligned}
```

There is a finitely supported function $`w\colon P\to\mathbb C`$ such that

```math
\mathrm{tr}_{\mathcal A_L}\bigl(T\circ B|_{\mathcal A_L}\bigr)=\sum_{p\in P}w(p)F(p),
```

and for every $`q\in P`$ such that $`F(p)\ne 0`$ for every $`p\in P`$ and every $`g\in M(p,q)`$, one has

```math
\sum_{p\in P}w(p)\,\#M(p,q)=c.
```

The sums against $`w`$ are finite. The natural cardinality $`\#`$ is the finite cardinality for a finite set and is zero for an infinite set. The constant $`c`$ and the two preservation assertions are chosen before $`\phi`$ and $`T`$.

## Proof

Put $`\Gamma=j(Q)`$, the [finite adelic image of the rational unitary group](../definitions/grh_space_gamma_f.md). The map $`j`$ is injective because the canonical embedding $`E\hookrightarrow\mathbb A_{E,f}`$ is injective and conjugation by the finite component $`u_f\in\mathrm{GL}_n(\mathbb A_{E,f})`$ is bijective. The subgroup $`K`$ is open in $`G`$ because it is a union of translates of the open subgroup $`L`$. Since $`L\leq K\leq K_0`$ and both $`K`$ and $`L`$ are open in $`G`$, both $`K`$ and $`L`$ are [level subgroups](../definitions/grh_is_level_2.md). Because $`V`$ has constant sign vector $`1`$, part 6 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) shows that both pairs $`(\Gamma,K)`$ and $`(\Gamma,L)`$ satisfy the [finiteness conditions for a double-coset space](../definitions/grh_has_finite_type.md). In particular, $`K`$ is compact, both double-coset spaces $`\Gamma\backslash G/K`$ and $`\Gamma\backslash G/L`$ are finite, and their stabilizers are finite. Take $`c=[K:L]`$ viewed in $`\mathbb C`$. The cosets of $`L`$ in $`K`$ form an open cover of the compact group $`K`$, so there are finitely many, and the identity coset ensures that there is at least one. This is the fact that an open subgroup has nonzero relative index in a compact subgroup.

For $`\psi\in\mathcal A`$, the inverse image of its right stabilizer under $`\sigma^{-1}`$ is an open subgroup by continuity and is contained in the right stabilizer of $`B\psi`$. A subgroup containing an open subgroup is open. For $`\gamma\in Q`$ and $`x\in G`$, the compatibility of $`j`$, $`\sigma`$, and $`\tau`$ and the intertwining identity for $`s`$ give

```math
(B\psi)(j(\tau(\gamma))x)
=s\rho(\gamma)\psi(\sigma^{-1}(x))
=\rho(\tau(\gamma))(B\psi)(x).
```

Surjectivity of $`\tau`$ gives the required covariance for every element of $`Q`$, proving the first preservation assertion. If $`\psi`$ is right $`L`$-invariant and $`\ell\in L`$, then $`\sigma^{-1}(\ell)\in L`$ and

```math
(B\psi)(x\ell)=s\bigl(\psi(\sigma^{-1}(x)\sigma^{-1}(\ell))\bigr)=(B\psi)(x).
```

This gives the second preservation assertion. Fix $`\phi,T`$ as in the statement and choose a witnessing group algebra element $`a`$.

For $`H\in\{K,L\}`$ and $`b,z\in G`$, set

```math
S_H(b,z)=\{g\in Q:b^{-1}j(g)z\in H\},\qquad m_H(b)=|\Gamma\cap bHb^{-1}|.
```

By the cardinality of a transporter between double cosets, applied with the injective map $`j`$ whose image is $`\Gamma`$, the set $`S_H(b,z)`$ is finite and has size $`m_H(b)`$ when $`b`$ and $`z`$ have the same $`(\Gamma,H)`$ double coset, and size zero otherwise. Each $`m_H(b)`$ is a positive integer because its stabilizer contains the identity. Let $`I=\Gamma\backslash G/L`$ and choose representatives $`x_i`$ for $`i\in I`$. Put $`d_i=1/m_L(x_i)`$. The following identity holds for each $`b\in G`$ and $`H\in\{K,L\}`$.

```math
\sum_{i\in I} d_i\,|S_H(b,x_i)|=[H:L].
```

Indeed, set $`H_b=H\cap b^{-1}\Gamma b=b^{-1}(\Gamma\cap bHb^{-1})b`$, a finite subgroup of $`H`$ of order $`|H_b|=m_H(b)`$. Since $`L\le H`$ has finite index $`[H:L]`$, the group $`H_b`$ acts on the finite left coset space $`H/L`$ by left multiplication. Consider the map $`\Phi\colon H/L\to I=\Gamma\backslash G/L`$ sending $`hL`$ to $`\Gamma bhL`$. For $`h,h'\in H`$, we have $`\Phi(h'L)=\Phi(hL)`$ if and only if $`bh'\in\Gamma bhL`$, i.e., there exists $`\gamma\in\Gamma`$ with $`h'L=(b^{-1}\gamma b)hL`$; in that case $`t=b^{-1}\gamma b`$ lies in $`h'Lh^{-1}\subseteq H`$ and hence in $`H\cap b^{-1}\Gamma b=H_b`$. Conversely, if $`h'L=thL`$ for some $`t\in H_b\subseteq b^{-1}\Gamma b`$, then $`bh'L=bthL\subseteq\Gamma bhL`$, so $`\Phi(h'L)=\Phi(hL)`$. Thus $`\Phi`$ bijects the $`H_b`$-orbits on $`H/L`$ onto the double cosets $`i\in I`$ contained in $`\Gamma bH`$, which are precisely those $`i\in I`$ with $`S_H(b,x_i)\ne\varnothing`$. Every $`i\in I`$ outside $`\Gamma bH`$ contributes $`0`$ to the sum. For each $`i\in I`$ contained in $`\Gamma bH`$, choose $`h_i\in H`$ with $`x_i\in\Gamma bh_iL`$, so $`\Phi(h_iL)=i`$. Since $`h_iLh_i^{-1}\subseteq H`$, the stabilizer of $`h_iL`$ in $`H_b`$ is $`H_b\cap h_iLh_i^{-1}=b^{-1}\Gamma b\cap h_iLh_i^{-1}=b^{-1}(\Gamma\cap(bh_i)L(bh_i)^{-1})b`$. Writing $`x_i=\gamma_0 bh_i\ell_0`$ with $`\gamma_0\in\Gamma`$ and $`\ell_0\in L`$, conjugation by $`\gamma_0`$ maps $`\Gamma\cap(bh_i)L(bh_i)^{-1}`$ bijectively onto $`\Gamma\cap x_iLx_i^{-1}`$, so this stabilizer has order $`m_L(x_i)`$. By the orbit–stabilizer theorem, the $`H_b`$-orbit of $`h_iL`$ in $`H/L`$ has size $`|H_b|/m_L(x_i)=m_H(b)/m_L(x_i)=d_i|S_H(b,x_i)|`$. Summing these orbit sizes over the partition of $`H/L`$ into $`H_b`$-orbits gives $`\sum_{i\in I}d_i|S_H(b,x_i)|=|H/L|=[H:L]`$.

For any fixed $`x\in G`$, the function $`\gamma\mapsto F(x,\gamma)`$ has finite support. Since $`a`$ has finite support, the coset coefficient formula in the statement shows that $`\phi`$ is nonzero on only finitely many cosets $`vL`$. For each of these cosets the condition $`x^{-1}j(\gamma)\sigma(x)\in vL`$ is equivalent to $`(xv)^{-1}j(\gamma)\sigma(x)\in L`$, so its solution set is $`S_L(xv,\sigma(x))`$ and is finite. The support in question is contained in the union of these finitely many sets. Denote the support for $`x=x_i`$ by $`D_i\subseteq Q`$.

Apply the [weighted trace formula for right-invariant equivariant functions](grh_trace_eq_weighted_sum.md) to $`T\circ B|_{\mathcal A_L}`$, using the inclusion $`\iota\colon\mathcal A_L\hookrightarrow(G\to W)`$, the representatives $`x_i`$, the weights $`d_i`$, and the transporters $`(i,z)\mapsto S_L(z,x_i)`$. The coefficient space $`W`$ is finite-dimensional since there are finitely many infinite places and each set $`\mathcal T^{\mathrm{std}}(n,|n|,k(v))`$ is finite. The inclusion is injective. Its range consists of the functions satisfying the $`j,\rho`$ covariance and fixed by right translation by $`L`$. Indeed, every such function has open right stabilizer because that stabilizer contains $`L`$, so it lies in $`\mathcal A_L`$. Thus the range condition of the trace lemma holds with its vanishing set empty. The transporter membership condition is the defining condition of $`S_L(z,x_i)`$. Its weighted cardinality condition is the preceding identity with $`H=L`$ and $`b=z`$, whose right side is $`1`$. For each $`\psi\in\mathcal A_L`$, the defining action of $`T`$, the formula for $`B`$, and the expression of the group algebra action as a sum over coefficient support show that $`\iota(TB\psi)`$ is the group algebra action of $`a`$ by right translation on $`x\mapsto s(\iota\psi(\sigma^{-1}(x)))`$. The remaining level condition is precisely $`\sigma^{-1}(L)=L`$.

The trace lemma gives finite-dimensionality of $`\mathcal A_L`$ and the equality

```math
\mathrm{tr}_{\mathcal A_L}\bigl(T\circ B|_{\mathcal A_L}\bigr)
=\sum_{i\in I}d_i\sum_{\gamma\in Q}^{\mathrm{fin}}\phi\bigl(x_i^{-1}\sigma(j(\gamma))\sigma(x_i)\bigr)\mathrm{tr}_W\bigl(s\rho(\gamma)\bigr),
```

where the inner sum $`\sum^{\mathrm{fin}}`$ is the finitary sum: the sum of the nonzero terms when there are finitely many, and zero otherwise. Since $`\sigma(j(\gamma))=j(\tau(\gamma))`$ and $`s\rho(\gamma)=\rho(\tau(\gamma))s`$, its summand is $`F(x_i,\tau(\gamma))`$. Reindexing by the bijection $`\tau`$ gives the finite sum over $`D_i`$. Consequently the finitely supported sample weights

```math
w=\sum_{i\in I}\sum_{\gamma\in D_i}d_i\,\mathbf 1_{\{(x_i,\gamma)\}}
```

give the required trace identity.

To verify the weight condition, fix $`q=(b,\delta)`$ such that $`F(p)\ne0`$ for every $`p`$ admitting a $`g\in M(p,q)`$. For each $`i`$, the map $`g\mapsto g^{-1}\delta\tau(g)`$ on $`S_K(b,x_i)`$ has fiber over $`\gamma`$ exactly $`M((x_i,\gamma),q)`$. Every value of this map belongs to $`D_i`$: for $`g\in S_K(b,x_i)`$, taking $`p=(x_i,g^{-1}\delta\tau(g))`$ gives $`g\in M(p,q)`$, hence $`F(p)\ne0`$. The finite fiber count therefore gives

```math
\sum_{\gamma\in D_i}\#M((x_i,\gamma),q)=|S_K(b,x_i)|.
```

Multiplying by $`d_i`$ and summing over $`i`$ yields $`\sum_{p\in P}w(p)\#M(p,q)=[K:L]=c`$ by the weighted transporter identity with $`H=K`$. This proves that the trace is a sample total of $`F`$ for $`M`$ with constant $`c`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/TwistedTraceSum.lean#L85-L117)

```lean
/-- Twisted trace formula on definite V: for compatible σ, τ, s and open σ-stable L ≤ K ≤ K_0,
some c ≠ 0 makes the trace on L-fixed forms of the Hecke operator of φ times ψ ↦ s∘ψ∘σ⁻¹ a
sample sum (`IsSampleTotal`) of weight c of φ(x⁻¹γσ(x)) tr(ρ(γ)s). -/
lemma Space.isSampleTotal_twisted_trace {E n} [Field E] [CMType E] [Fintype n] (V :
  Space E _ 1) κ {K L} (σ : _ ≃* _) (cσ : Continuous σ.symm) (hK : K ≤ Kf E n) (hL : L ≤ K) (oL :
  L.IsOpen) (hσ : L.comap σ = L) (τ : _ ≃* _) : let j := V.embFin; let ρ := V.weightRep _ κ.2; (∀ γ,
      j (τ γ) = σ (j γ)) → ∀ s, (∀ γ, s * ρ γ = ρ (τ γ) * s) → ∃ c ≠ 0, ∃ h h', ∀ {φ T},
      IsOperatorOf (V.formTranslation κ) L T φ → IsSampleTotal (fun p q : _ × _ ↦ {g | q.1⁻¹ * j g *
      p.1 ∈ K ∧ g⁻¹ * q.2 * τ g = p.2}) (fun y ↦ φ (y.1⁻¹ * j y.2 * σ y.1) * (ρ y.2 * s).trace ℂ _)
      c ((T * ((s.compLeft _ ∘ₗ funLeft ℂ _ σ.symm).restrict h).restrict h').trace ℂ _) := by
  intro j ρ hτ s hs
  have := V.hasFiniteType_of_isLevel.of_le hK (isOpen_mono hL oL)
  refine ⟨_, Nat.cast_ne_zero.2 (this.4.relIndex_ne_zero oL), fun _ h ↦ ⟨(comap σ.symm.toMonoidHom
    _).isOpen_mono (by aesop_cat) (cσ.1 _ h.1), (reindex_equiv τ).1.2 (by simp_all [j, ρ, forms,
    SmoothForm, DFunLike.ext_iff])⟩, fun _ h k ↦ ?_, fun ⟨a, e, C⟩ ↦ e.substr ?_⟩
  ext; simpa [LinearMap.restrict] using congr(s ($(h ⟨σ.symm k, hσ.le (by simp)⟩).1 _) _)
  have := this.of_le hL oL
  choose S hS cS using exists_transporter V.Γf Fact.out .rfl
  have N {J} [HasFiniteType V.Γf J] h x := classSum_eq_relIndex_smul (L := L) (f := fun y ↦ (#(S J x
    y) : ℂ)) h 1 (by simp; rfl) fun y ↦ (by rw [cS, cS, out_eq', mul_one] : _ = (#(S J x y) : ℂ))
  simp_rw [classSum, finsum_eq_sum_of_fintype, Rat.smul_def] at N
  conv at N in _ * ∑ _,
    _ => simp [cS, out_eq', ↓card_classAut_out x, -mem_classAut, -MonoidHom.coe_range]
  have f x : (fun γ ↦ cosetFn L a (x⁻¹ * j γ * σ x) * (ρ γ * s).trace ℂ _).HasFiniteSupport :=
    .mul_left ((cosetFn L a).hasFiniteSupport.preimage' fun q _ ↦ .ofFinset (S L (x * q.out) (σ x))
    (by simp [j, *, mul_assoc, ← QuotientGroup.eq, eq_comm])) _
  exact ⟨∑ i, ∑ γ ∈ _, .single (_, γ) _, (trace_eq_weighted_sum (·.out) _ (LinearMap.domRestrict
    (Submodule.subtype _) _) (le_antisymm (fun _ ⟨φ, e⟩ ↦ e ▸ ⟨⟨φ.1.2.2, by simp⟩, (congr($(φ.2
    ·).1))⟩) fun F h ↦ ⟨⟨⟨F, mem_smoothFunctions_of_eigen _ oL h.2, h.1.1⟩, (Subtype.ext <| h.2 ·)⟩,
    rfl⟩) σ _ (by simp [*, mul_assoc]) (D := ∅) ((ite_eq_left id).mpr <| N le_rfl · |>.trans
      (by simp))
    (fun _ ↦ by simpa [-map_mul, asAlgebraHom_eq_sum_support] using! congr($(C _).1)) hσ).2.trans
    (by simp [j, ρ, ← hτ, hs,
    (finsum_comp _ τ.bijective).trans (finsum_eq_sum _ (f _)), mul_sum, -MonoidHom.coe_range]; rfl),
    fun y h ↦ by simpa [*, mul_sum, ← ncard_coe_finset, ↓card_eq_sum_card_fiberwise fun g a ↦
    (f _).mem_toFinset.2 (h (_, g⁻¹ * y.2 * τ g) g ⟨((hS ..).1 a).2, rfl⟩)] using! N hL y.1⟩
```
