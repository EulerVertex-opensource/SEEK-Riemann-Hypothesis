---
type: definition
title: "Off-orbit weighted-minor integral on the compact unitary group"
status: draft
depends_on: [grh_hc_param_2, grh_open_orbit_2, grh_weight_minors, grh_compact_form, lib_unitary_group_volume, grh_haar_u, grh_cayley_chart, grh_cayley_denom, grh_cayley_density]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Orbital.offOrbitIntegral"
  module: "Lib.DiscreteSeries.Character.FormalDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/FormalDegree.lean"
  lines: "147-149"
  statement_hash: "87c598b632b0"
  proof_hash: "f634b05ed5fa"
uses_definitions: [grh_u_sign]
---

## Statement

Let $`N`$ be a finite index set, let $`\varepsilon\colon N\to\{1,-1\}`$ be a sign vector, let $`l\colon N\to\mathbb Z`$ be any integer vector (a [doubled Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$), and let $`A\in\mathbb C^{N\times N}`$ be any matrix. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ for the diagonal sign matrix and $`U(J_\varepsilon)=\{g\in GL_N(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$ for the indefinite unitary group, where $`g^*`$ denotes conjugate transpose. Write $`U(I)`$ for the compact unitary group. Let $`U(J_\varepsilon)\mathsf B_l`$ be the [open orbit](grh_open_orbit_2.md), the set of matrices $`gb`$ with $`g\in U(J_\varepsilon)`$ and $`b\in GL_N(\mathbb C)`$ satisfying $`b_{ij}=0`$ whenever $`l_j< l_i`$.

For each $`i\in N`$, set

```math
d_i=\#\{j\in N:l_j< l_i\}-\#\{j\in N:l_i< l_j\},\qquad
q_i=\left\lfloor\frac{l_i+d_i}{2}\right\rfloor,\qquad
\kappa_i=q_i-d_i.
```

Writing $`\rho(l)=(\rho_i(l))_{i\in N}`$ with $`\rho_i(l)=d_i/2`$, the shifted and rounded parameter is $`q=\lfloor(l+2\rho(l))/2\rfloor`$. Here $`\kappa`$ is the lowest $`K`$-type weight computed with every sign set to $`1`$, that is, for the [compact form](grh_compact_form.md) of $`l`$, so the compact-root count uses all indices.

For $`w\colon N\to\mathbb Z`$ and $`X\in\mathbb C^{N\times N}`$, put $`S_t(w)=\{i\in N:w_i\ge t\}`$ and let $`m_w`$ be the [weight-minor function](grh_weight_minors.md):

```math
m_w(X)=\prod_{t\in\mathbb Z}^{\mathrm{fin}}
\frac{\det X_{S_t(w),S_t(w)}}{\begin{cases}\det X,&t\le 0,\\1,&t>0.\end{cases}}
```

The empty principal minor has determinant $`1`$. The finitary product multiplies the factors different from $`1`$ if there are finitely many and equals $`1`$ if infinitely many factors differ from $`1`$. Complex division by zero equals $`0`$, both here and in the integral below.

With $`\mu_I`$ the [Cayley-chart Haar measure](grh_haar_u.md) on $`U(I)`$, we write $`\mathrm{off}_l(A)`$ for the complex number

```math
\mathrm{off}_l(A)=
\int_{\{k\in U(I):k\notin U(J_\varepsilon)\mathsf B_l\}}
\frac{m_{-\kappa}(k^*J_\varepsilon k)}{m_{-q}(k^*Ak)}\,d\mu_I(k).
```

Orbit membership is tested on the underlying matrix of $`k`$. The measure $`\mu_I`$ is the pushforward under the [Cayley chart](grh_cayley_chart.md) $`C_I`$ on the locus where the [Cayley denominator](grh_cayley_denom.md) for $`J=I`$, namely $`I-\tfrac12\mathrm{sk}(y)`$, has nonzero determinant, using Lebesgue measure with density $`D_I/\mathrm{vol}U(|N|)`$, where $`D_I`$ is the [Cayley density](grh_cayley_density.md) and the [volume of the compact unitary group](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md) $`\mathrm{vol}U(|N|)`$ is the normalizing denominator. The integral is taken against the restriction of $`\mu_I`$ to the displayed set and equals $`0`$ if the integrand is not integrable for that restricted measure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/FormalDegree.lean#L147-L149)

```lean
/-- For l = 2λ and J = diag ε, the Haar integral of m_{−(λ−ρ)}(k*Jk) / m_{−(λ+ρ)}(k*Ak) over the
k in U(n) outside the set `openOrbit` ε l; m is `weightMinors`. -/
noncomputable def Orbital.offOrbitIntegral (l : HCParam ε) A := ∫ k in {k :
  USign 1 | k.1.1 ∈ openOrbit ε l}ᶜ, weightMinors (-l.compactForm.lowestKType)
  (k.1.1ᴴ * signMatrix ε * k) / weightMinors (-paramAddRho l) (k.1.1ᴴ * A * k)
```
