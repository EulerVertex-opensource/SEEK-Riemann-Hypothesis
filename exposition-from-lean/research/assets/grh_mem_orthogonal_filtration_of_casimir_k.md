---
type: lemma
title: "Propagation of filtration orthogonality under a compact Casimir bound"
status: draft
source:
  kind: note
depends_on: [grh_e_mem_filtration_succ, grh_inner_casimir, grh_casimir_k_eq_smul_of_mem_filtration, grh_mul_e, grh_self_mem_filtration, grh_e_mem_filtration, grh_two_mul_lowest_k_type, grh_filtration_mono, grh_gap_finite_filtration, grh_gap_casimir_k_eq_smul, grh_gap_sum_inner_casimir_k, grh_gap_casimir_k_bound_of_highest, grh_gap_casimir_bound]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_is_unitary_casimir_ge, grh_lowest_k_type, grh_casimir_k_value, grh_filtration, grh_is_k_invariant_form, grh_word_weight_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_orthogonal_filtration_of_casimirK"
  module: "Lib.DiscreteSeries.Rigidity.CasimirGrowth"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirGrowth.lean"
  lines: "94-143"
  statement_hash: "519de8ae35e6"
  proof_hash: "70164e81f668"
---

## Statement

Let $`I`$ be a finite index set of cardinality $`N`$, let $`H`$ be a complex inner product space, and let $`\rho`$ be a $`\mathfrak{gl}_I(\mathbb C)`$-module structure on $`H`$, that is, a complex-linear representation of the Lie algebra of $`I\times I`$ complex matrices on $`H`$. Write $`E_{ij}=\rho(e_{ij})`$ for the action of the $`(i,j)`$ matrix unit $`e_{ij}`$. Fix $`\varepsilon:I\to\{1,-1\}`$, $`A\in\mathbb N`$, $`l:I\to\mathbb Z`$, $`x\in H`$, $`\theta\in\mathbb R`$, and $`s\in\mathbb N`$. Assume that $`l`$ is injective, that $`l_i+N-1`$ is even for every $`i`$, and that $`|l_i-l_j|\ge 2(500N^3+A)`$ whenever $`\varepsilon_i\ne\varepsilon_j`$; that is, $`l`$ [has a large gap relative](../definitions/grh_has_large_gap.md) to $`A`$.

Set $`r_i=2\rho_\top(i)=\#\{j:l_j< l_i\}-\#\{j:l_i< l_j\}`$, the signed count for the relation $`\top`$ admitting every pair, and define $`r_i^c=2\rho_{r_\varepsilon}(i)`$ by the same difference of counts restricted to $`\varepsilon_j=\varepsilon_i`$. Put $`\Lambda_i=(l_i+r_i)/2-r_i^c`$, the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$. This is integral because injectivity gives $`r_i\equiv N-1\pmod 2`$. Define the full Casimir operator $`\Omega`$, the compact Casimir operator $`\rho(\mathrm{Cas}_{\mathfrak k})`$, and the scalar $`C=\mathrm{cas}_{\mathfrak k,l}(\Lambda)`$, the [compact Casimir value](../definitions/grh_casimir_k_value.md) of $`\Lambda`$, by

```math
\Omega=\sum_{i,j\in I} E_{ij}E_{ji},\qquad
\rho(\mathrm{Cas}_{\mathfrak k})=\sum_{\substack{i,j\in I\\\varepsilon_i=\varepsilon_j}} E_{ij}E_{ji},\qquad
C=\sum_{i\in I}\Lambda_i(\Lambda_i+r_i^c).
```

Assume that for every $`i,j\in I`$ and $`v,w\in H`$ one has $`\langle E_{ij}v,w\rangle=\varepsilon_i\varepsilon_j\langle v,E_{ji}w\rangle`$, and that for every $`y\in H`$,

```math
\left(\sum_{i\in I}\frac{l_i^2-r_i^2}{4}\right)\|y\|^2\le\mathrm{Re}\langle y,\Omega y\rangle,
```

that is, $`\rho`$ is [infinitesimally unitary with Casimir bounded below](../definitions/grh_is_unitary_casimir_ge.md) by $`\mathrm{cas}(l)`$.

