---
type: lemma
title: "Simple lattice zeros and a basis for the doubled theta space"
status: draft
source:
  kind: note
depends_on: [lib_theta_space_dimension_pfaffian, grh_finrank_theta_space_nsmul]
uses_definitions: [grh_is_appell_humbert, grh_theta_space, grh_riemann_form]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsAppellHumbert.thetaSpace_two_eq_span"
  module: "Lib.CM.Sigma.SigmaFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/SigmaFunction.lean"
  lines: "112-131"
  statement_hash: "5535fe94b438"
  proof_hash: "322e0f758462"
---

## Statement

Let $`L`$ be a period pair with periods $`\omega_1,\omega_2`$ and lattice $`\Lambda_L\subset\mathbb C`$. Write $`A=\mathrm{area}(L)=|\mathrm{Im}(\overline{\omega_1}\omega_2)|`$ for its area, $`H_L(u,v)=(\pi/A)\overline u v`$ for its Hermitian form, and $`\wp_L`$ for the Weierstrass function of $`L`$. For a form $`B`$ on this lattice and a function $`\psi\colon\mathbb C\to\mathbb C`$, write $`\Theta_{\Lambda_L}(B,\psi)`$ for the [theta space](../definitions/grh_theta_space.md), the complex vector space of entire functions $`F\colon\mathbb C\to\mathbb C`$ satisfying

```math
F(z+\lambda)=\psi(\lambda)\exp\bigl(B(\lambda,z)+B(\lambda,\lambda)/2\bigr)F(z)
\qquad(\lambda\in\Lambda_L,\ z\in\mathbb C).
```

Let $`\chi,f\colon\mathbb C\to\mathbb C`$ and assume that $`(H_L,\chi)`$ is [Appell–Humbert data](../definitions/grh_is_appell_humbert.md) for $`\Lambda_L`$. Thus $`\mathrm{Re}H_L`$ is symmetric, $`|\chi(\lambda)|=1`$ for $`\lambda\in\Lambda_L`$, and $`\chi(\lambda+\mu)=\chi(\lambda)\chi(\mu)\exp(\pi i E_{H_L}(\mu,\lambda))`$ for $`\lambda,\mu\in\Lambda_L`$, where $`E_{H_L}(u,v)=\mathrm{Im}(H_L(u,v)-H_L(v,u))/(2\pi)`$ is the [Riemann form](../definitions/grh_riemann_form.md) of $`H_L`$. Assume $`f\in\Theta_{\Lambda_L}(H_L,\chi)`$, $`f`$ is nonzero as a function, and $`f(0)=0`$. Define $`Q\colon\mathbb C\to\mathbb C`$ by

```math
Q(z)=\begin{cases}
f'(z)^2,&z\in\Lambda_L,\\
\wp_L(z)f(z)^2,&z\notin\Lambda_L.
\end{cases}
```

Then $`f(z)=0`$ if and only if $`z\in\Lambda_L`$ for every $`z\in\mathbb C`$, and $`f'(z)\ne 0`$ for every $`z\in\Lambda_L`$. Moreover, as subspaces of the complex vector space of functions $`\mathbb C\to\mathbb C`$,

```math
\Theta_{\Lambda_L}(2H_L,\chi^2)=\mathrm{span}_{\mathbb C}\{Q,f^2\},
```

where both squares are pointwise.

## Proof

**Normalization and dimension.** Put $`H'(v,u)=\overline uv/A`$, which is complex linear in $`v`$, conjugate linear in $`u`$, and positive definite. Then $`\pi H'(z,\lambda)=H_L(\lambda,z)`$ and $`\tfrac\pi2H'(\lambda,\lambda)=\tfrac12H_L(\lambda,\lambda)`$, so $`\Theta_{\Lambda_L}(H_L,\chi)`$ is exactly the space of [canonical theta functions](../library/birkenhake_complex_abelian_varieties/assets/lib_theta_space_dimension_pfaffian.md) for $`(H',\chi|_{\Lambda_L})`$, and $`\Theta_{\Lambda_L}(2H_L,\chi^2)`$ is the space for $`(2H',\chi^2|_{\Lambda_L})`$. The imaginary part $`E'(\lambda,\mu)=\mathrm{Im}(\lambda\overline\mu)/A`$ of $`H'`$ equals $`-E_{H_L}(\lambda,\mu)=E_{H_L}(\mu,\lambda)`$, since $`E_{H_L}(u,v)=\mathrm{Im}(\overline uv)/A`$. Hence the Appell–Humbert condition says that $`\chi`$ is a semicharacter for $`H'`$, and then $`\chi^2`$ is a semicharacter for $`2H'`$. On the basis $`\omega_1,\omega_2`$ we have $`E'(\omega_1,\omega_2)=\pm\mathrm{Im}(\overline{\omega_1}\omega_2)/A=\pm1`$, so $`E'`$ is integral on $`\Lambda_L`$ with Pfaffian $`1`$, and $`2E'`$ has Pfaffian $`2`$. The cited theorem gives
```math
\dim\Theta_{\Lambda_L}(2H_L,\chi^2)=2.
```

