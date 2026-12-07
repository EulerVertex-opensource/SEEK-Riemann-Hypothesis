---
type: definition
title: "Smooth restriction of the Flensted–Jensen coefficient to the sign unitary group"
status: draft
depends_on: [grh_smooth_u, grh_ds_coeff, grh_hc_param_2, grh_lowest_k_type, grh_weight_minors, grh_k_type_norm_sq, grh_haar_k]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.dsCoeffSmooth"
  module: "Lib.DiscreteSeries.FlenstedJensen.PsiSmooth"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/PsiSmooth.lean"
  lines: "16-21"
  statement_hash: "40279d131cd2"
  proof_hash: "2925e5e374cf"
uses_definitions: []
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be a vector of signs, and let $`l\in\mathbb Z^n`$ be any integer vector, a [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$; write $`\lambda=l/2`$. Put $`M=\mathrm{Mat}_{n\times n}(\mathbb C)`$ and $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, with the signs viewed as complex numbers. Write $`U(J_\varepsilon)=\{g\in\mathrm{GL}_n(\mathbb C)\mid g^*J_\varepsilon g=J_\varepsilon\}`$, where $`g^*`$ is the conjugate transpose, and let $`\iota\colon U(J_\varepsilon)\to M`$ send each group element to its underlying matrix.

The definition assigns to $`l`$ an element of the complex subspace $`C^\infty(U(J_\varepsilon),\mathbb C)`$ of [smooth functions](grh_smooth_u.md) $`U(J_\varepsilon)\to\mathbb C`$. This subspace is the range of restriction along $`\iota`$ from the globally real $`C^\infty`$ functions $`M\to\mathbb C`$. We write $`\psi_\lambda`$ for this element; its underlying function is $`g\mapsto\psi_\lambda(\iota(g))`$, the restriction of the [Flensted–Jensen coefficient](grh_ds_coeff.md) $`\psi_\lambda`$ on $`M`$. To define $`\psi_\lambda(x)`$ for $`x\in M`$, let $`A`$ be the matrix with $`A_{ij}=x_{ij}`$ when $`\varepsilon_i=\varepsilon_j`$ and $`A_{ij}=0`$ otherwise, and put $`Z=A^{-1}x`$. Let $`\Lambda`$ be the [lowest](grh_lowest_k_type.md) $`K`$-type of $`l`$, let $`\lambda+\rho`$ be the shifted parameter (rounded down), write $`m_\nu(y)`$ for the [weight minors](grh_weight_minors.md) of $`y`$ with weight $`\nu`$, and let $`\|m_\Lambda\|^2_{L^2(K_\varepsilon)}`$ be the [squared](grh_k_type_norm_sq.md) $`K`$-type norm of $`\Lambda`$. With $`dk_\varepsilon`$ the [normalized Haar measure](grh_haar_k.md) on $`K_\varepsilon`$, and with $`k`$ in matrix products denoting its underlying matrix, the formula is

```math
\psi_\lambda(x)=\frac{\displaystyle\int_{K_\varepsilon}
\frac{m_\Lambda(Ak)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}(k^*Zk)}\,dk_\varepsilon}{\|m_\Lambda\|^2_{L^2(K_\varepsilon)}}.
```

The formula uses the following conventions: a singular matrix has inverse zero, complex division by zero gives zero, and a nonintegrable integrand has Bochner integral zero.

It is required that the function $`g\mapsto\psi_\lambda(\iota(g))`$ have a global real $`C^\infty`$ extension to $`M`$. In the construction, $`\psi_\lambda`$ [is complex analytic at every point](../assets/grh_gap_analytic_at_ds_coeff.md) of $`\iota(U(J_\varepsilon))`$. Since the set of points where a function is analytic is open, $`\psi_\lambda`$ is analytic on an open neighbourhood of $`\iota(U(J_\varepsilon))`$. Since $`\iota`$ is a closed embedding, there is a smooth partition of unity $`(\varphi_i)`$ subordinate to this neighbourhood along the image. The extension is the locally finite sum $`F(x)=\sum_i\varphi_i(x)\psi_\lambda(x)`$ formed with its partition functions. Complex analyticity gives real smoothness wherever a partition term needs it, by restriction of scalars. The extension $`F`$ is globally real smooth and satisfies $`F\circ\iota=\psi_\lambda|_{U(J_\varepsilon)}`$, because the partition functions sum to one on $`\iota(U(J_\varepsilon))`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/PsiSmooth.lean#L16-L21)

```lean
/-- The restriction of ψ_λ to U(diag ε), as an element of the space of smooth complex-valued
functions on that group. -/
@[simps] noncomputable def HCParam.dsCoeffSmooth : SmoothU ε ℂ := ⟨(l.dsCoeff ·),
  (SmoothPartitionOfUnity.exists_isSubordinate _ isClosedEmbedding_U.2 _ (fun _ ↦ isOpen_analyticAt
  ℂ l.dsCoeff) (subset_iUnion_of_subset () (range_subset_iff.2 analyticAt_dsCoeff))).elim fun f h ↦
  ⟨⟨_,
  (f.contMDiff_finsum_smul fun i _ x ↦ (h i x).restrictScalars.contDiffAt.contMDiffAt).contDiff⟩,
  funext (by simp [↓← finsum_smul, f.sum_eq_one])⟩⟩
```