Assume also that $`E_{ii}x=\Lambda_i x`$ for every $`i`$ and that $`E_{ij}x=0`$ whenever $`\varepsilon_i=\varepsilon_j`$ and $`l_j< l_i`$, that is, $`x`$ is a $`K`$-highest weight vector of weight $`\Lambda`$ for $`l`$. Let $`(M_k)_{k\in\mathbb N}`$ be the [filtration](../definitions/grh_filtration.md) of $`(\rho,\varepsilon,x)`$: $`M_0`$ is the least complex subspace containing $`x`$ and invariant under all $`E_{ij}`$ with $`\varepsilon_i=\varepsilon_j`$, and $`M_{k+1}=M_k+\sum_{i,j\in I}E_{ij}M_k`$. Then for every $`a\in H`$ satisfying $`\rho(\mathrm{Cas}_{\mathfrak k}) a=\theta a`$, $`\theta-C\le s`$, and $`a\in M_s^\perp`$, one has $`a\in M_t^\perp`$ for every $`t\in\mathbb N`$. The scalar inequality is in $`\mathbb R`$.

## Proof

In the proof, $`L`$ ranges over the matrix-unit actions indexed by all ordered pairs, and $`T`$ ranges over those indexed by equal-sign pairs. Every sum counts the ordered pairs even if some of their actions coincide. Write $`[U,V]=UV-VU`$ for the commutator. The adjoint identity in the hypotheses and the fact that [matrix-unit actions raise the filtration index by one](grh_e_mem_filtration_succ.md) give

```math
v\in M_{k+1}^\perp\quad\Longrightarrow\quad Lv\in M_k^\perp\quad\text{for every }L.
```

Indeed, moving $`L`$ across the inner product gives, up to sign, its transposed matrix-unit action, which maps $`M_k`$ into $`M_{k+1}`$. The same argument using the [invariance of the filtration under same-sign matrix units](grh_e_mem_filtration.md) shows that each $`T`$ preserves $`M_k^\perp`$ as well as $`M_k`$.

For a $`K`$-highest weight vector $`x`$, [each](grh_gap_finite_filtration.md) $`M_k`$ is finite dimensional. Let $`P`$ be the orthogonal projection onto $`M_0`$. The preservation of $`M_0`$ and $`M_0^\perp`$ gives $`PT=TP`$. The compact Casimir operator [acts](grh_gap_casimir_k_eq_smul.md) by $`C`$ on the $`K`$-highest weight vector $`x`$, and hence, since [the compact Casimir acts by the same scalar on the zeroth filtration subspace](grh_casimir_k_eq_smul_of_mem_filtration.md), $`\rho(\mathrm{Cas}_{\mathfrak k})`$ acts by $`C`$ on $`M_0`$. On equal-sign pairs the adjoint identity has sign $`+1`$, so the [quadratic form of the Casimir operator of a relation](grh_inner_casimir.md) gives, for every $`v\in H`$,

```math
\sum_T\|TPv\|^2=C\|Pv\|^2.
```

For a finite family $`J=(J_i)`$ of complex-linear endomorphisms, say that $`J`$ is $`K`$-invariant if the form $`\sum_i\langle J_iu,J_iv\rangle`$ is $`K`$-invariant [↗](../definitions/grh_is_k_invariant_form.md), that is, there is an endomorphism $`D`$ commuting with all $`T`$ such that $`\sum_i\langle J_i u,J_i v\rangle=\langle u,Dv\rangle`$ for all $`u,v\in H`$. The singleton family $`(P)`$ has this property with $`D=P^2`$. By [preservation](grh_mul_e.md) of $`K`$-invariance under right composition with matrix-unit actions, the property passes from $`J`$ to the family $`(J_i L)_{i,L}`$. For any $`K`$-invariant family, [moving the compact Casimir operator across the form](grh_gap_sum_inner_casimir_k.md) gives

```math
\sum_i\langle J_i u,J_i\rho(\mathrm{Cas}_{\mathfrak k}) v\rangle=\sum_{i,T}\langle J_i T u,J_i T v\rangle.
```

