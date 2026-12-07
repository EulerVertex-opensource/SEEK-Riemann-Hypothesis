---
type: lemma
title: "Vanishing of amplitude sums under finite-character disagreement"
status: draft
source:
  kind: note
depends_on: [grh_exists_cutoff_class_unip, grh_has_sum_amplitude_sum_change_of_weight, grh_tsum_class_cutoff_eq_one, grh_continuous_bessel_kernel, grh_bessel_kernel_bessel_u_mul, grh_bessel_fn_mul_of_mem_class_unip, grh_adelic_cutoff_finite_volume_level, grh_integral_quot_measure_stages]
uses_definitions: [grh_stably_unram, grh_filling_is_admissible, grh_side_2, grh_filling_is_stable, grh_chars_agree, grh_amplitude_sum, grh_class_unip, grh_class_cutoff, grh_rat_to_inf, grh_unipotent_char, grh_bessel_kernel, grh_rat_to_fin, grh_filling_classes, grh_g_res, grh_bessel_index, grh_amplitude, grh_terms_over, grh_subgroup_qms, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.amplitudeSum_eq_zero_of_not_charsAgree"
  module: "New.Filling.CrudeEnergy"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeEnergy.lean"
  lines: "24-41"
  statement_hash: "64bdeac27a75"
  proof_hash: "67c1bb70217e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape and $`S`$ a filling of shape $`\mathfrak{s}`$ over $`E`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity (that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md)) and that $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md). Fix a [Bessel side](../definitions/grh_side_2.md) $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$.

Write $`G=G_S(E)`$ for the unitary group of the filling over $`E`$ and $`\mathsf U(E)\le G`$ for its rational Bessel unipotent subgroup. For $`u\in \mathsf U(E)`$, put $`\chi(u)=\chi_S(u_f)`$, the [finite Bessel character](../definitions/grh_unipotent_char.md) $`\chi_S`$ evaluated on the [finite-adelic image](../definitions/grh_rat_to_fin.md) $`u_f`$ in the lattice basis. Let $`T\subseteq G`$ and assume that for every $`u,v\in \mathsf U(E)`$ and every $`\gamma\in G`$,

```math
u^{-1}\gamma v\in T\quad\Longleftrightarrow\quad\gamma\in T.
```

Assume also that for every $`\gamma\in T`$ there exist $`u,v\in \mathsf U(E)`$ with $`u\gamma=\gamma v`$ and $`\chi(u)\ne\chi(v)`$. This says that, for no $`\gamma\in T`$, $`\chi_S`$ is $`\gamma`$-invariant [↗](../definitions/grh_chars_agree.md).

Then for every $`c\in \mathcal C_S`$, every $`s\in \mathsf G_S`$, and every $`c'\in \mathcal C_S`$,

```math
A_{S,\sigma,T}(c,s,c')=0.
```

Here $`\mathcal C_S`$ is the [double-coset set](../definitions/grh_filling_classes.md) of the finite-adelic unitary group of the standard form on $`X_0`$, with the image of its rational subgroup on the left and the column level on the right. The [finite residue group](../definitions/grh_g_res.md) $`\mathsf G_S`$ is the product over $`i\in\{0,1\}`$ and $`w\in \mathcal P_i`$ (the chosen places of $`S`$ over the $`i`$-th level prime) of $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w)`$, where $`I_{\mathrm{Bessel}}`$ is the [Bessel index set](../definitions/grh_bessel_index.md) of $`\mathfrak s`$ and $`k_w`$ the residue field at $`w`$. The [amplitude sum](../definitions/grh_amplitude_sum.md) $`A_{S,\sigma,T}(c,s,c')`$ is the unordered sum of the [amplitudes](../definitions/grh_amplitude.md) $`A_{S,\sigma}(c,c',\gamma)`$ over $`\gamma\in T\cap \mathcal T(c,s,c')`$, in the complex Euclidean space indexed by pairs of Bessel coordinate tuples. A rational element $`\gamma`$ belongs to the [set of terms](../definitions/grh_terms_over.md) $`\mathcal T(c,s,c')`$ exactly when $`h_c^{-1}\gamma_fh_{c'}`$ belongs to the lattice stabilizer and reduces to $`s`$, where $`h_c`$ and $`h_{c'}`$ are the finite-adelic images of the chosen class representatives. The unordered sum uses item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Fix $`c,s,c'`$. Put $`X=T\cap \mathcal T(c,s,c')`$, $`H=\mathsf U_c(g)`$, and $`L=\mathsf U_{c'}(g)`$, the [class unipotent groups](../definitions/grh_class_unip.md). Write $`G_\infty=\prod_{v\mid\infty}G_1`$ for the archimedean group and $`\mu`$ for its Haar volume. For $`\eta\in G`$ write $`\eta_\infty`$ for its [rescaled archimedean image](../definitions/grh_rat_to_inf.md), and let $`K_\gamma(y)=\mathcal K_{S,\sigma}(\gamma,y)`$ be the [Bessel kernel](../definitions/grh_bessel_kernel.md).

Let $`Q=G/L`$ be the set of cosets $`\gamma L`$, on which $`H`$ acts by left multiplication, and put $`q_\gamma=\gamma L`$. Choose one representative $`r(O)`$ in each $`H`$-orbit $`O`$ in $`Q`$. For $`q\in Q`$, let $`H_q=\{h\in H:hq=q\}`$ and let $`\Gamma_q`$ be its image in $`G_\infty`$. By [the existence of a counting-measure cutoff](grh_exists_cutoff_class_unip.md) applied to $`H_q\le H`$, the group $`\Gamma_q`$ is discrete and there is a measurable function $`\phi_q:G_\infty\to[0,\infty]`$ that is a cutoff for its left action with counting measure. The lemma also gives, for every $`y\in G_\infty`$,

```math
\sum_{h\in H_q}\phi_q(h_\infty y)=1.
```

Put $`\beta=\beta_{c'}`$, the [class cutoff](../definitions/grh_class_cutoff.md). Since [the class cutoff sums to one](grh_tsum_class_cutoff_eq_one.md), $`\sum_{v\in L}\beta(v_\infty z)=1`$ for every $`z\in G_\infty`$. Define the weight

```math
p(\gamma,y)=\beta(\gamma_\infty^{-1})\,\mathbf 1_{\{q_\gamma=r(Hq_\gamma)\}}\,\phi_{q_\gamma}(y).
```

For each $`\gamma`$, this is measurable in $`y`$ because the first two factors are constant in $`y`$.

For fixed $`\gamma\in G`$ and $`y\in G_\infty`$, sum $`p(u\gamma v^{-1},u_\infty y)`$ over $`(u,v)\in H\times L`$. The coset of $`u\gamma v^{-1}`$ is $`u q_\gamma`$, and its inverse archimedean image is $`v_\infty(u\gamma)_\infty^{-1}`$. For each $`u`$, the sum of the $`\beta`$ factors over $`v`$ is therefore $`1`$. The other factors are independent of $`v`$. Regrouping the nonnegative sum leaves, with $`q_0=r(Hq_\gamma)`$,

```math
\sum_{\substack{u\in H\\u q_\gamma=q_0}}\phi_{q_0}(u_\infty y).
```

Choose $`a\in H`$ with $`a q_\gamma=q_0`$. The elements of $`H`$ carrying $`q_\gamma`$ to $`q_0`$ are precisely $`ha`$ with $`h\in H_{q_0}`$, because $`u q_\gamma=q_0`$ is equivalent to $`u a^{-1}q_0=q_0`$. The last sum is thus the cutoff sum for $`H_{q_0}`$ at $`a_\infty y`$, which equals $`1`$. This verifies the normalization in [the change of weight for amplitude sums](grh_has_sum_amplitude_sum_change_of_weight.md). Using the assumed stability of $`T`$, that lemma gives the family indexed by $`\gamma\in X`$ with terms

```math
I_\gamma=\int_{G_\infty}p(\gamma,y)_{\mathbb R}\,K_\gamma(y)\,d\mu(y)
```

and sum $`A_{S,\sigma,T}(c,s,c')`$. Here $`t_{\mathbb R}`$ denotes conversion to a real number as in item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The lemma also gives integrability of these weighted kernels.

Fix $`\gamma\in X`$. If $`q_\gamma\ne r(Hq_\gamma)`$, the weight vanishes identically, so $`I_\gamma=0`$. Otherwise put $`q=q_\gamma`$. Since $`t\mapsto t_{\mathbb R}`$ preserves products, $`I_\gamma`$ is $`\beta(\gamma_\infty^{-1})_{\mathbb R}`$ times the integral of $`\phi_q(y)_{\mathbb R}K_\gamma(y)`$ against $`\mu`$.

For $`h\in H_q`$, there is an $`\ell\in L`$ such that $`h\gamma=\gamma\ell`$. Thus $`\gamma_\infty^{-1}h_\infty=\ell_\infty\gamma_\infty^{-1}`$. At $`h_\infty y`$, the kernel coordinates are the products of the first Bessel factor at $`h_\infty y`$ with the conjugate of the second factor at $`\ell_\infty\gamma_\infty^{-1}y`$. By [the invariance of the Bessel function under the class unipotent subgroup](grh_bessel_fn_mul_of_mem_class_unip.md), applied to $`h\in H`$ and $`\ell\in L`$ respectively, the two factors agree with the corresponding factors at $`y`$ and $`\gamma_\infty^{-1}y`$. Hence $`K_\gamma`$ is left invariant under $`\Gamma_q`$. It is [continuous](grh_continuous_bessel_kernel.md), hence measurable. We record a general cutoff-independence identity. Let $`H_0`$ be a locally compact, second-countable Hausdorff group with $`\sigma`$-finite left Haar measure $`\lambda`$, let $`\Gamma_0\le H_0`$ be a discrete (hence countable) subgroup, let $`\alpha_1,\alpha_2\colon H_0\to[0,\infty]`$ be two measurable counting-measure cutoffs for $`\Gamma_0`$ (meaning $`\sum_{\delta\in\Gamma_0}\alpha_j(\delta y)=1`$ for every $`y\in H_0`$), and let $`f\colon H_0\to E_0`$ be a measurable left $`\Gamma_0`$-invariant function into a finite-dimensional complex normed space $`E_0`$. Since each $`\alpha_j(y)\le\sum_{\delta\in\Gamma_0}\alpha_j(\delta y)=1<\infty`$, we have $`\alpha_j(y)_{\mathbb R}=\alpha_j(y)`$. Inserting $`1=\sum_{\delta\in\Gamma_0}\alpha_2(\delta y)`$, applying Tonelli's theorem (valid since $`\Gamma_0`$ is countable and $`\lambda`$ is $`\sigma`$-finite), substituting $`x=\delta y`$ by left invariance of $`\lambda`$ and left $`\Gamma_0`$-invariance of $`\|f\|`$, and reindexing $`\delta\mapsto\delta^{-1}`$ gives

```math
\int_{H_0}\alpha_1(y)\|f(y)\|\,d\lambda(y)=\sum_{\delta\in\Gamma_0}\int_{H_0}\alpha_1(\delta^{-1}x)\alpha_2(x)\|f(x)\|\,d\lambda(x)=\int_{H_0}\alpha_2(x)\|f(x)\|\,d\lambda(x).
```

Hence $`\alpha_1 f`$ is $`\lambda`$-integrable if and only if $`\alpha_2 f`$ is $`\lambda`$-integrable. If neither is integrable, both Bochner integrals vanish by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md); if both are integrable, the same calculation with $`f`$ in place of $`\|f\|`$ (justified by Fubini's theorem since the sum of integrals of norms is finite) yields $`\int_{H_0}\alpha_1(y)_{\mathbb R}f(y)\,d\lambda(y)=\int_{H_0}\alpha_2(x)_{\mathbb R}f(x)\,d\lambda(x)=\int_{H_0}f\,d(\alpha_2\lambda)`$.

Since $`\phi_q`$ witnesses the existence of a measurable counting-measure cutoff for $`\Gamma_q`$ on $`G_\infty`$, the classically chosen density $`\beta_{\Gamma_q}`$ of the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) $`\beta_{\Gamma_q}\mu`$ also satisfies $`\sum_{\delta\in\Gamma_q}\beta_{\Gamma_q}(\delta y)=1`$ for all $`y\in G_\infty`$. Applying cutoff independence on $`G_\infty`$ with $`\Gamma_0=\Gamma_q`$, $`\alpha_1=\phi_q`$, $`\alpha_2=\beta_{\Gamma_q}`$, and $`f=K_\gamma`$ identifies $`\int_{G_\infty}\phi_q(y)_{\mathbb R}K_\gamma(y)\,d\mu(y)`$ with $`\int_{G_\infty}K_\gamma\,d(\beta_{\Gamma_q}\mu)`$.

