---
type: lemma
title: "Conjugation of the discrete-series kernel at the negated parameter"
status: draft
source:
  kind: note
depends_on: [grh_ds_coeff_neg]
uses_definitions: [grh_hc_param_has_gap, grh_ds_kernel, grh_ds_coeff, grh_haar_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "conj_dsKernel_neg"
  module: "Lib.DiscreteSeries.Rigidity.KernelFixes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/KernelFixes.lean"
  lines: "21-22"
  statement_hash: "f3c942252a4a"
  proof_hash: "5a987fe2d5c0"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon\colon I\to\mathbb Z^\times`$, and put $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$ and $`G=U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$. Let $`l\colon I\to\mathbb Z`$ and $`h\in\mathbb R`$. Assume that $`l`$ is injective, that $`l_i+|I|-1`$ is even for every $`i\in I`$, and that $`2h\le |l_i-l_j|`$ for all $`i,j\in I`$ with $`\varepsilon_i\ne\varepsilon_j`$, with the absolute difference viewed in $`\mathbb R`$; that is, $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$.

For an integer parameter $`m\colon I\to\mathbb Z`$ with $`\lambda=m/2`$, write $`\psi_\lambda(g)`$ for the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) evaluated on the underlying matrix of $`g`$. This coefficient uses the doubled parameter convention, so its Harish–Chandra parameter is $`\lambda=m/2`$. With $`d\mu_J`$ the [Cayley-chart measure](../definitions/grh_haar_u.md) on $`G`$, the [discrete-series kernel](../definitions/grh_ds_kernel.md) $`e_\lambda`$ is

```math
\deg_\lambda=\left(\int_G |\psi_\lambda(g)|^2\,d\mu_J(g)\right)^{-1},\qquad e_\lambda(g)=\deg_\lambda\,\overline{\psi_\lambda(g)},
```

where $`\deg_\lambda`$ is real and is viewed as a complex scalar in the product. The integral has value zero for a nonintegrable integrand, and the real inverse at zero is zero. Then, with $`\lambda=l/2`$, for every $`x\in G`$,

```math
\overline{e_{-\lambda}(x)}=e_\lambda(x).
```

## Proof

Under the stated gap hypothesis, [the coefficient at the negated parameter is the complex conjugate of the coefficient](grh_ds_coeff_neg.md), $`\psi_{-\lambda}(g)=\overline{\psi_\lambda(g)}`$ for every $`g\in G`$. Complex conjugation preserves the modulus, so $`|\psi_{-\lambda}(g)|^2=|\psi_\lambda(g)|^2`$ pointwise on $`G`$. The two integrals defining $`\deg_{-\lambda}`$ and $`\deg_\lambda`$ therefore have identical integrands and the same measure. Their values agree, including under the convention for nonintegrable functions. Applying the real inverse gives $`\deg_{-\lambda}=\deg_\lambda`$, also when the common integral is zero.

Fix $`x\in G`$. Complex conjugation preserves products, fixes real scalars, and is an involution. Thus

```math
\overline{e_{-\lambda}(x)}
= \deg_{-\lambda}\,\psi_{-\lambda}(x)
= \deg_\lambda\,\overline{\psi_\lambda(x)}
= e_\lambda(x).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/KernelFixes.lean#L21-L22)

```lean
/-- For a parameter l = 2λ of any gap h, the complex conjugate of e_{−λ}(x) equals e_λ(x) for
every x in U(diag ε), where e_λ = deg_λ · conj ψ_λ. -/
lemma conj_dsKernel_neg {h} (hg : l.HasGap h) x : conj ((-l).dsKernel x) =
  l.dsKernel x := by simp [formalDegree]
```
