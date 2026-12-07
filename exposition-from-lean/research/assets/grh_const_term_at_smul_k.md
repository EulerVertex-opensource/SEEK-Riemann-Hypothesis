---
type: lemma
title: "Constant-term contribution of a nonzero multiple of the target isotropic frame"
status: draft
source:
  kind: note
depends_on: [grh_zero_term_apply, grh_average_quot_measure_eq_quot_mean, grh_gap_source_term_radical_elt, grh_gram_at_point_eq_map, grh_is_theta_functional_raw_theta, grh_gap_exists_zero_term, grh_exists_has_fund_domain_to_adele, lib_adele_fundamental_domain_volume]
uses_definitions: [grh_const_term_at, grh_line_term, grh_to_adele_2, grh_a, grh_mat_to_vec, grh_vec_to_mat, grh_dual_frame, grh_weil_data, grh_space_2, grh_splitting, grh_theta_term, grh_line_radical, grh_hom_target, grh_raw_theta, grh_space_theta, grh_k_adelic, grh_heis_rep, grh_space_rat_vectors, grh_std_form_2, grh_adelic_heis, grh_subgroup_qms]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "constTermAt_smul_k"
  module: "Lib.SiegelWeil.Tower.ConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/ConstantTerm.lean"
  lines: "51-59"
  statement_hash: "f100fdfda5e9"
  proof_hash: "8cb7d5a9176e"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and write $`\iota:E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md). Let $`n,n',r,r'`$ be finite index sets with sign functions $`s,s',t,t'`$ taking values in $`\{\pm1\}`$. Let $`W,W',V,V'`$ be the corresponding [Hermitian spaces with adelic frames](../definitions/grh_space_2.md). Fix rational line [splittings](../definitions/grh_splitting.md) $`A\in\mathrm{Spl}_{\{\ast\}}(W',W)`$ and $`X\in\mathrm{Spl}_{\{\ast\}}(V',V)`$, indexed by the one-element set $`\{\ast\}`$.

For every $`\xi\in E`$ with $`\xi\ne0`$ and every $`f\in\mathcal S(\mathrm{Hom}(W',V'))`$, one has

```math
\mathrm{CT}_A(\xi k_X,f)
=\theta_{\mathrm{Hom}(W,V)}\!\left(L^{\mathrm{true}}_{A,X}(\iota(\xi))f\right).
```

Here $`k_X`$ is the rational isotropic column of $`X`$. For $`u\in\mathrm{Mat}_{r'\times\{\ast\}}(E)`$, the [constant-term contribution](../definitions/grh_const_term_at.md) $`\mathrm{CT}_A(u,f)`$ is zero if $`u^*J_{V'}u\ne0`$. If $`u^*J_{V'}u=0`$, it is the normalized average of $`y\mapsto\theta^A_{1,1}(u;\mathsf n_A(y,0),1)`$ against the quotient measure on the adelic column space indexed by $`n`$, relative to the diagonally embedded rational columns. Here $`\theta^A_{1,1}`$ is the [theta kernel term](../definitions/grh_theta_term.md) for $`A`$, the target $`V'`$, trivial characters and the vector $`f`$, and $`\mathsf n_A`$ is the [radical element](../definitions/grh_line_radical.md). The branch $`\beta=\mathrm{true}`$ of the [line-term operator](../definitions/grh_line_term.md) $`L^{\beta}_{A,X}(a)`$ first applies the mixed-model term $`f\mapsto f[aK_X]_{A,V'}`$ along the source splitting and then takes the zero term for the [induced target splitting](../definitions/grh_hom_target.md) $`\mathrm{Hom}(W,X)`$, where $`K_X=x_{V'}^{-1}\iota(k_X)`$ and $`x_{V'}`$ is the adelic frame of $`V'`$.

## Proof

Fix $`\xi\ne0`$ and $`f`$ as in the statement. Write $`\lambda=\iota(\xi)`$, $`H=\mathrm{Hom}(W,V')`$, and $`D=\mathrm{Hom}(W,X)`$. Let $`\varepsilon_W`$ be the standard adelic form for $`s`$, with diagonal $`s`$ at each infinite place and the identity at the finite places. Put $`C=\lambda K_X`$ and $`F=f[C]_{A,V'}\in\mathcal S(H)`$. By the branch $`\beta=\mathrm{true}`$ of the line term, the right-hand side is $`\theta_{\mathrm{Hom}(W,V)}(Z_DF)`$.

In the evaluation convention for model vectors, evaluation of a model vector at zero is its theta functional. Indeed, evaluation at $`z`$ is $`\theta^{\mathrm{raw}}(\varrho(z)f)`$, with $`\theta^{\mathrm{raw}}`$ the [raw theta functional](../definitions/grh_raw_theta.md), and the [theta functional](../definitions/grh_space_theta.md) is this functional at $`z=0`$. Thus the [pointwise formula for the zero term](grh_zero_term_apply.md) expresses the right-hand side as the Haar probability mean of

```math
P(z)=F(K_Dz),\qquad z\in B=\mathbb A_E^{\{\ast\}\times n},
```

modulo the rational vector subgroup $`\Lambda_B`$. Here $`K_D`$ is the [adelic](../definitions/grh_k_adelic.md) $`k`$-frame matrix of $`D`$, given by $`K_D=X_H^{-1}\iota(k_D)`$ where $`X_H`$ is the adelic frame of $`H`$ and $`k_D`$ is the rational $`k`$-frame matrix of $`D`$. The $`i`$-frame contribution to the zero-term formula vanishes at zero. Claim 3 in the [existence proof for the zero-term operator](grh_gap_exists_zero_term.md) gives continuity and rational-lattice periodicity for the splitting $`D`$ of $`H`$ over $`\mathrm{Hom}(W,V)`$, with model vector $`F`$ and residual coordinate zero. In this specialization the calculation is as follows. Since $`P(z)=\theta^{\mathrm{raw}}_H(\varrho_H(K_D z)F)`$, continuity of $`z\mapsto K_D z`$, joint continuity of the [adelic Heisenberg representation](../definitions/grh_heis_rep.md) $`(u,h)\mapsto\varrho_H(u)h`$, and continuity of the [raw theta functional](../definitions/grh_raw_theta.md) $`\theta^{\mathrm{raw}}_H`$ imply that $`P`$ is continuous on $`B`$. Moreover, for any $`\gamma=\iota(\gamma_0)\in\Lambda_B`$ with $`\gamma_0\in E^{\{\ast\}\times n}`$, the vector $`K_D\gamma=X_H^{-1}\iota(k_D\gamma_0)`$ lies in the [rational-vector subgroup](../definitions/grh_space_rat_vectors.md) $`R_H`$ of $`H`$ because $`\iota`$ is a ring homomorphism. Writing $`J_H`$ for the Gram matrix of $`H`$ and $`J_{\mathrm{std},\mathbb A}`$ for its [standard form](../definitions/grh_std_form_2.md), [the Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md) and the [splitting](../definitions/grh_splitting.md) isotropy relation $`k_D^*J_Hk_D=0`$ give $`K_D^*J_{\mathrm{std},\mathbb A}K_D=\iota(k_D^*J_Hk_D)=0`$. Since $`(K_D z)^*J_{\mathrm{std},\mathbb A}(K_D\gamma)=z^*(K_D^*J_{\mathrm{std},\mathbb A}K_D)\gamma=0`$ for every $`z\in B`$, the bicharacter $`\beta_H`$ of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) of $`H`$ satisfies $`\beta_H(K_D\gamma,K_D z)=1`$. By the Heisenberg multiplication law $`\varrho_H(u)\varrho_H(v)=\beta_H(u,v)\varrho_H(u+v)`$ and [rational invariance of the raw theta functional](grh_is_theta_functional_raw_theta.md) for $`K_D\gamma\in R_H`$, we obtain

```math
P(\gamma+z)
=\theta^{\mathrm{raw}}_H\bigl(\varrho_H(K_D\gamma+K_D z)F\bigr)
=\theta^{\mathrm{raw}}_H\bigl(\varrho_H(K_D\gamma)\varrho_H(K_D z)F\bigr)
=\theta^{\mathrm{raw}}_H\bigl(\varrho_H(K_D z)F\bigr)
=P(z).
```

Hence $`P`$ is continuous and invariant under translation by $`\Lambda_B`$ (in particular, $`P`$ is independent of the choice of coset representatives in the quotient mean).

Let $`M=\mathrm{Mat}_{n\times\{\ast\}}(\mathbb A_E)`$, with rational matrix subgroup $`\Lambda_M`$. Define $`\phi:M\to B`$ by $`\phi(y)=\lambda\mathrm{vec}(y^*)`$, where $`\mathrm{vec}`$ [↗](../definitions/grh_mat_to_vec.md) reads the entries of a matrix as a function of its row and column indices. This map is additive and continuous because conjugation, coordinate reindexing, and multiplication by a fixed adele are continuous. Its inverse sends $`z`$ to $`(\iota(\xi^{-1})\mathrm{vec}^{-1}(z))^*`$, since $`\lambda\iota(\xi^{-1})=1`$. Also $`\phi(\Lambda_M)\subseteq\Lambda_B`$ because the diagonal embedding commutes with CM conjugation and is multiplicative. Since $`E`$ is totally complex, the [volume-one fundamental domain for the diagonal embedding](grh_exists_has_fund_domain_to_adele.md) applies. The [discreteness of the diagonal number field in its adeles](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md) extends to both finite products as follows. For either subgroup $`\Lambda`$, take the product fundamental domain $`S`$ over its coordinate indices. Since $`S`$ is measurable and has Haar measure one, the Steinhaus theorem gives a neighborhood of zero contained in $`S-S`$. If $`\gamma=x-y\in\Lambda`$ with $`x,y\in S`$, then $`y`$ and $`y+\gamma=x`$ represent the same coset in $`S`$, so uniqueness gives $`x=y`$. Thus the neighborhood isolates zero in $`\Lambda`$, and its translates isolate every element of $`\Lambda`$. The compact product set containing $`S`$ maps onto the quotient because $`S`$ meets every coset, so the quotient is compact. The induced map $`M/\Lambda_M\to B/\Lambda_B`$ is a continuous surjective homomorphism, so it pushes Haar probability forward to Haar probability by translation invariance and uniqueness. As $`P`$ descends to a continuous function on $`B/\Lambda_B`$, its mean there equals the mean of $`P\circ\phi`$ on $`M/\Lambda_M`$.

To identify the pulled-back function, take $`y\in M`$ and set $`c=x_W^{-1}y`$. By definition, the radical element $`\mathsf n_A(y,0)`$ is the unipotent radical element of the stabilizer of the isotropic frame at the standard coordinates $`(c,0)`$. The rational column $`u=\xi k_X`$ satisfies

```math
u^*J_{V'}u=\overline\xi\,\xi\, k_X^*J_{V'}k_X=0
```

by the splitting equation $`k_X^*J_{V'}k_X=0`$. Its adelic coordinate $`x_{V'}^{-1}\iota(u)`$ is $`C`$, by entrywise application of the ring homomorphism $`\iota`$. Hence the isotropic branch of $`\mathrm{CT}_A`$ applies. In its integrand, expand the theta term and use [the formula for the source term of a radical translate](grh_gap_source_term_radical_elt.md) with central matrix zero and the two trivial characters. The additive-character factor is $`1`$ because its argument is zero. The resulting integrand is

```math
\theta_H\bigl(\varrho_H(\mathrm{vec}(C c^*\varepsilon_W))F\bigr)
=F\bigl(\mathrm{vec}(C c^*\varepsilon_W)\bigr),
```

where the equality follows from the evaluation convention and the definition of the theta functional.

By the formula for the $`k`$-frame of the induced target splitting, $`K_D=K_X\otimes L^{\mathsf T}`$ with $`L=x_W^\vee=(x_W^{-1})^*\varepsilon_W`$, the [dual frame](../definitions/grh_dual_frame.md) of $`W`$. Applying the relation between Kronecker multiplication and vectorization and using $`c=x_W^{-1}y`$ gives

```math
K_D\phi(y)
=\mathrm{vec}(K_X(\lambda y^*)L)
=\mathrm{vec}(C y^*(x_W^{-1})^*\varepsilon_W)
=\mathrm{vec}(C c^*\varepsilon_W).
```

Thus the integrand of $`\mathrm{CT}_A(u,f)`$ is exactly $`P\circ\phi`$. It is continuous and $`\Lambda_M`$-periodic by the corresponding properties of $`P`$ and the inclusion $`\phi(\Lambda_M)\subseteq\Lambda_B`$. The adelic matrix space is locally compact and Polish with its Borel measurable structure, and its product volume $`\mu_M`$ is additive Haar. The rational lattice $`\Lambda_M`$ is discrete and cocompact. Let $`S\subseteq M`$ be the measurable product fundamental domain for $`\Lambda_M`$ constructed above, which satisfies $`\mu_M(S)=1`$. Because each $`\Lambda_M`$-orbit meets $`S`$ in a unique translate, the indicator $`\mathbf 1_S`$ is a measurable function $`M\to[0,\infty]`$ whose sum over $`\Lambda_M`$-translates is identically $`1`$ on $`M`$, witnessing the existence of a cutoff for $`\Lambda_M`$. By the choice rule in the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md), the selected density $`\beta_{\Lambda_M}`$ therefore satisfies $`\sum_{\gamma\in\Lambda_M}\beta_{\Lambda_M}(\gamma+y)=1`$ for every $`y\in M`$. Since $`\Lambda_M`$ is countable and its pairwise disjoint measurable translates $`\gamma+S`$ partition $`M`$, translation invariance of $`\mu_M`$ and Tonelli's theorem give $`\int_M\beta_{\Lambda_M}\,d\mu_M=\sum_{\gamma\in\Lambda_M}\int_{\gamma+S}\beta_{\Lambda_M}\,d\mu_M=\int_S\sum_{\gamma\in\Lambda_M}\beta_{\Lambda_M}(\gamma+y)\,d\mu_M(y)=\mu_M(S)=1`$, so $`\beta_{\Lambda_M}\mu_M`$ has total mass one. These are the hypotheses of [the identification of the average of a periodic function with its quotient Haar mean](grh_average_quot_measure_eq_quot_mean.md), which identifies the normalized average in $`\mathrm{CT}_A`$ with the quotient mean of $`P\circ\phi`$. The change of variables already identifies that mean with the theta functional of $`Z_DF`$, giving the asserted equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/ConstantTerm.lean#L51-L59)

```lean
lemma constTermAt_smul_k {ξ} (h : ξ ≠ 0) {f} : constTermAt A (ξ • X.k) f =
  θ _ (lineTerm A X true (toAdele ξ) f) := by
  let φ : Matrix n Unit (𝔸 E) →+ _ := .mk' (toAdele ξ • matToVec ·ᴴ) (by simp)
  have h₀ y : y ∈ ratMatrices .. → φ y ∈ _root_.ratVectors .. := .imp' (ξ • matToVec ·ᴴ) (by aesop)
  erw [Splitting.zeroTerm_apply, ← quotMean_comp _ φ (isContPeriodic_along_k ..) h₀
    (⟨conjTranspose <| toAdele ξ⁻¹ • vecToMat ·, _⟩) _, ← average_quotMeasure_eq_quotMean _ volume
    ⟨_, by grind -ring -linarith [(isContPeriodic_along_k ..).2]⟩, constTermAt] <;>
  simp [X.k.map_smulₛₗ _ toAdele, φ, kAdelic, ↓homTarget_kAdelic, smul_smul, ← map_mul, h,
    kronecker_mulVec_eq_matToVec, dualFrame, -transpose_mul] <;> fun_prop [matToVec]
```
