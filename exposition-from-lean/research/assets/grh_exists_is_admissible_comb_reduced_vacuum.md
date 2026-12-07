---
type: lemma
title: "Uniform admissible expansion in reduced vacua"
status: draft
source:
  kind: note
depends_on: [grh_m_eq_two_mul_varrho_add_two, grh_is_admissible_eval_pair_eval_y, grh_is_admissible_comb_name, grh_span_pi_g_bar, grh_proj_on_vac_elem, grh_on_hom_fin, grh_is_admissible_comb_weil_vac_elem, grh_fin_multiplier_inv, grh_norm_fin_multiplier_eq_one, grh_local_level_le_integral_above_of_coprime, grh_fin_multiplier_eq_one_of_mem, grh_mu0_has_weight, grh_tensor_chain_pure_smul, grh_star_mem_weighted_translations, grh_arrow_product_vac_elem, grh_fin_heis_op_arrow_product, grh_abs_norm_pi_g_bar, grh_pi_g_bar_ne_zero, grh_card_x, grh_vac_elem_mem_finite_part, grh_on_hom_at_place_mem, grh_bind, grh_norm_padic_det, grh_norm_map_eq_one, grh_block_index_card, grh_is_admissible_comb_pure, grh_mem_kf_iff, grh_splitting_char_u1_weights, grh_class_number_le, grh_card_ohat_quot_span, grh_coe_mem_ohat, grh_is_of_fin_order_psi_f, grh_star_mem_ohat]
uses_definitions: [grh_local_level, grh_is_admissible_comb, grh_reduced_vacuum, grh_admissible_translations, grh_cut_bound, grh_tensor_chain_pure, grh_evaluated_datum, grh_data_u3f1, grh_pi_g_bar, grh_data_e, grh_data_w, grh_arrow_product, grh_pair_eval_y, grh_translate_datum, grh_translations, grh_translated_upsilon, grh_weighted_translations, grh_lift_char, grh_lift_tame_part, grh_norm_neg_one, grh_middle_index, grh_pair_translates, grh_heis_fin_part, grh_parameters_2, grh_data_2, grh_g_prod, grh_data_tame_char, grh_data_n_2, grh_data_y, grh_data_x, grh_translate_sum, grh_space_y, grh_upsilon_y, grh_data_level_places, grh_level_modulus, grh_lift_weil_fin, grh_fin_multiplier, grh_chain_char, grh_is_admissible_eval, grh_self_or_conj, grh_pi_places, grh_vacuum_scale, grh_int_vacuum, grh_af, grh_rank_twist]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_isAdmissibleComb_reducedVacuum"
  module: "New.Seesaw.GoodDatumExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GoodDatumExists.lean"
  lines: "43-82"
  statement_hash: "6b899ba23728"
  proof_hash: "d558f1785025"
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ an admissible datum over $`P`$. Write $`E=E_D`$, $`m=m_D`$, $`\rho=\max(\lfloor m/2\rfloor-1,0)`$, and $`B=B_{\mathrm{cut}}=(g_{\mathrm{lev}}(D))^{f_D(n_D(m))^2}`$. Let $`\beta=\overline{\pi_G}`$, and let $`\bar\beta`$ denote its conjugate. For a tame character $`\vartheta\in \mathrm{Tame}(D)`$, write $`Q`$ for its finite set of places and $`q=\prod_{w\in Q}\#(\mathcal O_E/w)`$, with empty product $`1`$. The tame character data consist of a weight-zero automorphic character of the norm-one ideles, its family of residue-field characters trivial outside $`Q`$, and the conditions $`Q\cap\bar Q=\varnothing`$ and $`\gcd(g_{\mathrm{lev}}(D)\,N_{\mathrm{lev}},q)=1`$.

