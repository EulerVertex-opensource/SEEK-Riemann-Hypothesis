---
type: definition
title: "Short algebraic forms"
status: draft
depends_on: [grh_weyl_norm_sq, grh_alg_form, grh_gauge_le, grh_weyl_index_fam, grh_weyl_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsShort"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "91-92"
  statement_hash: "e813c4555dfa"
  proof_hash: "c1411a15df25"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\tau`$ inducing each infinite place $`\tau`$. Let $`n`$ be a finite index set, let $`V_E^\infty`$ be the set of infinite places of $`E`$, and fix weights $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$. Let $`I_{n,\kappa}`$ be the [Weyl coordinate index set](grh_weyl_index_fam.md), whose elements choose at each $`\tau`$ a standard tableau from the chosen standard set with row set $`n`$, rank parameter $`|n|`$, and column multiplicities $`\kappa(\tau)`$. Write $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$ for the finite adelic unitary group, where $`g^*`$ is the transpose followed by CM conjugation. Let $`B\in\mathbb R`$, and let $`\varphi\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ be an [algebraic form of weight](grh_alg_form.md) $`(\kappa,e)`$ on the standard definite unitary space. Its underlying function $`\varphi:G_f\to\mathbb C^{I_{n,\kappa}}`$ has open right stabilizer and satisfies $`\varphi(\gamma_f g)=\rho_{\kappa,e}(\gamma)\varphi(g)`$ for every rational unitary element $`\gamma`$, where $`\gamma_f`$ is its finite adelic image and $`\rho_{\kappa,e}`$ is the weight representation through the infinite places.

We write $`\mathrm{short}(B,\varphi)`$, and say that $`\varphi`$ is $`B`$-short, when both conditions hold.

1. For every prime $`p\in\mathbb N`$, every unital ring homomorphism $`\iota:\mathbb C\to\mathbb C_p`$, and every $`g\in G_f`$, the [Weyl gauge](grh_gauge_le.md) of $`\varphi(g)`$ at $`g`$ is at most $`1`$. Explicitly, let $`M_{\kappa,e}(g^{-1};\iota)`$ be the weight $`(\kappa,e)`$ Weyl representation matrix obtained by mapping the entries of $`g^{-1}`$, at each $`\tau`$, through the finite adelic extension of $`x\mapsto\iota(\Phi_\tau(\overline{x}))`$. Then

   $`\displaystyle \bigl\|M_{\kappa,e}(g^{-1};\iota)(\iota\circ\varphi(g))\bigr\|_\infty\le 1.`$

   Here $`\iota`$ acts coordinatewise, and the inequality requires every transformed coordinate to have $`p`$-adic absolute value at most $`1`$.

2. For every field automorphism $`\sigma`$ of $`\mathbb C`$ and every $`g\in G_f`$, put $`\xi=\sigma\circ\varphi(g)`$, with $`\sigma`$ acting coordinatewise. If $`G_{n,\kappa}`$ is the integer [Weyl Gram matrix](grh_weyl_gram.md) for $`n`$ and $`\kappa`$, viewed as a complex matrix, then the [Weyl squared norm](grh_weyl_norm_sq.md) of $`\xi`$ satisfies

```math
\mathrm{Re}\!\left(\sum_{i,j\in I_{n,\kappa}}\overline{\xi_i}\,(G_{n,\kappa})_{ij}\,\xi_j\right)\le B.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L91-L92)

```lean
/-- All values φ(g) are integral for Weyl's lattice at g at every p-adic embedding, and all
their conjugates under Aut(ℂ) have squared norm at most B. -/
def IsShort B (φ : AlgForm n κ e) := (∀ p [Fact p.Prime] [PadicPlace p], GaugeLe 1 1 φ) ∧
  ∀ (σ : ℂ ≃+* ℂ) g, weylNormSq (σ ∘ φ.1 g) ≤ B
```
