---
type: lemma
title: "Flensted–Jensen integral formula for the discrete-series coefficient at a polar product"
status: draft
source:
  kind: note
depends_on: [grh_ds_coeff_eq_flensted_jensen]
uses_definitions: [grh_weight_minors, grh_haar_k, grh_ds_coeff, grh_flensted_jensen, grh_max_compact_u, grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "dsCoeff_polar"
  module: "Lib.DiscreteSeries.FlenstedJensen.PsiBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/PsiBasic.lean"
  lines: "28-35"
  statement_hash: "30a5acb1e375"
  proof_hash: "1bba4561317d"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon:I\to\mathbb Z^\times=\{\pm1\}`$, and let $`l:I\to\mathbb Z`$ and $`h\in\mathbb R`$. Assume that $`l`$ is injective, that $`l_i+|I|-1`$ is even for every $`i\in I`$, and that $`|l_i-l_j|\ge 2h`$ whenever $`\varepsilon_i\ne\varepsilon_j`$. In the gap inequality the absolute difference is viewed as a real number.

Set $`J=\mathrm{diag}(\varepsilon)`$, let $`U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$, and let $`K_\varepsilon=U(J)\cap U(1_I)`$ be the maximal compact subgroup, where $`1_I`$ is the identity matrix and $`*`$ denotes conjugate transpose. Write $`du`$ for the [Haar probability measure](../definitions/grh_haar_k.md) on $`K_\varepsilon`$.

For each $`i\in I`$, let $`r_i`$ be the number of $`j\in I`$ with $`l_j< l_i`$ minus the number with $`l_i< l_j`$. Let $`r_i^c`$ be the same difference with both counts restricted to $`\varepsilon_j=\varepsilon_i`$. Put $`\lambda=l/2`$, and set $`(\lambda+\rho)_i=\lfloor(l_i+r_i)/2\rfloor`$ and $`\Lambda_i=(\lambda+\rho)_i-r_i^c`$. For an integer weight $`w:I\to\mathbb Z`$ and a complex matrix $`A`$ indexed by $`I`$, put $`S_t=\{i\in I:w_i\ge t\}`$ and define the [weight minor](../definitions/grh_weight_minors.md)

```math
m_w(A)=\prod_{t\in\mathbb Z}^{\mathrm{fin}}\frac{\det A[S_t,S_t]}{\begin{cases}\det A,&t\le 0,\\1,&t>0.\end{cases}}
```

Here the empty principal minor is $`1`$. The finite product over $`\mathbb Z`$ multiplies the factors different from $`1`$ when there are finitely many and returns $`1`$ otherwise. Set $`c_\Lambda=\int_{K_\varepsilon} |m_\Lambda(u)|^2\,du`$. Write $`\psi_\lambda`$ for the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) associated with $`l`$.

For every $`p,q\in K_\varepsilon`$ and every $`z\in U(J)`$ whose matrix is positive definite,

```math
\psi_\lambda(pzq^{-1})=\frac{\displaystyle\int_{K_\varepsilon}\frac{m_\Lambda(pu)\,\overline{m_\Lambda(qu)}}{m_{-(\lambda+\rho)}(u^*zu)}\,du}{c_\Lambda}.
```

The real number $`c_\Lambda`$ is viewed as complex in the quotient. Division by zero has value zero, and the integral uses the totalized Bochner convention, with value zero for a nonintegrable integrand.

## Proof

Fix $`p,q,z`$ as in the statement and set $`g=pzq^{-1}`$ and $`a=pq^{-1}`$. The group laws give $`g\in U(J)`$ and $`a\in K_\varepsilon`$. By the characterization of membership in the maximal compact subgroup, the matrix $`a`$ belongs to the block diagonal algebra for $`\varepsilon`$. Its inverse as a matrix is its group inverse, so $`a^{-1}g=qzq^{-1}`$. Since $`q`$ is unitary, $`(q^{-1})^*=q`$ and

```math
a^{-1}g=(q^{-1})^*zq^{-1}.
```

Since positive-definite matrices are accretive, $`z`$ is accretive, meaning that $`z+z^*`$ is positive definite. The matrix $`q^{-1}`$ is invertible and has nonzero determinant. Thus $`a^{-1}g`$ is accretive. Indeed, its sum with its adjoint is $`(q^{-1})^*(z+z^*)q^{-1}`$, whose quadratic form on a nonzero vector $`v`$ is the positive quadratic form of $`z+z^*`$ on the nonzero vector $`q^{-1}v`$.

The gap hypotheses, block diagonal membership of $`a`$, and accretivity of $`a^{-1}g`$ are the hypotheses of the [independence of the accretive splitting in the Flensted–Jensen formula](grh_ds_coeff_eq_flensted_jensen.md). Applying it and expanding the [normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md) $`\mathrm{FJ}_\lambda(a,a^{-1}g)`$ gives

```math
\psi_\lambda(g)=\frac{\displaystyle\int_{K_\varepsilon} F(k)\,dk}{c_\Lambda},\qquad
F(k)=\frac{m_\Lambda(ak)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}(k^*(a^{-1}g)k)}.
```

Left multiplication by $`q`$ preserves Haar probability measure on $`K_\varepsilon`$. Consequently $`\int_{K_\varepsilon} F(k)\,dk=\int_{K_\varepsilon} F(qu)\,du`$ with the same totalized integral convention. For each $`u\in K_\varepsilon`$, we have $`a(qu)=pu`$ and, using $`q^*q=1_I`$,

```math
(qu)^*(a^{-1}g)(qu)=u^*q^*qzq^{-1}qu=u^*zu.
```

Substituting these identities into $`F(qu)`$ gives the stated integrand and leaves the normalizing denominator $`c_\Lambda`$ unchanged.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/PsiBasic.lean#L28-L35)

```lean
/-- For a parameter l = 2λ, p, q in K and z in U(diag ε) positive definite, ψ_λ(pzq⁻¹) = c_Λ⁻¹ ∫_K
m_Λ(pu) conj(m_Λ(qu)) / m_{−μ}(u*zu) du, c_Λ = ∫_K |m_Λ|², Haar probability on K. -/
lemma dsCoeff_polar (p q : maxCompactU ε) {z : USign ε} (hz : z.1.1.PosDef) :
  l.dsCoeff (p * z * q⁻¹ :) = (∫ u, weightMinors l.lowestKType (p * u.1) * conj (weightMinors
  l.lowestKType (q * u)) / weightMinors (-paramAddRho l) (u.1.1.1ᴴ * z * u) ∂haarK ε) /
  l.lowestKType.kTypeNormSq := by
    rw [dsCoeff_eq_flenstedJensen hg (mem_maxCompactU.1 (p * q⁻¹).2),
      flenstedJensen, ← integral_mul_left_eq_self _ q]
    · simp [mul_assoc]
    simpa [mul_assoc] using hz.isAccretive.conjTranspose_mul_mul (k := ↑q⁻¹)
```
