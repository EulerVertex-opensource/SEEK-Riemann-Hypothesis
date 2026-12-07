---
type: lemma
title: "Hecke root strings with integral multiples at generic Frobenius data"
status: draft
source:
  kind: note
depends_on: [grh_attached_gal_rep, grh_eventually_most_frobenii, grh_isotypic_is_eigenform, grh_chi_one_inv_spec, grh_is_root_hecke_string, grh_exists_integral_multiple_eval_one, grh_eventually_not_mem_star_not_mem, grh_norm_eq_one_of_continuous, grh_gap_inst_weil_data_e, grh_alg_hecke_char_continuous_avatar, grh_charpoly_smul_coeff, grh_cyc_inv_eq_of_is_frob]
uses_definitions: [grh_normalised_rep, grh_isotypic_gal_rep, grh_most_frobenii, grh_rank_diff, grh_has_root_string, grh_hecke_poly_at, grh_chi_one_inv, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_aux_pair_kappa, grh_aux_pair_det_exp, grh_attached, grh_aux_pair_a, grh_frob_value, grh_data_e, grh_space_char, grh_stably_unram, grh_weil_data, grh_cyc_inv, grh_ell_adic_integers]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eventually_heckePoly_eq_string_mul"
  module: "New.Selmer.HeckeString"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/HeckeString.lean"
  lines: "68-87"
  statement_hash: "060bb888a8bd"
  proof_hash: "0d431589e215"
---

## Statement