Since $`\gamma\in T`$, choose $`u,v\in \mathsf U(E)`$ with $`u\gamma=\gamma v`$ and $`\chi(u)\ne\chi(v)`$. The definition of $`\chi_S`$ and the unit modulus of the self-dual character give $`|\chi(u)|=|\chi(v)|=1`$. Thus $`\lambda=\chi(u)^{-1}\chi(v)`$ has modulus one and $`\lambda\ne1`$. Substituting $`u\gamma v^{-1}=\gamma`$ into [the unipotent equivariance of the Bessel kernel](grh_bessel_kernel_bessel_u_mul.md) gives

```math
K_\gamma(u_\infty y)=\lambda K_\gamma(y)\qquad(y\in G_\infty).
```

The group $`G_\infty`$ is a finite product of locally compact, second-countable Hausdorff complex unitary groups with their Borel structures and Haar measures. The kernel takes values in a complete complex Euclidean space. Write $`F=K_\gamma`$ and $`w=u_\infty`$. The quotient-integral vanishing lemma applies to any continuous, left $`\Gamma_q`$-invariant $`F`$ satisfying $`F(wy)=\lambda F(y)`$ for all $`y`$, with $`|\lambda|=1`$ and $`\lambda\ne1`$. To see why $`w`$ may be any element of $`G_\infty`$, put

