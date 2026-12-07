---
type: lemma
title: "Schrödinger invariance of the integral box indicator after semicharacter correction"
status: draft
source:
  kind: note
depends_on: [grh_psi0_congr]
uses_definitions: [grh_schrodinger_act, grh_trace_one_adele, grh_weil_data, grh_std_lattice_psi0, grh_semichar, grh_integral_box_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schrodingerAct_boxIndicator"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "188-194"
  statement_hash: "850460f532ad"
  proof_hash: "f42c82fa0c1c"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and let $`n`$ be a finite index set. Let $`S`$ be a set of finite places of $`E`$ with $`S\cap\bar S=\varnothing`$, where $`\bar S`$ is its conjugate under the CM involution. Equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`A=\mathbb A_{E,f}`$ for the finite adele ring and $`\widehat{\mathcal O}_E`$ for its subring of everywhere integral adeles. For a set $`T`$ of finite places, let $`e_T\in A`$ be the idempotent adele, with component $`1`$ on $`T`$ and $`0`$ elsewhere. Let $`\Lambda_T\subseteq A^n`$ be the integral box, the additive subgroup of vectors integral at every place in $`T`$, and let $`\mathbf 1_{\Lambda_T}\colon A^n\to\mathbb C`$ be its indicator.

Write $`H(u,v)=\sum_{i\in n}\bar u_i v_i`$, let $`\tau_{\mathcal W}`$ be the [finite adele](../definitions/grh_trace_one_adele.md) of $`(1-j^{-1})/2`$, and let $`\psi_0(a)=\psi_f(j\alpha\bar\alpha a)`$ be the [additive character](../definitions/grh_std_lattice_psi0.md) of the Weil data, where $`j`$ and $`\alpha`$ come from the Weil data and $`\psi_f`$ is the standard finite adelic additive character. Use the [semicharacter](../definitions/grh_semichar.md) $`\mathrm{sc}(z)=\psi_0(\tau_{\mathcal W}H(z,z)/2)`$ and the [Schrödinger operator](../definitions/grh_schrodinger_act.md) given by

```math
(\sigma_S(y)F)(x)=\psi_0\!\left(\tfrac12 H(y,e_S(2x+y))\right)F(x+y)
```

for $`F\colon A^n\to\mathbb C`$. Then for every $`y\in \Lambda_{S\cup\bar S}`$, the following equality holds as functions on $`A^n`$, with pointwise scalar multiplication on the left.

```math
\mathrm{sc}(e_{S\cup\bar S}y)\,\sigma_S(y)\mathbf 1_{\Lambda_S}=\mathbf 1_{\Lambda_S}.
```

## Proof

Put $`T=S\cup\bar S`$. Since CM conjugation on $`A`$ carries each finite place to its conjugate place, $`\bar e_S=e_{\bar S}`$. Because $`S\cap\bar S=\varnothing`$, the idempotents satisfy $`e_S^2=e_S`$, $`\bar e_S^2=\bar e_S`$, $`e_S\bar e_S=0`$, and $`e_T=e_S+\bar e_S`$; in particular, $`\bar e_T=e_T`$ and $`e_S e_T=e_S`$.

By hypothesis $`y\in\Lambda_T`$, so $`e_T y\in\widehat{\mathcal O}_E^n`$. Since $`e_S\in\widehat{\mathcal O}_E`$, we have $`e_S y=e_S(e_T y)\in\widehat{\mathcal O}_E^n`$, hence $`y\in\Lambda_S`$. Because $`\Lambda_S`$ is an additive subgroup of $`A^n`$, for any $`x\in A^n`$ we have $`x+y\in\Lambda_S`$ if and only if $`x\in\Lambda_S`$. Thus for $`x\notin\Lambda_S`$, both $`\mathbf 1_{\Lambda_S}(x+y)`$ and $`\mathbf 1_{\Lambda_S}(x)`$ vanish, and both sides of the claimed equality are $`0`$ at $`x`$.

Now let $`x\in\Lambda_S`$, so that $`e_S x\in\widehat{\mathcal O}_E^n`$ and $`\mathbf 1_{\Lambda_S}(x+y)=\mathbf 1_{\Lambda_S}(x)=1`$. Put $`\tau=\tau_{\mathcal W}`$. Since $`\psi_0`$ is an additive character, the value of the left-hand side at $`x`$ is $`\psi_0(a)`$, where

```math
a=\tfrac12\tau H(e_T y,e_T y)+\tfrac12 H\bigl(y,e_S(2x+y)\bigr),
```

and we must show that $`\psi_0(a)=1=\psi_0(0)`$. Set $`h=H(y,e_S y)=e_S H(y,y)`$ and $`t=\tfrac12\bar\tau h`$. Because CM conjugation is a ring involution on the commutative ring $`A`$, we have $`\overline{H(y,y)}=H(y,y)`$ and therefore $`\bar h=\bar e_S H(y,y)`$. Using $`\bar e_T=e_T`$ and $`e_T^2=(e_S+\bar e_S)^2=e_S+\bar e_S`$, we obtain

```math
H(e_T y,e_T y)=\bar e_T e_T H(y,y)=(e_S+\bar e_S)H(y,y)=h+\bar h.
```

From the [Weil data](../definitions/grh_weil_data.md) relation $`\bar j=-j`$, the [trace-one adele](../definitions/grh_trace_one_adele.md) satisfies $`\tau+\bar\tau=1`$. Moreover, $`\tfrac12`$ (the diagonal image of $`2^{-1}\in E`$) satisfies $`2\cdot\tfrac12=1`$ and $`\overline{\tfrac12}=\tfrac12`$, so $`\bar t=\tfrac12\tau\bar h`$. Expanding $`a`$ therefore yields

```math
a=\tfrac12\tau(h+\bar h)+H(y,e_S x)+\tfrac12 h
=\tfrac12\tau h+\tfrac12\tau\bar h+H(y,e_S x)+\tfrac12(\tau+\bar\tau)h
=0+(t+\bar t)+o,
```

where $`o=H(y,e_S x)+\tau h`$.

It remains to check that $`o\in\widehat{\mathcal O}_E`$. Using $`\bar e_T=e_T`$ and $`e_T e_S=e_S`$, we rewrite

```math
o=H(y,e_S x)+\tau H(y,e_S y)=H(e_T y,\,e_S x+\tau e_S y).
```

By the [Weil data](../definitions/grh_weil_data.md), $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$, so $`\tau\in\widehat{\mathcal O}_E`$. Combined with $`e_S x\in\widehat{\mathcal O}_E^n`$ and $`e_S y\in\widehat{\mathcal O}_E^n`$, this gives $`e_S x+\tau e_S y\in\widehat{\mathcal O}_E^n`$. Since also $`e_T y\in\widehat{\mathcal O}_E^n`$ and $`\widehat{\mathcal O}_E`$ is a subring of $`A`$ closed under CM conjugation, it follows that $`o\in\widehat{\mathcal O}_E`$. Applying [invariance of the finite adelic character under integral adeles and conjugate sums](grh_psi0_congr.md) with $`b=0`$ and the elements $`t`$ and $`o`$ above yields $`\psi_0(a)=\psi_0(0)=1`$, completing the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L188-L194)

```lean
lemma schrodingerAct_boxIndicator {y} (hy : y ∈ integralBox n S.conjClosure) :
  semichar (idem S.conjClosure • y) • schrodingerAct S y (boxIndicator n S) = boxIndicator n S := by
  have := smul_mem_stdLattice (idem_mem_Ô S) hy
  simp_all [integralBox, add_mem_cancel_right, semichar, ← map_add_eq_mul, ite_eq_iff']
  exact fun _ h ↦ (psi₀ E).2 ▸ psi₀_congr
    (star stdLattice.traceOneAdele * half * idem S ^ 2 * star y ⬝ᵥ y) (dot_mem (add_mem h
    (smul_mem_stdLattice traceOneAdele_mem this)) hy) (by simp; grind [star_dotProduct])
```
