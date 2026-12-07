---
type: lemma
title: "Inversion conjugates the Flensted–Jensen coefficient"
status: draft
source:
  kind: note
depends_on: [grh_ds_coeff_polar, grh_exists_polar, grh_weight_minors_unitary_inv]
uses_definitions: [grh_ds_coeff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "dsCoeff_inv"
  module: "Lib.DiscreteSeries.FlenstedJensen.PsiBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/PsiBasic.lean"
  lines: "38-42"
  statement_hash: "0d892a5be6e4"
  proof_hash: "8af5e38a43a4"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon:I\to\{1,-1\}`$, and set $`J=\mathrm{diag}(\varepsilon)`$. Let $`l:I\to\mathbb Z`$ and $`h\in\mathbb R`$. Assume that $`l`$ is injective, that $`l_i+|I|-1`$ is even for every $`i\in I`$, and that $`2h\le |l_i-l_j|`$ whenever $`\varepsilon_i\ne\varepsilon_j`$. Put $`\lambda=l/2`$ and write $`\psi_\lambda`$ for the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) of $`l`$. Then for every $`g\in U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$,
```math
\psi_\lambda(g^{-1})=\overline{\psi_\lambda(g)}.
```

## Proof

By polar decomposition $`g=kz`$, with $`k\in K_\varepsilon=U(J)\cap U(I)`$ and $`z\in U(J)`$ Hermitian positive definite, so $`g^{-1}=z^{-1}k^{-1}`$, where $`z^{-1}`$ is again Hermitian positive definite. The Flensted–Jensen integral formula at a polar product writes $`\psi_\lambda(g)`$ and $`\psi_\lambda(g^{-1})`$ as the same real multiple of integrals over $`K_\varepsilon`$. The integrands are complex conjugates of each other, because $`u^*z^{-1}u=(u^*zu)^{-1}`$ and weight minors of a sign-unitary inverse are conjugate to those of the element. Since conjugation commutes with the integral and preserves integrability (a nonintegrable integrand has integral $`0`$), the claim follows.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/PsiBasic.lean#L38-L42)

```lean
/-- For a parameter λ of gap h and g in U(diag ε), ψ_λ(g⁻¹) is the complex conjugate of ψ_λ(g). -/
lemma dsCoeff_inv : l.dsCoeff ↑g⁻¹ = conj (l.dsCoeff g) := by
  obtain ⟨k, z, ⟨hz⟩⟩ := exists_polar g
  obtain ⟨⟩ := dsCoeff_polar hg 1 k (z := z⁻¹) (by simpa), dsCoeff_polar hg k 1 hz,
    (weightMinors_unitary_inv <| ·⁻¹ * z * ·)
  simp_all [mul_assoc, mul_comm]
```