There exists $`C\in\mathbb C`$ such that, for every such $`\vartheta`$ and every family $`y=(y_k)_{k\in\mathbb N}`$ with $`y_k\in G_f(E,I_{Y,D}(k))`$, the following holds. Here $`G_f(E,I)`$ is the group of invertible matrices on $`I`$ over the finite adeles of $`E`$ satisfying $`g^*g=1`$. Suppose that for every $`k\in\mathbb N`$ and every finite place $`w`$ with $`q\notin w`$ as an ideal of $`\mathcal O_E`$, the local matrix $`y_k(w)`$ belongs to $`\mathrm{GL}_{I_{Y,D}(k)}(\mathcal O_{E_w})`$. Then there are finitely supported complex coefficients $`r(u)`$ on the families of finite adelic matrices $`u=(u_j)_{j\in\mathbb N}`$ with rows indexed by $`I_{X_\bullet}(j+1)`$ and columns by $`I_{X_\bullet}(j)`$, such that

```math
\Upsilon^{\mathrm{ev}}(\vartheta,y)^{\otimes}_{<\rho+1}
=\sum_{u\in\mathrm{supp}r}r(u)\,C\,v^{\mathrm{red}}(u).
```

For each $`u\in\mathrm{supp}r`$, every entry of $`\bar\beta u_j`$ is integral at every $`w`$ with $`q\notin w`$, for every $`j\in\mathbb N`$. For every $`u`$, every rational prime $`\ell`$ coprime to $`q`$, and every ring homomorphism $`\iota:\mathbb C\to\mathbb C_\ell`$, one has $`\lvert\iota(B^{2m}r(u))\rvert_\ell\le1`$. If $`Q=\varnothing`$, then every field automorphism $`\sigma`$ of $`\mathbb C`$ satisfies $`\sum_{u\in\mathrm{supp}r}|\sigma(r(u))|\le1`$.

Both sides lie in the complex tensor chain with factors $`F_\rho,\ldots,F_0`$ in that order, where $`F_i=\mathcal W_{2i}\otimes_{\mathbb C}\mathcal W_{2i+1}`$ and $`\mathcal W_j`$ is the finite part of the Weil model for the Hom space between the standard definite spaces on $`I_{X_\bullet}(j)`$ and $`I_{X_\bullet}(j+1)`$. The factor $`\Upsilon^{\mathrm{ev}}(\vartheta,y,i)`$ is the finite pair evaluation of the arrow product of the two moved data at edges $`2i`$ and $`2i+1`$. The $`i`$-th factor of $`v^{\mathrm{red}}(u)`$ is the pair translate sum $`\mathrm{Pair}_D`$ applied to the family of normalized vacua translated by the finite Heisenberg operators of $`u_j`$. This map applies the translation sum at the places dividing the chosen algebraic integer $`\pi`$ of $`D`$, at level $`N_{\mathrm{lev}}`$, to the tensor for the two edges $`2i`$ and $`2i+1`$.

## Proof

Put $`N=N_{\mathrm{lev}}`$, $`M=n_D(m)`$,
$`a=g_{\mathrm{lev}}(D)^{f_D}`$, and $`X_j=I_{X_\bullet}(j)`$, so $`B=a^{M^2}`$.
For each $`0\le i\le\rho`$, fix the witness $`c_i`$ for $`\mathrm{ev}_i`$ before choosing $`\vartheta`$ and $`y`$
(“Admissibility of the finite evaluation for consecutive pairs of lifts”).
Now fix $`\vartheta`$ and $`y`$ as in the statement, with $`\vartheta`$ as in
“Weight-zero automorphic characters with prescribed tame support”,
and let $`p`$ denote the proposition $`Q=\varnothing`$.
For an edge index set $`I`$ and a scalar $`d`$, let $`T_q(I,d)`$ be the set of vectors on $`I`$ whose entries become integral at every $`w`$ with $`q\notin w`$ after multiplication by $`d`$.
On edge $`j`$, write $`H_j(x)`$ for the finite Heisenberg operator with translation $`x`$ on the chosen framed Hom space and $`v_j`$ for its vacuum. The edge coordinates are $`I_j=I_{Y,D}(j+1)\times I_{Y,D}(j)`$.
In the norm estimates for character values and multipliers, take $`\iota`$ unital. A ring homomorphism to a field that sends $`1`$ to $`0`$ is the zero map and satisfies the required coefficient inequality.

