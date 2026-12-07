---
type: definition
title: "Uniform Weyl gauge bound at a right translate"
status: draft
depends_on: [grh_weyl_gauge, grh_weyl_index, grh_weight_rep, grh_schur_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "GaugeLe"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "54-54"
  statement_hash: "f7d4ffbf9d97"
  proof_hash: "722b2ff541dc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\tau\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`\tau`$. Write $`V_E^\infty`$ for the set of infinite places and $`a\mapsto\bar a`$ for CM conjugation. Let $`n`$ be a finite index set, and let $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e\colon V_E^\infty\to\mathbb Z`$ be arbitrary. Write $`I=I_{n,\kappa}`$ for the [Weyl index set](grh_weyl_index.md), the finite set of families that choose, at each $`\tau`$, a filling from the chosen standard set for row set $`n`$, heights below $`|n|`$, and multiplicities $`\kappa(\tau)`$.

Let $`p`$ be a prime natural number and let $`d`$ belong to the finite adelic unitary group $`G_f(E,n)`$. This is the group of invertible $`n`$-by-$`n`$ matrices over the finite adeles of $`E`$ satisfying $`h^*h=1`$, where $`h^*`$ is conjugate transpose for the adelic CM involution. Fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$, given by a unital ring homomorphism. Let $`c\in\mathbb R`$ and let $`\varphi`$ be an algebraic form of weight $`(\kappa,e)`$ on the standard definite unitary space $`I_n`$. Its underlying function $`\varphi\colon G_f(E,n)\to\mathbb C^I`$ has open stabilizer under right translation and satisfies $`\varphi(\gamma_f g)=\rho^{I_n}_{\kappa,e}(\gamma)\varphi(g)`$ for every rational unitary element $`\gamma`$ and every $`g\in G_f(E,n)`$. Here $`\gamma_f`$ is its finite adelic image and $`\rho^{I_n}_{\kappa,e}`$ is the [weight representation](grh_weight_rep.md) of the standard space.

For each $`\tau`$, let $`\sigma_\tau(a)=\iota_p(\Phi_\tau(\bar a))`$. Let $`\hat\sigma_\tau`$ be the extension of $`\sigma_\tau`$ to the finite adeles, which takes the finite adelic component at the prime induced by $`\sigma_\tau`$ and then applies the chosen continuous extension to that completion. For $`h\in G_f(E,n)`$, let $`A_\tau(h)`$ be the matrix obtained by applying $`\hat\sigma_\tau`$ entrywise to $`h^{-1}`$. For $`\xi\in\mathbb C^I`$, the [Weyl gauge](grh_weyl_gauge.md) is

```math
\lVert\xi\rVert_{\iota_p,h}=
\left\|
\left(\prod_{\tau\in V_E^\infty}\det A_\tau(h)^{e(\tau)}\right)
S_{\kappa}\bigl((A_\tau(h))_{\tau\in V_E^\infty}\bigr)
(\iota_p\circ\xi)
\right\|_\infty.
```

Here $`S_\kappa`$ is the [Schur matrix](grh_schur_2.md), the product with $`\iota_p\circ\xi`$ is matrix–vector multiplication, and the norm is the largest $`p`$-adic absolute value of the resulting coordinates, with value $`0`$ when $`I`$ is empty. With $`\iota_p`$ fixed, we say that the Weyl gauge of $`\varphi`$ at $`d`$ is bounded by $`c`$ if

```math
\forall g\in G_f(E,n),\qquad
\lVert\varphi(g)\rVert_{\iota_p,gd}\le c.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L54-L54)

```lean
/-- The bound c for the form φ read at d: the gauge of φ(g) at gd and ι is at most c for every
g. -/
def GaugeLe := ∀ g, weylGauge κ e (g * d) (φ.1 g) ≤ c
```
