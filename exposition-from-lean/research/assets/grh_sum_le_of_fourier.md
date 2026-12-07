---
type: lemma
title: "One-sided Poisson summation bound on the adeles of a totally complex field"
status: draft
source:
  kind: note
depends_on: [lib_local_character_annihilator_inverse_different, grh_exists_has_fund_domain_to_adele, grh_average_quot_measure_eq_quot_mean, lib_adele_ring_self_dual, lib_quotient_integral_formula]
uses_definitions: [grh_place_embedding, grh_a, grh_std_add_char, grh_to_adele_2, grh_quot_mean, grh_is_dual_family_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsDualFamily.sum_le_of_fourier"
  module: "Lib.Adelic.Adeles.OneSidedPoisson"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/OneSidedPoisson.lean"
  lines: "16-47"
  statement_hash: "68f9e022b592"
  proof_hash: "4cd336b78731"
---

## Statement

**Setting.** $`E`$ is a totally complex number field. For each infinite place $`w`$ we fix a complex embedding $`\Phi_w`$ of $`E`$ inducing $`w`$ ([a choice of a complex embedding for each infinite place](../definitions/grh_place_embedding.md)). Let $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ be the [adele ring](../definitions/grh_a.md), where $`\mathbb A_{E,f}`$ is the ring of finite adeles. Let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota(a)=((\Phi_w(a))_w,a)`$, and let $`\Lambda=\iota(E)\subset\mathbb A_E`$ be the diagonal subgroup, written $`E`$ in $`\mathbb A_E/E`$.

The measure $`\mathrm{vol}`$ on $`\mathbb A_E`$ is the product of Lebesgue measure on $`\mathbb C^{V_E^\infty}`$ (the standard measure on each $`\mathbb C`$) and the Haar measure $`\mu_f`$ on $`\mathbb A_{E,f}`$ normalised by $`\mu_f(\widehat{\mathcal O}_E)=2^{r_2}/\sqrt{|\mathrm{disc}E|}`$. Here $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles.

The character is the [standard additive character](../definitions/grh_std_add_char.md) $`\psi_E(x)=\mathbf e\bigl(-\sum_w 2\mathrm{Re}x_w\bigr)\cdot\psi_{E,f}(x_f)`$, with $`\mathbf e(t)=\exp(2\pi i t)`$, where $`\psi_{E,f}(y)=\mathbf e(\mathrm{Tr}_{E/\mathbb Q}a)`$ for any $`a\in E`$ with $`y-a\in\widehat{\mathcal O}_E`$.

**Theorem.** Let $`S\in\mathbb R`$ and $`F\colon\mathbb A_E\to\mathbb R`$. Assume:

1. $`F`$ is $`\mathrm{vol}`$-integrable;
2. $`F(x)\ge 0`$ for all $`x`$;
3. $`T`$ is a finite subset of $`\Lambda`$ and $`F`$ is lower semicontinuous at every $`t\in T`$;
4. for every finite set $`Y\subset E`$, $`\sum_{\xi\in Y}|\widehat F(\xi)|\le S`$, where $`\widehat F(\xi):=\int_{\mathbb A_E}\psi_E(\iota(\xi)\cdot(-x))\,F(x)\,d\mathrm{vol}(x)\in\mathbb C`$.

Then $`\sum_{t\in T}F(t)\le S`$.

## Proof

Write $`\psi`$ for the standard character of [Self-duality of the adele ring under the standard character](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md) for $`K=E`$ (identifying $`\prod_{w\mid\infty}E_w`$ with $`\mathbb C^{V_E^\infty}`$ via the chosen embeddings $`\Phi_w`$), and write $`\xi x`$ for $`\iota(\xi)x`$.

**Character identification.** We have $`\psi_E=\psi`$. At a complex place $`\psi_w(z)=\exp(-2\pi i\mathrm{Tr}_{\mathbb C/\mathbb R}z)=\mathbf e(-2\mathrm{Re}z)`$. At a finite place $`\psi_v`$ is trivial on $`\mathcal O_v`$, since $`1\in\mathcal O_v\subseteq\mathfrak D_v^{-1}`$ ([annihilator of the local integers](../library/tate_fourier_analysis/assets/lib_local_character_annihilator_inverse_different.md)); and for $`a\in E`$ the triviality $`\psi(\iota(a))=1`$ gives $`\prod_{v<\infty}\psi_v(a)=\prod_{w\mid\infty}\psi_w(\Phi_w(a))^{-1}=\mathbf e(\mathrm{Tr}_{E/\mathbb Q}a)`$. So for $`y\in\mathbb A_{E,f}`$ and $`a\in E`$ with $`y-a\in\widehat{\mathcal O}_E`$, the finite part of $`\psi`$ at $`y`$ is $`\mathbf e(\mathrm{Tr}_{E/\mathbb Q}a)=\psi_{E,f}(y)`$. Consequently
```math
\widehat F(\xi)=\int_{\mathbb A_E}F(x)\,\psi(-\xi x)\,d\mathrm{vol}(x).
```

**The quotient.** Let $`Q=\mathbb A_E/\Lambda`$ with projection $`\pi`$, and let $`dq`$ be the Haar probability measure on the compact group $`Q`$. By [the volume-one fundamental domain](grh_exists_has_fund_domain_to_adele.md) there is a measurable $`D`$, contained in a compact set $`C`$, of volume $`1`$, such that every $`x\in\mathbb A_E`$ has exactly one translate $`x+\lambda`$, $`\lambda\in\Lambda`$, in $`D`$. Since $`D`$ has positive Haar measure, $`D-D`$ contains a neighbourhood of $`0`$. Uniqueness of the representative in $`D`$ gives $`(D-D)\cap\Lambda=\{0\}`$, so $`\Lambda`$ is discrete and hence closed in the Hausdorff group $`\mathbb A_E`$. The quotient $`Q=\pi(C)`$ is compact. Apply the [quotient integral formula](../library/deitmar_harmonic_analysis/assets/lib_quotient_integral_formula.md) with $`\mathrm{vol}`$ on $`\mathbb A_E`$ and counting measure on $`\Lambda`$. Both groups are locally compact and abelian, so their modular functions are trivial. The formula gives an invariant measure $`\nu`$ on $`Q`$ for which integration of the sum over each coset recovers the ambient integral of every $`L^1`$ function. The coset sum of $`\mathbf 1_D`$ is identically $`1`$, so $`\nu(Q)=\mathrm{vol}(D)=1`$ and $`\nu=dq`$. For each Borel set $`B\subseteq Q`$, the coset sum of $`\mathbf 1_{D\cap\pi^{-1}(B)}`$ is $`\mathbf 1_B`$, giving $`\pi_*(\mathrm{vol}|_D)=dq`$.

For $`u\in L^1(\mathbb A_E)`$ the coset sum converges absolutely for $`dq`$-almost every $`q`$, by the formula applied to $`|u|`$. For measurable $`u\ge0`$, take bounded truncations on increasing finite unions of the countably many translates of $`C`$ that cover $`\mathbb A_E`$. Monotone convergence in the coset sum and both integrals then gives the same identity. In either case,
```math
\int_{\mathbb A_E}u\,d\mathrm{vol}=\int_Q\sum_{\lambda\in\Lambda}u(\tilde q+\lambda)\,dq,\qquad\text{(U)}
```
where $`\tilde q\in\mathbb A_E`$ is any representative of $`q`$; a $`\Lambda`$-periodic function of $`x`$ is regarded as a function on $`Q`$ in the same way.
For $`\xi\in E`$ the function $`x\mapsto\psi(\xi x)`$ is $`\Lambda`$-periodic, since $`\psi`$ is trivial on $`\Lambda`$.

**Claim (Fourier inversion on $`Q`$).** Let $`G\colon\mathbb A_E\to\mathbb C`$ be continuous and $`\Lambda`$-periodic, and put $`c_\xi=\int_QG(q)\psi(\xi q)\,dq`$ for $`\xi\in E`$. If $`\sum_{\xi\in E}|c_\xi|<\infty`$, then $`G(x)=\sum_{\xi\in E}c_\xi\,\psi(-\xi x)`$ for every $`x\in\mathbb A_E`$.

*Proof.* For each $`\xi\in E`$, the continuous $`\Lambda`$-periodic function $`x\mapsto\psi(-\xi x)`$ descends to a continuous unitary character $`\chi_\xi\in C(Q,\mathbb C)`$ with $`\chi_\xi(\pi(x))=\psi(-\xi x)`$, $`\chi_0=1`$, $`\chi_\xi\chi_\eta=\chi_{\xi+\eta}`$, and $`\overline{\chi_\xi}=\chi_{-\xi}`$. By [Self-duality of the adele ring under the standard character](../library/tate_fourier_analysis/assets/lib_adele_ring_self_dual.md), the family $`(x\mapsto\psi(\xi x))_{\xi\in E}`$ is a [dual family](../definitions/grh_is_dual_family_2.md) for $`\Lambda`$: if $`\chi_\xi\equiv 1`$ then $`\psi(-\xi x)=1`$ for all $`x\in\mathbb A_E`$, so $`\iota(\xi)=0`$ (item 2) and hence $`\xi=0`$; and if $`\chi_\xi(\pi(x))=\chi_\xi(\pi(y))`$ for all $`\xi\in E`$, then $`\psi(\xi(y-x))=1`$ for all $`\xi\in E`$, so $`y-x\in\Lambda`$ (item 3) and hence $`\pi(x)=\pi(y)`$. In particular, $`\Lambda=\bigcap_{\xi\in E}\{x\in\mathbb A_E:\psi(\xi x)=1\}`$ is closed, so $`Q=\pi(C)`$ is compact Hausdorff and the family $`\{\chi_\xi:\xi\in E\}`$ separates the points of $`Q`$.

If $`\alpha\in E`$ is nonzero, nondegeneracy gives $`x_0\in\mathbb A_E`$ with $`\chi_\alpha(\pi(x_0))\ne 1`$; by translation invariance of $`dq`$, $`\chi_\alpha(\pi(x_0))\int_Q\chi_\alpha(q)\,dq=\int_Q\chi_\alpha(q+\pi(x_0))\,dq=\int_Q\chi_\alpha(q)\,dq`$, so $`\int_Q\chi_\alpha(q)\,dq=0`$. Since $`\int_Q\chi_0\,dq=1`$, this yields the orthogonality relation
```math
\int_Q\chi_\xi(q)\overline{\chi_\eta(q)}\,dq=\int_Q\chi_{\xi-\eta}(q)\,dq=\begin{cases}1,&\xi=\eta,\\0,&\xi\ne\eta.\end{cases}
```
Define $`H(q)=\sum_{\xi\in E}c_\xi\chi_\xi(q)`$ on $`Q`$. Since $`|\chi_\xi(q)|=1`$ and $`\sum_{\xi\in E}|c_\xi|<\infty`$, the net of finite partial sums converges absolutely and uniformly on $`Q`$, so $`H\in C(Q,\mathbb C)`$. For every $`\eta\in E`$, multiplying by $`\overline{\chi_\eta}`$ preserves uniform convergence, and integrating term by term against the probability measure $`dq`$ gives
```math
\int_Q H(q)\overline{\chi_\eta(q)}\,dq=\sum_{\xi\in E}c_\xi\int_Q\chi_\xi(q)\overline{\chi_\eta(q)}\,dq=c_\eta=\int_Q G(q)\overline{\chi_\eta(q)}\,dq,
```
regarding $`G`$ as an element of $`C(Q,\mathbb C)`$ and using $`\overline{\chi_\eta(q)}=\psi(\eta q)`$.

Let $`\mathcal A\subseteq C(Q,\mathbb C)`$ be the $`\mathbb C`$-linear span of $`\{\chi_\xi:\xi\in E\}`$. Because $`\{\chi_\xi:\xi\in E\}`$ contains $`1`$ and is closed under multiplication and complex conjugation, $`\mathcal A`$ is a unital conjugation-closed subalgebra of $`C(Q,\mathbb C)`$ that separates the points of the compact Hausdorff space $`Q`$. By the complex Stone–Weierstrass theorem, $`\mathcal A`$ is dense in $`C(Q,\mathbb C)`$ for the uniform norm $`\|\cdot\|_\infty`$. Put $`\Delta=G-H\in C(Q,\mathbb C)`$. By the identity above and linearity, $`\int_Q\Delta(q)\overline{p(q)}\,dq=0`$ for every $`p\in\mathcal A`$. Given any $`\varepsilon>0`$, choose $`p\in\mathcal A`$ with $`\|\Delta-p\|_\infty\le\varepsilon`$; since $`dq`$ is a probability measure,
```math
\int_Q|\Delta(q)|^2\,dq=\int_Q\Delta(q)\overline{\bigl(\Delta(q)-p(q)\bigr)}\,dq\le\|\Delta\|_\infty\|\Delta-p\|_\infty\le\|\Delta\|_\infty\varepsilon.
```
Since $`\varepsilon>0`$ is arbitrary, $`\int_Q|\Delta(q)|^2\,dq=0`$. Because $`|\Delta|^2\ge 0`$ is continuous and the Haar measure $`dq`$ assigns positive measure to every nonempty open subset of $`Q`$, we have $`\Delta(q)=0`$ for all $`q\in Q`$. Thus $`G(x)=H(\pi(x))=\sum_{\xi\in E}c_\xi\psi(-\xi x)`$ for every $`x\in\mathbb A_E`$.

**A lower bound.** Fix a real $`m<\sum_{t\in T}F(t)`$; we show $`m\le S`$. Each function $`x\mapsto F(x+t)`$, $`t\in T`$, is lower semicontinuous at $`0`$, hence so is their finite sum, whose value at $`0`$ exceeds $`m`$. So there is an open neighbourhood $`U`$ of $`0`$ with $`\sum_{t\in T}F(u+t)>m`$ for all $`u\in U`$. Since $`\pi`$ is open and $`Q`$ is compact Hausdorff, Urysohn's lemma gives a continuous $`\varphi\colon Q\to[0,1]`$ with $`\varphi(0)=1`$ that vanishes outside $`\pi(U)`$. Then $`\int_Q\varphi\,dq>0`$, because Haar measure charges the nonempty open set $`\{\varphi>1/2\}`$.

Put $`P_F(x)=\sum_{\lambda\in\Lambda}F(x+\lambda)\in[0,\infty]`$. If $`\varphi(\pi x)>0`$, then $`x=u+\lambda_0`$ with $`u\in U`$ and $`\lambda_0\in\Lambda`$, and since $`F\ge0`$ and $`T\subseteq\Lambda`$,
```math
P_F(x)=P_F(u)\ge\sum_{t\in T}F(u+t)>m.
```
Hence $`\varphi(\pi x)P_F(x)\ge m\,\varphi(\pi x)`$ for every $`x`$. Applying (U) to the integrable function $`x\mapsto\varphi(\pi x)F(x)`$ gives
```math
I:=\int_{\mathbb A_E}\varphi(\pi x)F(x)\,d\mathrm{vol}(x)=\int_Q\varphi(q)P_F(q)\,dq\ge m\int_Q\varphi\,dq.
```

**An upper bound.** Let $`G(z)=\int_{\mathbb A_E}\varphi(\pi(z+x))F(x)\,d\mathrm{vol}(x)`$. By dominated convergence $`G`$ is continuous; it is $`\Lambda`$-periodic, and $`G(0)=I`$. For $`\xi\in E`$, Fubini's theorem (the integrand is bounded by $`|F(x)|`$, and $`dq`$ is a probability measure) and the substitution $`q\mapsto q-\pi(x)`$ in $`Q`$ give
```math
c_\xi=\int_{\mathbb A_E}F(x)\int_Q\varphi(q+\pi(x))\psi(\xi q)\,dq\,d\mathrm{vol}(x)=\widehat F(\xi)\,\widehat\varphi(\xi),\qquad \widehat\varphi(\xi)=\int_Q\varphi(q)\psi(\xi q)\,dq.
```
Since $`|\widehat\varphi(\xi)|\le\int_Q\varphi\,dq`$, hypothesis 4 gives $`\sum_{\xi\in Y}|c_\xi|\le S\int_Q\varphi\,dq`$ for every finite $`Y\subseteq E`$. So the coefficients of $`G`$ are absolutely summable, and the Claim at $`x=0`$ gives
```math
I=\mathrm{Re}G(0)=\sum_{\xi\in E}\mathrm{Re}c_\xi\le\sum_{\xi\in E}|c_\xi|\le S\int_Q\varphi\,dq,
```
where $`I`$ is real.

**Conclusion.** Combining the two bounds, $`m\int_Q\varphi\,dq\le S\int_Q\varphi\,dq`$, and dividing by $`\int_Q\varphi\,dq>0`$ gives $`m\le S`$. As $`m<\sum_{t\in T}F(t)`$ was arbitrary, $`\sum_{t\in T}F(t)\le S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/OneSidedPoisson.lean#L16-L47)

```lean
/-- One-sided Poisson summation on the adeles of E: let F ≥ 0 be integrable and lower
semicontinuous at the points of a finite set T ⊂ E. If S bounds all finite sums of |∫
ψ(−ξx)F(x) dx| over ξ in E, then ∑_{t∈T} F(t) ≤ S. -/
lemma IsDualFamily.sum_le_of_fourier {E} [Field E] [NumberField E] [IsTotallyComplex E]
  [PlaceEmbedding E] {S} {F : 𝔸 E → ℝ} (hF : Integrable F) (h₀ : 0 ≤ F) (T : Finset (ratAdeles E))
  (hT : ∀ t ∈ T, LowerSemicontinuousAt F t) (hS : ∀ Y, ∑ i ∈ Y, ‖∫ x, stdAddChar E (toAdele
  i * -x) * ofReal (F x)‖ ≤ S) : ∑ t ∈ T, F t ≤ S := le_of_forall_lt_imp_le_of_dense fun m _ ↦ by
  choose f _ fc f₀ hf _ using exists_continuousMap_one_of_isCompact_subset_isOpen
    isCompact_singleton (isOpenMap_coe _ isOpen_setOfPred_eventually_nhds) (forall_eq.2 ⟨0,
    lowerSemicontinuousAt_sum (a := T) (add_zero ·.1 ▸ hT _ · |>.comp (by fun_prop)) m (by simpa),
    mk_zero (ratAdeles E)⟩)
  refine have p : IsContPeriodic (ratAdeles E) (f ·) := ⟨by fun_prop, ?_⟩
    have J := f.2.integral_pos_of_hasCompactSupport_nonneg_nonzero (μ := addHaarMeasure ⊤) (x := 0)
      fc hf ?_
    have := (average_quotMeasure_eq_quotMean _ volume p).symm
    have c Y := by
      grw [← hS, mul_sum]; gcongr; simp [quotMean, ← integral_const_mul, ← mul_assoc]
      rw [integral_integral_swap ((hF.comp_snd _).ofReal.bdd_mul (c := 1) ((isDualFamily_ratAdeles.1
        x).integrable_out.1.comp_fst.mul (by fun_prop)) ?_)]
      simp [↓integral_mul_const, AddChar.map_neg_eq_inv, mul_right_comm, by
        simpa [quotMean, ← eq_inv_mul_iff_mul_eq₀] using mul_quotMean_translate p x]
      grw [mul_comm, norm_integral_le_integral_norm]; simp_all [norm_coe, abs_of_nonneg]
    le_of_mul_le_mul_left (.trans ?_ (le_of_tendsto' (hasSum_re
      (isDualFamily_ratAdeles.fourier_inversion (F := fun z ↦ ∫ x, f (.mk'' (z + x)) * F x)
      ⟨continuous_of_dominated (by fun_prop) ?_ hF (.of_forall (by fun_prop)), ?_⟩
      (summable_of_sum_le ?_ c).of_norm (fun _ ↦ rfl) 0)) ((sum_le_sum ?_).trans ∘' c))) J <;>
    simp_all [quotMean, Pi.le_def, norm_coe, mul_le_of_le_one_left, abs_of_nonneg, ← eq_zero_iff,
    re_le_norm, ← ofReal_mul, integral_complex_ofReal, ← integral_mul_const, average_eq_integral]
  refine (measurePreserving_addOrbitMeasure.fubini (hF.bdd_mul (by fun_prop) (.of_forall
    (f.norm_coe_le_norm ·)))).elim fun I ↦ (integral_mono_ae (.mul_const (.of_integral_ne_zero
    J.ne') _) I.integral_prod_left (I.prod_right_ae.mono fun x h ↦ ?_)).trans_eq
  cases (hf x).eq_or_lt' <;> simp_all [-integral_const_mul, AddSubgroup.vadd_def, (eq_zero_iff _).2]
  choose u hu e using f₀ (subset_closure (ne_of_gt ‹_›))
  grw [hu.self_of_nhds]; simpa [add_assoc, mul_sum] using! sum_le_hasSum (T.map (addRightEmbedding
    ⟨_, eq_iff_sub_mem.1 e⟩)) (by aesop) (hasSum_integral_measure h)
```