**Unmoved datum.**
The chosen and tame places of the level datum are distinct, and the set of these places is disjoint from its conjugate.
The definitions of the level places and the level modulus, together with
“Prime ideal factorization of the conjugate generator”,
give the modulus at exponent one with every place of $`Q`$ included

```math
\mathfrak m=(\beta)\prod_{w\in Q}w.
```

Thus $`\mathfrak m`$ is nonzero and coprime to its conjugate.
For each $`w\in Q`$, the order $`\#(\mathcal O_E/w)`$ of the additive group of the quotient annihilates the class of $`1`$.
Hence $`\#(\mathcal O_E/w)\in w`$, and multiplying these inclusions gives $`\beta q\in\mathfrak m`$.

The unmoved datum is the name of the indicator of the block inclusion modulo $`\mathfrak m`$, applied to $`v_j`$.
The indicator is integral away from $`q`$, and its sum of absolute values is $`1`$ under every complex automorphism.
The projection for the places dividing $`\mathfrak m`$ fixes $`v_j`$
(“The projection at the selected places fixes the vacuum vector”).
Apply “Admissible Heisenberg expansion of a mixed-model name”
with input and projected vacuum both $`v_j`$, $`g=\beta`$, and $`d`$ the diagonal image of $`\beta`$.
The inclusion $`\beta q\in\mathfrak m`$ gives $`\mathrm{red}_{\mathfrak m}(dq)=0`$.
The result is an admissible combination of $`H_j(x)v_j`$ for $`x\in T_q(I_j,\bar\beta)`$
with denominator $`\mathrm N((\beta))^{|I_j|}=a^{|I_j|}`$ and conditional bound $`1`$
(“Absolute norm of the principal ideal generated by the conjugate of $`\pi_G`$”).

**Moving the datum.**
The finite pair Weil operator is $`\omega(1,g_j)`$ multiplied by a determinant-character scalar.
The Hom action on the lifted inputs is $`(1,g_j)`$, with finite component acting by $`X\mapsto y_{j+1}Xy_j^{-1}`$
(“The adelic Hom action sends finite inputs to a finite element”).
For each $`w`$ with $`q\notin w`$, this map and its inverse $`X\mapsto y_{j+1}^{-1}Xy_j`$ both preserve the integral matrix lattice by the hypotheses on $`y_j`$ and $`y_{j+1}`$.
Thus $`g_j(w)`$ is integral and invertible there.
In particular, if $`x\in T_q(I_j,\bar\beta)`$ and $`b\in\widehat{\mathcal O}_E^{I_j}`$, then $`g_j(x+b)\in T_q(I_j,\bar\beta)`$, since $`\bar\beta`$ is integral and $`g_j`$ commutes with multiplication by $`\bar\beta`$.

Write $`\Delta=\Delta_f(g_j)`$. If $`\ell`$ is coprime to $`q`$, both $`g_j`$ and $`g_j^{-1}`$ are integral above $`\ell`$
(“Local level inclusion for coprime integers”).
The multiplier norm and inversion formulas give $`|\iota(\Delta)|_\ell=|\iota(\bar\Delta)|_\ell=1`$, so $`|\iota(\Delta/|\Delta|^2)|_\ell=1`$
(“The finite multiplier has l-adic absolute value 1 on the integral-above-l subgroup” and
“Inversion conjugates the finite adelic multiplier”).
When $`p`$ holds, integrality at every finite place gives $`g_j\in K_f`$ by [Lemma A.133](grh_mem_kf_iff.md), and then $`\Delta=1`$
(“The finite multiplier is trivial on the standard integral subgroup $`K_f`$”).
Apply “Admissible expansion of a finite Weil translate of a shifted vacuum”
with scalar parameters $`C=1`$ and $`c=\Delta`$, denominator $`1`$, and condition $`p`$.
This expresses each $`\omega(1,g_j)H_j(x)v_j`$ using the same translation set, with denominator and conditional bound both $`1`$.
Apply $`\omega(1,g_j)`$ linearly to the unmoved expansion and substitute these shifted-vacuum expansions using
“Composition of admissible linear combinations”.
The denominator remains $`a^{|I_j|}`$ and the conditional bound remains $`1`$.

