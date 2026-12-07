---
type: lemma
title: "Existence of a good datum for an invariant combination of reduced vacua"
status: draft
source:
  kind: note
depends_on: [grh_le_of_has_log_bound, grh_m_eq_two_mul_varrho_add_two, grh_bind, grh_is_admissible_comb_reduced_vacuum, grh_lift_pure, grh_lift_in_pairs_pure, grh_proj_on_fin_part_pair_translates, grh_map_pure, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_log_bound_index_types]
uses_definitions: [grh_is_admissible_comb, grh_reduced_vacuum, grh_admissible_translations, grh_cut_bound, grh_data_u3f1, grh_column_level, grh_tensor_chain_map, grh_two_kernel_action, grh_data_lift_kernel, grh_is_good_datum, grh_tensor_chain_lift, grh_lift_in_pairs, grh_chain_comb, grh_translate_datum, grh_tensor_chain, grh_tensor_chain_pure, grh_pair_translates, grh_translate_sum, grh_proj_on_fin_part, grh_chain_2, grh_parameters_2, grh_data_2, grh_data_twist, grh_data_e, grh_data_n_2, grh_data_n, grh_g_prod, grh_alg_form, grh_last_entry, grh_weyl_index, grh_pi_places, grh_parameters_c, grh_has_log_bound, grh_integral_away, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_isGoodDatum_of_invariant"
  module: "New.Seesaw.GoodDatumExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GoodDatumExists.lean"
  lines: "121-136"
  statement_hash: "817d73e86867"
  proof_hash: "cb64d32d14ed"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`\vartheta\in\mathrm{Twist}`$ be a [weight-zero adelic twist with exact tame support](../definitions/grh_data_twist.md). Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, $`Q`$ the finite set of places of $`\vartheta`$, $`q=\prod_{v\in Q}\mathrm N v`$, and $`N`$ the [chosen prime level](../definitions/grh_data_n_2.md), where $`\mathrm N v`$ is the absolute norm of the finite place $`v`$ and the empty product is $`1`$. Put $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$, the [truncated half-count of lifts](../definitions/grh_data_u3f1.md), where $`m`$ is the number of theta lifts. The half-count uses items 7 and 8 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Put $`\ell=\varrho+1`$. Then $`m=2\ell`$ by the [lift-count identity](grh_m_eq_two_mul_varrho_add_two.md). Write $`x=\exp(\log x)`$ for the scale with stored logarithm $`\log x`$, $`f`$ for the number of infinite places of $`E`$, $`n_j`$ for the [rank](../definitions/grh_data_n.md) at stage $`j`$, and $`g=g_0g_1`$ for the [product of the two primes](../definitions/grh_g_prod.md). Set $`B_{\mathrm{cut}}=g^{f n_m^2}`$, the [cut bound](../definitions/grh_cut_bound.md), and $`B=B_{\mathrm{cut}}^{2m}B_{\mathrm{cut}}^{2\varrho+2}`$, with the powers viewed in $`\mathbb R`$ in the bound.

At stage $`j`$, let $`X_j=\mathrm{Fin}(\max(n_j-1,0))\sqcup\{*\}`$, let $`K^{\mathrm{col}}_j`$ be the [column level](../definitions/grh_column_level.md), and put $`V_j=\mathrm{Hom}(I_{X_j},I_{X_{j+1}})`$ for the standard definite Hermitian spaces $`I_{X_j}`$. Write $`S_j=\mathcal W_f(V_j)`$ for the finite part of the Weil model of $`V_j`$. Let $`M_j=\mathcal A^{\mathrm{sm}}_{\kappa,e_j}(X_j)`$ be the space of [algebraic forms](../definitions/grh_alg_form.md) of weight $`(\kappa,e_j)`$, where $`\kappa`$ is the column datum of $`D`$ and $`e_j`$ is the [determinant exponent](../definitions/grh_last_entry.md). These are forms on the finite adelic unitary group with open right stabilizer and the rational left equivariance of the indicated weight. Write $`W_j=\mathbb C^{I_{X_j,\kappa}}`$ for their value space, where $`I_{X_j,\kappa}`$ is the [Weyl index set](../definitions/grh_weyl_index.md). Use the [theta kernels](../definitions/grh_data_lift_kernel.md) $`\mathcal K^X_{\vartheta,j}`$, with Weil actions $`\omega_j`$ and theta lifts $`L_j(s):M_j\to M_{j+1}`$ for $`s\in S_j`$. For each pair, set $`U_i=S_{2i}\otimes_{\mathbb C}S_{2i+1}`$. Write $`F^{\otimes}_{< d}`$ for the [pure tensor](../definitions/grh_tensor_chain_pure.md) of a family $`F`$ in the [tensor chain](../definitions/grh_tensor_chain.md) of length $`d`$, with factors in descending order and initial scalar $`1`$. Given $`\phi\in M_0`$, write $`\mathcal L_\phi`$ for the linear map from the length-$`\ell`$ tensor chain of the $`U_i`$ to $`M_m`$ obtained by composing the paired lifts on $`\phi`$. On the $`i`$-th pair, the datum $`s\otimes s'`$ gives $`L_{2i+1}(s')\circ L_{2i}(s)`$.

A translation tuple $`t`$ has a finite adelic matrix $`t_j`$ with rows $`X_{j+1}`$ and columns $`X_j`$ for every $`j\in\mathbb N`$. Write $`\mathrm{Adm}_D(a)`$ for the set of [admissible translation families](../definitions/grh_admissible_translations.md): the tuples whose entries, after multiplication by the image of $`\pi_G`$, are integral at each finite place of $`E`$ away from $`a`$. Let $`v_j(t)=t\cdot\Upsilon_j`$ be the [finite Heisenberg translate](../definitions/grh_translate_datum.md) by $`t_j`$ of the normalized vacuum. Write $`\tau_i`$ for the [translation sum](../definitions/grh_translate_sum.md) $`\tau_N`$ at the places of the [set](../definitions/grh_pi_places.md) $`\mathcal P_\pi`$ of places dividing $`\pi`$. Its summands range over $`y:X_{2i+1}\times\mathcal P_\pi\to\mathbb Z/N\mathbb Z`$. For each coordinate in $`X_{2i+1}`$, form the finite adele $`y/N`$ from the least nonnegative residue representatives divided by $`N`$ at the places in $`\mathcal P_\pi`$ and zero components elsewhere. The first translation matrix has last column $`-y/N`$ and all other columns zero. The second has last row $`-\overline{y/N}`$ and all other rows zero. Here CM conjugation acts on the entire zero-extended adele, so the last-row entries are supported on $`\overline{\mathcal P_\pi}`$. Put

```math
v^{\mathrm{red}}(t)=\bigl((\tau_i(v_{2i}(t)\otimes v_{2i+1}(t)))_i\bigr)^{\otimes}_{<\ell}.
```

This is the [reduced vacuum tensor](../definitions/grh_reduced_vacuum.md). For a family $`b=(b_j)_{j\in\mathbb N}`$ with $`b_j\in K^{\mathrm{col}}_j`$, write $`\Omega_2(b)`$ for the [tensor chain map](../definitions/grh_tensor_chain_map.md) with $`i`$-th factor map the [tensor-product action of two consecutive theta kernels](../definitions/grh_two_kernel_action.md) $`\omega_{2i}(b_{2i},b_{2i+1})\otimes\omega_{2i+1}(b_{2i+1},b_{2i+2})`$.

Let $`w`$ belong to the length-$`\ell`$ tensor chain of the $`U_i`$. Suppose $`w=\sum_{t\in\mathrm{supp}r}r(t)v^{\mathrm{red}}(t)`$ for a finitely supported complex coefficient family $`r`$ on translation tuples. Assume $`\mathrm{supp}r\subseteq\mathrm{Adm}_D(q)`$ and that every $`r(t)`$ is integral away from $`q`$. Here a complex number $`z`$ is integral away from $`q`$ if $`|\iota(z)|_p\le 1`$ for every rational prime $`p`$ coprime to $`q`$ and every ring homomorphism $`\iota:\mathbb C\to\mathbb C_p`$. If $`Q=\varnothing`$, assume that $`\sum_{t\in\mathrm{supp}r}|\sigma(r(t))|\le B`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$. Also suppose that for every family $`b`$ as above, $`b_m=1`$ implies $`\Omega_2(b)w=w`$.

Then there is a finitely supported complex coefficient family $`\Psi`$ on translation tuples such that $`\Psi`$ is a [good datum](../definitions/grh_is_good_datum.md) for $`\vartheta`$ and such that for every $`\phi\in M_0`$,

```math
\mathcal L_\phi(w)=\sum_{t\in\mathrm{supp}\Psi}\Psi(t)\,C_t(\phi),
```

where $`C_t=L_{m-1}(v_{m-1}(t))\circ\cdots\circ L_0(v_0(t))`$. The good-datum condition means that $`\mathrm{supp}\Psi\subseteq\mathrm{Adm}_D(qN)`$, every $`\Psi(t)`$ is integral away from $`q`$, and, if $`Q=\varnothing`$, the sum of $`|\sigma(\Psi(t))|`$ over the support is at most $`\exp(x^{60})`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$. It also requires joint invariance. For every family $`b_j\in K^{\mathrm{col}}_j`$ that is the identity at every $`j\ge m`$, and every complex-linear map $`\beta`$ from the length-$`m`$ tensor chain of the $`S_j`$ to $`W_m`$, one has

```math
\sum_{t\in\mathrm{supp}\Psi}\Psi(t)\,\beta\!\left(\bigl((\omega_j(b_j,b_{j+1})v_j(t))_j\bigr)^{\otimes}_{< m}\right)
=\sum_{t\in\mathrm{supp}\Psi}\Psi(t)\,\beta\!\left(\bigl((v_j(t))_j\bigr)^{\otimes}_{< m}\right).
```

Finally, let $`\Pi_j=P^{\mathcal P_\pi}_{V_j}|_{S_j}:S_j\to S_j`$ be the [projection onto the vacuum above](../definitions/grh_proj_on_fin_part.md) $`\mathcal P_\pi`$, restricted to the finite part, with both domain and codomain $`S_j=\mathcal W_f(V_j)`$. For every $`\phi\in M_0`$, the good-datum condition requires

```math
\sum_{t\in\mathrm{supp}\Psi}\Psi(t)\,C_t(\phi)
=\sum_{t\in\mathrm{supp}\Psi}\Psi(t)\,\mathcal L_\phi\!\left(\bigl((\tau_i(\Pi_{2i}v_{2i}(t)\otimes\Pi_{2i+1}v_{2i+1}(t)))_i\bigr)^{\otimes}_{<\ell}\right).
```

## Proof

For a translation tuple $`t`$, put $`u(t)=\bigl((v_{2i}(t)\otimes v_{2i+1}(t))_i\bigr)^{\otimes}_{<\ell}`$. By the [admissible expansion of the reduced vacuum into pure tensors](grh_is_admissible_comb_reduced_vacuum.md), for every $`t\in\mathrm{Adm}_D(q)`$ the vector $`v^{\mathrm{red}}(t)`$ is a finite combination of the $`u(t')`$ supported on $`\mathrm{Adm}_D(qN)`$, with denominator parameter $`1^\ell=1`$ and coefficients integral away from $`q`$. Under $`Q=\varnothing`$, the sum of the absolute values of the coefficients after applying any field automorphism of $`\mathbb C`$ is at most $`B'=N^{f n_m\ell}`$. Since $`N`$ is prime, $`N^{f n_m}`$ is positive, so the bound $`|N^{f n_m}|^\ell`$ in that result equals $`B'`$.

To check the bound for substituting these combinations, put $`\xi=\log x`$ and $`L=\log b`$. The data satisfy $`m=2^{e+1}`$ and $`s=22(e+1)\le 32\xi`$ for some natural number $`e`$, so $`\xi\ge 11/16`$. The scale inequalities give $`L\ge 10^{12}\xi>\exp(1)`$, $`\log L\le\xi/100`$, and $`c\le 10^{-12}\log L`$, where $`c`$ is the [parameter constant](../definitions/grh_parameters_c.md). In particular, $`\xi\ge 100\log L>100`$.

For this admissible datum, parts 4, 11, 13, and 15 of the [bounds for scales and ranks](grh_has_log_bound_scales.md) give [logarithmic upper bounds](../definitions/grh_has_log_bound.md) with exponents $`\xi/2+2`$ for $`m`$, $`11\xi+(\log L)/5+c`$ for $`f`$, and $`5.5\xi+12`$ for $`n_m`$, and upper and lower exponents $`22L`$ and $`20L`$ for $`g`$. Part 4 of the [bounds for the level prime](grh_has_log_bound_index_types.md) gives upper exponent $`\xi/2+\log L+32`$ for $`\log N`$. By [the logarithm rule, part 18](grh_has_log_bound_rules.md), $`\log g`$ has upper exponent $`\max(99+\log L,\max(22L,-20L)-99L)+1=100+\log L`$. The upper exponent for $`m`$ also bounds $`\ell`$, since $`0<\ell=m/2\le m`$.

The prime product $`g`$ and the prime $`N`$ are positive, hence so are $`B`$ and $`B'`$. Taking the logarithm of the product gives

```math
F=\log(B|B'|)=3m f n_m^2\log g+\ell f n_m\log N.
```

By the [numeral, product, and power rules, parts 2, 5, and 10](grh_has_log_bound_rules.md), the two terms have logarithmic upper exponents

```math
\begin{aligned}
\lambda_1&=3+(\xi/2+2)+(11\xi+(\log L)/5+c)+2(5.5\xi+12)+(100+\log L)\\
&=22.5\xi+129+\tfrac65\log L+c,\\
\lambda_2&=(\xi/2+2)+(11\xi+(\log L)/5+c)+(5.5\xi+12)+(\xi/2+\log L+32)\\
&=17.5\xi+46+\tfrac65\log L+c.
\end{aligned}
```

The [sum rule, part 6](grh_has_log_bound_rules.md) gives upper exponent $`\max(\lambda_1,\lambda_2)+1=\lambda_1+1`$ for $`F`$. The right-hand side $`x^{60}=\exp(60\xi)`$ has lower exponent $`60\xi`$ by the [exponential rule, part 4](grh_has_log_bound_rules.md). Since $`\tfrac65\log L+c\le (\tfrac65+10^{-12})\xi/100<\xi/50`$ and $`\xi>100`$, we have $`\lambda_1+1<24\xi+130<60\xi`$. The [weak logarithmic comparison](grh_le_of_has_log_bound.md) therefore gives $`F\le x^{60}`$. Exponentiating yields $`B|B'|\le\exp(x^{60})`$. Applying the [composition of admissible linear combinations](grh_bind.md) to the given combination and the combinations for the individual $`v^{\mathrm{red}}(t)`$ gives a finitely supported family $`\Psi`$ with the required support, integrality, and conditional size bound, and with

```math
w=\sum_{t\in\mathrm{supp}\Psi}\Psi(t)u(t).
```

In this application the denominator divisibility is $`1\cdot1\mid1`$. The substitution multiplies the outer and inner coefficients and collects terms with the same tuple $`t`$. The coefficients stay in the subring $`\mathbb C^{\mathrm{int},q}`$ of [complex numbers integral away](../definitions/grh_integral_away.md) from $`q`$. When $`Q=\varnothing`$, the outer coefficient sum after each automorphism is at most $`B`$, and each inner coefficient sum is at most $`B'`$. The triangle inequality then bounds the collected coefficient sum for that automorphism by $`BB'`$.

To prove joint invariance, let $`T`$ be the linear map from the paired tensor chain to the length-$`m`$ tensor chain of the $`S_j`$ that removes the pairing. It is obtained by starting at $`1\in\mathbb C`$ and inserting the two entries of each pair in order. At step $`i`$, insertion on a pure pair sends $`((s\otimes s'),z)`$ to $`s'\otimes(s\otimes z)`$, where $`z`$ is in the tensor chain of length $`2i`$. This defines the map by bilinearity and the universal property of tensor products. The [evaluation of a tensor-chain lift on a pure tensor](grh_lift_pure.md) and the [comparison of paired steps with single steps at pure tensors](grh_lift_in_pairs_pure.md) give $`Tu(t)=\bigl((v_j(t))_j\bigr)^{\otimes}_{< m}`$. Since [componentwise linear maps preserve pure tensors in a tensor chain](grh_map_pure.md), also

```math
T\Omega_2(b)u(t)=\bigl((\omega_j(b_j,b_{j+1})v_j(t))_j\bigr)^{\otimes}_{< m}.
```

Now take any family $`b_j\in K^{\mathrm{col}}_j`$ with $`b_j=1`$ for every $`j\ge m`$, and any $`\beta`$ of the type in the joint-invariance condition. In particular $`b_m=1`$, so applying $`\beta\circ T`$ to $`\Omega_2(b)w=w`$ and expanding the finite combination of the $`u(t)`$ gives precisely the required joint-invariance equality.

For the chain identities, let $`F`$ be the tensor chain endomorphism with $`i`$-th factor map $`\tau_i\circ(\Pi_{2i}\otimes\Pi_{2i+1})`$. The twist supplies a tame character of level norm $`q`$. For each $`t`$ in the original support, the assumed membership $`t\in\mathrm{Adm}_D(q)`$ allows us to apply the [finite-part projection of paired Heisenberg translates](grh_proj_on_fin_part_pair_translates.md), which gives

```math
(\Pi_{2i}\otimes\Pi_{2i+1})\,\tau_i(v_{2i}(t)\otimes v_{2i+1}(t))
=v_{2i}(t)\otimes v_{2i+1}(t).
```

Applying $`\tau_i`$ and using the factorwise action on pure tensors shows that $`F v^{\mathrm{red}}(t)=v^{\mathrm{red}}(t)`$ for such tuples. The original expansion with coefficients $`r`$ therefore gives $`Fw=w`$. On the other hand, on every $`u(t)`$ the map $`F`$ produces the pure paired tensor with factors $`\tau_i(\Pi_{2i}v_{2i}(t)\otimes\Pi_{2i+1}v_{2i+1}(t))`$.

Fix any $`\phi\in M_0`$. The paired lift on $`u(t)`$ equals $`C_t(\phi)`$ by the [evaluation of a tensor-chain lift on a pure tensor](./grh_lift_pure.md) and the comparison of paired steps with single steps: each pair composes the two consecutive lifts, and the pairs are applied in increasing stage order. Applying $`\mathcal L_\phi`$ to the expansion of $`w`$ with coefficients $`\Psi`$ proves the asserted equality with the unpaired chain sum. Applying the same map to $`Fw=w`$ and expanding $`Fw`$ using those same coefficients identifies that sum with the paired chain sum on the projected data. This proves the chain identity in the definition of a good datum. Together with admissibility and joint invariance it shows that $`\Psi`$ is a good datum for $`\vartheta`$, and the lift equality holds for every $`\phi`$ with this single choice of $`\Psi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GoodDatumExists.lean#L121-L136)

```lean
/-- For a twist ϑ, q = ∏_Q Nv, let w be an admissible combination of the `Data.reducedVacuum` t, t
in `Data.admissibleTranslations` q (denominator 1, size ≤ `Data.cutBound`^{3m} if Q = ∅), fixed by ∏
K_j with last component 1. Then for some good datum Ψ the chain of paired lifts with datum w equals
∑_t Ψ(t)·(chain with data `Data.translateDatum` t) on all smooth forms on X₀. -/
lemma exists_isGoodDatum_of_invariant {w} (hw :
  IsAdmissibleComb D.reducedVacuum (D.admissibleTranslations ϑ.levelNorm) ϑ.levelNorm 1 (ϑ.Q = ∅)
  (↑(D.cutBound ^ (2 * D.m)) * D.cutBound ^ (2 * D.ϱ + 2)) w) (hi : ∀ b : ∀ k, D.columnLevel k,
  b (2 * D.ϱ + 2) = 1 → TensorChain.map (twoKernelAction (D.liftKernel ϑ) (b ·)) _ w = w) : ∃ Ψ,
  IsGoodDatum ϑ Ψ ∧ ∀ φ, TensorChain.lift (TensorChain.liftInPairs (D.liftKernel ϑ · |>.lift)) φ _
  w = chainComb ϑ Ψ D.translateDatum _ φ := let T := TensorChain.lift (TensorChain.liftInPairs (M :=
    (TensorChain _ ·)) fun _ ↦ TensorProduct.mk ..) _ _
  hw.bind _ _ D.isAdmissibleComb_reducedVacuum
    (hB := by simpa using fun _ ↦ Real.le_exp_of_log_le D.le_of_hasLogBound).imp fun Ψ s ↦
  ⟨⟨s.1, @id (_ = 2 * (_ + 1)) D.m_eq_two_mul_varrho_add_two ▸ fun b h β ↦ by simpa [s,
    twoKernelAction, ← ((lift_pure ..).trans (liftInPairs_pure ..) : T _ = TensorChain.pure ..)]
    using (congr(β (T $(hi b (h _ .refl))))), fun φ ↦ by
  simpa [s] using! congrArg (TensorChain.lift (TensorChain.liftInPairs (D.liftKernel ϑ · |>.lift)) φ
    _) (hw.elim fun r e ↦ by simp +contextual [e, reducedVacuum, D.projOnFinPart_pairTranslates ϑ,
    e.1.1, ← pairTranslates.eq_1] : w = TensorChain.map (fun i ↦ translateSum .. ∘ₗ
    TensorProduct.map (projOnFinPart ..) (projOnFinPart ..)) _ w)⟩, by simp [s, chain]⟩
```