```math
D(s,y)=\|F(swy)-\lambda F(sy)\|,\qquad M=\{m\in G_\infty:D(ms,y)=D(s,y)\text{ for all }s,y\}.
```

This stabilizer is a closed subgroup by continuity. Left invariance of $`F`$ gives $`\Gamma_q\le M`$, and $`F(wy)=\lambda F(y)`$ with $`|\lambda|=1`$ gives $`w\in M`$. For $`s\in M`$, $`D(s,y)=D(1,y)=0`$, so $`F(swy)=\lambda F(sy)`$.

Suppose the quotient integral were nonzero. Then $`F`$ is integrable for the cutoff-weighted measure by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Let $`\nu`$ be left Haar measure on $`M`$. The left action of the closed subgroup $`M`$ on $`G_\infty`$ is proper, so [cutoff existence, part 1](grh_adelic_cutoff_finite_volume_level.md) gives a cutoff $`b`$ for inverse Haar measure on $`M`$ (a right Haar measure). To see that the weighted measure $`b\mu`$ is $`s`$-finite even though $`b`$ may take the value $`+\infty`$, observe that $`G_\infty`$ is locally compact, second-countable, and Hausdorff, hence $`\sigma`$-compact, so its Haar measure $`\mu`$ is $`\sigma`$-finite; partition $`G_\infty`$ into countably many pairwise disjoint measurable sets $`(E_i)_{i\ge 0}`$ with $`\mu(E_i)<\infty`$. For each integer $`j\ge 1`$, set $`b_j(y)=\min(b(y),j)-\min(b(y),j-1)`$. Each $`b_j\colon G_\infty\to[0,1]`$ is measurable, and $`\sum_{j=1}^\infty b_j(y)=b(y)`$ for every $`y\in G_\infty`$ (including where $`b(y)=\infty`$, since every $`b_j(y)=1`$ there). By the monotone convergence theorem, $`b\mu=\sum_{i\ge 0}\sum_{j\ge 1}(\mathbf 1_{E_i}b_j)\mu`$ is a countable sum of finite measures (each of total mass at most $`\mu(E_i)<\infty`$), so $`b\mu`$ is $`s`$-finite. By left invariance of $`\mu`$ and Tonelli's theorem for the $`s`$-finite measures $`b\mu`$ and $`\nu`$, the map $`(y,s)\mapsto sy`$ sends $`(b\mu)\otimes\nu`$ to $`\mu`$: its density at $`x`$ is $`\int_M b(s^{-1}x)\,d\nu(s)=1`$. Thus [unfolding the quotient integral in stages](grh_integral_quot_measure_stages.md) applies to the inclusion $`M\hookrightarrow G_\infty`$ with the $`s`$-finite outer measure $`b\mu`$ and $`\Gamma_q`$ discrete in both groups. Since the outer integral is nonzero, for some $`y`$ the inner integral $`J=\int_{\Gamma_q\backslash M}F(sy)\,d\bar\nu(s)`$ is nonzero, where $`\bar\nu`$ denotes the counting-cutoff measure associated to $`\nu`$.

