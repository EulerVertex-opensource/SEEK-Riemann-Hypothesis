---
type: definition
title: "Bessel phase at an integral place"
status: draft
depends_on: [grh_simple_root_sum, grh_semilocal_field, grh_bessel_u, grh_integral_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IntegralPlace.phase"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "23-24"
  statement_hash: "58f8ddb76c23"
  proof_hash: "1af2c0731e64"
uses_definitions: []
---

## Statement

Let $`A`$ be a [semilocal field](grh_semilocal_field.md) with a ring involution and an [integral-place structure](grh_integral_place.md) $`P`$. Write $`R=\mathcal O`$ for the ring of integers and $`\psi\colon A\to\mathbb C`$ for the additive character supplied by $`P`$. For $`a\in R`$, the self-duality axiom of $`P`$ gives $`\psi(a)=1`$ by testing the axiom at $`1\in R`$. Fix a shape $`\mathfrak s=(\rho,\kappa,k_0)`$, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ for the middle index set, with $`z`$ the extra index, and let $`T`$ be any $`M\times M`$ matrix over $`A`$. On the full index set $`I=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$, set

```math
J=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix},
\qquad G=\{x\in\mathrm{GL}_I(A):x^*Jx=J\},
```

where $`x^*`$ is the conjugate transpose. Let $`\mathsf U`$ be the [block unitriangular subgroup](grh_bessel_u.md) of $`G`$, consisting of block upper triangular matrices with identity diagonal blocks for the levels $`i`$ on the first copy of $`\{0,\ldots,\rho-1\}`$, $`\rho`$ on $`M`$, and $`2\rho-i`$ on the final copy, with $`i`$ starting at $`0`$.

For $`g\in A^\times`$, let $`\Gamma_J(g)`$ be the principal congruence subgroup of $`G`$ modulo $`g`$ over $`R`$. It consists of the $`k\in G`$ for which both $`k`$ and $`k^{-1}`$ have entries in $`R`$ and every entry of $`g^{-1}(k-1)`$ lies in $`R`$. Let $`(f_0,\ldots,f_\rho)=(e_1,\ldots,e_\rho,z)`$ be the Bessel frame, where $`e_1,\ldots,e_\rho`$ are the indices of the first block in order. For $`u\in G`$, let $`\sigma_T(u)`$ be the [sum of the superdiagonal frame entries](grh_simple_root_sum.md)

```math
\sigma_T(u)=\sum_{a=0}^{\rho-1}u_{f_a,f_{a+1}},
```

with the empty sum equal to $`0`$ if $`\rho=0`$. For each $`g\in A^\times`$ and $`x\in G`$, let $`S_{g,x}=\{u\in\mathsf U:u^{-1}x\in\Gamma_J(g)\}`$. When $`S_{g,x}`$ is nonempty, let $`u_{g,x}\in S_{g,x}`$ be a witness fixed once and for all by a choice. With $`P`$ and $`T`$ fixed, we write $`\chi_g`$ for the Bessel phase, the complex-valued function on $`G`$ defined by

```math
\chi_g(x)=\begin{cases}
\psi\bigl(g^{-1}\sigma_T(u_{g,x})\bigr),& S_{g,x}\ne\varnothing,\\
0,&S_{g,x}=\varnothing.
\end{cases}
```

Here $`g^{-1}`$ in the matrix and character formulas denotes the inverse unit viewed as an element of $`A`$.

The value is independent of the witness. For $`u,v\in S_{g,x}`$, put $`w=u^{-1}v=(u^{-1}x)(v^{-1}x)^{-1}`$. Both $`u^{-1}x`$ and $`v^{-1}x`$ lie in $`\Gamma_J(g)`$, so $`w`$ lies there as well. Also $`w\in\mathsf U`$ because $`u,v\in\mathsf U`$. By the [inclusion of the Bessel unipotent subgroup in every](../assets/grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_l`$ with $`l=\rho+1`$, both $`u`$ and $`w`$ lie in the Bessel subgroup. [Additivity of the simple-root sum](../assets/grh_simple_root_sum_mul.md) thus gives $`\sigma_T(v)=\sigma_T(u)+\sigma_T(w)`$, since $`v=uw`$. Membership of $`w`$ in $`\Gamma_J(g)`$ gives the integral matrix and congruence conditions of the [normalized simple-root sum lemma](../assets/grh_inv_mul_simple_root_sum_mem.md) with level subring $`R`$, so $`g^{-1}\sigma_T(w)\in R`$. The character law now gives $`\psi(g^{-1}\sigma_T(v))=\psi(g^{-1}\sigma_T(u))\psi(g^{-1}\sigma_T(w))=\psi(g^{-1}\sigma_T(u))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/TopFloor.lean#L23-L24)

```lean
/-- The function χ_g equal to ψ(σ(u)/g) on uK(g), for a chosen u in 𝖴, and to 0 off 𝖴K(g); σ(u)
sums the entries at the simple roots, 𝖴 = `besselU`, K(g) = `unitaryLevel` R g. -/
def IntegralPlace.phase g z := if h : ∃ u ∈ T.besselU,
  u⁻¹ * z ∈ unitaryLevel R g _ then P.ψ (g⁻¹.1 * simpleRootSum h.choose) else 0
```
