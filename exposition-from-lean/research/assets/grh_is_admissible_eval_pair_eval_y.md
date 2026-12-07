---
type: lemma
title: "Admissibility of the finite evaluation for consecutive pairs of lifts"
status: draft
source:
  kind: note
depends_on: [grh_spans_lattice_grading_y, grh_is_admissible_eval_fin_eval, grh_generator_spec, grh_not_is_chosen_of_n_mem, grh_v_chosen_idele, grh_is_split_level_pi_places, grh_pi_idele_spec, grh_inv_x_fin_mul_vec_mem_of_spans_lattice, grh_m_eq_two_mul_varrho_add_two, grh_star_norm_neg_one_mul_self, grh_pi_mul_star]
uses_definitions: [grh_data_u3f1, grh_is_admissible_eval, grh_data_n_2, grh_pi_places, grh_pi_g_bar, grh_pair_eval_y, grh_spans_lattice, grh_chosen_idele, grh_is_chosen, grh_self_or_conj, grh_idele_a, grh_norm_neg_one, grh_last_grading, grh_space_y, grh_pi_idele, grh_data_e, grh_parameters_2, grh_data_2, grh_data_x, grh_init_index, grh_flip_space, grh_is_admissible_coeffs, grh_translate_sum, grh_residue_over_n, grh_grading_y, grh_last_pair, grh_middle_pair, grh_is_neighbour_vector, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isAdmissibleEval_pairEvalY"
  module: "New.Seesaw.GoodDatumExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GoodDatumExists.lean"
  lines: "21-38"
  statement_hash: "04d5c59382dd"
  proof_hash: "a2526cbc0b2d"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, $`R=\widehat{\mathcal O}_E`$, $`N`$ the [chosen prime level](../definitions/grh_data_n_2.md), and $`\varrho=\max\{\lfloor m/2\rfloor-1,0\}`$ the [truncated half-count of lifts](../definitions/grh_data_u3f1.md), where $`m`$ is the number of theta lifts. Let $`\mathcal P_\pi`$ be the [finite set of places dividing](../definitions/grh_pi_places.md) the chosen $`\pi`$ with $`\pi\bar\pi=N`$. Let $`\beta\in R`$ be the diagonal image of the [complex conjugate](../definitions/grh_pi_g_bar.md) $`\overline{\pi_G}`$ of the image of $`\pi_G`$ in $`\mathcal O_E`$.

For every $`i\in\mathbb N`$ with $`i\le\varrho`$, let $`Y_j`$ be the [chosen framed space](../definitions/grh_space_y.md), let $`I_{X_j}=\mathrm{Fin}(n_j-1)\sqcup\{*\}`$ be the [basis index set](../definitions/grh_data_x.md), formed from the [initial basis indices](../definitions/grh_init_index.md) $`\mathrm{Fin}(n_j-1)`$, and let $`S_j`$ be the standard definite space on $`I_{X_j}`$. Here $`*`$ denotes the distinguished last index in each $`I_{X_j}`$. Write $`Y_j^-`$ for the [opposite Hermitian space](../definitions/grh_flip_space.md) with its prescribed adelic frame, and $`\mathcal W_f`$ for the span of the finite Heisenberg translates of the vacuum in the Weil model $`\mathcal S`$. The complex-linear map $`\mathrm{ev}_i`$, the [finite evaluation for two consecutive arrows](../definitions/grh_pair_eval_y.md), has domain and codomain
```math
\mathcal S\bigl(\mathrm{Hom}(Y_{2i+1},Y_{2i}^-\oplus Y_{2i+2})\bigr)
\longrightarrow
\mathcal W_f\bigl(\mathrm{Hom}(S_{2i},S_{2i+1})\bigr)
\otimes_{\mathbb C}
\mathcal W_f\bigl(\mathrm{Hom}(S_{2i+1},S_{2i+2})\bigr).
```
Then $`\mathrm{ev}_i`$ is an [admissible evaluation](../definitions/grh_is_admissible_eval.md) at $`(N,\mathcal P_\pi,\beta)`$ with the default weights. Explicitly, put weight $`\beta`$ on rows belonging to $`Y_{2i}`$ and weight $`\bar\beta`$ on rows belonging to $`Y_{2i+2}`$. For $`n\in\mathbb N`$, let $`A_n`$ be the set of pairs $`(t,t')`$ of finite adelic matrices on the two target Hom index sets for which every entry of $`\bar\beta t`$ and $`\bar\beta t'`$ is integral at each finite place away from $`n`$. Put
```math
M_i=\left|\mathrm{Map}\bigl((I_{X_{2i}}\sqcup I_{X_{2i+2}})\times I_{X_{2i+1}},R/(\beta)\bigr)\right|.
```
There exists $`C\in\mathbb C`$ such that for every $`n\in\mathbb N`$ and every proposition $`q`$, if $`\gcd(N,n)=1`$, then the following holds for every finite adelic matrix $`y`$ on the source Hom index set whose entries become integral away from $`n`$ after multiplication by their row weights. There is a finitely supported complex coefficient function $`r`$ on pairs of target translation matrices that is an [admissible coefficient vector](../definitions/grh_is_admissible_coeffs.md) for $`(A_n,n,M_i,q,1)`$ and satisfies
```math
\mathrm{ev}_i\bigl(\varrho_f(y)\,\varphi^\circ\bigr)
=\sum_{(t,t')\in\mathrm{supp}r} r(t,t')\,C\,\tau_N
\bigl(\varrho_f(t)\,\varphi^\circ\otimes\varrho_f(t')\,\varphi^\circ\bigr).
```
Here $`\varrho_f`$ denotes the finite Heisenberg operator on the indicated model, $`\varphi^\circ`$ its vacuum, and $`\tau_N`$ is the [translation sum](../definitions/grh_translate_sum.md) at the places of $`\mathcal P_\pi`$ on the target tensor product. This operator sums over $`u:I_{X_{2i+1}}\to(\mathbb Z/N\mathbb Z)^{\mathcal P_\pi}`$. At index $`j\in I_{X_{2i+1}}`$ it uses the shift $`-a(u(j))`$, with $`a`$ the [finite adele attached to the residues divided](../definitions/grh_residue_over_n.md) by $`N`$, in the distinguished column of the first factor and the conjugate of that shift in the distinguished row of the second factor, with zero shifts elsewhere.

## Proof

Fix $`i\le\varrho`$ and put $`r_0=\varrho-i`$. In finite adelic formulas write $`\pi`$ also for its [principal idele](../definitions/grh_pi_idele.md). Let $`\varpi_{\bar G}`$ be the [chosen finite idele attached](../definitions/grh_chosen_idele.md) to $`\overline{\pi_G}`$, let $`\alpha`$ be the finite idele in the Weil data, and put
```math
\alpha_G=\alpha/\overline{\varpi_{\bar G}},\qquad \lambda=\alpha_G/\overline{\alpha_G},\qquad \delta=\varpi_{\bar G}/\overline{\varpi_{\bar G}},\qquad \varepsilon\in R^\times,
```
where $`\alpha_G`$ is the [finite idele obtained by dividing the Weil idele by the conjugate modulus generator](../definitions/grh_idele_a.md) and $`\varepsilon`$ is the [chosen integral finite adele unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$. Thus $`\bar\varepsilon\varepsilon=-1`$ by [the norm identity](grh_star_norm_neg_one_mul_self.md) for $`\varepsilon`$. Both $`\lambda`$ and $`\delta`$ have conjugate norm one, and $`\bar\alpha\alpha^{-1}\lambda=\delta`$ by substitution.

By [the number of lifts in terms of the index parameter](grh_m_eq_two_mul_varrho_add_two.md), the number of lifts is $`m=2\varrho+2`$. The first two spaces of the pair have graded strings of lengths $`2r_0+1`$ and $`2r_0`$. When $`r_0>0`$, the third space has string length $`2r_0-1`$. When $`r_0=0`$, the third space is $`Y_m`$ with the empty string of the [terminal grading](../definitions/grh_last_grading.md) $`\mathcal Y_m`$ and base indexed by $`\mathrm{Fin}(n_m-1)`$. The first two grading constants agree by the formula for the [chosen gradings](../definitions/grh_grading_y.md) $`\mathcal Y_k`$. Also, the ambient dimensions of the first and third spaces differ by $`2t`$, since each successive $`Y`$ index set appends one block of size $`t`$. Their sum is therefore even. These are the length, constant, and parity conditions for the pair construction. In the endpoint case [the identity](grh_pi_mul_star.md) $`\pi\bar\pi=N`$ supplies the norm identity for the [arrow-pair data for a string of length one](../definitions/grh_last_pair.md). Thus $`\mathrm{ev}_i`$ is the finite evaluation of the [arrow pair removing the middle hyperbolic plane](../definitions/grh_middle_pair.md) for $`r_0>0`$ and of the length-one arrow pair for $`r_0=0`$.

By [the fact that the grading](grh_spans_lattice_grading_y.md) of $`Y_k`$ spans the lattice of its finite adelic frame, every grading $`\mathcal Y_k`$ at an index $`k< m`$ [spans the graded lattice](../definitions/grh_spans_lattice.md) of $`(\alpha_G,\pi,\lambda^{\lfloor(m-k+1)/2\rfloor})`$. The first and second spaces both have scale $`u=\lambda^{r_0+1}`$, since their exponent numerators are $`2r_0+3`$ and $`2r_0+2`$. If $`r_0>0`$, the third space has scale $`u''=\lambda^{r_0}`$, since its numerator is $`2r_0+1`$. In particular the lattice comparison for the second space is available for the [admissibility criterion for finite evaluation of a pair of consecutive lifts](grh_is_admissible_eval_fin_eval.md) in both cases.

We verify the other hypotheses of that criterion. At a finite place $`w\mid N`$, neither $`w`$ nor $`\bar w`$ is [chosen](../definitions/grh_is_chosen.md), since [a finite place above the level prime and its conjugate are both unchosen](grh_not_is_chosen_of_n_mem.md). The defining modulus of $`\varpi_{\bar G}`$ is generated by $`\overline{\pi_G}`$, so [the description of the chosen finite idele of a modulus](grh_generator_spec.md) gives $`(\varpi_{\bar G})_w=(\varpi_{\bar G})_{\bar w}=1`$. The adelic involution acts on the component at $`\bar w`$ by local conjugation to $`w`$. Hence $`\delta_w=1`$, and the [local valuations of the chosen finite idele](grh_v_chosen_idele.md) give $`v_w(\beta)=1`$. The split-level and split-squarefree conditions are [the split level property of the primes dividing](grh_is_split_level_pi_places.md) $`\pi`$ and the [split squarefree property of the principal finite idele](grh_pi_idele_spec.md).

Take the weight multiplier $`\kappa`$ on $`I_{X_{2i}}\sqcup I_{X_{2i+2}}`$ to be $`1`$ everywhere when $`r_0>0`$. When $`r_0=0`$, take it to be $`\delta`$ at the last right index and $`1`$ everywhere else. Since local conjugation preserves the valuation (complex conjugation preserves the valuation on finite-place completions), the local valuations of $`\varpi_{\bar G}`$ and inversion of local idele components give, at every finite place,
```math
v_w(\bar\beta\delta)=v_w(\overline{\varpi_{\bar G}})\frac{v_w(\varpi_{\bar G})}{v_w(\overline{\varpi_{\bar G}})}=v_w(\beta).
```
These local idele valuations are nonzero. Thus $`\bar\beta\kappa(b)`$ and $`(\beta\sqcup\bar\beta)(b)\kappa(b)`$ are integral for every base column $`b`$, where $`\beta\sqcup\bar\beta`$ is $`\beta`$ [on the first summand](../definitions/grh_self_or_conj.md) and $`\bar\beta`$ on the second. For $`\kappa(b)=1`$ this uses integrality of $`\beta`$ and $`\bar\beta`$. At the last right index in the endpoint case both products are $`\bar\beta\delta`$, which is integral by the displayed equality and the valuation criterion for membership in $`\widehat{\mathcal O}_E`$.

The criterion also compares the valuation of the ambient row weight with that of the weighted base column wherever the grade-zero inclusion has a nonzero entry in that column. In the middle arrow pair, each base column goes to its own row on the same side, so the two weights agree. In the length-one arrow pair, the same holds for all left base columns and for the ordinary right base columns. The extra right column maps to the sole left string vector with coefficient $`\pi^{-1}`$. Its weighted column has valuation $`v_w(\bar\beta\delta)=v_w(\beta)`$, which is the valuation of the left row weight. This verifies the comparison at every nonzero entry of every base column.

It remains to check the frame integrality condition of the criterion. Take arbitrary $`\sigma,\tau\in\mathbb A_{E,f}`$ with $`\sigma\lambda=\bar\varepsilon\delta`$ and $`\tau\sigma=1`$. Take an arbitrary [neighbour vector](../definitions/grh_is_neighbour_vector.md) $`x=(x_L,x_R)`$ with scalar $`c`$. Denote its two distinguished entries by $`A`$ and $`B`$. By the [neighbour vector condition](../definitions/grh_is_neighbour_vector.md), the ordinary entries of both base vectors are integral, $`\bar\pi A`$ and $`\bar\pi B`$ are integral, and
```math
\delta c=c,\qquad e_L=c-\pi^{-1}A\in R,\qquad e_R=\bar\varepsilon c-\pi^{-1}B\in R.
```
In the criterion, the inclusion matrix is applied to the following inputs. On the two hyperbolic blocks the inputs are $`0`$ and the constant vector of value $`\sigma u c`$. On the two base blocks they are $`\sigma\kappa_Lx_L`$ and $`\kappa_Rx_R`$. The criterion then multiplies the resulting left ambient vector by $`\tau`$ before applying the left inverse finite frame, and applies the right inverse finite frame directly on the right. We use [integral coordinates in the finite frame of an odd grading](grh_inv_x_fin_mul_vec_mem_of_spans_lattice.md) to check these two outputs. For an odd string with scale $`u_0`$, that result gives integrality after applying the inverse frame when the ordinary base entries lie in $`R`$, the distinguished entry $`b`$ satisfies $`\bar\pi b\in R`$, and the string entries vanish off the middle, where the entry is $`u_0(\pi^{-1}b+e)`$ for some $`e\in R`$.

If $`r_0>0`$, let $`z,z''`$ be the left and right middle string vectors. The two hyperbolic columns of the middle arrow pair are $`(z-z'')/(2N)`$ and $`z+z''`$. Only the second contributes, so before left rescaling each middle entry is $`\sigma u c`$, and all other string entries vanish. The left base after rescaling is $`x_L`$, and its middle entry is $`uc=u(\pi^{-1}A+e_L)`$. The right base is $`x_R`$, and its middle entry is
```math
\sigma u c=u''\bar\varepsilon\delta c=u''\bar\varepsilon c=u''(\pi^{-1}B+e_R).
```
Both string lengths are odd. The lattice comparison and the stated result therefore give integrality in both inverse frames.

If $`r_0=0`$, there are no hyperbolic columns and $`u=\lambda`$. By the inclusion formula for the length-one arrow pair, the right distinguished entry contributes $`\pi^{-1}\delta B`$ to the sole left string entry. After rescaling, the left base is $`x_L`$ and that string entry is $`\tau\pi^{-1}\delta B`$. The equations for $`\sigma,\tau`$ give $`\tau\delta=-\varepsilon\lambda`$, using $`\bar\varepsilon\varepsilon=-1`$. Since $`e_L+\varepsilon e_R\in R`$ and
```math
\pi^{-1}A+e_L+\varepsilon e_R=-\varepsilon\pi^{-1}B,
```
the left middle entry is $`u(\pi^{-1}A+e_L+\varepsilon e_R)`$. The lattice result applies with string length one. On the right the inclusion yields just the ordinary entries of $`x_R`$ in the indexing of $`\mathcal Y_m`$. They are integral, and since the space $`Y_m`$ is standard, its finite frame $`x_{Y_m,f}`$ is the identity. Thus the right inverse frame also yields an integral vector.

The frame calculation holds for every input in the criterion. Applying the admissibility criterion for finite evaluation to the identified pair establishes the claimed admissibility with the default row weights.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GoodDatumExists.lean#L21-L38)

```lean
lemma isAdmissibleEval_pairEvalY i (hi : i ≤ D.ϱ) :
  IsAdmissibleEval D.N D.piPlaces (algebraMap _ _ D.piGBar) (pairEvalY i) := by
  have L {k l} j (e : _ =
    j := by grind) := congr(Grading.SpansLattice _ _ _ (_ ^ $e)).mp (D.spansLattice_gradingY k l)
  let δ := star D.chosenIdele⁻¹.1 * D.chosenIdele
  unfold pairEvalY; split_ifs <;> (try lia) <;> apply isAdmissibleEval_finEval (1 ⊕ᵥ (1 ⊕ᵥ fun _ ↦
    ite (i < D.ϱ) 1 δ)) (L (D.ϱ - i).succ) δ (by simp +contextual [δ, chosenIdele, generator_spec,
    places, v_inv, not_isChosen_of_N_mem, ← v_chosenIdele, ← IsChosen.eq_1]) <;> (first
    | rintro s t e x c ⟨o, h, k, a, b⟩ _ rfl (j | j) | simp +contextual [D.isSplitLevel_piPlaces,
      selfOrConj, mem_Ô, piIdele_spec, mem_Ô.1 (generator_spec _).1, chosenIdele, ← v_chosenIdele,
      δ, ↓coe_divStar, ideleA, *, v_inv, division_def] <;> grind [Units.mul_inv, star_one,
      star_mul']) <;> subst_vars <;> [apply inv_xFin_mulVec_mem_of_spansLattice (L (D.ϱ -
    i).succ) (x ∘ .inl) a; apply inv_xFin_mulVec_mem_of_spansLattice (L (D.ϱ - i)) (x ∘ .inr)
    b; apply inv_xFin_mulVec_mem_of_spansLattice (L 1) (x ∘
    .inl) (add_mem a (mul_mem Weil.normNegOne.1.2 b)); revert j] <;> (try simp [univ_eq_empty, xFin,
    reindex_equiv (D.lastGrading D.m_eq_two_mul_varrho_add_two).indexEquiv,
    (D.m_eq_two_mul_varrho_add_two ▸ D.isStd_spaceY).point_eq_one]) <;> grind
    [star_normNegOne_mul_self, show D.piIdele⁻¹.1 = (_⁻¹ : D.E) by rfl]
```
