---
type: lemma
title: "Nakayama’s lemma for the lifting ideal modulo a power of p"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lift_ideal, grh_with_exponents]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.liftIdeal_le_of_p_pow_mem"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "95-99"
  statement_hash: "cf96deb30f3e"
  proof_hash: "bdd5a7df4d0e"
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$ with residue degree $`f`$. Let $`O`$ be a coefficient datum for $`k`$ and $`S`$ a pairing side over $`O`$. Fix a level $`l\in\mathbb N`$, a letter $`i\in\mathbb F_{p^f}^\times`$, where $`\mathbb F_{p^f}`$ is the field with $`p^f`$ elements in the tilt, and $`c\in\mathbb N`$.

Write $`A=A_{\inf}=W(O^\flat)`$ and let $`\bar r`$ denote the image of $`r\in\mathbb N`$ in $`A`$. In $`W(C^\flat)\otimes_{\mathbb Z_p} C`$, where $`C`$ is the lattice of constants of $`S`$, let $`M`$ be the image of the extension lattice’s [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md) at letter $`i`$ under the Witt scalar extension of the projection onto $`C`$. The exponents are $`0`$ for $`a< l`$ and $`-u`$ for $`a\ge l`$, with $`a\in\mathbb N`$ and $`u\in\mathbb Z`$. Let $`N`$ be the image under the letter-$`i`$ projection of the $`A`$-span of $`1\otimes x`$ for $`x\in C`$. For $`r\in\mathbb N`$, the [lifting ideal](../definitions/grh_lift_ideal.md) is

```math
I_{r,l}(i)=(\bar r)+(M:N),\qquad (M:N)=\{b\in A:bN\subseteq M\}.
```

If $`\bar p^{\,c}\in I_{p^{c+1},l}(i)`$, where the first index $`p^{c+1}`$ is computed in $`\mathbb N`$, then

```math
I_{p^{c+1},l}(i)\subseteq I_{0,l}(i).
```

## Proof

Set $`I=(M:N)`$. The image of a natural number power is the power of the image, so the two lifting ideals are $`(\bar p^{\,c+1})+I`$ and $`I`$, respectively. The assumed membership gives $`b\in A`$ and $`y\in I`$ such that

```math
\bar p^{\,c}=b\bar p^{\,c+1}+y.
```

Since $`A`$ is $`\bar p`$-adically complete, the principal ideal $`(\bar p)`$ lies in the Jacobson radical of $`A`$. In particular, $`b\bar p`$ belongs to every maximal ideal of $`A`$. If $`1-b\bar p`$ belonged to a maximal ideal, that ideal would also contain $`1=(1-b\bar p)+b\bar p`$. Hence $`1-b\bar p`$ is a unit, since every nonunit in a commutative ring lies in a maximal ideal.

Rearranging the displayed equality gives $`(1-b\bar p)\bar p^{\,c}=y\in I`$. Multiplying by the inverse of $`1-b\bar p`$ shows that $`\bar p^{\,c}\in I`$. Since $`I`$ is an ideal, it contains $`\bar p\,\bar p^{\,c}=\bar p^{\,c+1}`$ and therefore the whole principal ideal $`(\bar p^{\,c+1})`$. It follows that $`(\bar p^{\,c+1})+I\subseteq I`$, as required. The argument includes $`c=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L95-L99)

```lean
/-- Nakayama step: if p^c lies in the ideal J_l(i) taken modulo p^{c+1}
(`Lift.KummerChart.PairingSide.liftIdeal`), then this ideal is contained in the ideal taken modulo
0, of the multipliers that lift constants exactly. -/
lemma liftIdeal_le_of_p_pow_mem (H : p.cast ^ c ∈ S.liftIdeal (p ^ (c + 1)) l i) :
  S.liftIdeal (p ^ (c + 1)) l i ≤ S.liftIdeal 0 l i := by
  have := smul_le_of_le_smul_of_le_jacobson_bot (N :=
    S.liftIdeal 0 l i) (fg_span_singleton (p.cast ^ c)) (IsAdicComplete.le_jacobson_bot (span {↑p}))
  simp_all [liftIdeal, span_mul_span', pow_succ', sup_comm]
```
