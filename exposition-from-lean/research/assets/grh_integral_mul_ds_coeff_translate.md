---
type: lemma
title: "Translation identity for the discrete-series coefficient under lowest-K-type convolution"
status: draft
source:
  kind: note
depends_on: [grh_integral_conj_weight_minors_mul_ds_coeff, grh_norm_ds_coeff_le_one, grh_k_type_norm_sq_pos, grh_gap_analytic_at_ds_coeff, grh_gap_is_k_dominant_lowest_k_type, grh_is_haar_measure_haar_u, grh_compact_dual_haar_measure, grh_integrable_of_compact_space]
uses_definitions: [grh_weight_minors, grh_lowest_k_type, grh_haar_k, grh_ds_coeff, grh_haar_u, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integral_mul_dsCoeff_translate"
  module: "Lib.DiscreteSeries.CuspKernel.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean"
  lines: "55-62"
  statement_hash: "5ef1a0421f64"
  proof_hash: "cf4f971e9b20"
---

## Statement

Let $`I`$ be a finite, possibly empty index set of cardinality $`N`$. Let $`\varepsilon\colon I\to\{\pm1\}`$ and $`A\in\mathbb N`$. Put $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$, $`G=U(J)=\{g\in\mathrm{GL}_I(\mathbb C)\mid g^*Jg=J\}`$, and let $`K=K_\varepsilon=G\cap U(N)`$ be the maximal compact subgroup. Write $`\mu_J`$ for the compact-dual [Haar measure](../definitions/grh_haar_u.md) on $`G`$ and $`dk_\varepsilon`$ for the [Haar probability measure](../definitions/grh_haar_k.md) on $`K`$.

Let $`l\colon I\to\mathbb Z`$ be injective and assume $`l_i+N-1`$ is even for every $`i\in I`$. Assume also that

```math
|l_i-l_j|\ge 2(500N^3+A)\qquad\text{whenever }\varepsilon_i\ne\varepsilon_j.
```

Write $`\Lambda`$ for the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$, $`m_\Lambda(k)`$ for the [weight minors](../definitions/grh_weight_minors.md) of weight $`\Lambda`$ evaluated on the matrix $`k`$, and $`\psi(g)=\psi_\lambda(g)`$, with $`\lambda=l/2`$, for the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) evaluated on the matrix $`g`$. Set $`c_\Lambda=\int_K |m_\Lambda(k)|^2\,dk_\varepsilon`$, viewed as a complex scalar in the identities below.

Suppose $`w\colon G\to\mathbb C`$ is integrable with respect to $`\mu_J`$ and satisfies, for every $`g\in G`$,

```math
\int_K\overline{m_\Lambda(k)}\,w(k^{-1}g)\,dk_\varepsilon=c_\Lambda w(g).
```

The integral on the left uses the Bochner integral convention in item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Then for every $`x,a\in G`$,

```math
\int_G w(g)\psi(xga)
\,d\mu_J(g)=\psi(x)\int_G w(g)\psi(ga)\,d\mu_J(g).
```

## Proof

Fix $`x,a\in G`$ and set $`F(g)=\psi(xga)`$ and $`q(k)=\overline{m_\Lambda(k)}`$. The map $`g\mapsto xga`$ is continuous and [the coefficient](grh_gap_analytic_at_ds_coeff.md) $`\psi`$ is continuous, so $`F`$ is continuous. By the Borel structure on $`G`$ and separability of $`\mathbb C`$, $`F`$ is strongly measurable. The assumed gap gives $`|F(g)|\le 1`$ for all $`g`$ by the [uniform bound for the normalized Flensted–Jensen coefficient](grh_norm_ds_coeff_le_one.md). The same bound applies to $`g\mapsto\psi(ga)`$, which is also continuous. Multiplying either function by $`w`$ therefore gives an integrable function on $`G`$.

Every matrix underlying an element of $`K`$ has nonzero determinant. Since the weight minors are continuous on invertible matrices and complex conjugation is continuous, $`q`$ is continuous. Compactness of $`K`$ and finiteness of its Haar probability measure then give $`q\in L^1(K,dk_\varepsilon)`$ by integrability of continuous functions on a compact space. The inclusion $`K\hookrightarrow G`$ is continuous and hence measurable for the Borel structures. The group operations on $`G`$ are continuous and Borel measurable. Since the diagonal entries of $`J`$ are signs, $`J^*=J`$ and $`J^2=1`$. Thus $`\mu_J`$ is [left invariant](grh_is_haar_measure_haar_u.md) and [sigma-finite by part 6 of the Cayley-chart measure result](grh_compact_dual_haar_measure.md). The measure $`dk_\varepsilon`$ is finite, so it too is sigma-finite.

