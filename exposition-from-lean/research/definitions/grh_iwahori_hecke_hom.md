---
type: definition
title: "The Hecke monoid homomorphism on pro-p Iwahori fixed vectors"
status: draft
depends_on: [lib_pro_p_iwahori_gln, grh_compact_mean, lib_hecke_operator_fixed_vectors, grh_class_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "iwahoriHeckeHom"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "342-344"
  statement_hash: "096f2887ed83"
  proof_hash: "89c5279bf9f7"
uses_definitions: []
---

## Statement

Let $`n`$ be a finite linearly ordered index set and let $`F`$ be a field with a multiplicative valuation $`v`$ valued in $`\{0\}\cup\{q^m:m\in\mathbb Z\}`$, where $`q>1`$, $`0`$ is least, and the powers are ordered by their exponents. Assume the valuation ring $`\mathcal O=\{a\in F:v(a)\le 1\}`$ is compact in the valuation topology. Write $`\mathfrak m=\{a\in F:v(a)<1\}`$ for its maximal ideal. Let $`G=\mathrm{GL}_n(F)`$ and let $`\rho`$ be a smooth complex representation of $`G`$ on a vector space $`V`$. Smoothness means that each vector is fixed by every element in some neighborhood of the identity.

Let $`I(1)`$ be the pro-$`p`$ [Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md) of $`\mathrm{GL}_n(\mathcal O)`$, whose reduction modulo $`\mathfrak m`$ is upper triangular with all diagonal entries equal to $`1`$. Its fixed subspace is $`V^{I(1)}=\{x\in V:\rho(h)x=x\text{ for all }h\in I(1)\}`$. The domain is the dominant monoid

```math
T^+=\{t\in(F^\times)^n : v(t_i)\le v(t_j)\text{ whenever }i\le j\},
```

with pointwise multiplication and identity the constant family $`1`$. For $`t\in T^+`$, let $`D_t=\mathrm{diag}(t_i)_{i\in n}`$ be the diagonal matrix with entries $`t_i`$. We write $`t\mapsto U_t`$ for the Hecke monoid homomorphism $`T^+\to\mathrm{End}_{\mathbb C}(V^{I(1)})`$ whose value at $`t`$ is the restriction of $`e_{I(1)}\circ\rho(D_t)`$ to $`V^{I(1)}`$, where $`e_{I(1)}`$ is the [mean operator](grh_compact_mean.md) over $`I(1)`$. Thus it first applies the diagonal action and then takes the normalized compact mean.

Explicitly, for $`x\in V^{I(1)}`$ put $`y=\rho(D_t)x`$ and define $`f_y(a,b)=\rho(a^{-1}b)y`$ on $`I(1)\times I(1)`$. With $`K=I(1)\times I(1)`$ and $`\{1\}`$ the trivial subgroup of $`K`$, the underlying vector of $`U_t x`$ is the [class integral](grh_class_integral.md)

```math
U_t x=\int_{\{1\}\backslash K}f_y\,dg_K
       =[I(1):J_y]^{-1}\sum_{hJ_y\in I(1)/J_y}\rho(h)y,
\qquad J_y=\{h\in I(1):\rho(h)y=y\}.
```

Here the sum uses one representative of each coset $`hJ_y`$, and the rational normalization acts through the complex scalar structure. Smoothness makes $`J_y`$ open in the compact group $`I(1)`$, so the index is finite. That the averaged vector lies in $`V^{I(1)}`$ holds because the compact mean takes values in the subspace of fixed vectors. Each $`U_t`$ is complex-linear, so it preserves addition and complex scalar multiplication. As a monoid homomorphism it satisfies $`U_1=\mathrm{id}_{V^{I(1)}}`$ and $`U_{st}=U_s\circ U_t`$ for all $`s,t\in T^+`$, with composition as multiplication in the endomorphism monoid.

## Relation to the standard definition

For $`t\in T^+`$, the operator $`U_t`$ is the Hecke operator $`U_a=e_K\circ\pi(a)|_{V^K}`$ of [Hecke operators](../library/casselman_admissible_representations/definitions/lib_hecke_operator_fixed_vectors.md) $`e_K\circ\pi(a)`$ on $`K`$-fixed vectors, for the locally profinite group $`G=\mathrm{GL}_n(F)`$, the compact open subgroup $`K=I(1)`$ and $`a=D_t`$. The mean operator $`e_{I(1)}`$ is the projection $`e_K`$, written as the finite average over $`I(1)/J_y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L342-L344)

```lean
/-- The monoid homomorphism t ↦ U_t from dominant torus elements to endomorphisms of the vectors
fixed by the pro-p Iwahori subgroup. -/
def iwahoriHeckeHom : @dominantTorus n F _ _ _ →* Module.End ℂ (levelSpace ρ.ρ proIwahori) :=
    ⟨⟨fun t ↦ (compactMean .. * ρ (diagGL t)).restrict fun _ _ ↦
  compactMean_mem_levelSpace _, by aesop⟩, by aesop⟩
```
