---
type: lemma
title: "Automorphic forms and quotient integrals under reversal of signs"
status: draft
source:
  kind: note
depends_on: [grh_mem_gamma_iff_range, grh_measure_preserving_haar_u]
uses_definitions: [grh_space_2, grh_g_neg, grh_space_gamma, grh_space_neg, grh_flip_space, grh_space_is_form, grh_type_kernel, grh_space_quot_measure, grh_haar_k, grh_g_inf_2, grh_haar_u, grh_ds_kernel, grh_lowest_k_type, grh_flensted_jensen, grh_k_type_norm_sq, grh_ds_coeff, grh_formal_degree, grh_subgroup_qms, grh_orbit_measure, grh_max_compact_u, grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isForm_neg_iff_and_integral_neg"
  module: "New.Exchange.SquareLawFourier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/SquareLawFourier.lean"
  lines: "29-40"
  statement_hash: "b1e49b1e0744"
  proof_hash: "6c70e9e9c58b"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ be a finite index set and let $`s:n\to\mathbb Z^\times=\{\pm1\}`$. For a sign vector $`\sigma`$, put $`D_\sigma=\mathrm{diag}(\sigma)`$ and $`G_\sigma=G_{\infty,\sigma}\times G_f`$, where $`G_{\infty,\sigma}=\prod_{w\in V_E^\infty}U(D_\sigma)`$ and $`G_f=U(1)(\mathbb A_{E,f})`$. Here $`U(D)`$ consists of the invertible matrices $`g`$ satisfying $`g^*Dg=D`$.

Let $`W`$ be a space of signs $`s`$ and $`S`$ a space of signs $`-s`$. A space $`X=(J_X,x_X)`$ of signs $`\sigma`$ has $`J_X`$ an $`n\times n`$ matrix over $`E`$ and $`x_X\in\mathrm{GL}_n(\mathbb A_E)`$, with $`x_X^*J_Xx_X`$ equal to $`D_\sigma`$ at every infinite place and to the identity at the finite places. The matrix $`J_X`$ is embedded entrywise in the adeles in this equation. Write $`\Gamma_X=x_X^{-1}U(J_X)(E)x_X`$ for the image of the rational unitary group in $`G_\sigma`$ and $`d\mu_X`$ for the [cutoff-weighted quotient measure](../definitions/grh_space_quot_measure.md), the measure on $`G_\sigma`$ obtained by weighting the ambient measure by the chosen cutoff for counting measure on $`\Gamma_X`$.

Let $`\iota:G_s\to G_{-s}`$, $`g\mapsto g^-`$, be the [identification under reversal of all signs](../definitions/grh_g_neg.md), which keeps every matrix coordinate unchanged. Assume that for every $`g\in G_s`$, $`\iota(g)\in\Gamma_S`$ if and only if $`g\in\Gamma_W`$. Then for every $`l:V_E^\infty\to(n\to\mathbb Z)`$ and every $`F:G_{-s}\to\mathbb C`$,

```math
F\circ\iota\in\mathcal A(W,e_{l,s})
\quad\Longleftrightarrow\quad
F\in\mathcal A(S,e_{l,-s}),
```

where the [type kernel](../definitions/grh_type_kernel.md) $`e_{l,\sigma}`$ is the product of the local [discrete-series kernels](../definitions/grh_ds_kernel.md) $`e_\lambda`$ with parameters $`l(w)=2\lambda`$. Here $`H\in\mathcal A(X,e)`$, that is, $`H`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e`$ on $`X`$, means that $`H`$ is continuous, left $`\Gamma_X`$-invariant, bounded, and right invariant under $`\{1\}\times K`$ for some open subgroup $`K\le G_f`$, and that $`R(e)H=H`$ whenever $`e`$ is integrable for the archimedean measure. The operator $`R(e)`$ is right convolution over the archimedean factor.

Moreover, for every function $`F:G_{-s}\to\mathbb C`$,

```math
\int_{G_{-s}} F(h)\,d\mu_S(h)
=
\int_{G_s} F(\iota(g))\,d\mu_W(g).
```

These are Bochner integrals, which take the value zero for a nonintegrable integrand.

## Proof

By definition, $`D_{-s}=-D_s`$. The identity $`g^*(-D_s)g=-g^*D_sg`$ shows that the two unitary conditions define the same subgroup of $`\mathrm{GL}_n(\mathbb C)`$. Thus the local map underlying $`\iota`$ is the identity after identifying the two subgroups in their common matrix group. The induced topology and measurable structure are the same under this identification. Taking the product over the infinite places and the identity on $`G_f`$ gives the group and topological identification $`\iota`$. Write $`\iota_\infty`$ for its archimedean part.

Apply [Haar measure preservation under two-sided matrix multiplication](grh_measure_preserving_haar_u.md) with both general linear matrices equal to the identity, scalar $`-1`$, and the local equivalence that keeps the matrix unchanged. Its matrix hypotheses hold because $`1^*((-1)D_s)1=D_{-s}`$ and the image of $`g`$ has matrix $`1g1=g`$. After identifying the unitary subgroups, the pushforward in this result is by the identity, which gives equality of the two local [Cayley-chart measures](../definitions/grh_haar_u.md) $`d\mu_{D_s}`$ and $`d\mu_{D_{-s}}`$. Consequently the archimedean product measures agree under $`\iota_\infty`$, and the ambient measures agree under $`\iota`$ since the finite factor and its measure are the same.

Fix a local parameter $`u:n\to\mathbb Z`$. For all $`i,j`$, $`s_i=s_j`$ if and only if $`-s_i=-s_j`$. This leaves the block-diagonal part $`\mathrm{pr}_{\mathfrak k_{\mathbb C}}`$ unchanged, since its mask uses precisely those equalities. It also leaves the restricted counts $`2\rho_r`$ unchanged, since they count the same indices satisfying the same comparisons between the entries of $`u`$. The shifted parameter $`\lambda+\rho`$ depends only on $`u`$, so the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda`$, obtained by subtracting the restricted vector $`2\rho_r`$ from $`\lambda+\rho`$, is the same on both sides.

The maximal compact subgroup $`K_{s}`$ is the intersection of the common unitary subgroup with $`U(1)`$. Hence the [normalized Haar measure](../definitions/grh_haar_k.md) $`dk_{s}`$, defined as its Haar measure of mass one, is the same. For any fixed pair of matrices $`a,z`$, the integrand defining the [normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md) $`\mathrm{FJ}_\lambda(a,z)`$ is built from the weight minors at $`ak`$, $`k`$, and $`k^*zk`$, with weights given by $`\Lambda`$ and the negative of $`\lambda+\rho`$. Those matrices and weights are identical on both sides. The [normalizing integral](../definitions/grh_k_type_norm_sq.md) $`\|m_\Lambda\|^2_{L^2(K_s)}`$ is also identical because it integrates the squared modulus of the same lowest-weight minor function against the same $`dk_s`$. It follows that $`\mathrm{FJ}_\lambda(a,z)`$ agrees for each pair $`a,z`$. In the [coefficient](../definitions/grh_ds_coeff.md) $`\psi_\lambda(g)=\mathrm{FJ}_\lambda(a,a^{-1}g)`$ the pair is $`a=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)`$ and $`z=a^{-1}g`$, which is the same pair for either sign vector. Therefore the coefficients agree. Their squared norms have equal integrals against the common local Cayley-chart measure, so the inverses defining the [formal degree](../definitions/grh_formal_degree.md) $`\deg_\lambda`$ agree, and multiplying that degree by the conjugate of the coefficient gives equal values of $`e_\lambda`$. Each step compares identical inputs to the same operations, including the conventions for division by zero and nonintegrable integrands. Taking the product over $`w`$ with $`u=l(w)`$ yields $`e_{l,s}=e_{l,-s}\circ\iota_\infty`$.

Continuity and boundedness are equivalent for $`F`$ and $`F\circ\iota`$ because $`\iota`$ is a homeomorphism onto $`G_{-s}`$. The subgroup hypothesis and surjectivity give $`\iota(\Gamma_W)=\Gamma_S`$, so multiplicativity gives equivalence of left invariance. For every open subgroup $`K\le G_f`$, the same $`K`$ works for right invariance on either side, since $`\iota(g(1,k))=\iota(g)(1,k)`$ and every point of $`G_{-s}`$ is an image. Kernel integrability is equivalent by the kernel identity and equality of the archimedean measures. In the right-convolution integral at $`g`$, make the change of variable $`y=\iota_\infty(x)`$. The kernel identity and $`\iota(g(x,1))=\iota(g)(y,1)`$ give

```math
R(e_{l,s})(F\circ\iota)(g)=R(e_{l,-s})F(\iota(g)).
```

This change of variables identifies the integrands and measures, including the nonintegrable case. Surjectivity now gives equivalence of the two convolution fixed-point conditions whenever the kernels are integrable. These are all the conditions in the definitions of bounded automorphic forms and of automorphic functions, so the first conclusion follows.

Under the common matrix realization, the hypothesis gives equality of $`\Gamma_W`$ and $`\Gamma_S`$ as subgroups. The subgroup with its counting measure, its left action on the ambient group, and the ambient measure are therefore identical in the two [cutoff-weighted measures for a subgroup action](../definitions/grh_subgroup_qms.md). In the [orbit measure](../definitions/grh_orbit_measure.md) the chosen cutoff is obtained by applying the same choice operation to the same cutoff predicate. The cutoff densities thus agree, and weighting the common ambient measure by this common density gives the same measure. In these coordinates $`F`$ and $`F\circ\iota`$ are the same function, which proves the integral equality for every $`F`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/SquareLawFourier.lean#L29-L40)

```lean
/-- Let W, S have opposite signs and the same rational points under `G.neg`. Then F is a
form of type typeKernel l on S iff its pull-back is one on W, and integrals over the two quotients
agree under pull-back. -/
-- Full names are used in the default tactic, since it runs in the scope of the caller.

lemma isForm_neg_iff_and_integral_neg (S : Space E _ (-s)) (Γ : ∀ g, G.neg g ∈ S.Γ ↔ g ∈ W.Γ := by
  simp [Space.neg, flipSpace, Space.mem_Γ_iff_range, ← map_inv, ← smul_one_eq_diagonal, ← mul_assoc,
    ← star_mul]) : (∀ l F, W.IsForm (typeKernel l s) (F <| G.neg ·) ↔ S.IsForm (typeKernel l (-s))
  F) ∧ ∀ F : _ → ℂ, integral S.quotMeasure F = ∫ g, F g.neg ∂W.quotMeasure := by
  have m h :=
    measurePreserving_haarU 1 1 (-1) (.subtypeEquivRight h : USign s ≃ USign (-s)) (by simp)
  simp_rw [isForm_iff, isAutomorphic_iff, quotMeasure]; generalize W.Γ = Γ' at *
  delta HasLevel realConv typeKernel dsKernel formalDegree dsCoeff blockDiagPart flenstedJensen
    kTypeNormSq lowestKType haarK maxCompactU G.neg USign G GInf measureSpaceU at *
  simp_rw [Pi.neg_apply, neg_inj]; generalize_proofs at *
  generalize U (signMatrix s) = H, haarU (signMatrix s) = quotMeasure at *
  subst_vars; cases Subgroup.ext Γ; cases Measure.map_id ▸ (m (by simp)).2; bound
```
