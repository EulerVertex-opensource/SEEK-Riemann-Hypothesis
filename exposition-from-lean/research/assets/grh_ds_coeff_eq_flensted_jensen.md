---
type: lemma
title: "Independence of the accretive splitting in the Flensted–Jensen formula"
status: draft
source:
  kind: note
depends_on: [grh_flensted_jensen_eq_of_accretive, grh_is_accretive_block_diag_part_inv_mul]
uses_definitions: [grh_hc_param_has_gap, grh_ds_coeff, grh_flensted_jensen, grh_haar_k, grh_weight_minors, grh_lowest_k_type, grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "dsCoeff_eq_flenstedJensen"
  module: "Lib.DiscreteSeries.FlenstedJensen.FlenstedJensenInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/FlenstedJensenInvariance.lean"
  lines: "121-123"
  statement_hash: "7fb2c75aaa3d"
  proof_hash: "cd63797548cc"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon\colon I\to\mathbb Z^\times=\{\pm1\}`$, and put $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$. Let $`l\colon I\to\mathbb Z`$, put $`\lambda=l/2`$, and let $`h\in\mathbb R`$. Assume that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$, that is, that $`l`$ is injective, that $`l_i+|I|-1`$ is even for every $`i\in I`$, and that $`2h\le |l_i-l_j|`$ for all $`i,j\in I`$ with $`\varepsilon_i\ne\varepsilon_j`$.

For every $`g`$ in the indefinite unitary group $`U(J)=\{g\in\mathrm{GL}_I(\mathbb C)\mid g^*Jg=J\}`$ and every $`a\in\mathrm{Mat}_I(\mathbb C)`$ satisfying $`aJ=Ja`$ and $`a^{-1}g+(a^{-1}g)^*>0`$ in the positive-definite sense,

```math
\psi_\lambda(g)=\mathrm{FJ}_\lambda(a,a^{-1}g).
```

Here $`\psi_\lambda`$ is the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) and $`\mathrm{FJ}_\lambda`$ is the [normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md). With $`K_\varepsilon=U(J)\cap U(I)`$, where $`U(I)`$ is the ordinary unitary group on $`\mathbb C^I`$, it is given by

```math
\mathrm{FJ}_\lambda(x,z)=\frac{\displaystyle\int_{K_\varepsilon}\frac{m_\Lambda(xk)\,\overline{m_\Lambda(k)}}{m_{-(\lambda+\rho)}(k^*zk)}\,dk_\varepsilon(k)}{\displaystyle\int_{K_\varepsilon}|m_\Lambda(k)|^2\,dk_\varepsilon(k)}.
```

The measure $`dk_\varepsilon`$ is [Haar probability measure](../definitions/grh_haar_k.md), $`m_w`$ is the [weight-minor function](../definitions/grh_weight_minors.md) for the integer weight $`w`$, $`\Lambda`$ is the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$, and $`\lambda+\rho`$ is the shifted parameter of $`l`$. The matrix inverse returns the zero matrix on singular inputs. Division by zero and integration of a nonintegrable function are assigned the value zero.

## Proof

Set $`b=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)`$, the block-diagonal part of $`g`$, that is, the matrix obtained from $`g`$ by keeping the entries $`g_{ij}`$ for which $`\varepsilon_i=\varepsilon_j`$ and replacing the other entries by zero. Since the block-diagonal part belongs to the block-diagonal algebra, $`b`$ belongs to $`\mathfrak k_{\varepsilon,\mathbb C}`$, the algebra of matrices commuting with $`J`$. Since $`g\in U(J)`$, the second conclusion of [invertibility and accretivity for the sign-block diagonal part](grh_is_accretive_block_diag_part_inv_mul.md) gives that $`b^{-1}g`$ is accretive.

The assumptions on $`l`$ and $`h`$ are exactly the three conditions for $`l`$ to have gap $`h`$. Apply [Flensted–Jensen invariance under accretive block-diagonal factorizations](grh_flensted_jensen_eq_of_accretive.md) with this gap and the two matrices $`a`$ and $`b`$. Both matrices belong to $`\mathfrak k_{\varepsilon,\mathbb C}`$, and both $`a^{-1}g`$ and $`b^{-1}g`$ are accretive. That result therefore gives

```math
\mathrm{FJ}_\lambda(b,b^{-1}g)=\mathrm{FJ}_\lambda(a,a^{-1}g).
```

By the definition of $`\psi_\lambda`$, the left-hand side is $`\psi_\lambda(g)`$, which proves the equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/FlenstedJensenInvariance.lean#L121-L123)

```lean
/-- Independence of the splitting: for a parameter l = 2λ of some gap, g in U(diag ε) and a
block diagonal matrix a such that a⁻¹g has positive definite hermitian part, ψ_λ(g) is the
normalised integral `HCParam.flenstedJensen` at (a, a⁻¹g). -/
lemma dsCoeff_eq_flenstedJensen {g : USign ε} {a} (ha : a ∈ blockDiagAlg ε) (h :
  (a⁻¹ * g).IsAccretive) : l.dsCoeff g = l.flenstedJensen a (a⁻¹ * g) :=
  flenstedJensen_eq_of_accretive hg ha h (blockDiagPart_mem _) (by simp)
```
