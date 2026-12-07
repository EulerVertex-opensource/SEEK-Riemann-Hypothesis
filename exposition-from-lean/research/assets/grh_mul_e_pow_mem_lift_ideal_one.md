---
type: lemma
title: "Raising the lift ideal from level zero to level one by multiplication by a power of the chart element"
status: draft
source:
  kind: note
depends_on: [grh_mem_lift_ideal_iff, grh_frob_e_unit_zpow_mem_with_exponents, grh_frob_e_unit_pow_smul]
uses_definitions: [grh_lift_ideal, grh_with_exponents, grh_ext_lattice, grh_proj_triv, grh_letter_proj, grh_step_back, grh_frob_e_unit, grh_frob_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.mul_E_pow_mem_liftIdeal_one"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "87-90"
  statement_hash: "920e3beba7c5"
  proof_hash: "0fc3c8822e45"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, with residue degree $`f`$, coefficient data $`O`$ for $`k`$, and a pairing side $`S`$ over $`O`$, with letter-indexed finite sets of integers $`U_i`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$ for the ring of $`p`$-typical Witt vectors of the tilt of the ring of integers of $`\mathbb C_p`$. Let $`E\in A_{\inf}`$ be the image of the chart series $`X^e A+p`$, where $`A`$ is the unit series specified by $`k`$.

For a letter $`i\in\mathbb F_{p^f}^\times`$ and a level $`\ell\in\mathbb N`$, let $`M_\ell=X^{d_\ell}_i(L^{\mathrm{ext}}_S)`$ be the [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md) of the [extension jump lattice](../definitions/grh_ext_lattice.md) $`L^{\mathrm{ext}}_S`$ at $`i`$ with exponent function $`d_\ell(a,u)=0`$ for $`a<\ell`$ and $`d_\ell(a,u)=-u`$ for $`a\ge\ell`$, where $`a\in\mathbb N`$ and $`u\in\mathbb Z`$. Let $`P=1\otimes\pi_S`$ be the map from the extension's ambient tensor module to $`W(C^\flat)\otimes_{\mathbb Z_p} C`$ induced by the [projection](../definitions/grh_proj_triv.md) $`\pi_S`$, with $`C`$ the lattice of $`S`$ given the trivial action and $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$. Let $`\mathrm{pr}_i`$ be the letter-$`i`$ [projection](../definitions/grh_letter_proj.md) on this target and let $`N_i`$ be the $`A_{\inf}`$-span of the vectors $`\mathrm{pr}_i(1\otimes c)`$ for $`c\in C`$. The [lift ideal](../definitions/grh_lift_ideal.md) is

```math
I_{r,\ell}(i)=(r\cdot1_{A_{\inf}})+\{b\in A_{\inf}:bN_i\subseteq P(M_\ell)\},
```

where $`(r\cdot1_{A_{\inf}})`$ denotes the principal ideal. For $`r,n\in\mathbb N`$ and $`s\in A_{\inf}`$, assume $`s\in I_{r,0}(i)`$ and that every $`u\in U_i`$ satisfies $`u\le n`$ in $`\mathbb Z`$. Then $`sE^n\in I_{r,1}(i)`$.

## Proof

By [the criterion for membership in the lift ideal](grh_mem_lift_ideal_iff.md) at level zero, there is a single $`t\in A_{\inf}`$ such that for every $`c\in C`$ there is an $`x\in M_0`$ with $`P(x)=(s-rt)\mathrm{pr}_i(1\otimes c)`$. Here and below $`r`$ in scalar expressions denotes its image in $`A_{\inf}`$. Use $`t'=tE^n`$ as the witness for the level-one criterion and fix $`c\in C`$ with a corresponding lift $`x`$.

Apply [the shift of filtration exponents under an integer power of a Frobenius translate](grh_frob_e_unit_zpow_mem_with_exponents.md) of $`E`$ to the extension lattice with Frobenius index $`b=0`$, integer power $`m=n`$, and exponent functions $`d_0,d_1`$. The lemma requires, for every $`a\in\mathbb N`$ and every $`u`$ in the jump set of $`L^{\mathrm{ext}}_S`$ at the letter $`i^{p^{-a}}`$ $`a`$ [steps back](../definitions/grh_step_back.md) from $`i`$, that

```math
d_1(a,u)\le d_0(a,u)+\begin{cases}n,&a=0,\\0,&a>0.\end{cases}
```

The extension lattice uses the sets $`U`$ of $`S`$. At $`a=0`$ the backward step fixes $`i`$, so the inequality is $`0\le -u+n`$, which follows from $`u\le n`$. At $`a>0`$ both exponents equal $`-u`$, so the inequality is an equality. The lemma therefore puts $`\varphi^0(E)^{n}\cdot x`$ in $`M_1`$, where $`\varphi^0(E)`$ is the [unit](../definitions/grh_frob_e_unit.md) of $`W(C^\flat)`$ and $`n`$ is taken as an integer exponent. Since the exponent is nonnegative, this integer power agrees with the natural power. By [the scalar action of powers of the Frobenius unit](grh_frob_e_unit_pow_smul.md), its action on $`x`$ is scalar multiplication by $`\varphi^0(E)^n`$ in $`A_{\inf}`$, with $`\varphi^0(E)`$ the [Frobenius iterate](../definitions/grh_frob_e.md) of the chart element. The zeroth iterate of Frobenius fixes $`E`$, so $`y=E^n\cdot x`$ belongs to $`M_1`$.

The map $`P`$ is $`W(C^\flat)`$-linear and hence $`A_{\inf}`$-linear under restriction of scalars. It follows that

```math
P(y)=E^nP(x)=E^n(s-rt)\mathrm{pr}_i(1\otimes c)=(sE^n-rt')\mathrm{pr}_i(1\otimes c),
```

where the last equality uses distributivity and commutativity in $`A_{\inf}`$. This gives a level-one lift for every $`c`$ with the same $`t'`$. Applying [the criterion](grh_mem_lift_ideal_iff.md) at level one yields $`sE^n\in I_{r,1}(i)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L87-L90)

```lean
lemma mul_E_pow_mem_liftIdeal_one (H : s ∈ S.liftIdeal r 0 i) (hn : ∀ u ∈ S.U i, u ≤ n) :
    s * k.E ^ n ∈ S.liftIdeal r 1 i := mem_liftIdeal_iff.2 ((mem_liftIdeal_iff.1 H).imp' (· * _ ^ n)
  fun _ ↦ forall_imp fun _ ⟨_, s, q⟩ ↦ ⟨_, frobEUnit_zpow_mem_withExponents 0 n s
  (by rintro ⟨⟩ <;> simp_all), by simp [*, frobEUnit_pow_smul]; module⟩)
```