The two rank-twisted determinant characters in the moved operator are obtained from $`\mu^0_{j+1}\vartheta^{j+1}`$ by multiplying by $`\upsilon_{U(1)}^{\lfloor |I|/2\rfloor}`$ for the two index sets $`I=I_{Y,D}(j)`$ and $`I=I_{Y,D}(j+1)`$
(“Translation of the finite datum Υ by the twisted Weil action”).
The weight of $`\mu^0_{j+1}`$ is $`-w_{j+1}`$ and its tame part is $`(\omega_w^{j+1})_w`$
(“Weight and tame part of the norm-one adelic character $`\mu_j^0`$”).
If a norm-one idele has integral finite part, its inverse finite part is its conjugate, so its finite part is a unit.
On these ideles the splitting-character formula is $`\prod_{v\mid\infty}u_v`$ because every $`|u_v|=1`$.
Thus $`\upsilon_{U(1)}`$ has weight one and trivial tame part.
The tame-character formula gives $`\vartheta^{j+1}`$ weight zero and residue characters $`(\psi_w^{j+1})_w`$.
Multiplying these formulas gives each rank-twisted character weight
$`v\mapsto -w_{j+1}(v)+\lfloor |I|/2\rfloor`$ and tame part $`(\omega_w^{j+1}\psi_w^{j+1})_w`$.

For the determinant estimate, let $`\chi`$ be either rank-twisted character with weight $`e`$, and let $`u=(1,u_f)`$ be a norm-one idele.
Write $`n_w=\mathrm{ord}_w(u_w)`$ for the additive valuations. They have finite support and satisfy $`n_{\bar w}=-n_w`$.
Choose one $`w`$ in each two-element conjugate pair meeting that support and set $`\mathfrak a=\prod_w w^{n_w}`$ over the chosen representatives.
The fractional ideal with exponents $`n_w`$ at all finite places is $`\mathfrak a/\bar{\mathfrak a}`$.
By finiteness of the ideal class group ([Lemma A.21](grh_class_number_le.md)), there exist an integer $`h\ge1`$ and $`b\in E^\times`$ with $`\mathfrak a^h=(b)`$.
Put $`\gamma=b/\bar b`$. Then $`\gamma\bar\gamma=1`$ and $`\mathrm{ord}_w(\gamma)=h n_w`$ for every $`w`$.
The norm-one idele $`u^h\gamma^{-1}`$ has unit finite part and infinite components $`\Phi_v(\gamma)^{-1}`$, where $`\Phi_v`$ are the chosen embeddings defining the infinite components.
Triviality on diagonal norm-one elements and the weight formula give

```math
\chi(u)^h=\zeta\prod_{v\mid\infty}\Phi_v(\gamma)^{-e(v)},
```

where $`\zeta`$ is a root of unity because the residue characters are evaluated on units in finite fields.

If $`u_f`$ is a unit at every place above $`\ell`$, so is $`\gamma`$.
For each $`v`$, the embedding $`\iota\circ\Phi_v`$ induces a place of $`E`$ above $`\ell`$, so the absolute value of its image of $`\gamma`$ is $`1`$ by the unit condition at that place.
The image of $`\zeta`$ also has absolute value $`1`$.
Taking $`\ell`$-adic absolute values in the identity gives $`|\iota(\chi(u))|_\ell=1`$.
For $`u=\det(1,y_j)`$ or $`u=\det(1,y_{j+1})`$, norm one follows by taking determinants in $`y_k^*y_k=1`$.
For $`\ell`$ coprime to $`q`$, every $`w`$ above $`\ell`$ satisfies $`q\notin w`$, and the determinant of the invertible integral local matrix is a unit.
When $`p`$ holds, $`q=1`$ and these finite determinants are units everywhere.
Their infinite components are $`1`$, so the weight formula directly gives that each character value is a root of unity.
All its images under complex automorphisms consequently have absolute value $`1`$.