We first prove the estimate needed to start the induction. Put $`U=M_1\cap M_0^\perp`$, which is finite dimensional and preserved by every $`T`$. Apply, on $`U`$, the [lower bound for the compact Casimir operator on a finite-dimensional invariant subspace in terms of the highest weights occurring there](grh_gap_casimir_k_bound_of_highest.md), with $`\alpha=1`$, $`\beta=C+4N+2`$, and the invariant family $`(PL)_L`$. Its weight hypothesis is that a word $`w`$ of length at most one satisfies $`\mathrm{cas}_{\mathfrak k,l}(\Lambda+\mathrm{wt}(w))\ge\beta`$, where $`\Lambda+\mathrm{wt}(w)`$ is its [word weight](../definitions/grh_word_weight_2.md), whenever there is a highest vector $`z\in U`$ of that weight with $`\langle \rho(w)x,z\rangle\ne 0`$. Here $`\rho(w)`$ is the product of the matrix-unit actions in the word, with the empty product acting as the identity.

For the empty word, $`x\in M_0`$, so the pairing vanishes. For a one-letter word $`E_{ij}`$ with $`\varepsilon_i=\varepsilon_j`$, one has $`E_{ij}x\in M_0`$, so the pairing again vanishes. For the remaining words, the word weight is $`\Lambda+\nu`$ with $`\nu=\delta_i-\delta_j`$ and $`\varepsilon_i\ne\varepsilon_j`$, where $`\delta_i`$ is the $`i`$th coordinate vector. A witness to the nonzero pairing has $`z\ne 0`$. Thus the [bound on the weights of nonzero](grh_gap_casimir_bound.md) $`K`$-highest weight vectors coming from the Casimir lower bound gives

```math
0\le\sum_{b\in I}\bigl(N^2+\nu_b(\nu_b+l_b)\bigr)=N^3+2+l_i-l_j.
```

The presence of the pair implies $`N\ge 1`$. The gap gives $`|l_i-l_j|\ge 1000N^3+2A`$, and the last inequality gives $`l_i-l_j\ge -N^3-2`$. Since $`1000N^3>N^3+2`$, it follows that $`l_i-l_j\ge 1000N^3+2A`$. Put $`r^n=r-r^c`$. Then $`2\Lambda+r^c=l+r^n`$, by the [coordinate formula for twice the lowest](grh_two_mul_lowest_k_type.md) $`K`$-type. Since $`\mathrm{cas}_{\mathfrak k,l}(\mu)=\sum_b\mu_b(\mu_b+r_b^c)`$, we obtain

```math
\mathrm{cas}_{\mathfrak k,l}(\Lambda+\nu)-C=l_i-l_j+r_i^n-r_j^n+2\ge 1000N^3-2N+2\ge 4N+2.
```

Here each $`|r_b^n|`$ is at most $`N`$, and $`1000N^3\ge 6N`$ for $`N\ge 1`$. This verifies the weight hypothesis for every relevant word. The Casimir bound on $`U`$ and the invariant-form identity therefore give, for $`y\in U`$,

```math
(C+4N+2)\sum_L\|PLy\|^2\le\sum_{L,T}\|PLTy\|^2.
```

For any $`v\in M_0^\perp`$, decompose $`v=y+z`$ with $`y\in M_1`$ and $`z\in M_1^\perp`$, using the finite dimensionality of $`M_1`$. Since $`M_0\subseteq M_1`$, we have $`y\in U`$. The orthogonality implication above gives $`PLz=0`$. Also $`Tz\in M_1^\perp`$, so $`PLTz=0`$. The displayed inequality thus holds with $`v`$ in place of $`y`$.

To expand its right-hand side, write $`Q=\sum_L\|PLv\|^2`$ and $`R=\sum_{L,T}\|P[L,T]v\|^2`$. Since $`PLTv=TPLv+P[L,T]v`$, expanding the squared norms gives

```math
\sum_{L,T}\|PLTv\|^2=CQ+R+2\mathrm{Re}\sum_{L,T}\langle TPLv,P[L,T]v\rangle.
```

