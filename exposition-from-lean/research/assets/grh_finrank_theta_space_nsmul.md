---
type: lemma
title: "Dimension of the theta space for a positive integral multiple of the period-pair form"
status: draft
source:
  kind: note
depends_on: [lib_theta_space_dimension_pfaffian]
uses_definitions: [grh_is_appell_humbert, grh_real_complex_form_dual_lattice]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsAppellHumbert.finrank_thetaSpace_nsmul"
  module: "Lib.CM.Sigma.SigmaFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/SigmaFunction.lean"
  lines: "97-107"
  statement_hash: "818a02dfab23"
  proof_hash: "bcf578090cc1"
---

## Statement

Let $`L`$ be a period pair with periods $`\omega_1,\omega_2`$ and lattice $`\Lambda_L=\mathbb Z\omega_1+\mathbb Z\omega_2`$. Let $`m\in\mathbb N`$ and $`\chi\colon\mathbb C\to\mathbb C`$. Set $`A=|\mathrm{Im}(\overline{\omega_1}\omega_2)|`$, let $`H_L(u,v)=(\pi/A)\overline u v`$ be the Hermitian form of $`L`$, and let $`E(u,v)=\mathrm{Im}(H_L(u,v)-H_L(v,u))/(2\pi)`$. Assume that $`(H_L,\chi)`$ is [Appell–Humbert data](../definitions/grh_is_appell_humbert.md) for $`\Lambda_L`$. Thus $`\mathrm{Re}H_L(u,v)=\mathrm{Re}H_L(v,u)`$ for all $`u,v\in\mathbb C`$, $`|\chi(\ell)|=1`$ for all $`\ell\in\Lambda_L`$, and for every $`\ell\in\Lambda_L`$ and every $`t\in\Lambda_L`$,

```math
\chi(\ell+t)=\chi(\ell)\chi(t)\exp\!\bigl(\pi i E(t,\ell)\bigr).
```

Assume also that $`m\ne 0`$. Then the complex vector space of entire functions $`f\colon\mathbb C\to\mathbb C`$ satisfying, for every $`\ell\in\Lambda_L`$ and every $`z\in\mathbb C`$,

```math
f(z+\ell)=\chi(\ell)^m\exp\!\left(mH_L(\ell,z)+\frac{mH_L(\ell,\ell)}2\right)f(z)
```

has dimension $`m`$ over $`\mathbb C`$.

## Proof

We apply [the dimension formula for spaces of canonical theta functions](../library/birkenhake_complex_abelian_varieties/assets/lib_theta_space_dimension_pfaffian.md) with $`V=\mathbb C`$, $`g=1`$ and $`\Lambda=\Lambda_L`$. The normalizations differ: here the factor of automorphy is $`\exp(mH_L(\ell,z)+\tfrac m2H_L(\ell,\ell))`$, with $`H_L`$ conjugate-linear in the first variable and the factor $`\pi`$ built into $`H_L`$, while the cited result uses $`\exp(\pi H(v,\lambda)+\tfrac\pi2H(\lambda,\lambda))`$ with $`H`$ complex-linear in the first variable. So set

```math
H'(v,w)=\frac mA\,v\,\overline w\qquad(v,w\in\mathbb C).
```

Then $`\pi H'(z,\ell)=mH_L(\ell,z)`$ and $`\tfrac\pi2H'(\ell,\ell)=\tfrac m2H_L(\ell,\ell)`$, so the space in the statement is the space of the cited result for the pair $`(H',\chi^m)`$. The periods are $`\mathbb R`$-linearly independent, so $`A>0`$, and $`H'`$ is a positive definite Hermitian form because $`m\ne0`$. Its imaginary part is $`E'(v,w)=\tfrac mA\mathrm{Im}(v\overline w)`$, while the Riemann form of $`H_L`$ is $`E(u,v)=\mathrm{Im}(\overline uv)/A`$; hence $`E'(\lambda,\mu)=mE(\mu,\lambda)`$. For $`\lambda=a\omega_1+b\omega_2`$ and $`\mu=c\omega_1+d\omega_2`$ with $`a,b,c,d\in\mathbb Z`$ one has $`\mathrm{Im}(\lambda\overline\mu)=(bc-ad)\mathrm{Im}(\overline{\omega_1}\omega_2)`$, so $`E'(\lambda,\mu)=\pm m(bc-ad)`$ is an integer, and $`E'(\omega_1,\omega_2)=\pm m`$. By the Appell–Humbert conditions, $`|\chi(\ell)^m|=1`$ on $`\Lambda_L`$, and raising the semicharacter identity to the $`m`$-th power gives

```math
\chi(\lambda+\mu)^m=\chi(\lambda)^m\chi(\mu)^m\exp\bigl(\pi i\,mE(\mu,\lambda)\bigr)=\chi(\lambda)^m\chi(\mu)^m\exp\bigl(\pi iE'(\lambda,\mu)\bigr),
```

so $`\chi^m`$ restricted to $`\Lambda_L`$ is a semicharacter for $`H'`$. The cited result gives the dimension $`\sqrt{\det\bigl(E'(\omega_i,\omega_j)\bigr)}=|E'(\omega_1,\omega_2)|=m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/SigmaFunction.lean#L97-L107)

```lean
lemma IsAppellHumbert.finrank_thetaSpace_nsmul [h : IsAppellHumbert L.hermitianForm χ] [NeZero m] :
  finrank ℂ ((m • L.hermitianForm).thetaSpace (χ ^ m)) = m := by
  simpa [ZLattice.rank ℝ] using (h.nsmul m).finrank_sq_eq_relIndex.2.1.trans
    ((congrArg index (le_antisymm (fun ⟨a, _⟩ l ↦ by use ⟨a / m,
    mem_dualLattice_nsmul.2 (h.le_dualLattice ?_)⟩ <;> simp [↓nsmul_eq_mul']; exact l) (by
  rintro _ ⟨⟨x, c⟩, ⟨⟩⟩
  obtain ⟨⟨a⟩, ⟨b⟩, ⟨k⟩⟩ := c _ L.ω₁_mem_lattice, c _ L.ω₂_mem_lattice,
    exists_riemannForm_periods_eq_sign L
  use mem_lattice.2 ⟨k * b, -k * a, by
    simp_all [Complex.ext_iff]; casesm* _ ∧ _, _ ∨ _ <;> simp_all <;> grind⟩))).trans
    (index_range_nsmul (RealComplexForm.dualLattice _) m))
```
