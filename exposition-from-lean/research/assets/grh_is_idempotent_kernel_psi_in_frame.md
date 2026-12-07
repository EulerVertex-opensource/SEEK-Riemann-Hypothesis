---
type: lemma
title: "Idempotence of the framed discrete-series kernel"
status: draft
source:
  kind: note
depends_on: [lib_schur_orthogonality_square_integrable, grh_formal_degree_pos, grh_ds_coeff_of_mem_max_compact_u, grh_ds_coeff_inv, grh_ds_coeff_neg, grh_gap_integrable_norm_pow_smul_ds_kernel, grh_measure_preserving_haar_u, grh_integral_comp_frame_equiv, grh_ds_coeff_schur_orthogonality]
uses_definitions: [grh_has_large_gap, grh_formal_degree, grh_psi_in_frame, grh_frame_equiv_2, grh_haar_u, grh_ds_coeff, grh_ds_coeff_smooth, grh_ds_kernel]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "isIdempotentKernel_psiInFrame"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "142-147"
  statement_hash: "301fa96fe38c"
  proof_hash: "36fd50859ba2"
---

## Statement

Let $`I`$ be a nonempty finite index set of cardinality $`N`$, let $`\varepsilon:I\to\mathbb Z^\times=\{\pm1\}`$, and let $`A\in\mathbb N`$. Let $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ be the sign matrix. Let $`J\in M_I(\mathbb C)`$ satisfy $`J^*=J`$ and $`J^2=1`$, and fix $`p\in\mathrm{GL}_I(\mathbb C)`$ with $`p^*Jp=J_\varepsilon`$. For $`H=J,J_\varepsilon`$, equip $`U(H)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Hg=H\}`$ with its matrix topology and its compact dual Haar measure $`\mu_H`$, the [Cayley-chart measure](../definitions/grh_haar_u.md).

Let $`l:I\to\mathbb Z`$ be a doubled Harish-Chandra parameter, with $`\lambda=l/2`$. Assume that $`l`$ is injective, that $`l_i+N-1`$ is even for every $`i\in I`$, and that $`|l_i-l_j|\ge 2(500N^3+A)`$ whenever $`\varepsilon_i\ne\varepsilon_j`$. Write $`\psi_\lambda`$ for the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) restricted to $`U(J_\varepsilon)`$, and set, with $`\deg_\lambda`$ the [formal degree](../definitions/grh_formal_degree.md),

```math
\deg_\lambda=\left(\int_{U(J_\varepsilon)} |\psi_\lambda(u)|^2\,d\mu_{J_\varepsilon}(u)\right)^{-1},\qquad e(g)=\deg_\lambda\,\psi_\lambda(p^{-1}gp)\quad(g\in U(J)).
```

Thus $`e=\deg_\lambda\,\psi_l^p`$, where $`\psi_l^p`$ is the [discrete-series coefficient in the frame](../definitions/grh_psi_in_frame.md) $`p`$. Here $`\deg_\lambda`$ is real and is viewed as a complex scalar in $`e`$. The inverse at zero is zero, and the Bochner integrals assign zero to a nonintegrable integrand. Then $`e`$ is continuous and integrable on $`U(J)`$, satisfies $`e(g^{-1})=\overline{e(g)}`$ for every $`g\in U(J)`$ and $`e(1)\ne0`$, and for every $`x,y\in U(J)`$ satisfies

```math
\int_{U(J)}e(z)e((zx)^{-1}y)\,d\mu_J(z)=\frac{e(x^{-1})}{e(1)}\,e(y).
```

## Proof

Write $`G=U(J_\varepsilon)`$, $`\psi=\psi_\lambda|_G`$, $`d=\deg_\lambda`$ and $`\Phi(g)=p^{-1}gp`$, so that $`\Phi\colon U(J)\to G`$ is the [frame isomorphism](../definitions/grh_frame_equiv_2.md), a homeomorphism and a group isomorphism, and $`e=d\,(\psi\circ\Phi)`$. The hypotheses on $`l`$ say that $`l`$ [has a large gap](../definitions/grh_has_large_gap.md) relative to $`A`$. The same holds for $`-l`$: it is injective, $`-l_i+N-1=-(l_i+N-1)+2(N-1)`$ is even, and $`|(-l_i)-(-l_j)|=|l_i-l_j|`$.

**Facts about $`\psi`$ and $`d`$.** By [the formal degree is positive](grh_formal_degree_pos.md), $`d>0`$. The identity matrix lies in the maximal compact subgroup $`K_\varepsilon`$, so by [the coefficient](grh_ds_coeff_of_mem_max_compact_u.md) on $`K_\varepsilon`$, $`\psi(1)=m_\Lambda(1)=1`$, since every principal minor of the identity is $`1`$. By [the inversion formula](grh_ds_coeff_inv.md), $`\psi(h^{-1})=\overline{\psi(h)}`$ for $`h\in G`$. The function $`\psi`$ is continuous on $`G`$, being the restriction of the [smooth coefficient](../definitions/grh_ds_coeff_smooth.md). By [the coefficient](grh_ds_coeff_neg.md) of $`-l`$, $`\psi_{-\lambda}=\overline{\psi}`$ on $`G`$; hence $`|\psi_{-\lambda}|=|\psi|`$, so $`\deg_{-\lambda}=d`$, and the [discrete-series kernel](../definitions/grh_ds_kernel.md) of $`-l`$ is