By [Definition A.236](../definitions/grh_lift_weil_fin.md), the determinant scalar is the source-rank character at $`\det(1,y_{j+1})`$ times the inverse of the target-rank character at $`\det(1,y_j)`$.
It is an $`\ell`$-adic unit for every required embedding and prime, and has absolute value $`1`$ under every complex automorphism when $`p`$ holds.
Multiplying the coefficients by this scalar gives the moved-datum expansion with denominator $`a^{|I_j|}`$ and conditional bound $`1`$.

**Pair evaluation.**
Take the arrow product of the moved expansions on edges $`2i`$ and $`2i+1`$.
Bilinearity multiplies their coefficients, with denominator $`a^{|I_{2i}|+|I_{2i+1}|}`$ and conditional bound $`1`$ by the product of the two sums of absolute values.
Combining coincident indices preserves both bounds by addition and the triangle inequality.
Write $`x,x'`$ for the two edge translations and $`\nu`$ for the chosen integral finite adelic unit with $`\nu\bar\nu=-1`$.
Define the pair translation $`z`$ by its two row blocks

```math
z_L(b,c)=-\nu\,\overline{x(c,b)},\qquad z_R(b,c)=x'(b,c).
```

After multiplication by $`\beta`$, the left block is integral away from $`q`$ by conjugation, reindexing, and integral scaling
(“Weighted translations under conjugation, reindexing, and integral scaling”).
After multiplication by $`\bar\beta`$, the right block is integral away from $`q`$ by the support condition on $`x'`$.
The finite Heisenberg action on the arrow product uses $`\nu\overline{z_L(b,c)}=x(c,b)`$ and $`z_R=x'`$.
The arrow product of the two translated vacua is therefore the translate by $`z`$ of the pair vacuum multiplied by $`\mathrm{sc}(z_L)^{-2}`$
(“Finite Heisenberg action on the arrow product” and
“The Arrow Product of Two Vacuum Vectors”).
This scalar is a root of unity by
“Finite order of values of the standard additive character on finite adeles”,
so it can be absorbed into the coefficients with the same bounds.

Apply $`\mathrm{ev}_i`$ linearly to obtain the evaluated datum $`\Upsilon^{\mathrm{ev}}(\vartheta,y,i)`$ from the arrow product.
The tame coprimality condition gives $`\gcd(N,q)=1`$, and the row weights just checked permit the admissible evaluation with witness $`c_i`$ and condition $`p`$.
For each $`j`$, let $`V_j(t)`$ be the finite Heisenberg translate by $`t`$ of the unscaled vacuum on the standard definite Hom space with matrix coordinates $`X_{j+1}\times X_j`$.
The generators of the resulting pair expansion are

```math
G_i(t,t')=c_i\,\tau_N\bigl(V_{2i}(t)\otimes V_{2i+1}(t')\bigr),
```

where $`\tau_N`$ is the translation sum at the places dividing $`\pi`$, and both output translations are integral away from $`q`$ after multiplication by $`\bar\beta`$.
The evaluation denominator is $`a^{(|X_{2i}|+|X_{2i+2}|)|X_{2i+1}|}`$ because $`\beta\ne0`$ and
$`|\widehat{\mathcal O}_E/(\beta)|=\mathrm N((\beta))=a`$
(“Nonvanishing of the conjugate of $`\pi_G`$” and
“Cardinality of a principal quotient of the integral finite adeles”).

Since $`m=2\rho+2`$ by [Lemma A.400](grh_m_eq_two_mul_varrho_add_two.md), all stage indices in these pairs are at most $`m`$.
For $`j\le m`$, $`|X_j|=n_D(j)\le M`$
(“Cardinality of the basis index set”).
The row index set and the block cardinality formula
(“Cardinality of the block index type”)
give

```math
|I_{Y,D}(j)|=n_D(0)+2\rho+1+j\,t_{\mathrm{aux},D}
\le n_D(0)+m(t_{\mathrm{aux},D}+1)=M.
```

Thus the two edge denominator exponents sum to at most $`2M^2`$, and the evaluation denominator exponent is at most $`2M^2`$.
The product of the denominators divides $`a^{4M^2}=B^4`$.
Composition of admissible combinations gives each evaluated factor as a finite sum of $`G_i(t,t')`$ with coefficients $`r_i(t,t')`$, denominator $`B^4`$, and conditional bound $`1`$.

