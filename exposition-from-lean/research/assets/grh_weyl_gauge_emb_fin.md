---
type: lemma
title: "Invariance of the Weyl gauge under the diagonal action of the rational unitary group"
status: draft
source:
  kind: note
depends_on: [grh_std_space_weight_rep_apply, grh_weyl_rep_map]
uses_definitions: [grh_weyl_gauge, grh_std_space_2, grh_weight_rep, grh_weyl_index, grh_emb_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylGauge_embFin"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "29-31"
  statement_hash: "24f835badacf"
  proof_hash: "3f49f2406d9d"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_\tau:E\to\mathbb C`$ inducing each infinite place $`\tau`$, and let $`n`$ be a finite index set. Write $`V_E^\infty`$ for the set of infinite places. Let $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$, and let $`p`$ be a natural-number prime. Take $`g\in G_f(E,n)`$, the group of invertible matrices over the finite adeles $`\mathbb A_{E,f}`$ with rows and columns indexed by $`n`$ and satisfying $`g^*g=I_n`$. Here $`*`$ is conjugate transpose for the involution induced by CM conjugation. Fix a $`p`$-adic place of $`\mathbb C`$, given by a unital ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$, and take a coordinate vector $`\xi:I_{n,\kappa}\to\mathbb C`$, where $`I_{n,\kappa}`$ is the [Weyl index set](../definitions/grh_weyl_index.md). The index set consists of families choosing, at each $`\tau`$, one of the chosen standard fillings with row set $`n`$, heights below $`|n|`$, and column multiplicities $`\kappa(\tau)`$.

Let $`I_n`$ be the [standard space](../definitions/grh_std_space_2.md) with Hermitian matrix $`I_n`$ and adelic point $`1`$, and write $`\rho^{I_n}_{\kappa,e}`$ for its complex [weight representation](../definitions/grh_weight_rep.md). Let $`\gamma\mapsto\gamma_f`$ be its finite adelic embedding, the [finite adelic component of the rational unitary homomorphism](../definitions/grh_emb_fin.md) for $`I_n`$. Then for every $`\gamma\in U(I_n)(E)=\{u\in\mathrm{GL}_n(E):u^*u=I_n\}`$, the [Weyl gauge](../definitions/grh_weyl_gauge.md) satisfies

```math
\bigl\lVert\rho^{I_n}_{\kappa,e}(\gamma)\xi\bigr\rVert_{\iota_p,\gamma_fg}
=\lVert\xi\rVert_{\iota_p,g}.
```

## Proof

Write $`\sigma_\tau(z)=\iota_p(\Phi_\tau(\bar z))`$ for the weight embedding at $`\tau\in V_E^\infty`$, where $`z\mapsto\bar z`$ is CM conjugation on $`E`$, and write $`A(h)=(\hat\sigma_\tau(h))_{\tau\in V_E^\infty}`$ for the entrywise image of $`h\in G_f(E,n)`$ under the finite adelic extensions $`\hat\sigma_\tau\colon\mathbb A_{E,f}\to\mathbb C_p`$. Each $`\hat\sigma_\tau`$ is a unital ring homomorphism (evaluation at the induced finite place $`w_\tau`$ followed by a continuous extension of $`\sigma_\tau`$ to $`E_{w_\tau}\to\mathbb C_p`$) whose restriction along the diagonal map $`E\to\mathbb A_{E,f}`$ equals $`\sigma_\tau`$. Hence $`A\colon G_f(E,n)\to\prod_{\tau\in V_E^\infty}\mathrm{GL}_n(\mathbb C_p)`$ is a group homomorphism. Moreover, because the [standard space](../definitions/grh_std_space_2.md) $`I_n`$ has distinguished adelic point $`1`$, $`\gamma_f`$ is the entrywise canonical image of $`\gamma`$ in $`\mathrm{GL}_n(\mathbb A_{E,f})`$, so $`A(\gamma_f)=(\sigma_\tau(\gamma))_{\tau\in V_E^\infty}`$ is the entrywise image of $`\gamma`$ under the $`\sigma_\tau`$.

To compute $`\iota_p\circ(\rho^{I_n}_{\kappa,e}(\gamma)\xi)`$, apply [the weight representation formula for the standard Hermitian space](grh_std_space_weight_rep_apply.md) (whose hypotheses hold for the CM field $`E`$ with embeddings $`\Phi_\tau`$, finite index set $`n`$, weights $`\kappa,e`$, $`\gamma\in U(I_n)(E)`$, and $`\xi\colon I_{n,\kappa}\to\mathbb C`$): it gives $`\rho^{I_n}_{\kappa,e}(\gamma)\xi=\rho_{\kappa,e}^{\mathbb C}\bigl((B_\tau)_{\tau\in V_E^\infty}\bigr)\xi`$, where $`B_\tau\in\mathrm{GL}_n(\mathbb C)`$ is the entrywise image of $`\gamma`$ under $`z\mapsto\Phi_\tau(\bar z)`$. Applying the unital ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$ commutes with matrix-vector multiplication, and since $`V_E^\infty`$ and $`n`$ are finite and $`\mathbb C,\mathbb C_p`$ are commutative rings, [coefficient change for the determinant-twisted Weyl representation](grh_weyl_rep_map.md) applies to $`\iota_p`$ and $`(B_\tau)_{\tau\in V_E^\infty}`$ and yields

```math
\iota_p\circ\bigl(\rho^{I_n}_{\kappa,e}(\gamma)\xi\bigr)
=(\iota_p)_*\Bigl(\rho_{\kappa,e}^{\mathbb C}\bigl((B_\tau)_{\tau\in V_E^\infty}\bigr)\Bigr)(\iota_p\circ\xi)
=\rho_{\kappa,e}^{\mathbb C_p}\bigl(((\iota_p)_*(B_\tau))_{\tau\in V_E^\infty}\bigr)(\iota_p\circ\xi)
=\rho_{\kappa,e}\bigl(A(\gamma_f)\bigr)(\iota_p\circ\xi),
```

using $`(\iota_p)_*(B_\tau)=\sigma_\tau(\gamma)=A(\gamma_f)_\tau`$. By definition of the [Weyl gauge](../definitions/grh_weyl_gauge.md) and the fact that $`\rho_{\kappa,e}`$ and $`A`$ are group homomorphisms, $`(\gamma_fg)^{-1}\gamma_f=g^{-1}`$ implies

```math
\rho_{\kappa,e}\bigl(A((\gamma_f g)^{-1})\bigr)\bigl(\iota_p\circ(\rho^{I_n}_{\kappa,e}(\gamma)\xi)\bigr)
=\rho_{\kappa,e}\bigl(A((\gamma_f g)^{-1})A(\gamma_f)\bigr)(\iota_p\circ\xi)
=\rho_{\kappa,e}\bigl(A(g^{-1})\bigr)(\iota_p\circ\xi).
```

Thus the two vectors whose supremum norms over $`I_{n,\kappa}`$ define $`\bigl\lVert\rho^{I_n}_{\kappa,e}(\gamma)\xi\bigr\rVert_{\iota_p,\gamma_fg}`$ and $`\lVert\xi\rVert_{\iota_p,g}`$ coincide, proving the equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L29-L31)

```lean
lemma weylGauge_embFin : weylGauge κ e ((stdSpace ..).embFin γ * g) (weightRep κ e _ γ ξ) =
  weylGauge κ e g ξ := by
  simp [weylGauge, map_weightRep, ← map_mul]; congr!; aesop (add simp [mul_assoc, inv_mul_eq_one])
```