On $`K\times G`$ put $`H(k,h)=q(k)w(h)F(kh)`$. This function is almost everywhere strongly measurable for $`dk_\varepsilon\otimes\mu_J`$ because $`w`$ has a Borel representative equal to it almost everywhere, and $`(k,h)\mapsto q(k)F(kh)`$ is continuous. Since $`|F|\le 1`$, Tonelli's theorem gives $`\int_{K\times G}|H|\le\|q\|_1\|w\|_1<\infty`$.

The continuous map $`T(k,g)=(k,k^{-1}g)`$ preserves $`dk_\varepsilon\otimes\mu_J`$. Indeed, each translation $`g\mapsto k^{-1}g`$ preserves $`\mu_J`$, so integrating the measures of the sections of any Borel set over $`k`$ gives the same measure for its preimage under $`T`$. Hence $`H\circ T(k,g)=q(k)w(k^{-1}g)F(g)`$ is also almost everywhere strongly measurable and integrable, and its integral equals that of $`H`$. Fubini's theorem, integrating over $`K`$ first in both product integrals and taking the factors $`F(g)`$ and $`w(g)`$ outside their respective inner integrals, gives

```math
\int_G\left(\int_K q(k)w(k^{-1}g)\,dk_\varepsilon\right)F(g)\,d\mu_J(g)
=
\int_G w(g)\left(\int_K q(k)F(kg)\,dk_\varepsilon\right)\,d\mu_J(g).
```

The hypothesis on $`w`$ gives $`c_\Lambda w(g)`$ for the inner integral on the left. For each $`g\in G`$, apply the [lowest](grh_integral_conj_weight_minors_mul_ds_coeff.md) $`K`$-type projection of the Flensted–Jensen coefficient with left argument $`x`$, right argument $`ga`$, and weight $`\Lambda`$. The required $`K`$-dominance of $`\Lambda`$ for the order $`-l`$ [holds because](grh_gap_is_k_dominant_lowest_k_type.md) $`l`$ has a large gap. Since the weight is exactly the lowest $`K`$-type, the projection result applies in its lowest-weight case. By associativity,

```math
\int_K q(k)F(kg)\,dk_\varepsilon
=\int_K\overline{m_\Lambda(k)}\,\psi(xk(ga))\,dk_\varepsilon
=c_\Lambda\psi(x)\psi(ga).
```

Substitute these inner integrals and pull the constant complex factors outside the integrals over $`G`$ to get

```math
c_\Lambda\int_G w(g)\psi(xga)\,d\mu_J(g)
=c_\Lambda\psi(x)\int_G w(g)\psi(ga)\,d\mu_J(g).
```

By [strict positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm, $`c_\Lambda>0`$ as a real number. Its complex cast is therefore nonzero, so cancellation gives the stated identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean#L55-L62)

```lean
/-- Let l = 2λ have gap 500n³ + A, and w be integrable on U(diag ε) with ∫_K conj(m_Λ(k)) w(k⁻¹g)
dk = c_Λ w(g) for all g, c_Λ = ∫_K |m_Λ|². Then ∫ w(g)ψ_λ(xga) dg = ψ_λ(x) ∫ w(g)ψ_λ(ga) dg. -/
lemma integral_mul_dsCoeff_translate {w} (i : Integrable w) (hw : ∀ g, ∫ k, conj (weightMinors
  l.lowestKType k) * w (k.1⁻¹ * g) ∂haarK ε = l.lowestKType.kTypeNormSq * w g) x a : ∫ g,
  w g * l.dsCoeff (x * g * a :) = l.dsCoeff x * ∫ g, w g * l.dsCoeff (g * a :) :=
  by simpa [hw, mul_left_comm (w _), by simpa using fun g ↦
  integral_conj_weightMinors_mul_dsCoeff hg x (g * a) hg.isKDominant_lowestKType] using
  (_root_.integral_conv (k := (conj <| weightMinors l.lowestKType ·)) (ν :=
  haarK ε) (↑) integrable_of_compactSpace i
  (.of ⟨_, (norm_dsCoeff_le_one hg <| x * · * a)⟩)).symm.elim (·.symm.trans)
```
