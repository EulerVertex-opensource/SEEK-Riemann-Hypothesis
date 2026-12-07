---
type: lemma
title: "The normalized simple-root sum lies in the level subring"
status: draft
source:
  kind: note
depends_on: [grh_bessel_frame_cast_succ, grh_bessel_frame_injective]
uses_definitions: [grh_simple_root_sum, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inv_mul_simpleRootSum_mem"
  module: "Lib.Adelic.Poincare.BesselSubgroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/BesselSubgroup.lean"
  lines: "57-60"
  statement_hash: "33f48012ed59"
  proof_hash: "b1591f523517"
---

## Statement

Let $`R`$ be a commutative ring with involution, and let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`F_m=\{0,\ldots,m-1\}`$, with $`F_0=\varnothing`$. Let $`T`$ be any matrix over $`R`$ indexed by $`\kappa\sqcup\{z\}`$, and put $`I=F_\rho\sqcup(\kappa\sqcup\{z\})\sqcup F_\rho`$. In this block order, set
```math
J=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix}.
```
Let $`u\in U(J)=\{v\in\mathrm{GL}_I(R):v^*Jv=J\}`$, where $`v^*`$ is the conjugate transpose. Let $`Q\subseteq R`$ be a unital subring and let $`g\in R^\times`$. Suppose $`u`$ belongs to the image of $`\mathrm{GL}_I(Q)`$ in $`\mathrm{GL}_I(R)`$ and every entry of $`g^{-1}(u-1)`$ lies in $`Q`$, where $`1`$ is the identity matrix and $`g^{-1}`$ acts as a scalar in $`R`$. Let $`f\colon F_{\rho+1}\to I`$ send $`a<\rho`$ to its index in the first block and send $`\rho`$ to the middle-block index $`z`$. Then
```math
g^{-1}\sum_{a\in F_\rho}u_{f(a),f(a+1)}\in Q.
```

## Proof

For $`a\in F_\rho`$ the indices $`f(a)`$ and $`f(a+1)`$ are distinct, so $`u_{f(a),f(a+1)}=(u-1)_{f(a),f(a+1)}`$ and $`g^{-1}u_{f(a),f(a+1)}\in Q`$ by hypothesis. The sum of these elements lies in the subring $`Q`$, the empty sum for $`\rho=0`$ being $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/BesselSubgroup.lean#L57-L60)

```lean
lemma inv_mul_simpleRootSum_mem (k : u ∈ unitaryLevel Q g _) : g⁻¹ * simpleRootSum u ∈ Q :=
  (Finset.mul_sum ..).substr (sum_mem fun a ↦ by
    simpa [besselFrame_injective.ne, ne_of_lt, ← besselFrame_castSucc] using!
      k.2 (.inl a) (𝔰.besselFrame a.succ))
```