For $`L=E_{qp}`$ and $`T=E_{dc}`$ the commutator is $`[T,L]=\delta_{cq}E_{dp}-\delta_{pd}E_{qc}`$. This is the action of the product of two matrix units together with bracket preservation. In bounding $`R`$, enlarge the sum over $`T`$ to all pairs $`(c,d)`$ and use $`\|u-w\|^2\le 2\|u\|^2+2\|w\|^2`$. In the first resulting sum, $`c=q`$ leaves $`N`$ choices of the common index for each $`(d,p)`$. In the second, $`p=d`$ leaves $`N`$ choices for each $`(q,c)`$. Thus $`R\le 4NQ`$. Substituting these two formulas into the inequality for $`v`$ yields

```math
2\sum_L\|PLv\|^2\le 2\mathrm{Re}\sum_{L,T}\langle TPLv,P[L,T]v\rangle\qquad(v\in M_0^\perp).
```

For a family $`J`$ define

```math
B_J(v)=\sum_i\|J_i v\|^2,\qquad
D_J(v)=\sum_{i,T}\bigl(\|J_iTv\|^2-\|[T,J_i]v\|^2\bigr).
```

We now construct, for each $`k\ge 0`$, a finite $`K`$-invariant family $`J`$ with two properties. First, for $`v\in M_k^\perp`$ and each $`i`$, one has $`J_i v=0`$ and

```math
2\sum_L\|J_iLv\|^2\le 2\mathrm{Re}\sum_{L,T}\langle TJ_iLv,J_i[L,T]v\rangle.
```

Second, whenever $`v\in M_m^\perp`$ for all $`m< k`$, one has

```math
B_J(v)=0\ \Longrightarrow\ v\in M_k^\perp,
\qquad (C+2k)B_J(v)\le D_J(v).
```

For $`k=0`$ take the singleton $`(P)`$. The first property is the estimate just proved together with $`P v=0`$ on $`M_0^\perp`$. For the second, $`\ker P=M_0^\perp`$, while $`[T,P]=0`$ and $`\sum_T\|TPv\|^2=C\|Pv\|^2`$ give $`D_{(P)}(v)=CB_{(P)}(v)`$.

For the step from $`k`$ to $`k+1`$, take $`J'=(J_i L_0)_{i,L_0}`$, where $`L_0`$ ranges over all matrix-unit actions. This family is $`K`$-invariant. Suppose first that $`v\in M_{k+1}^\perp`$. Then $`L_0v\in M_k^\perp`$, so $`J_i L_0v=0`$. The action of every matrix sends $`v`$ into $`M_k^\perp`$ by linearity and the matrix-unit orthogonality implication. Both $`[L_0,L]`$ and $`[L_0,[L,T]]`$ are actions of matrix commutators, so their values on $`v`$ are killed by $`J_i`$. Consequently $`J_i L_0Lv=J_i LL_0v`$ and $`J_i L_0[L,T]v=J_i[L,T]L_0v`$. The first property for $`J_i`$ at $`L_0v`$ now gives the first property for $`J_i L_0`$ at $`v`$.

Suppose next that $`v\in M_m^\perp`$ for all $`m< k+1`$. Each $`Lv`$ is orthogonal to all $`M_m`$ with $`m< k`$, by applying the orthogonality implication to $`M_{m+1}`$. If $`B_{J'}(v)=0`$, then every $`B_J(Lv)=0`$. The second property at level $`k`$ gives $`Lv\in M_k^\perp`$ for all $`L`$. Moving each matrix-unit action across the inner product shows that $`v`$ is orthogonal to each $`LM_k`$. Since $`v\in M_k^\perp`$ as well, the recursion for $`M_{k+1}`$ gives $`v\in M_{k+1}^\perp`$.

For the inequality in the second property, fix $`i,L,T`$ and put $`b=J_i TLv`$, $`d=[T,J_i]Lv`$, and $`u=J_i[L,T]v`$. The corresponding summand in $`D_{J'}(v)`$ is $`\|b+u\|^2-\|d-u\|^2`$, since $`[T,J_i L]=[T,J_i]L+J_i[T,L]`$. Also $`b+d=TJ_i Lv`$. Expanding the difference cancels $`\|u\|^2`$ and gives, after summation,

