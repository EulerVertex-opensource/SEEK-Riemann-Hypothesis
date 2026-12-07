---
type: lemma
title: "Right invariance of the Weyl gauge under elements integral above p"
status: draft
source:
  kind: note
depends_on: [grh_weyl_rep_map, grh_norm_mul_vec_le, grh_adele_extension_mem_int_gl, grh_weyl_rep_entry_mem]
uses_definitions: [grh_weyl_gauge, grh_cm_type_2, grh_local_level, grh_weyl_rep, grh_weyl_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "weylGauge_mul"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "35-39"
  statement_hash: "1b75ed66fdb8"
  proof_hash: "8744fde12015"
---

## Statement

Let $`E`$ be a field equipped with a CM type, let $`n`$ be a finite indexing type, and let $`p\in\mathbb N`$ be prime. Fix the $`p`$-adic place of $`\mathbb C`$, that is, an embedding $`\iota_p:\mathbb C\to\mathbb C_p`$. Let

```math
\kappa:V^{\infty}(E)\to\mathbb N\to\mathbb N,
\qquad e:V^{\infty}(E)\to\mathbb Z.
```

Write $`G_f(E,n)=U(1_n)(\mathbb A_{E,f})`$ for the finite adelic unitary group, and put

```math
K_p=\{k\in G_f(E,n):k_w\in K_w(n)\text{ for every finite place }w\text{ with }p\in\mathfrak p_w\},
```

where $`K_w(n)`$ is the integral general linear subgroup at $`w`$ used in the local level subgroups $`K_S`$.

For each infinite place $`\tau`$, let $`\sigma_\tau`$ be the weight embedding associated with $`\iota_p`$ and $`\tau`$, let $`a_\tau=\widehat{(\cdot)}_{\mathbb A_f}(\sigma_\tau)`$, and define

```math
A(h)_\tau=\mathrm{GL}_n(a_\tau)(h),\qquad
W(h,\xi)=\left\|{\rho^{\mathrm{Weyl}}}_{\kappa,e}(A(h^{-1}))\,(\iota_p\circ\xi)\right\|.
```

Here $`\mathrm{GL}_n(a_\tau)`$ means entrywise application to the underlying invertible matrix, and the vector norm is the finite supremum norm over $`I^{\mathrm{Weyl}}(n,\kappa)`$ (zero for an empty index type). Thus $`W(h,\xi)`$ is the Weyl gauge $`\lVert\xi\rVert_{\iota_p,h}`$.

For every $`g,k\in G_f(E,n)`$ and every $`\xi:I^{\mathrm{Weyl}}(n,\kappa)\to\mathbb C`$, if $`k\in K_p`$, then

```math
W(gk,\xi)=W(g,\xi).
```

There is no additional support condition on $`\kappa`$ or sign condition on $`e`$.

## Proof

Write $`\rho={\rho^{\mathrm{Weyl}}}_{\kappa,e}`$ and $`v=\iota_p\circ\xi`$. Entrywise application of a ring homomorphism respects matrix multiplication, so $`A(ab)=A(a)A(b)`$, with multiplication componentwise in $`\tau`$. The definition of the [Weyl representation](../definitions/grh_weyl_rep.md) makes $`\rho`$ a monoid homomorphism. Hence $`\rho(A(ab))=\rho(A(a))\rho(A(b))`$.

For any $`u\in K_p`$, the adelic extension $`a_\tau`$ evaluates at the finite place $`w_\tau`$ induced by $`\sigma_\tau`$, which lies above $`p`$. By valuation compatibility, the extension on the completion sends the entries of both $`u_{w_\tau}`$ and $`u_{w_\tau}^{-1}`$ into $`\mathcal O_{\mathbb C_p}`$. Thus

```math
A(u)_\tau\in\mathrm{GL}_n(\mathcal O_{\mathbb C_p})
\quad\text{for every }\tau.
```

Here $`\mathcal O_{\mathbb C_p}`$ is the valuation ring. Since the valuation defining this ring is the norm valuation, membership in this ring means norm at most one. By compatibility of the [Weyl representation](../definitions/grh_weyl_rep.md) with change of coefficients, $`\rho(A(u))`$ is the entrywise image of the representation matrix computed over $`\mathcal O_{\mathbb C_p}`$. Its entries therefore have norm at most one. Applying the [Sup-norm bound for matrix–vector multiplication over an ultrametric field](grh_norm_mul_vec_le.md) with $`c=1`$ yields, for every vector $`x`$,

```math
\|\rho(A(u))x\|\leq\|x\|.
```

Each summand in a finite row sum has norm at most the supremum norm of $`x`$, so the ultrametric inequality gives the same bound for the row sum. Taking the supremum over rows proves the assertion, including the empty-index case.

For every $`h\in G_f(E,n)`$ and $`u\in K_p`$, the identity $`(hu^{-1})^{-1}=uh^{-1}`$ and multiplicativity give

```math
\begin{aligned}
W(hu^{-1},\xi)
&=\|\rho(A(u))\rho(A(h^{-1}))v\|\\
&\leq\|\rho(A(h^{-1}))v\|\\
&=W(h,\xi).
\end{aligned}
```

Because $`K_p`$ is a subgroup, $`k^{-1}\in K_p`$. Taking $`h=g`$ and $`u=k^{-1}`$ proves $`W(gk,\xi)\leq W(g,\xi)`$. Taking $`h=gk`$ and $`u=k`$ proves the reverse inequality, since $`(gk)k^{-1}=g`$. Antisymmetry gives the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L35-L39)

```lean
lemma weylGauge_mul (hk : k ∈ integralAbove n p) : weylGauge κ e (g * k) ξ = weylGauge κ e g ξ :=
  have {k} a g : weylGauge κ e (g * k⁻¹) ξ ≤ weylGauge .. := by simpa [weylGauge, ← Pi.mul_def]
                  using
    (norm_mulVec_le (weylRep_entry_mem _ fun _ ↦ adeleExtension_mem_intGL (k := k) _ a) (_ *ᵥ _))
  by grind [inv_mem, mul_inv_cancel_right]
```