Right translation $`s\mapsto sw`$ on $`M`$ commutes with the left $`\Gamma_q`$-action and pushes $`\nu`$ to $`d\nu`$ for some real $`d>0`$ by uniqueness of left Haar measure. If $`\beta_M`$ is the chosen counting-measure cutoff for $`\Gamma_q`$ on $`M`$ (which exists by [cutoff existence, part 3](grh_adelic_cutoff_finite_volume_level.md), since $`M`$ is locally compact, second-countable and Hausdorff and $`\Gamma_q`$ is discrete), then for any left $`\Gamma_q`$-invariant measurable function $`f`$, substituting $`s'=sw`$ gives $`\int_M f(sw)\beta_M(s)\,d\nu(s)=d\int_M f(s')\beta_M(s'w^{-1})\,d\nu(s')`$. Because right translation by $`w^{-1}`$ commutes with left multiplication by $`\Gamma_q`$, the function $`s'\mapsto\beta_M(s'w^{-1})`$ is again a measurable counting-measure cutoff for $`\Gamma_q`$ on $`M`$, so the cutoff-independence identity proved above identifies this integral with $`d\int_M f\,d\bar\nu`$. The counting cutoff exists by [cutoff existence, part 3](grh_adelic_cutoff_finite_volume_level.md), since $`M`$ is locally compact, second-countable and Hausdorff and $`\Gamma_q`$ is discrete. Applied to $`s\mapsto F(sy)`$, right translation thus gives $`dJ`$, while $`F(swy)=\lambda F(sy)`$ gives $`\lambda J`$. Since $`J\ne0`$, this forces $`\lambda=d`$, contrary to $`|\lambda|=1`$ and $`\lambda\ne1`$. Hence the quotient integral vanishes, and so does $`I_\gamma`$.