```math
D_{J'}(v)=\sum_L D_J(Lv)+2\mathrm{Re}\sum_{i,L,T}\langle TJ_iLv,J_i[L,T]v\rangle.
```

The inequality at level $`k`$ applied to each $`Lv`$ bounds the first sum below by $`(C+2k)\sum_L B_J(Lv)`$. The first property at $`v\in M_k^\perp`$, summed over $`i`$, bounds the second sum below by $`2\sum_L B_J(Lv)`$. Together these give $`D_{J'}(v)\ge (C+2(k+1))B_{J'}(v)`$. This completes the construction.

Finally, fix $`a`$ as in the statement and use strong induction on $`t`$. If $`t\le s`$, monotonicity of the filtration gives $`a\in M_t^\perp`$ from $`a\in M_s^\perp`$. For $`t>s`$, the induction hypothesis supplies orthogonality to each $`M_m`$ with $`m< t`$. Choose the family at level $`t`$. The invariant-form identity and $`\rho(\mathrm{Cas}_{\mathfrak k}) a=\theta a`$ give $`\sum_{i,T}\|J_iTa\|^2=\theta B_J(a)`$. By the second property and the nonnegativity of the commutator squares,

```math
(C+2t)B_J(a)\le D_J(a)\le\theta B_J(a).
```

Since $`\theta\le C+s< C+2t`$, this forces $`B_J(a)=0`$. The implication in the second property now gives $`a\in M_t^\perp`$, completing the induction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirGrowth.lean#L94-L143)

