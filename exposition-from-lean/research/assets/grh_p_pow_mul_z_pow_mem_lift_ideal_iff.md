---
type: lemma
title: "Frobenius transport of lift-ideal membership for $p^c z^a$"
status: draft
source:
  kind: note
depends_on: [grh_phi_pow_mem_lift_ideal_iff, grh_phi_pow_smul_z]
uses_definitions: [grh_lift_ideal, grh_letter_frob]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.p_pow_mul_z_pow_mem_liftIdeal_iff"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "113-115"
  statement_hash: "0d904d9eaf6e"
  proof_hash: "796c1af8b4c7"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Write $`f`$ for the residue degree of $`k`$, $`A_{\inf}=W(\mathcal O_C^\flat)`$, and let $`z\in A_{\inf}`$ be the image of the power-series variable under the chart map. Let $`O`$ be a coefficient datum for $`k`$, consisting of the ring of integers of a finite extension of $`\mathbb Q_p`$ with a chosen element $`\zeta`$ satisfying $`\zeta^{p^f-1}=1`$. Let $`S`$ be a pairing side over $`O`$.

Write $`I_{r,\ell}(j)`$ for the [lifting ideal](../definitions/grh_lift_ideal.md). This is the ideal $`(r)+(M_{\ell,j}:N_j)`$ of $`A_{\inf}`$, where $`M_{\ell,j}`$ is the image of the extension lattice's letter-$`j`$ standard-exponent submodule of level $`\ell`$ under the scalar extension of the projection onto $`C`$ with trivial action. The standard exponent at index $`b`$ for jump $`u`$ is $`0`$ when $`b<\ell`$ and $`-u`$ when $`b\ge\ell`$. The submodule $`N_j`$ is the image of the $`A_{\inf}`$-lattice of that trivial lattice under the letter-$`j`$ projection. The colon consists of the scalars $`x\in A_{\inf}`$ such that $`xN_j\subseteq M_{\ell,j}`$.

For every $`r\in\mathbb N`$, every letter $`i\in\mathbb F_{p^f}^{\times}`$, and every $`a,c\in\mathbb N`$, one has
```math
p^c z^{pa}\in I_{r,1}(i^p)\quad\Longleftrightarrow\quad p^c z^a\in I_{r,0}(i).
```
Here $`p`$ in the coefficient $`p^c`$ is viewed in $`A_{\inf}`$, $`pa`$ in the exponent is a product in $`\mathbb N`$, and $`i\mapsto i^p`$ is the [Frobenius permutation of the letters](../definitions/grh_letter_frob.md).

## Proof

Let $`\varphi`$ denote the Witt-vector Frobenius acting on $`A_{\inf}`$. It acts by a unital ring automorphism, so it fixes the image of $`p`$ and preserves products and natural powers. The case of one iterate of [the iterated Frobenius on the chart coordinate](grh_phi_pow_smul_z.md) gives $`\varphi(z)=z^p`$. Thus
```math
\varphi(p^c z^a)=\varphi(p)^c\varphi(z)^a=p^c(z^p)^a=p^c z^{pa},
```
where the last equality is the power-of-a-power identity.

Apply [the Frobenius transport of the level-zero lift ideal](grh_phi_pow_mem_lift_ideal_iff.md) at level $`1`$ to $`s=p^c z^a`$. It gives
```math
\varphi(s)\in I_{r,1}(i^p)\quad\Longleftrightarrow\quad s\in I_{r,0}(i).
```
Substituting the computed value of $`\varphi(s)`$ gives the claimed equivalence.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L113-L115)

```lean
lemma p_pow_mul_z_pow_mem_liftIdeal_iff : p ^ c * k.z.1 ^ (p * a) ∈ S.liftIdeal r 1
  (k.letterFrob i) ↔ p ^ c * k.z.1 ^ a ∈ S.liftIdeal r 0 i := by
    simp [← phi_pow_mem_liftIdeal_iff 1, ↓phi_pow_smul_z, ↓smul_mul', ↓smul_pow']
```
