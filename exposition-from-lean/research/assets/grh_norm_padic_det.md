---
type: lemma
title: "Unit ℓ-adic norm of a weighted automorphic character on an integral finite adelic determinant"
status: draft
source:
  kind: note
depends_on: [grh_gap_norm_padic_eq_prod]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_aut_char, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar.HasWeight.norm_padic_det"
  module: "New.Seesaw.IntegralAway"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IntegralAway.lean"
  lines: "34-36"
  statement_hash: "ea99bee2559a"
  proof_hash: "a17a58533730"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`\tau`$, with a complex embedding $`\Phi_\tau`$ inducing that place. Let $`\ell`$ be a prime natural number, let $`n`$ be a finite index set, and let $`\iota\colon\mathbb C\to\mathbb C_\ell`$ be a unital ring homomorphism. Let $`g\in G_f(E,n)`$, where the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f(E,n)`$ consists of the invertible matrices over the finite adeles of $`E`$ satisfying $`g^*g=I`$ for the conjugate transpose induced by CM conjugation.

Let $`a\in\widehat{[U(1)]}`$ be a [continuous circle-valued character of the norm-one adeles](../definitions/grh_aut_char.md), that is, of the group of adeles $`u`$ satisfying $`u\bar u=1`$, trivial on the diagonally embedded elements of $`E`$ in that group. Let $`e`$ be an integer-valued function on the infinite places, let $`\psi=(\psi_w)_w`$ be a family of complex-valued multiplicative characters of the local residue fields $`k_w`$ at the finite places, and let $`s\colon n\to\mathbb Z^\times`$ be a sign vector. Assume that $`a`$ [has weight](../definitions/grh_has_weight.md) $`e`$ with tame residue characters $`\psi`$. This means that $`\psi_w`$ is trivial for all but finitely many $`w`$ and that for every norm-one adele $`u`$ with integral finite part,

```math
a(u)=\left(\prod_{\tau\mid\infty}u_\tau^{e(\tau)}\right)\left(\prod_w^{\mathrm{fin}}\psi_w(u_w\bmod w)\right).
```

Here $`u_w\bmod w`$ is reduction in $`k_w`$, the character values are viewed in $`\mathbb C`$, and the finite product over places multiplies the factors different from $`1`$ when there are finitely many and takes the value $`1`$ otherwise.

Suppose that for every finite place $`w`$ above $`\ell`$, the local component $`g_w`$ lies in $`\mathrm{GL}_n(\mathcal O_w)`$, where $`\mathcal O_w`$ is the ring of integers of the completion $`E_w`$; that is, $`g`$ lies in the level subgroup $`K_\ell`$ integral above $`\ell`$. Write $`\det_f(g)`$ for the determinant of $`(1,g)`$ in the adelic unitary group with form $`\mathrm{diag}(s)`$ at each infinite place and the identity form at the finite places. This determinant is a norm-one adele. Then, viewing the circle-valued character value as a complex number,

```math
\bigl\|\iota\bigl(a(\det_f(g))\bigr)\bigr\|_\ell=1.
```

## Proof

Set $`u=\det_f(g)`$ and write $`x=u_f`$ for its finite adelic part. By definition of $`\det_f`$, the infinite component of $`u`$ at every $`\tau`$ is the determinant of the identity matrix, hence equals $`1`$, and $`x_w=\det(g_w)`$ at every finite place $`w`$.

For each infinite place $`\tau`$, put $`\sigma_\tau=\iota\circ\Phi_\tau`$ and let $`w_\tau=w_{\sigma_\tau}`$ be the finite place induced by $`\sigma_\tau`$. Since the rational prime belongs to the prime ideal induced by the embedding, the prime ideal defining $`w_\tau`$ contains $`\ell`$, so the integrality hypothesis gives $`g_{w_\tau}\in\mathrm{GL}_n(\mathcal O_{w_\tau})`$. Write $`v_w`$ for the multiplicative valuation on $`E_w`$. The determinant condition in the determinant criterion for membership in the integral general linear group gives

```math
v_{w_\tau}(x_{w_\tau})=v_{w_\tau}(\det(g_{w_\tau}))=1=v_{w_\tau}(1).
```

Let $`\hat\sigma_\tau`$ be the extension of $`\sigma_\tau`$ to the finite adeles. Apply the equality of norms under the adelic extension to $`x`$ and the identity finite adele. The valuation equality just proved gives $`\|\hat\sigma_\tau(x)\|_\ell=\|\hat\sigma_\tau(1)\|_\ell=1`$, since $`\hat\sigma_\tau`$ is a unital ring homomorphism.

The $`\ell`$-adic [norm formula for a character with a weight](grh_gap_norm_padic_eq_prod.md) applies to $`u`$ because its infinite part is the constant function $`1`$. It yields

```math
\bigl\|\iota(a(u))\bigr\|_\ell
=\prod_{\tau\mid\infty}\|\hat\sigma_\tau(x)\|_\ell^{-e(\tau)}
=1,
```

since every factor is an integer power of $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IntegralAway.lean#L34-L36)

```lean
lemma AutChar.HasWeight.norm_padic_det {a : AutChar E} {e ψ s} [ha : a.HasWeight e ψ] (hg :
  g ∈ integralAbove n l) : ‖ι (a.1 (detFin s g))‖ = 1 := by simp [ha.norm_padic_eq_prod,
  funext_iff, ↓(norm_adeleExtension_eq_iff _ 1).2, mem_intGL_iff_det.1 (hg ..)]
```