**Tensor chain and reduced vacua.**
Expand the pure tensor by the recursion $`f^{\otimes}_{<0}=1`$ and $`f^{\otimes}_{<i+1}=f_i\otimes f^{\otimes}_{<i}`$.
Repeated bilinearity gives a finite sum over tuples $`(s_0,\ldots,s_\rho)`$ with $`s_i\in\mathrm{supp}r_i`$, where $`s_i`$ is the ordered pair of translations on edges $`2i`$ and $`2i+1`$.
Each coefficient is $`\prod_{i=0}^\rho r_i(s_i)`$, and the associated vector is the chain of the $`G_i(s_i)`$ in decreasing $`i`$, ending in $`1`$.
A tuple determines a unique full family $`u`$ by setting $`u_{2i},u_{2i+1}`$ to the entries of $`s_i`$ and setting the unused coordinates to zero.
Different tuples give different families, and every such family belongs to $`\mathrm{Adm}_D(q)`$.
Define $`r(u)`$ to be that product on these families and zero elsewhere.
For a family obtained from a tuple,

```math
B^{2m}r(u)=\prod_{i=0}^\rho \bigl(B^4r_i(s_i)\bigr),
```

the required integrality follows from closure under multiplication.
When $`p`$ holds, summing the absolute values after any $`\sigma`$ gives

```math
\sum_{u\in\mathrm{supp}r}|\sigma(r(u))|
=\prod_{i=0}^\rho\sum_{s_i\in\mathrm{supp}r_i}|\sigma(r_i(s_i))|
\le1.
```

If a pair has empty support, its evaluated factor is zero and the tensor expansion is the empty sum.

Finally, let $`\kappa=c_{\mathrm{vac}}(s_D)\ne0`$ and $`R_j=|X_{j+1}|\,|X_j|`$.
The translated normalized vacuum on edge $`j`$ is $`\kappa^{R_j}V_j(u_j)`$.
By linearity of the translation sum and its agreement with $`\mathrm{Pair}_D`$
(“Sum of paired last-column and last-row Heisenberg translates”),
$`G_i(u_{2i},u_{2i+1})`$ is the $`i`$-th factor of $`v^{\mathrm{red}}(u)`$ multiplied by $`c_i/\kappa^{R_{2i}+R_{2i+1}}`$.
Multilinearity of the pure tensor
(“The pure tensor is multiplicative under scalar rescaling of the factors”)
therefore makes every chain generator equal to $`C\,v^{\mathrm{red}}(u)`$ for the same scalar

```math
C=\prod_{i=0}^\rho \frac{c_i}{\kappa^{R_{2i}+R_{2i+1}}}.
```

It depends on $`D`$ and the fixed pair witnesses, hence is independent of $`\vartheta`$ and $`y`$.
Substituting these equal generators proves the asserted expansion with the coefficient and support bounds above.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GoodDatumExists.lean#L43-L82)