Every term in the family with sum $`A_{S,\sigma,T}(c,s,c')`$ is zero. The zero family has sum zero, including when $`X`$ is empty. Uniqueness of the sum gives $`A_{S,\sigma,T}(c,s,c')=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeEnergy.lean#L24-L41)

```lean
/-- Under the standing hypotheses, if T is stable under the rational points of 𝖴 on both sides
and no γ in T satisfies `Filling.CharsAgree` (agreement of the finite characters on 𝖴 ∩ γ𝖴γ⁻¹),
then the sum of amplitudes of T over every (c, s, c') vanishes. -/
lemma Filling.amplitudeSum_eq_zero_of_not_charsAgree [StablyUnram E]
    [S.IsAdmissible] [Side] {T} (hT :
  S.IsStable T) (h : ∀ γ ∈ T, ¬S.CharsAgree γ) c s c' : S.amplitudeSum T c s c' = 0 := by
  choose φ _ w _ q using (S.exists_cutoff_classUnip <| stabilizer _ (α := _ ⧸ S.classUnip c') ·)
  choose a e using @Quotient.mk_out _ (orbitRel (S.classUnip c) (_ ⧸ S.classUnip c'))
  refine (hasSum_amplitudeSum_change_of_weight hT c s _ (fun γ ↦ (S.classCutoff c' (S.ratToInf
    γ)⁻¹ * indicator {x | x = a x • x} 1 γ) • φ γ) fun γ _ y ↦ ?_).1.unique (hasSum_zero.congr_fun
    fun γ ↦ (h _ γ.2.1).imp_symm fun n _ a _ b e ↦ eq_of_inv_mul_eq_one (n.imp_symm fun z ↦ ?_))
  simp [tsum_classCutoff_eq_one, show ∀ u : S.classUnip c, ↑(u * γ) =
    u • (γ : _ ⧸ S.classUnip c') by tauto]
  erw [← (Equiv.mulRight (a γ)).tsum_eq, ← w (a γ • γ) (S.ratToInf (a γ) * y),
    tsum_subtype _ fun u : S.classUnip c ↦ φ _ (S.ratToInf u * _)]
  simp +contextual [indicator, *, mul_assoc, mul_smul]
  simp [mul_smul, integral_smul, (fun i ↦ ((q γ).integral_orbitMeasure i).symm.trans
    (integral_quotMeasure_eq_zero_of_twist volume (i ⟨·, ·⟩) continuous_besselKernel
    (by simp [unipotentChar]) z (mul_inv_eq_of_eq_mul e ▸ besselKernel_besselU_mul a b γ))) fun ⟨_,
    u, h, rfl⟩ y ↦ by simp [besselKernel, mul_assoc, besselFn_mul_of_mem_classUnip u,
    ← besselFn_mul_of_mem_classUnip ⟨_, QuotientGroup.eq.1 h.symm⟩ (_ * y)]]
```