```lean
/-- Let λ have gap 500n³+A, `IsUnitaryCasimirGe` hold, x be K-highest of weight Λ, M_s =
`GlModule.filtration`. If Ω_K a = θa with real θ ≤ |Λ+ρ_c|²−|ρ_c|²+s and a is orthogonal to M_s,
then a is orthogonal to every M_t. -/
lemma mem_orthogonal_filtration_of_casimirK {n} [Fintype n] {H} [NormedAddCommGroup H]
  [InnerProductSpace ℂ H] {ε A} {l : HCParam ε} {ρ : GlModule n H} {x θ} (s : ℕ) [hg :
  l.HasLargeGap A] (h : IsUnitaryCasimirGe l ρ) (hx : l.IsKHighest ρ l.lowestKType x) a
  (ha : ρ.casimirK ε a = ofReal θ • a) (hs : θ - l.casimirKValue l.lowestKType ≤ s) (h0 :
  a ∈ (ρ.filtration ε x s)ᗮ) t : a ∈ (ρ.filtration ε x t)ᗮ := by
  let F := ρ.filtration ε x
  have r {s a X} : a ∈ (F (s + 1))ᗮ → ρ X a ∈ (F s)ᗮ := by simp_all [F, ρ.apply_eq_sum X,
    mem_orthogonal', h.1, E_mem_filtration_succ]
  have := hx.finite_filtration h; let P := (F 0).starProjection.1
  have pc c d (e : ε c = ε d) v : P (ρ.E c d v) = ρ.E c d (P v) := by
    apply eq_starProjection_of_mem_of_inner_eq_zero <;>
      simp_all [P, F, ← map_sub, h.1, ↓starProjection_inner_eq_zero]
  have pk {a} : P a = 0 ↔ _ := starProjection_apply_eq_zero_iff _
  have hj : IsKInvariantForm ε ρ ![P] := ⟨P * P, by
    simp_all [commute_iff_eq, DFunLike.ext_iff, P, inner_starProjection_left_eq_right]⟩
  have g a := by simpa +contextual [h.inner_casimir, sum_filter, -Units.val_mul] using (congr(re
    ⟪P a, $(casimirK_eq_smul_of_mem_filtration (y := P a) (coe_mem _) hx.casimirK_eq_smul)⟫_ℂ))
  have w k : ∃ I, ∃ _ : Fintype I, ∃ J : I → _, IsKInvariantForm ε ρ J ∧ (∀ a ∈ (F k)ᗮ, ∀ i,
    J i a = 0 ∧ ∑ p, ∑ q, 2 * ‖J i (ρ.E q p a)‖ ^ 2 ≤ ∑ p, ∑ q, ∑ c, ∑ d with ε c = ε d, 2 * re ⟪ρ.E
    d c (J i (ρ.E q p a)), J i (⁅ρ.E q p, ρ.E d c⁆ a)⟫_ℂ) ∧ ∀ a, (∀ m < k, a ∈ (F m)ᗮ) → (¬0 <
    ∑ i, ‖J i a‖ ^ 2 → a ∈ (F k)ᗮ) ∧ (l.casimirKValue l.lowestKType + 2 * k) * ∑ i, ‖J i a‖ ^ 2 ≤
    ∑ i, ∑ c, ∑ d with ε c = ε d, (‖J i (ρ.E d c a)‖ ^ 2 - ‖⁅ρ.E d c, J i⁆ a‖ ^ 2)
  refine k.rec ⟨_, _, _, hj, fun a h0 0 ↦ ⟨pk.2 h0, ?_⟩, by simp_all [sum_filter]⟩ fun k ⟨I, _, J,
    h1, h2, h3⟩ ↦ ⟨_, _, _, h1.mul_E h,
    fun a o (p, q, i) ↦ by simpa [r o, ρ.apply_apply_eq_swap_add_bracket (.single q p 1), h2,
    ← map_bracket] using (h2 _ (r o) i), fun a o ↦ have v p q := h3 (ρ.E q p a) (by bound); ⟨by
      simp! +contextual [o, h.1, (v ..).1 _ _, F, ← inf_orthogonal, ← iInf_orthogonal,
        mem_orthogonal,
      ↓Finset.sum_pos_iff_of_nonneg], by simpa [↓@sum_comm I, add_assoc, @norm_sub_sq ℂ] using (
      add_le_add (sum_mono fun p ↦ sum_mono (v p · |>.2)) (sum_mono (h2 a (by tauto) · |>.2)))⟩⟩
  obtain ⟨y, u, z, q, rfl⟩ := (F 1).exists_add_mem_mem_orthogonal a
  simp [-map_sub, ← map_bracket, pk.2, r q]
  have := hx.casimirK_bound_of_highest h 1 (l.casimirKValue l.lowestKType + 4 * card n + 2)
    inf_le_left (by simp_all [← pk])
    (hj.mul_E h) ⟨u, (add_mem_cancel_right (orthogonal_le le_sup_left q)).1 h0⟩ ?_
  have := show ∑ p, ∑ q, ∑ c, ∑ d with ε c = ε d, ‖P (⁅ρ.E d c, ρ.E q p⁆ y)‖ ^ 2 ≤ _ by
    simp [← map_bracket, map_single_mul_single]; grw [filter_subset, norm_sub_le, add_sq_le]
  rw [(hj.mul_E h).sum_inner_casimirK h] at *; simp +contextual [pc, g, ↓re_sum, @norm_sub_sq ℂ,
    map_bracket, sum_filter, DFunLike.ite_apply, apply_ite (‖P ·‖)] at *
  rw [sum_comm] at *; linarith
  rintro (_ | ⟨⟨a, b⟩, ⟨⟩⟩) ⟨z, ⟨_, v⟩, hν, k⟩ (_ | ⟨⟨⟩⟩)
  cases k (v _ self_mem_filtration)
  obtain ⟨e, t⟩ := hg.gap a b (k ∘ v _ ∘ E_mem_filtration self_mem_filtration),
    hν.casimir_bound h (by bound)
  simp [HCParam.casimirKValue, sub_mul, wordWeight] at *
  norm_cast at *; grind [two_mul_lowestKType, twoRho, card_pos_iff.2 ⟨a⟩, le_self_pow₀]
  refine t.strongRec fun t hm ↦ have ⟨_, _, W, h2, _, h4⟩ := w t; have ⟨q, p⟩ := h4 a hm
      by_cases (fun n ↦ orthogonal_le (filtration_mono ?_) h0) q
  rify; grw [sub_le_self] at p <;> nlinarith
    [by simpa [ha] using congr(re $(h2.sum_inner_casimirK h a a))]
```
