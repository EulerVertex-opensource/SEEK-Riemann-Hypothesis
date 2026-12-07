---
type: lemma
title: "Constancy of the equal-rank theta integral in even rank"
status: draft
source:
  kind: note
depends_on: [grh_exists_constant_term_theta_large, grh_exists_is_equivariant_lift, grh_is_rapid_datum_vac_vector, grh_is_partner_std_row_datum_std_col_datum, grh_gap_apply_eq_apply_one]
uses_definitions: [grh_is_base_adapted, grh_is_rapid_datum, grh_theta_large, grh_std_col_datum, grh_split_tame_char_chi, grh_std_space_2, grh_weil_data, grh_space_2, grh_splitting, grh_split_tame_char, grh_std_row_datum, grh_theta_small, grh_is_equivariant_lift, grh_local_char_2, grh_line_radical, grh_radical_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaLarge_eq_apply_one_of_even_rank"
  module: "New.Exchange.LowRankIdentity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LowRankIdentity.lean"
  lines: "75-86"
  statement_hash: "cd66f3ec9e0f"
  proof_hash: "37bba0e28d2d"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`m`$ and $`a`$ be finite index sets, with sign functions $`r\colon m\to\{\pm1\}`$ and $`t\colon a\to\{\pm1\}`$. Let $`X`$ and $`W`$ be [framed Hermitian spaces](../definitions/grh_space_2.md) over $`E`$ indexed by $`(m,r)`$ and $`(a,t)`$, respectively. In these frames their Gram matrices are diagonal with the indicated signs at every infinite place and are the identity at the finite places. Fix a [splitting](../definitions/grh_splitting.md) $`D_1`$ of $`X`$ along an isotropic line with complement $`W`$. Thus $`D_1`$ gives normalized isotropic vectors $`k,l`$ with $`l^*J_Xk=1`$ and an isometric embedding $`i\colon W\to X`$ orthogonal to both, with $`|m|=|a|+2`$.

Let $`\mu\colon V_E^\infty\to\mathbb Z`$ be a weight function and let $`\mathfrak c`$ be a [split tame character](../definitions/grh_split_tame_char.md) datum of weight $`\mu`$. It consists of an automorphic character $`\nu`$ of the norm-one ideles and residue characters $`\psi_w`$ satisfying the weight law. On norm-one ideles with integral finite part, that law gives the product of the archimedean factors $`u_\tau^{\mu(\tau)}`$ and the residue factors $`\psi_w(\mathrm{red}_w u_w)`$. Every $`\mu(\tau)`$ is positive, and the set $`S`$ of places with nontrivial $`\psi_w`$ is finite, nonempty, and disjoint from its conjugate. Assume $`D_1`$ is [base-adapted](../definitions/grh_is_base_adapted.md), meaning that the adelic columns of $`(l,k,i)`$ in the chosen frames are orthonormal for the ordinary Hermitian inner product at each infinite place and have integral entries at every finite place.

Let $`v`$ lie in the Fock space on $`\mathbb C^{V_E^\infty\times m\times m}`$ with sign $`r(i)r(j)`$ on coordinate $`(\tau,i,j)`$. Assume $`2\mid |m|`$ and that $`v`$ is [rapid](../definitions/grh_is_rapid_datum.md), meaning that $`\int (1+\|z\|_\infty)^N|v(z)|\,dz`$ is finite for every $`N\in\mathbb N`$, with Lebesgue measure divided by $`\pi`$ to the power of the complex dimension.

Put $`R=\prod_{w\in S}E_w`$ and $`O_S=\prod_{w\in S}\mathcal O_{E_w}`$. The [local character](../definitions/grh_split_tame_char_chi.md) $`\chi=\chi_{\mathfrak c}`$ on $`R^\times`$ is $`z\mapsto\nu(z/\bar z)`$, with $`z`$ read as an idele equal to $`1`$ away from $`S`$. It is extended by zero to nonunits of $`R`$. On $`m\times m`$ matrices over $`R`$, let $`\Phi_X=\phi^{\mathrm{col}}_{\chi,I_m}`$ be the [standard column datum](../definitions/grh_std_col_datum.md), which takes the value $`\chi(\det Y)^{-1}`$ for $`Y\in\mathrm{GL}_m(O_S)`$ and zero otherwise. Write $`\theta^{\mathrm{lg}}_{\mathfrak c;P,Q}(u,\Phi)`$ for the [theta integral with equal rank twists](../definitions/grh_theta_large.md) $`\theta^{\mathrm{lg}}_{\mathfrak c}`$ for the spaces $`(P,Q)`$ and the fixed datum $`\mathfrak c`$. This is the theta integral over the automorphic quotient of $`U(Q)`$, with both twisting characters equal to $`\nu^{-1}(\upsilon|_{U(1)})^{\lfloor\mathrm{rk}(P)/2\rfloor}`$, archimedean datum $`u`$, finite datum $`\Phi`$ at $`S`$, and the finite vacuum away from $`S`$. The integral is taken to be zero for a nonintegrable integrand.

Then for every $`g\in G(E,r)`$, the product of the unitary groups of $`\mathrm{diag}(r)`$ at the infinite places and the unitary group of $`I_m`$ over the finite adeles,

```math
\theta^{\mathrm{lg}}_{\mathfrak c;X,X}(v,\Phi_X)(g)=\theta^{\mathrm{lg}}_{\mathfrak c;X,X}(v,\Phi_X)(1).
```

## Proof

For $`P=X,W`$, use the canonical bijection from the disjoint union of the empty set and the index set of $`P`$ to the index set of $`P`$. Let $`s_P`$ be the unique matrix over $`R`$ with no rows and with columns indexed by $`P`$. Stacking $`s_P`$ above a square matrix $`Y`$ and reindexing by this bijection gives $`Y`$ itself. Consequently the [standard row datum](../definitions/grh_std_row_datum.md) $`\phi^{\mathrm{row}}_{\chi,s_P}`$ equals $`\Phi_P=\phi^{\mathrm{col}}_{\chi,I_P}`$. Let $`\Psi=\phi^{\mathrm{col}}_{\chi,s_X}`$ be the standard column datum at $`s_X`$, on the singleton space of matrices with rows indexed by $`m`$ and no columns. It is locally constant because its domain is a singleton. Entrywise integrality of $`s_X`$ is vacuous, so [the standard row and column data are partners](grh_is_partner_std_row_datum_std_col_datum.md), and $`\Phi_X`$ and $`\Psi`$ are partners.

Apply the existence of [an equivariant lift for the difference of two theta integrals](grh_exists_is_equivariant_lift.md) to $`X,X`$ and the rank-zero [standard space](../definitions/grh_std_space_2.md) $`I_\varnothing`$ with empty index set, with the above bijection for $`X`$ and with scalar coefficient zero. Its evenness and rapidity assumptions follow from the hypotheses and from the fact that [all weighted norms of the Fock vacuum are finite](grh_is_rapid_datum_vac_vector.md), for the vacuum of the rank-zero pair. The theorem provides a subspace $`M`$ and a lift $`\mathcal D`$. By the partner identity, $`\Psi\in M`$ and $`\mathcal D\Psi=F`$, where $`F=\theta^{\mathrm{lg}}_{\mathfrak c;X,X}(v,\Phi_X)`$, since the term involving the [small theta integral](../definitions/grh_theta_small.md) $`\theta^{\mathrm{sm}}_{\mathfrak c}`$ is multiplied by zero. In particular, by the definition of an [equivariant lift](../definitions/grh_is_equivariant_lift.md), $`F`$ is an automorphic function: it is continuous and left invariant under the rational points of $`U(X)`$.

The character in the lift’s transformation law is the inverse of the [local character](../definitions/grh_local_char_2.md) $`\xi_{S,0}`$ for the trivial Hecke character $`\xi`$ and exponent zero, since the auxiliary rank is zero. It is $`1`$ on $`R^\times`$. If $`k_f`$ is a finite adelic unitary element supported on $`S\cup\bar S`$, its restriction to $`S`$ is invertible, so its determinant belongs to $`R^\times`$. Left multiplication by that restriction fixes the unique matrix in the domain of $`\Psi`$. Thus the transformation law of the lift at $`S`$ gives $`F(g(1,k_f))=F(g)`$. Its transformation law away from $`S`$ gives the same equality for every $`k_f\in K_f\cap G_f^{S}`$, where $`K_f`$ is the stabilizer of the standard integral lattice and $`G_f^{S}`$ is the subgroup of elements trivial at $`S`$, so the components of $`k_f`$ at $`S`$ are the identity.

Apply [the large-side theta constant term after removing a hyperbolic plane](grh_exists_constant_term_theta_large.md) with $`D_1`$ on both sides and the two bijections used above. Its lower rank is $`|a|`$, which is even because $`|m|=|a|+2`$. Use the resulting formula at $`\mathfrak c`$, $`v`$, and $`s_W`$, which is integral because it has no entries. The product of $`s_W`$ with the inverse-frame block $`I'`$ is $`s_X`$, as it has no rows and has columns indexed by $`m`$. The upper row datum in the formula is therefore $`\Phi_X`$, and the lower row datum is $`\Phi_W`$. Write $`\ell`$ for the Levi map of $`D_1`$ and $`\mathsf n_{D_1}(q)`$ for the [radical element](../definitions/grh_line_radical.md) of $`D_1`$ at $`q=(q_1,q_2)`$. The formula supplies a scalar $`\gamma`$ and a Fock vector $`v_0`$ for $`(W,W)`$, given by the cone integral, such that for every $`u\in\mathbb A_E^\times`$ and $`h\in G(E,t)`$,

```math
\int F\bigl(\mathsf n_{D_1}(q)\,\ell(\mathrm{scalar}(u),h)\bigr)\,d\nu^{\mathrm{rad}}_{a}(q)
=\gamma\,\theta^{\mathrm{lg}}_{\mathfrak c;W,W}(v_0,\Phi_W)(h).
```

Here $`\mathrm{scalar}(u)\in\mathrm{GL}_1(\mathbb A_E)`$ is the $`1\times1`$ matrix with entry $`u`$, and $`\nu^{\mathrm{rad}}_a`$ is the [product measure on the radical coordinates](../definitions/grh_radical_measure.md). The formula applies for every $`u`$ because the two lower spaces are both $`W`$ and hence have equal rank.

To verify the remaining hypothesis of the constancy criterion for automorphic functions used below, suppose $`F`$ is left invariant under every unipotent radical element of the stabilizer of the isotropic line of $`D_1`$, with frame parameters $`(c,z)`$. Each $`\mathsf n_{D_1}(q)`$ is such an element, with parameters $`(x_W^{-1}q_1,2q_2)`$ in the adelic frame $`x_W`$ of $`W`$. Thus the integrand is constant in $`q`$. The measure $`\nu^{\mathrm{rad}}_a`$ is the product of the covolume-one quotient measures for the two parameter lattices and has total mass one. The integral consequently equals $`F(\ell(\mathrm{scalar}(u),h))`$. Every $`A\in\mathrm{GL}_1(\mathbb A_E)`$ is $`\mathrm{scalar}(\det A)`$, since its single entry is its determinant. It follows that $`F(\ell(A,h))=\gamma\,\theta^{\mathrm{lg}}_{\mathfrak c;W,W}(v_0,\Phi_W)(h)`$ for every $`A,h`$. This is the required independence of the one-dimensional Levi coordinate under the radical-invariance hypothesis.

[The criterion that an automorphic function with these invariance properties is constant](grh_gap_apply_eq_apply_one.md) now applies with $`D_1`$, the nonempty set $`S`$, the two right-invariance laws, and the implication just proved. It yields $`F(g)=F(1)`$ for every $`g\in G(E,r)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LowRankIdentity.lean#L75-L86)

```lean
/-- Equal rank: if X has even rank and an adapted splitting along an isotropic line, and v is rapid,
the theta integral for (X, X) with a tame character and finite datum χ⁻¹∘det is constant in g. -/
lemma thetaLarge_eq_apply_one_of_even_rank [IsBaseAdapted D₁] {v} (hn : 2 ∣ card m) (hv :
  IsRapidDatum v) g :
  thetaLarge X X 𝔠 v (stdColDatum 𝔠.χ 1) g = thetaLarge X X 𝔠 v (stdColDatum 𝔠.χ 1) 1 := by
  obtain ⟨⟨_, _, _, _, L⟩, _, _, R, H⟩ := exists_constant_term_thetaLarge D₁ D₁ (.emptySum Empty _)
    (.emptySum ..) (by grind [D₁.card_eq]) μ,
    exists_isEquivariantLift X X (stdSpace E Empty) 𝔠 (.emptySum ..) hn hv isRapidDatum_vacVector 0
  obtain ⟨O,
    e⟩ := by simpa using H (.of_discrete _) (isPartner_stdRowDatum_stdColDatum (s := 0) _ nofun)
  erw [← e, (R.isAutFunction O).apply_eq_apply_one D₁ 𝔠.nonempty (by convert (R.law_on
    O · · |>.2) <;> simp [← ext_iff, MulChar.inv_apply_eq_inv']) (R.law_off _ O) fun N ↦
    ⟨_, fun t g ↦ by simpa [← e, N,
    (by ext <;> simp : .scalar _ t.det = t)] using (L 𝔠).choose_spec.2.2 v hv 0 nofun t.det g⟩]
```
