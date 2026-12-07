---
type: lemma
title: "Positivity of the formal degree for a large-gap parameter"
status: draft
source:
  kind: note
depends_on: [grh_gap_has_large_gap_mem_lp, grh_ds_coeff_one, grh_is_haar_measure_haar_u]
uses_definitions: [grh_formal_degree, grh_ds_generator, grh_haar_u, grh_ds_coeff, grh_has_large_gap, grh_ds_module, grh_ds_coeff_smooth, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "formalDegree_pos"
  module: "Lib.DiscreteSeries.CuspKernel.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean"
  lines: "104-106"
  statement_hash: "08c670eb4ba3"
  proof_hash: "0e3b35806e5e"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon:I\to\mathbb Z^\times=\{-1,1\}`$, let $`A\in\mathbb N`$, and let $`l:I\to\mathbb Z`$. Assume $`I`$ is nonempty and write $`N=|I|`$ and $`\lambda=l/2`$. Suppose that $`l`$ is injective, that $`l_i+N-1`$ is even for every $`i\in I`$, and that for every $`i,j\in I`$ with $`\varepsilon_i\ne\varepsilon_j`$,
```math
2(500N^3+A)\le |l_i-l_j|.
```
Set $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$ and let $`G=U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$, equipped with the compact-dual [Haar measure](../definitions/grh_haar_u.md) $`\mu_J`$. Let $`\psi_\lambda:G\to\mathbb C`$ be the restriction of the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md). Then the [formal degree](../definitions/grh_formal_degree.md)
```math
\deg_\lambda=\left(\int_G |\psi_\lambda(g)|^2\,d\mu_J(g)\right)^{-1}
```
is strictly positive. The real reciprocal follows item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

The injectivity, parity and opposite-sign inequalities give a [large gap relative](../definitions/grh_has_large_gap.md) to $`A`$ for $`l`$. The [generating vector](../definitions/grh_ds_generator.md) of the [discrete-series module](../definitions/grh_ds_module.md) $`\mathcal U(\mathfrak g)\psi_\lambda`$ has underlying function $`\psi_\lambda`$ on $`G`$. Since $`I`$ is nonempty and $`l`$ has the required gap, [square integrability of the generated module](grh_gap_has_large_gap_mem_lp.md) applies to this vector for the compact-dual measure $`\mu_J`$. Thus $`|\psi_\lambda|^2`$ is $`\mu_J`$-integrable.

The [smooth restriction of the coefficient](../definitions/grh_ds_coeff_smooth.md) to $`G`$ makes $`\psi_\lambda`$ continuous, so $`|\psi_\lambda|^2`$ is continuous and nonnegative. By [normalization at the identity](grh_ds_coeff_one.md) for the parameter $`l`$, this square has value $`1`$ at the identity. Therefore $`V=\{g\in G:|\psi_\lambda(g)|^2>1/2\}`$ is nonempty and open. Since the signs are real and square to $`1`$, $`J`$ is a Hermitian involution, so the [Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md) gives $`\mu_J(V)>0`$. The integral of $`|\psi_\lambda|^2`$ over $`G`$ is at least $`\tfrac12\mu_J(V)>0`$. Hence the integral is finite and positive, and so is its reciprocal.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean#L104-L106)

```lean
/-- For n ≥ 1 and a parameter λ of gap 500n³ + A, the degree deg_λ, the reciprocal of ∫_G
|ψ_λ|², is positive. -/
@[simp] lemma _root_.formalDegree_pos : 0 < l.formalDegree :=
  inv_pos.2 (integral_pos_of_integrable_nonneg_nonzero
  (x := 1) (by fun_prop) (hg.memLp l.dsGenerator).norm.integrable_sq (by aesop_cat) (by simp))
```
