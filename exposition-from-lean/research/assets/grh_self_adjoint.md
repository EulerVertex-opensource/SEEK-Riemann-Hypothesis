---
type: lemma
title: "Central idempotents are self-adjoint for invariant twisted sesquilinear forms"
status: draft
source:
  kind: note
depends_on: [lib_central_idempotents_group_algebra, grh_as_algebra_hom_eq_sum]
uses_definitions: [grh_is_central_proj]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsCentralProj.self_adjoint"
  module: "Lib.General.Groups.CentralConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CentralConvolution.lean"
  lines: "14-18"
  statement_hash: "87e5b1aa8dbb"
  proof_hash: "507f4d5b5e39"
---

## Statement

Let $`G`$ be a finite group, let $`V`$ be a complex inner product space, and let $`e=\sum_{g\in G}a_g g\in\mathbb C[G]`$ satisfy $`e^2=e`$ and $`a_{hgh^{-1}}=a_g`$ for all $`g,h\in G`$, so that $`e`$ is a central projection. Let $`\rho:G\to\mathrm{End}_{\mathbb C}(V)`$ be a representation, and let $`\sigma:\mathbb C\to\mathbb C`$ be a field automorphism. Put $`\tau=\sigma^{-1}\circ\mathrm{conj}\circ\sigma`$. Let $`B:V\times V\to\mathbb C`$ be additive in each argument, $`\tau`$-semilinear in its first argument, and complex-linear in its second argument; thus
```math
B(cx,y)=\tau(c)B(x,y),\qquad B(x,cy)=cB(x,y).
```
Suppose that $`B(\rho(g)x,\rho(g)y)=B(x,y)`$ for every $`g\in G`$ and every $`x,y\in V`$. Write $`\rho_{\mathrm{alg}}`$ for the extension of $`\rho`$ to the group algebra. Then, for every $`x,y\in V`$,
```math
B\bigl(\rho_{\mathrm{alg}}(e)x,y\bigr)=B\bigl(x,\rho_{\mathrm{alg}}(e)y\bigr),\qquad
\rho_{\mathrm{alg}}(e)=\sum_{g\in G}a_g\rho(g).
```

## Proof

The main step is the coefficient identity $`\tau(a_g)=a_{g^{-1}}`$ for every $`g\in G`$. By [the structure of central idempotents](../library/serre_linear_representations/assets/lib_central_idempotents_group_algebra.md), the idempotents of the centre of $`\mathbb C[G]`$ are the sums $`\sum_{i\in S}e_i`$, whose coefficient at $`g`$ is $`\sum_{i\in S}\frac{n_i}{|G|}\overline{\chi_i(g)}`$. Since $`\overline{\chi_i(g)}=\chi_i(g^{-1})`$, the coefficients $`c_g`$ of any central idempotent satisfy $`\overline{c_g}=c_{g^{-1}}`$. A central projection $`e`$ is a central idempotent, because its coefficients are class functions. Applying $`\sigma`$ to the coefficients is a ring automorphism of $`\mathbb C[G]`$ that preserves the centre, so $`\sigma(e)=\sum_g\sigma(a_g)g`$ is again a central idempotent. Hence $`\overline{\sigma(a_g)}=\sigma(a_{g^{-1}})`$, that is, $`\tau(a_g)=\sigma^{-1}\bigl(\overline{\sigma(a_g)}\bigr)=a_{g^{-1}}`$. This twist by $`\sigma`$ is the only difference from the cited result, which concerns $`\sigma=\mathrm{id}`$.

Now we use that $`B`$ is additive and $`\tau`$-semilinear in its first argument, linear in its second, and $`G`$-invariant; the invariance is applied with $`g^{-1}`$. For $`x,y\in V`$,

```math
B\bigl(\rho_{\mathrm{alg}}(e)x,y\bigr)=\sum_{g\in G}\tau(a_g)\,B(\rho(g)x,y)=\sum_{g\in G}a_{g^{-1}}\,B\bigl(x,\rho(g^{-1})y\bigr)=\sum_{h\in G}a_h\,B(x,\rho(h)y)=B\bigl(x,\rho_{\mathrm{alg}}(e)y\bigr).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CentralConvolution.lean#L14-L18)

```lean
lemma IsCentralProj.self_adjoint (ρ : Representation ℂ G V) (he : IsCentralProj e) (σ : ℂ ≃+* ℂ)
    (B : V →ₛₗ[(.comp ↑σ⁻¹ ((starRingEnd ℂ).comp σ) : ℂ →+* ℂ)] V →ₗ[ℂ] ℂ) (hρ : ∀ s x y, B (ρ s x)
    (ρ s y) = B x y) x y : B (ρ.asAlgebraHom e x) y = B x (ρ.asAlgebraHom e y) :=
  by simpa [asAlgebraHom_eq_sum] using Fintype.sum_equiv (.inv G) _ _
      (by simp [← hρ · x, ← by simpa using (he.map σ).isChar.apply_inv])
```
