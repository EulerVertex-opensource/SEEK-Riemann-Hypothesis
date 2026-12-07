---
type: lemma
title: "Schur orthogonality for a translation-invariant family of theta shifts"
status: draft
source:
  kind: note
depends_on: [grh_theta_shift_theta_shift, grh_finrank_sq_eq_rel_index, grh_schur_lemma]
uses_definitions: [grh_theta_shift_end, grh_riemann_form, grh_is_appell_humbert, grh_real_complex_form_dual_lattice, grh_theta_space, grh_theta_shift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsAppellHumbert.sum_shift_mul_shift"
  module: "Lib.Shimura.GoodReduction.ThetaOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/GoodReduction/ThetaOrthogonality.lean"
  lines: "209-221"
  statement_hash: "24a6ccee1f56"
  proof_hash: "2b4a2565e45d"
---

## Statement

Let $`V`$ be a finite-dimensional complex normed vector space, and let $`L`$ be a full-rank discrete $`\mathbb Z`$-lattice in the underlying real vector space of $`V`$. Let $`B`$ be a continuous complex-valued form on $`V\times V`$, real-linear in the first variable and complex-linear in the second, and let $`\chi\colon V\to\mathbb C`$. Let $`E_B`$ be the real bilinear [Riemann form](../definitions/grh_riemann_form.md)

```math
E_B(u,v)=\frac{\mathrm{Im}(B(u,v)-B(v,u))}{2\pi}.
```

Assume that $`(B,\chi)`$ is [Appell–Humbert data](../definitions/grh_is_appell_humbert.md) for $`L`$: $`\mathrm{Re}B(u,v)=\mathrm{Re}B(v,u)`$ for all $`u,v\in V`$, $`|\chi(\ell)|=1`$ for all $`\ell\in L`$, and

```math
\chi(\ell+m)=\chi(\ell)\chi(m)\exp(\pi i E_B(m,\ell))\qquad(\ell,m\in L).
```

Assume also that $`E_B(u,iu)>0`$ for every nonzero $`u\in V`$. Let $`L^\perp=\{a\in V:E_B(a,\ell)\in\mathbb Z\text{ for every }\ell\in L\}`$ be the [dual lattice](../definitions/grh_real_complex_form_dual_lattice.md) and put $`h=\lfloor\sqrt{[L^\perp:L]}\rfloor`$. Let $`\Theta_L(B,\chi)`$ be the [theta space](../definitions/grh_theta_space.md), the complex vector space of entire functions $`F\colon V\to\mathbb C`$ satisfying

```math
F(z+\ell)=\chi(\ell)\exp\!\left(B(\ell,z)+\tfrac12 B(\ell,\ell)\right)F(z)
\qquad(\ell\in L,\ z\in V).
```

For $`u\in V`$ let $`\mathrm{sh}^B_u`$ be the [twisted translation](../definitions/grh_theta_shift.md) on complex-valued functions on $`V`$:

```math
(\mathrm{sh}^B_uF)(z)=\exp\!\left(-B(u,z)-\tfrac12 B(u,u)\right)F(z+u).
```

Let $`T`$ be a finite set and $`a\colon T\to L^\perp`$, written $`s\mapsto a_s`$. Suppose that for every $`t\in L^\perp`$ there exists a bijection $`e\colon T\to T`$ such that $`t+a_s-a_{e(s)}\in L`$ for every $`s\in T`$. Then for all $`f,g\in\Theta_L(B,\chi)`$ and $`z,w\in V`$,

```math
h\sum_{s\in T}(\mathrm{sh}^B_{-a_s}g)(z)(\mathrm{sh}^B_{a_s}f)(w)=|T|\,f(z)g(w).
```

## Proof

The form $`E_B`$ is alternating by its definition. For $`\ell,m\in L`$, apply the semicharacter identity to $`(\ell,m)`$ and $`(m,\ell)`$. Since $`\chi(\ell)`$ and $`\chi(m)`$ are nonzero, the identities give $`\exp(\pi i E_B(m,\ell))=\exp(\pi i E_B(\ell,m))`$. Alternation gives $`\exp(2\pi i E_B(\ell,m))=1`$, so $`E_B(\ell,m)\in\mathbb Z`$. Thus $`L\subseteq L^\perp`$, and the relative index is the index $`[L^\perp:L]`$, with value zero in the infinite-index case. By [Frobenius’ dimension formula for theta functions](grh_finrank_sq_eq_rel_index.md), the complex dimension $`d`$ of $`\Theta_L(B,\chi)`$, taken to be $`0`$ for an infinite-dimensional space, is positive and its square equals this relative index. Positivity therefore makes $`\Theta_L(B,\chi)`$ finite-dimensional, so $`d=\dim_{\mathbb C}\Theta_L(B,\chi)`$. Also $`[L^\perp:L]=d^2`$ is finite and $`h=d`$.

For $`u\in L^\perp`$, the operator $`\mathrm{sh}^B_u`$ preserves $`\Theta_L(B,\chi)`$. On $`\Theta_L(B,\chi)`$, the [composition law for twisted translations](grh_theta_shift_theta_shift.md) reads

```math
\mathrm{sh}^B_u\mathrm{sh}^B_v=\exp(\pi i E_B(u,v))\mathrm{sh}^B_{u+v}\qquad(u,v\in L^\perp).
```

As $`E_B(u,-u)=E_B(-u,u)=0`$ and $`\mathrm{sh}^B_0`$ is the identity, $`(\mathrm{sh}^B_u)^{-1}=\mathrm{sh}^B_{-u}`$ on $`\Theta_L(B,\chi)`$. Also, the formula for the [twisted translation by a vector](../definitions/grh_theta_shift.md) plus a lattice element gives

```math
\mathrm{sh}^B_{u+\ell}=\exp(-\pi i E_B(u,\ell))\chi(\ell)\mathrm{sh}^B_u
\qquad(u\in L^\perp,\ \ell\in L)
```

as an identity on $`\Theta_L(B,\chi)`$.

Fix $`f\in\Theta_L(B,\chi)`$ and $`z\in V`$. Let $`R`$ be the endomorphism $`R(x)=x(z)f`$ of $`\Theta_L(B,\chi)`$ and set

```math
Q=\sum_{s\in T}\mathrm{sh}^B_{a_s}R (\mathrm{sh}^B_{a_s})^{-1}.
```

Fix $`t\in L^\perp`$ and choose the bijection $`e`$ given by the hypothesis. For each $`s\in T`$, set $`\ell_s=t+a_s-a_{e(s)}\in L`$. The two translation identities give

```math
\mathrm{sh}^B_t\mathrm{sh}^B_{a_s}=\lambda_s \mathrm{sh}^B_{a_{e(s)}},\qquad
\lambda_s=\exp(\pi i E_B(t,a_s))\exp(-\pi i E_B(a_{e(s)},\ell_s))\chi(\ell_s).
```

Here $`\lambda_s\ne 0`$. In the conjugation of $`R`$ by $`\mathrm{sh}^B_t\mathrm{sh}^B_{a_s}`$, the factor $`\lambda_s`$ and the reciprocal factor from the inverse cancel. Therefore

```math
\mathrm{sh}^B_t Q (\mathrm{sh}^B_t)^{-1}=\sum_{s\in T}\mathrm{sh}^B_{a_{e(s)}}R (\mathrm{sh}^B_{a_{e(s)}})^{-1}=Q,
```

where the last equality reindexes the finite sum by $`e`$. Thus $`Q`$ commutes with every $`\mathrm{sh}^B_t`$ for $`t\in L^\perp`$. Applying [Schur’s lemma for twisted translations of theta functions](grh_schur_lemma.md) to these endomorphisms gives $`Q=c\,\mathrm{id}`$ on $`\Theta_L(B,\chi)`$ for some $`c\in\mathbb C`$.

Each summand of $`Q`$ has trace $`\mathrm{tr}R`$ by invariance of trace under conjugation. To compute that trace, take a basis $`(b_j)_{j=1}^d`$ of $`\Theta_L(B,\chi)`$ and write $`f=\sum_j f_j b_j`$. The $`j`$th diagonal entry of $`R`$ is $`b_j(z)f_j`$, so $`\mathrm{tr}R=\sum_j f_j b_j(z)=f(z)`$. Taking traces in $`Q=c\,\mathrm{id}`$ now gives $`dc=|T|f(z)`$. Finally, for any $`g\in\Theta_L(B,\chi)`$ and $`w\in V`$,

```math
\sum_{s\in T}(\mathrm{sh}^B_{-a_s}g)(z)(\mathrm{sh}^B_{a_s}f)(w)=(Qg)(w)=c\,g(w).
```

Multiplying by $`h=d`$ gives the claimed identity. The sum and trace computations also apply when $`T`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/GoodReduction/ThetaOrthogonality.lean#L209-L221)

```lean
/-- Let B be positive, a_s (s ∈ T finite) dual lattice points that each dual translation
permutes modulo L, and h = ⌊√[L^∨ : L]⌋. Theta functions f, g satisfy h·Σ_s
(U_{−a_s}g)(z)·(U_{a_s}f)(w) = |T|·f(z)g(w), with U = `RealComplexForm.thetaShift`.

Known result: Schur orthogonality for the theta group of a polarised complex torus. -/
lemma IsAppellHumbert.sum_shift_mul_shift T [Fintype T] (a : T → B.dualLattice) (ha : ∀ t, ∃ e :
  T ≃ T, ∀ s, (t + a s - a (e s)).1 ∈ L) (f g : B.thetaSpace χ) z w :
  (L.toAddSubgroup.relIndex B.dualLattice.toAddSubgroup).sqrt * ∑ s, B.thetaShift
  (-a s) g z * B.thetaShift (a s) f w = Fintype.card T * f.1 z * g.1 w := by
  have i s := by simpa using (hB.thetaShift_thetaShift (-s) s (f := ·))
  obtain ⟨⟨-, r, p⟩, c, E⟩ := hB.finrank_sq_eq_relIndex,
    schur_lemma (Q := ∑ s, (LinearMap.domRestrict (LinearMap.proj z ∘ₗ B.thetaShift (-a s))
    _).smulRight (thetaShiftEnd (a s) f)) fun t ↦ LinearMap.ext fun x ↦ (ha t).elim fun e j ↦ by
    simpa [Subtype.ext_iff] using Fintype.sum_equiv e _ _ fun s ↦
      i (-a s) x ▸ by simp [hB.thetaShift_thetaShift t, thetaShift_mem_of_dual, smul_smul, mul_comm,
      (by simpa using hB.thetaShift_add_mem (f := ·) · (a (e s)) (j s)), *]
  rcases finite_of_finrank_pos p, congr(($E g).1 w), congr(LinearMap.trace _ _ $E)
  simp_all [← r, -E, field]
```
