---
type: lemma
title: "Denominator clearing for a scaled vacuum datum"
status: draft
source:
  kind: note
depends_on: [grh_is_admissible_comb_name, grh_proj_on_vac_elem]
uses_definitions: [grh_integral_away, grh_vacuum_datum, grh_std_space_2, grh_standard_data, grh_int_vacuum, grh_vec_to_mat, grh_parameters_2, grh_parameters_k, grh_parameters_e, grh_vac_elem, grh_vacuum_scale, grh_fin_heis_op, grh_name, grh_modulus_lift_fn, grh_proj_on, grh_weighted_translations, grh_is_admissible_comb, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.smul_vacuumDatum_mem_standardData"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "121-128"
  statement_hash: "74de378b0de5"
  proof_hash: "558c04c2612a"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`s\in\mathbb N`$. Set $`K=K(P)`$, the [imaginary quadratic field](../definitions/grh_parameters_k.md), and $`E=E(P,s)`$, the [cyclotomic extension](../definitions/grh_parameters_e.md), with the CM type and Weil data attached to $`P,s`$. Let $`n,n'`$ be finite index sets, set $`I=n'\times n`$, and let $`V=\mathrm{Hom}(I_n,I_{n'})`$ be the corresponding Hermitian space, where $`I_n`$ and $`I_{n'}`$ are the [standard definite spaces](../definitions/grh_std_space_2.md) over $`E`$. Write $`r=|I|`$ and $`f=|V_E^\infty|`$ for the number of infinite places of $`E`$. Let $`\mathfrak m`$ be a modulus of $`E`$, meaning a nonzero ideal of $`\mathcal O_E`$ such that whenever a finite place divides it, the conjugate place does not. Let $`\Psi\colon\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$.

Let $`N,q,\ell\in\mathbb N`$, with $`\ell`$ prime, and fix an $`\ell`$-adic place $`\iota_\ell\colon\mathbb C\to\mathbb C_\ell`$. Assume that the image of $`qN`$ in $`\mathcal O_E`$ belongs to $`\mathfrak m`$, that for every matrix $`X`$ the value $`\Psi(X)`$ has image of norm at most $`1`$ under every ring homomorphism $`\mathbb C\to\mathbb C_t`$ for every prime $`t`$ coprime to $`q`$, and that $`\gcd(\ell,q)=1`$.

Let $`\varphi^\circ_V`$ be the [vacuum element](../definitions/grh_vac_elem.md) in $`\mathcal S(V)`$ and $`\kappa_0=c_{\mathrm{vac}}(P,s)`$ the [vacuum scaling factor](../definitions/grh_vacuum_scale.md). Write $`H_y=\varrho_f(y)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) of $`V`$, where $`y\in\mathbb A_{E,f}^{I}`$. Let $`M`$ be the $`\{z\in\mathbb C:|\iota_\ell(z)|\le 1\}`$-submodule of $`\mathcal S(V)`$ spanned by the vectors $`H_y(\kappa_0^r \varphi^\circ_V)`$ for which $`Ny_i`$ is integral at every finite place above $`\ell`$ for each $`i\in I`$. This is the space $`M=\mathcal S^{\mathrm{std}}_N(V)`$ of [standard integral data](../definitions/grh_standard_data.md), whose parameter $`N`$ is taken in $`\mathcal O_K`$. Let $`v_\Psi`$ be the underlying vector of the [vacuum datum](../definitions/grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$ for $`I_n`$, $`I_{n'}`$ and $`\mathfrak m`$. Then

```math
\bigl(N^{2fr}\bigr)_{\mathbb C}\cdot\bigl(\kappa_0^r\cdot v_\Psi\bigr)\in M.
```

The first power is computed in $`\mathbb N`$ and then cast to $`\mathbb C`$, with $`0^0=1`$.

## Proof

Write $`a`$ for the image of $`N`$ in $`\mathcal O_E`$, $`S`$ for the set of finite places dividing $`\mathfrak m`$, and $`u=\kappa_0^r \varphi^\circ_V`$. Set $`F(x)=\Psi(\mathrm{vec}^{-1}(x))`$ for $`x\in(\mathcal O_E/\mathfrak m)^I`$, using the [matrix](../definitions/grh_vec_to_mat.md) $`\mathrm{vec}^{-1}(x)`$ whose $`(i,j)`$ entry is $`x(i,j)`$. Let $`L=\mathcal N_S(\mathrm{infl}_{\mathfrak m}(F))`$, with the [naming map](../definitions/grh_name.md) $`\mathcal N_S`$ of $`V`$ and the [inflation](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}`$. This is a complex-linear operator on $`\mathcal S(V)`$, and the definition of the vacuum datum gives $`L(\varphi^\circ_V)=v_\Psi`$. [The fixing of the vacuum by projections](grh_proj_on_vac_elem.md) and linearity of the [averaging operator](../definitions/grh_proj_on.md) $`P^S_V`$ give $`P^S_Vu=u`$.

Apply the [admissible Heisenberg expansion of a mixed-model name](grh_is_admissible_comb_name.md) to $`F`$, with $`g=a`$ and both input and projected vector equal to $`u`$. The ideal hypothesis is $`aq\in\mathfrak m`$, by commutativity and preservation of multiplication under the natural-number cast. Every $`F(x)`$ belongs to the [ring](../definitions/grh_integral_away.md) $`\mathbb C^{\mathrm{int},q}`$ of complex numbers integral away from $`q`$, by the hypothesis on $`\Psi`$. For the conditional bound in this lemma, take the proposition $`p`$ that the range of $`T(\sigma)=\sum_x |\sigma(F(x))|`$, over ring automorphisms $`\sigma`$ of $`\mathbb C`$, is bounded above, and take $`B=\sup_\sigma T(\sigma)`$, the real supremum, with the convention that the supremum of a set that is not bounded above is $`0`$. Under $`p`$ every $`T(\sigma)`$ is at most $`B`$. The bound is used only under $`p`$.

Take the lemma's default integral adele $`d`$, the diagonal image of $`a`$. Its product $`dq`$ has reduction $`0`$ modulo $`\mathfrak m`$ because the adelic reduction of an algebraic integer identifies this reduction with the residue class of $`aq`$. Complex conjugation fixes $`d`$ since $`a`$ is a natural-number scalar and conjugation on finite adeles is a ring involution. The lemma therefore gives $`L(u)`$ as an admissible combination of the vectors $`H_yu`$ indexed by $`y`$ in the subgroup $`\mathcal T_q(d)`$ of [weighted finite adelic translations](../definitions/grh_weighted_translations.md), with parameter $`q`$ and clearing factor $`D=\mathrm N((a))^r`$.

For any such $`y`$, each $`a y_i`$ is integral at every finite place whose prime ideal does not contain $`q`$, by the definition of $`\mathcal T_q(d)`$. If $`w`$ is above $`\ell`$, its prime ideal contains $`\ell`$. Coprimality supplies an integer Bézout identity for $`\ell`$ and $`q`$, which remains valid in $`\mathcal O_E`$. Thus $`q`$ cannot also belong to the prime ideal of $`w`$, since then it would contain $`1`$. Hence $`Ny_i`$ is integral at every such $`w`$, and $`H_yu`$ belongs to the generating set of $`M`$. Applying the membership criterion for scaled [admissible combinations](../definitions/grh_is_admissible_comb.md) with the given coprimality now gives $`D_{\mathbb C}\cdot L(u)\in M`$.

To compute $`D`$, put $`b=[E:\mathbb Q]=2f`$, using the degree of a totally complex number field for $`E`$. The ideal $`(a)`$ is $`N\mathcal O_E`$. An integral basis identifies the additive quotient $`\mathcal O_E/N\mathcal O_E`$ with $`(\mathbb Z/N\mathbb Z)^b`$. For $`N>0`$ its cardinality is $`N^b`$, which is the absolute norm of $`(a)`$. For $`N=0`$ the quotient is infinite because $`b>0`$, and the absolute norm, which takes the value $`\mathrm N(0)=0`$, is then $`0=0^b`$. Thus $`D=(N^b)^r=N^{2fr}`$, including $`r=0`$. Finally, complex linearity gives $`L(u)=\kappa_0^r L(\varphi^\circ_V)=\kappa_0^r v_\Psi`$, yielding the claimed membership.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L121-L128)

```lean
/-- If qN ∈ 𝔪, Ψ is integral away from q and l is prime to q, then N^(2fnn′) times the datum Ψ ⊗
θ° lies in the module `Parameters.standardData` for N at l, where θ° is the vacuum scaled by
κ₀^(nn′). -/
lemma Parameters.smul_vacuumDatum_mem_standardData {N q l : ℕ} [Fact l.Prime] [PadicPlace l] (hd :
  ↑(q * N) ∈ 𝔪.ideal) (hΨ : ∀ x, Ψ x ∈ integralAway q) (hl : l.Coprime q) :
  ((N ^ (2 * numInfPlaces (P.E s) * Fintype.card (n' × n)) : ℕ) : ℂ) • P.vacuumScale s ^
  Fintype.card (n' × n) • (vacuumDatum (stdSpace ..) (stdSpace ..) 𝔪 Ψ).1 ∈ standardData _ N := by
  simpa [intVacuum, comp_def, vacuumDatum] using (isAdmissibleComb_name (g := N) (u :=
    intVacuum _) _ _ (by grind [mul_comm]) (hΨ <| vecToMat ·) le_ciSup rfl).smul_mem (M :=
    standardData ..) hl fun y x ↦ Submodule.subset_span ⟨y, by simpa [integralAfter] using
    (x · · ∘ IsPrime.notMem_of_isCoprime_of_mem hl.cast), by simp [intVacuum]⟩
```