**The two functions.** The pointwise square $`f^2`$ lies in $`\Theta_{\Lambda_L}(2H_L,\chi^2)`$, by squaring the functional equation of $`f`$. The functional equation and $`f(0)=0`$ give $`f(\lambda)=0`$ for every $`\lambda\in\Lambda_L`$. Near a lattice point $`\lambda`$, $`\wp_L`$ has principal part $`(z-\lambda)^{-2}`$ and $`f(z)=f'(\lambda)(z-\lambda)+O((z-\lambda)^2)`$, so $`\wp_Lf^2`$ extends holomorphically across $`\lambda`$ with value $`f'(\lambda)^2`$. Thus $`Q`$ is entire. Off $`\Lambda_L`$ it satisfies the functional equation of $`f^2`$ because $`\wp_L`$ is $`\Lambda_L`$-periodic, and by continuity it satisfies it everywhere, so $`Q\in\Theta_{\Lambda_L}(2H_L,\chi^2)`$. The functions $`Q`$ and $`f^2`$ are linearly independent. Indeed, $`f^2\ne0`$ and a relation $`Q=cf^2`$ would give $`(\wp_L-c)f^2=0`$ off $`\Lambda_L`$, hence $`\wp_L=c`$ on the dense open set where $`f\ne0`$, which is impossible since $`\wp_L`$ has poles. As the space is $`2`$-dimensional,
```math
\Theta_{\Lambda_L}(2H_L,\chi^2)=\mathrm{span}_{\mathbb C}\{Q,f^2\}.
```

**No base points.** For $`a\in\mathbb C`$ put $`g_a(z)=f(z+a)f(z-a)`$. Since $`H_L(\lambda,\cdot)`$ is additive, $`H_L(\lambda,z+a)+H_L(\lambda,z-a)=2H_L(\lambda,z)`$, and multiplying the functional equations of $`f`$ at $`z+a`$ and $`z-a`$ gives $`g_a\in\Theta_{\Lambda_L}(2H_L,\chi^2)`$. Given $`z_0\in\mathbb C`$, the zeros of the nonzero entire function $`f`$ are discrete, so some $`a`$ has $`f(z_0+a)f(z_0-a)\ne0`$, that is, $`g_a(z_0)\ne0`$. Hence no point is a common zero of all elements of $`\Theta_{\Lambda_L}(2H_L,\chi^2)`$.

**The zeros of $`f`$.** If $`f(z_0)=0`$ with $`z_0\notin\Lambda_L`$, then $`Q(z_0)=\wp_L(z_0)f(z_0)^2=0`$ and $`f(z_0)^2=0`$, so every element of $`\mathrm{span}\{Q,f^2\}`$ vanishes at $`z_0`$, contradicting the absence of base points. Together with $`f(\Lambda_L)=0`$, this shows $`f(z)=0`$ if and only if $`z\in\Lambda_L`$. If $`f'(\lambda)=0`$ for some $`\lambda\in\Lambda_L`$, then $`Q(\lambda)=f'(\lambda)^2=0`$ and $`f(\lambda)^2=0`$, giving the same contradiction. Hence $`f'(\lambda)\ne0`$ for every $`\lambda\in\Lambda_L`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/SigmaFunction.lean#L112-L131)

```lean
/-- For Appell–Humbert data (H, χ) on L, a nonzero theta function f with f(0) = 0 has simple
zeros exactly at the lattice points, and ℘f² (extended by f′² on the lattice) and f² span
the theta functions of type (2H, χ²). -/
lemma IsAppellHumbert.thetaSpace_two_eq_span [h : IsAppellHumbert L.hermitianForm χ] (hf :
  f ∈ L.hermitianForm.thetaSpace χ) (hf0 : f ≠ 0) (h0 : f 0 = 0)
  : let Q z := if z ∈ L.lattice then deriv f z ^ 2 else ℘[L] z * f z ^ 2
  (∀ z, f z = 0 ↔ z ∈ L.lattice) ∧ (∀ z ∈ L.lattice, deriv f z ≠ 0) ∧
    (2 • L.hermitianForm).thetaSpace (χ ^ 2) = Submodule.span ℂ {Q, f ^ 2} := by
  intro Q; have := (hf.2 · · 0)
  have : Differentiable ℂ Q := fun z ↦ .congr_of_eventuallyEq (f := ite (z ∈ L.lattice) (dslope f z
    ^ 2 - (z⁻¹ • f) ^ 2) 0 + ℘[L - z] * f ^ 2) (by split <;> rcases hf.1, (hf.1.analyticAt z
    ).choose_spec.has_fpower_series_dslope_fslope.analyticAt <;> fun_prop) (.mono
    (L.compl_lattice_sdiff_singleton_mem_nhds z) (by split <;> simp [*, dslope,
    weierstrassPExcept_of_notMem] <;> grind [slope_def_field, weierstrassPExcept_add L ⟨z, _⟩]))
  have := congr($(((LinearIndependent.pair_iff' (by simp [*])).2 fun c e ↦ hf0
    (hf.1.contDiff.analyticOnNhd.eq_of_frequently_eq analyticOnNhd_const
    (((tendsto_cobounded_of_meromorphicOrderAt_neg ((L.order_weierstrassP 0 (by simp)).trans_lt (by
    decide))).eventually_ne_cobounded c).frequently.mono (by simp_all; grind)))
    ).span_eq_top_of_card_eq_finrank (b := ![⟨_, pow hf 2⟩, ⟨Q, this, Subtype.forall'.2 fun l
    ↦ L.eq_of_eq_off_lattice 0 (by simp [Q, add_mem_cancel_right, hf.2, ← exp_nsmul]; grind)⟩])
    (by simp [finrank_thetaSpace_nsmul])).map (thetaSpace ..).subtype)
  simp_all [Submodule.map_span, image_pair, SetLike.ext_iff, Submodule.mem_span_pair, ← forall_and]
  intro; grind [h.exists_apply_ne_zero ‹_› 2 (by lia)]
```