Let $`\ell`$ be a prime, let $`K_\ell=\overline{\mathbb Q}_\ell`$ with its $`\ell`$-adic norm, and let $`\mathcal O_\ell`$ be its valuation ring. Fix the ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}K_\ell`$ and put $`j_\ell=\iota_\ell^{-1}|_{\mathcal O_\ell}`$. For a ring map $`\phi`$, write $`\phi_*`$ for its coefficientwise action on polynomials.

Let $`P`$ be an admissible parameter pair and $`D`$ an admissible datum over $`P`$. Let $`s_D`$ be the exponent of $`D`$ and put $`E=E_D=E(P,s_D)`$, with its specified embedding in the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Use the CM type consisting of the embeddings of $`E`$ into $`\mathbb C`$ extending the given inclusion of $`\mathbb Q(i\sqrt d)`$. Let $`\upsilon`$ be the splitting character of the Weil datum on $`E`$ associated to $`(P,s_D)`$ for this CM type. Write $`G=\mathrm{Gal}(\Omega/E)`$. Let $`r,n`$ be finite index sets with $`n`$ nonempty, and let $`O\in\mathcal{AP}(E,r,n)`$. Set $`N=|n|`$ and $`t=\Delta_O=N-|r|`$. The rank inequality in $`O`$ gives $`|r|<N`$. Let $`x`$ be an isotypic subspace of the forms of weight $`(\kappa_O,e_O)`$ on the standard definite unitary space indexed by $`n`$, where $`\kappa_O`$ is the mixed weight of $`O`$. Let $`f`$ be a form in that space with $`f\in x`$ and $`f\ne0`$.

Write $`R\colon G\to\mathrm{GL}_n(K_\ell)`$ for the chosen representation of $`x`$, $`\lambda(g)=\chi_{O,\ell}^{-1}(g)\in K_\ell^\times`$ for the value of the normalizing character formed from $`a_O^{-1}`$ using $`\upsilon`$, and $`H_w\in\mathbb C[X]`$ for the chosen Hecke polynomial of $`x`$ at $`w`$. Put $`C_g(X)=\det(XI-\lambda(g)R(g))`$. Assume that $`C_g(1)=0`$ for every $`g\in G`$ and that $`\|[X^i]C_g\|_\ell\le1`$ for every $`g\in G`$ and $`i\in\mathbb N`$.

Write $`y=(w,V,s)`$ for a Frobenius datum, where $`w`$ is a finite place with prime residue-field order $`q_w`$, $`V`$ is a valuation subring of $`\Omega`$ over $`w`$, and $`s`$ is a geometric Frobenius at $`V`$. A property holds eventually in $`\mathcal{F}^{\mathrm{Frob}}(E)`$ if every nonempty open subset of $`G`$ contains a nonempty open subset $`U`$ such that, for all but finitely many finite places $`w`$, the property holds for every such datum $`(w,V,s)`$ with $`s\in U`$.

Eventually in $`\mathcal{F}^{\mathrm{Frob}}(E)`$, for every $`S\in K_\ell[X]`$ with $`\|S(1)\|_\ell\ge1`$, if

```math
\left\|[X^i]C_s-[X^i]\left(S(X)\prod_{j=0}^{t-1}(X-\chi_{\mathrm{cyc}}(s)^{-j})\right)\right\|_\ell<1
\qquad\text{for every }i\in\mathbb N,
```

where $`\chi_{\mathrm{cyc}}`$ is the $`\ell`$-adic cyclotomic character viewed in $`K_\ell^\times`$, then there exists $`e\in\mathcal O_\ell[X]`$ with the following properties. There exists $`T\in\mathbb C[X]`$ such that

```math
H_w(d_yX)=\left(\prod_{j=0}^{t-1}(X-q_w^j)\right)T(X),
\qquad T\mid (j_\ell)_*e\quad\text{in }\mathbb C[X],
\qquad d_y=\bigl(\iota_\ell^{-1}(\lambda(s))\bigr)^{-1},
```

and $`e(1)=1`$ in $`\mathcal O_\ell`$.

## Proof

Use the prescribed [Weil data](grh_gap_inst_weil_data_e.md) on $`E=E(P,s_D)`$, with splitting character $`\upsilon`$. This datum supplies a primitive $`5040`$th root of unity in $`E`$ by [Definition A.85](../definitions/grh_weil_data.md), so $`E`$ is stably unramified by [Definition A.111](../definitions/grh_stably_unram.md).

With this Weil datum, the standard space on the nonempty index set $`n`$ and the hypotheses $`f\in x`$ and $`f\ne0`$ allow us to apply [Lemma A.192](grh_attached_gal_rep.md). It gives attachment of $`R`$ to $`w\mapsto H_w`$ with the identity map on $`G`$. Taking tolerance $`1/2`$ gives, eventually in $`\mathcal F^{\mathrm{Frob}}(E)`$,

```math
\bigl\|[X^i]\det(XI-R(s))-[X^i](\iota_\ell)_*H_w\bigr\|_\ell\le\tfrac12
\qquad\text{for every }i\in\mathbb N.
```

Since $`E`$ is stably unramified, [Lemma A.190](grh_isotypic_is_eigenform.md) applies to the nonzero form $`f\in x`$. For all but finitely many $`w`$, if $`q_w`$ is prime, then $`w`$ is split and $`f`$ has Hecke polynomial $`H_w`$ there. [Lemma A.195](grh_eventually_not_mem_star_not_mem.md), applied with the empty set and $`\ell\ne0`$, gives $`\ell\notin\mathfrak p_w`$ for all but finitely many $`w`$. Every Frobenius datum has prime $`q_w`$, so [Lemma A.218](grh_eventually_most_frobenii.md) gives both conclusions eventually on the data. Intersect this eventual condition with the attachment estimate and fix a datum $`y=(w,V,s)`$ in the intersection. We make this choice before choosing $`S`$.

Let $`m`$ be the number of negative source signs of $`O`$. By [Definition A.414](../definitions/grh_aux_pair_a.md), $`a_O=\upsilon_{U(1)}^m`$, where $`\upsilon_{U(1)}`$ is the restriction to the norm-one ideles. As in [Definition A.295](../definitions/grh_frob_value.md), set

```math
\chi(u)=a_O(u/\bar u)\upsilon(u)^{-|r|},
\qquad b_w=(\sqrt{q_w})^{|r|}\chi(\varpi_w),
```

where $`\varpi_w`$ is the idele equal to the chosen uniformizer at $`w`$ and $`1`$ elsewhere. Since $`s^{-1}`$ acts on the residue field of $`V`$ by the $`q_w`$-power map and $`\ell\notin\mathfrak p_w`$, [Lemma A.514](grh_chi_one_inv_spec.md) with exponent $`1`$ gives $`\lambda(s)=\iota_\ell(b_w^{-1})`$. Thus $`d_y=b_w\ne0`$.

The identity $`C_g(1)=\det(I-\lambda(g)R(g))=0`$ means that $`\lambda(g)R(g)`$ has eigenvalue $`1`$ for every $`g\in G`$. Since $`w`$ is split, $`f`$ has Hecke polynomial $`H_w`$ there, and $`\ell\notin\mathfrak p_w`$, [Lemma A.536](grh_is_root_hecke_string.md) gives $`H_w(b_wq_w^j)=0`$ for each $`0\le j<t`$. By the factor theorem, each $`X-q_w^j`$ divides $`H_w(d_yX)`$. Since $`q_w>1`$, the roots $`q_w^j`$ are distinct and the corresponding linear factors are pairwise coprime. Their product therefore divides $`H_w(d_yX)`$, so there is $`T\in\mathbb C[X]`$ with

```math
H_w(d_yX)=\left(\prod_{j=0}^{t-1}(X-q_w^j)\right)T(X).
```

In $`K_\ell[X]`$ put $`B=\prod_{j=0}^{t-1}(X-q_w^j)`$ and $`A=\lambda(s)^N(\iota_\ell)_*T`$. The map $`\iota_\ell`$ fixes the natural-number constants and sends $`d_y`$ to $`\lambda(s)^{-1}`$. Applying it coefficientwise to the factorization and multiplying by $`\lambda(s)^N`$ gives

```math
AB=\lambda(s)^N\bigl((\iota_\ell)_*H_w\bigr)(\lambda(s)^{-1}X).
```

The normalizing character is the $`\ell`$-adic avatar of an algebraic Hecke character by [Definition A.513](../definitions/grh_chi_one_inv.md), and is continuous by [Continuity of the p-adic avatar of an algebraic Hecke character](grh_alg_hecke_char_continuous_avatar.md). With the Krull topology, $`G`$ is the inverse limit of the Galois groups of the finite Galois subextensions of $`\Omega/E`$, so it is compact. [Lemma A.197](grh_norm_eq_one_of_continuous.md) therefore gives $`\|\lambda(s)\|_\ell=1`$.

For $`i\le N`$, the formula for $`AB`$ gives $`[X^i](AB)=\lambda(s)^{N-i}[X^i](\iota_\ell)_*H_w`$. By [Characteristic polynomial coefficients under scalar multiplication](grh_charpoly_smul_coeff.md), scaling $`R(s)`$ by $`\lambda(s)`$ multiplies $`[X^i]\det(XI-R(s))`$ by the same factor to give $`[X^i]C_s`$. The multiplier has norm one, so the attachment estimate yields $`\|[X^i](AB-C_s)\|_\ell\le1/2<1`$. For $`i>N`$, both coefficients are zero. Indeed, the characteristic polynomial has degree $`N`$, and the defining sum for $`H_w`$ has degree at most $`N`$ by [Definition A.189](../definitions/grh_hecke_poly_at.md).

Now let $`S`$ satisfy the two hypotheses at $`y`$. Since $`w`$ lies away from $`\ell`$, the formula for [The inverse cyclotomic character at geometric Frobenius](grh_cyc_inv_eq_of_is_frob.md) gives $`\chi_{\mathrm{cyc}}(s)^{-1}=q_w`$ in $`K_\ell`$. The second hypothesis is thus $`\|[X^i]C_s-[X^i](SB)\|_\ell<1`$ for every $`i\in\mathbb N`$. The polynomial $`B`$ is monic, the coefficients of $`C_s`$ have norm at most one by hypothesis, and $`\|S(1)\|_\ell\ge1`$. Applying [An integral polynomial multiple with value 1 at 1](grh_exists_integral_multiple_eval_one.md) with $`(A,A',B,C)=(A,S,B,C_s)`$ gives $`e\in\mathcal O_\ell[X]`$ with $`e(1)=1`$ such that $`A`$ divides the coefficientwise image of $`e`$ in $`K_\ell[X]`$. Since $`\lambda(s)^N`$ is nonzero, $`(\iota_\ell)_*T`$ also divides that image. Applying $`\iota_\ell^{-1}`$ coefficientwise gives $`T\mid(j_\ell)_*e`$. This holds for every such $`S`$ at each datum in the eventual intersection, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/HeckeString.lean#L68-L87)

```lean
/-- Let the normalised representation u of an eigenform have integral characteristic polynomials,
all with root 1. At generic geometric Frobenii σ (`mostFrobenii`): if char
u(σ) ≡ S·∏_{i<n−r}(X − cyc(σ)^{−i}) with ‖S(1)‖ ≥ 1, the rescaled Hecke polynomial is
∏_{i<n−r}(X − q^i)·T, and ιT divides an integral e with e(1) = 1. -/
lemma eventually_heckePoly_eq_string_mul (z : ∀ g i, ‖(normalisedRep O x.galRep g).1.charpoly.coeff
  i‖ ≤ 1) : ∀ᶠ y in mostFrobenii _, ∀ S, 1 ≤ ‖eval 1 S‖ → (∀ i, ‖(normalisedRep O x.galRep
  y.frob).1.charpoly.coeff i - coeff (S * ∏ i ∈ .range O.rankDiff, (X
  - C (cycInv ℓ _ _ y.frob ^ i))) i‖ < 1) → ∃ e, HasRootString (x.heckePolyAt y.w) (.map (algebraMap
  EllAdicIntegers _) e) y.w.q (ιℓ.symm (chiOneInv O y.frob).1)⁻¹ O.rankDiff ∧ e.eval 1 = 1 := by
  filter_upwards [(x.attached_galRep hf h₀).2.2.2 _ one_half_pos, eventually_mostFrobenii
    ((x.isEigenform hf h₀).2.and (eventually_notMem_star_notMem ℓ ∅))] with w a ⟨k, _, _, l⟩ _ b e
  refine (Finset.prod_dvd_of_coprime ((pairwise_coprime_X_sub_C (pow_right_strictMono₀ (by
    simp)).injective).set_pairwise _)
    (by simpa [chiOneInv_spec w.isPlaceOver l 1, w.isFrob, ↓dvd_iff_isRoot] using (fun
    _ ↦ isRoot_hecke_string hf h₀ h l (k w.prime_q).2))).elim fun T y ↦
    (exists_integral_multiple_eval_one (A := chiOneInv O w.frob ^ card n • 1 * T.map ιℓ)
    (monic_prod_X_sub_C ..) (z _) (fun i ↦ ?_) e b).imp fun _ : (intQpBar ℓ)[X] ↦ .imp_left (⟨T,
    y, by simpa [Polynomial.map_map] using! map_dvd (mapEquiv ιℓ.symm) <| dvd_of_mul_left_dvd ·⟩)
  generalize x.heckePolyAt _ = H at *
  by_cases! i ≤ card n <;> simpa [‹_›, cycInv_eq_of_isFrob w l, pow_sub₀, Units.smul_def, ← mul_sub,
    ← by simpa [Polynomial.map_prod, mul_comm _ T] using congr(mapEquiv ιℓ $y), norm_sub_rev,
    charpoly_smul_coeff, coeff_eq_zero_of_natDegree_lt, mul_assoc, mul_comm (ιℓ _),
    norm_eq_one_of_continuous, AlgHeckeChar.continuous_avatar] using
    (a _ rfl i).trans_lt one_half_lt_one
```