```lean
/-- There is a constant C such that, for every tame ϑ (q = ∏_Q Nw) and y integral away from q,
⊗_{i≤ϱ} `Data.evaluatedDatum` ϑ y i is an admissible combination of the C·`Data.reducedVacuum` t, t
in `Data.admissibleTranslations` q, of denominator `Data.cutBound`^{2m} and, if Q = ∅, size 1. -/
lemma exists_isAdmissibleComb_reducedVacuum : ∃ C : ℂ, ∀ ϑ y,
  (∀ k, y k ∈ localLevel _ {w | ϑ.levelNorm ∉ w.1}) →
  IsAdmissibleComb (C • D.reducedVacuum ·) (admissibleTranslations ϑ.levelNorm) ϑ.levelNorm
  (D.cutBound ^ (2 * D.m)) (ϑ.Q = ∅) 1 (TensorChain.pure (evaluatedDatum ϑ y) _) := by
  choose! C hC using D.isAdmissibleEval_pairEvalY
  use (range D.ϱ.succ).prod ?Grading.c, fun ϑ y hy ↦ ?_; swap
  have a {k} : IsAdmissibleComb _ (translations _ ϑ.levelNorm (star (D.piGBar : 𝔸f D.E))).carrier
    ϑ.levelNorm _ (ϑ.Q = ∅) 1 (translatedUpsilon ϑ y k).1 :=
    .smul (.bind (.map (isAdmissibleComb_name (g := D.piGBar) (B := 1) _ _ (by
    erw [Nat.cast_prod, ← prod_coe_sort]
    exact mul_mem_mul (span_piGBar D ▸ by simp) (prod_mem_prod fun _ _ ↦ absNorm_mem _)) (by
    simp [ite_mem]) (by erw [Pi.single_comp_equiv (.curry ..)]; simp [apply_ite])
    (projOn_vacElem _)) _) 1 1 (fun x hx ↦ by
    erw [G.onHom_fin]; generalize e : Prod.snd _ = g
    have I : g ∈ localLevel _ {w | ↑ϑ.levelNorm ∉ w.1} := by simp_all [localLevel, ← e]
    exact isAdmissibleComb_weil_vacElem _ (mul_one _) (fun y hy ↦
      mulVec_eq_sum _ g.1.1 ▸ (weightedTranslations ..).sum_mem fun j _ i w h
      ↦ by erw [mul_left_comm, map_mul]; exact mul_le_one' ((I w h).isIntMatrix ..) (add_mem
      hx (fun j w _ ↦ mem_Ô.1 (mul_mem (star_mem_Ô (coe_mem_Ô _)) (hy j)) w) j w h))
      (fun _ _ hl ↦ by simp [← Complex.mul_conj', ← finMultiplier_inv,
      Parameters.norm_finMultiplier_eq_one, localLevel_le_integralAbove_of_coprime hl I]) (by
      simp +contextual [finMultiplier_eq_one_of_mem, mem_Kf_iff, I _, one_notMem])) (mul_one _).dvd)
    (fun l _ hl ↦ by simp [D.hasWeight_liftChar.hasWeight_rankTwist.norm_padic_det,
    localLevel_le_integralAbove_of_coprime hl (hy _)]) ?_
  refine .bind (.pure (D.cutBound ^ 4) 1 _ fun i hi ↦ (((a.map_bilinear arrowProduct.toLinearMap₁₂
    a).of_eq_isOfFinOrder_smul fun y hy ↦ ?_).map (D.pairEvalY i)).bind _ _ (hC i (by omega) _ _
    ϑ.7.coprime_mul_left) ?_) 1 1 (fun t h ↦ (congrArg _ (pure_smul _ _ _ fun i _ ↦ ?_)).mpr
    (.single t h)) (by rw [m_eq_two_mul_varrho_add_two]; ring_nf; rfl)
  exact ⟨_, invMonoidHom.isOfFinOrder (isOfFinOrder_ψf _).pow, fun r ↦
    r.1.elim (fun i ↦ -Weil.normNegOne.1.1 * star (y.1 (r.2, i))) (y.2 ⟨·, r.2⟩), Prod.rec (Sum.rec
    (fun i l ↦ star_star (_ : 𝔸f D.E) ▸ star_mem_weightedTranslations (neg_mem Weil.normNegOne.1.2)
    hy.1 id (l, i)) fun _ _ ↦ hy.2 _), by simp [eq_inv_smul_iff₀, ← arrowProduct_vacElem,
    finHeisOp_arrowProduct, mul_left_comm Weil.normNegOne.1.1, ← mul_assoc]; rfl⟩
  simp [↓absNorm_piGBar, ↓card_Ohat_quot_span D.piGBar_ne_zero, Nat.card_fun, ← pow_mul,
    ← pow_add, ↓card_X, n, m_eq_two_mul_varrho_add_two, Shape.MiddleIndex]
  gcongr; grw [Nat.le_of_lt_succ hi]; lia
  simp [pairTranslates, smul_smul, ← smul_tmul',
    (show translateDatum t · = _ from (heisFinPart ..).map_smul _ ⟨_, vacElem_mem_finitePart⟩)]
  congr! 1; rw [← div_mul_cancel₀ (C i)]; simp
  simp [D.hasWeight_liftChar.hasWeight_rankTwist.norm_map_eq_one, funext_iff]
```