```math
e_{-\lambda}(h)=\deg_{-\lambda}\,\overline{\psi_{-\lambda}(h)}=d\,\psi(h)\qquad(h\in G).
```

Applying [the integrability of the discrete-series kernel](grh_gap_integrable_norm_pow_smul_ds_kernel.md) to $`-l`$ with exponent $`C=0`$ shows that $`d\,\psi`$ is integrable on $`G`$ for $`\mu_{J_\varepsilon}`$.

**Transport to $`U(J)`$.** Since $`p^*Jp=J_\varepsilon`$ and $`J`$, $`J_\varepsilon`$ are Hermitian involutions, [the Cayley-chart measures are preserved](grh_measure_preserving_haar_u.md) by $`\Phi`$, with $`a=p^{-1}`$, $`b=p`$ and scalar $`1`$: $`\Phi`$ is measurable and $`\Phi_*\mu_J=\mu_{J_\varepsilon}`$. Therefore $`e=(d\,\psi)\circ\Phi`$ is integrable on $`U(J)`$, and [integrals transport along](grh_integral_comp_frame_equiv.md) $`\Phi`$:

```math
\int_{U(J)}f(\Phi(g))\,d\mu_J(g)=\int_G f(h)\,d\mu_{J_\varepsilon}(h)
```

for every function $`f`$ on $`G`$. Continuity of $`e`$ follows from that of $`\psi`$ and $`\Phi`$.

**Symmetry and value at $`1`$.** For $`g\in U(J)`$, $`\Phi(g^{-1})=\Phi(g)^{-1}`$, so $`e(g^{-1})=d\,\psi(\Phi(g)^{-1})=d\,\overline{\psi(\Phi(g))}=\overline{e(g)}`$, because $`d`$ is real. Also $`e(1)=d\,\psi(1)=d\ne0`$.

**The convolution identity.** Fix $`x,y\in U(J)`$ and put $`x'=\Phi(x)`$, $`y'=\Phi(y)`$. Transporting along $`\Phi`$, which is multiplicative,

```math
\int_{U(J)}e(z)\,e((zx)^{-1}y)\,d\mu_J(z)=d^2\int_G\psi(h)\,\psi(x'^{-1}h^{-1}y')\,d\mu_{J_\varepsilon}(h).
```

By the inversion formula, $`\psi(x'^{-1}h^{-1}y')=\overline{\psi(y'^{-1}hx')}`$. Since complex conjugation commutes with the integral (also under the convention for nonintegrable integrands), the integral on the right is the conjugate of

```math
\int_G\psi(y'^{-1}hx')\,\overline{\psi(h)}\,d\mu_{J_\varepsilon}(h)=d^{-1}\,\psi(y'^{-1})\,\psi(x'),
```

where the equality is [Schur orthogonality for the coefficient](grh_ds_coeff_schur_orthogonality.md) with left multiplier $`y'^{-1}`$ and right multiplier $`x'`$, divided by $`d\ne0`$. This is the project's form of [Schur orthogonality for square-integrable representations](../library/knapp_representation_semisimple/assets/lib_schur_orthogonality_square_integrable.md), with the Cayley-chart normalization and with the formal degree defined as the inverse squared $`L^2`$ norm of $`\psi`$. Conjugating and using the inversion formula again,

```math
\int_{U(J)}e(z)\,e((zx)^{-1}y)\,d\mu_J(z)=d^2\cdot d^{-1}\,\psi(y')\,\psi(x'^{-1})=d\,\psi(x'^{-1})\,\psi(y').
```

On the other hand, $`e(x^{-1})=d\,\psi(x'^{-1})`$, $`e(y)=d\,\psi(y')`$ and $`e(1)=d`$, so

```math
\frac{e(x^{-1})}{e(1)}\,e(y)=d\,\psi(x'^{-1})\,\psi(y'),
```

which is the same value.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L142-L147)

```lean
/-- Let l = 2λ have gap 500n³+A for ε, n ≥ 1, J a hermitian involution, p invertible with p*Jp =
diag(ε). Then g ↦ deg_λ·ψ_λ(p⁻¹gp) is a kernel (`IsIdempotentKernel`) on U(J) for the compact dual
measure. -/
lemma isIdempotentKernel_psiInFrame [Nonempty n]
    (hg : l.HasLargeGap A) : IsIdempotentKernel (l.formalDegree *
  l.psiInFrame ·) := have h := HCParam.HasLargeGap.isIdempotentKernel_dsKernel hg.neg
  by simpa [dsKernel, formalDegree] using! show IsIdempotentKernel ((-l).dsKernel <| frameEquiv
    ·) by use by fun_prop, measurePreserving_frameEquiv.integrable_comp_of_integrable h.2 <;>
    simp [h.4, ← h.3, ← h.5, ← integral_comp_frameEquiv]
```
