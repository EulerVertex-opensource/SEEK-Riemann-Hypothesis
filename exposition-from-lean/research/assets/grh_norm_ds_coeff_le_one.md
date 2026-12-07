---
type: lemma
title: "Uniform bound for the normalized Flensted–Jensen coefficient"
status: draft
source:
  kind: note
depends_on: [grh_norm_ds_coeff_sq_mul_det_pow_le_one]
uses_definitions: [grh_hc_param_has_gap, grh_ds_coeff, grh_flensted_jensen, grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_dsCoeff_le_one"
  module: "Lib.DiscreteSeries.CuspKernel.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean"
  lines: "46-47"
  statement_hash: "a7c60bc7308a"
  proof_hash: "911f886ba5a9"
---

## Statement

Let $`I`$ be a finite index set of cardinality $`N`$, let $`\varepsilon:I\to\mathbb Z^\times=\{\pm1\}`$, let $`h\in\mathbb R`$, and let $`l:I\to\mathbb Z`$. Suppose that $`l`$ is injective, that $`l(i)+N-1`$ is even for every $`i\in I`$, and that for every $`i,j\in I`$ with $`\varepsilon(i)\ne\varepsilon(j)`$,
```math
2h\le |l(i)-l(j)|,
```
where the integer absolute value is viewed as a real number. Put $`\lambda=l/2`$ and $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$ over $`\mathbb C`$. For a complex matrix $`g`$ indexed by $`I\times I`$, let $`a(g)=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)`$ be its block-diagonal part, which retains the entries $`g_{ij}`$ for which $`\varepsilon(i)=\varepsilon(j)`$ and sets all other entries to zero. Write $`\psi_\lambda(g)=\mathrm{FJ}_\lambda(a(g),a(g)^{-1}g)`$ for the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md), where $`\mathrm{FJ}_\lambda`$ is the [normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md) and the inverse of a singular matrix is taken to be zero. Then every $`g`$ in the indefinite unitary group $`U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$ satisfies
```math
|\psi_\lambda(g)|\le 1.
```

## Proof

The injectivity and parity hypotheses hold with gap $`0`$, so $`l`$ has gap $`0`$ whatever the sign of $`h`$. The determinant decay estimate for the Flensted–Jensen coefficient with gap $`0`$ and exponent $`0`$ then gives $`|\psi_\lambda(g)|^2=|\psi_\lambda(g)|^2|\det a(g)|^0\le 1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean#L46-L47)

```lean
/-- For a parameter l = 2λ of any gap h for the signs ε, |ψ_λ(g)| ≤ 1 for every g in U(diag ε). -/
lemma norm_dsCoeff_le_one (hg : l.HasGap h) (g : USign ε) : ‖l.dsCoeff g‖ ≤ 1 := by
  simpa using norm_dsCoeff_sq_mul_det_pow_le_one (c := 0) ⟨hg.1, hg.2, by simp⟩ le_rfl g
```
