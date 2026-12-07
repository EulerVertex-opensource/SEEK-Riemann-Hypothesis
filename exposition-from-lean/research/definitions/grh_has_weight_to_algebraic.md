---
type: definition
title: "Algebraic Hecke character attached to a weighted norm-one character"
status: draft
depends_on: [lib_algebraic_hecke_character, lib_base_change_u1_gl1, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar.HasWeight.toAlgebraic"
  module: "Lib.ClassField.HeckeL.AutCharLFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/AutCharLFunction.lean"
  lines: "88-91"
  statement_hash: "22f788b0b14f"
  proof_hash: "293a4b4b9afb"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for the adeles and finite adeles of $`E`$, and write $`x\mapsto\bar x`$ for CM conjugation and its induced action on the adeles.

Let $`\nu`$ be a continuous circle-valued character of the group $`\{u\in\mathbb A_E^\times:u\bar u=1\}`$, trivial on its diagonal points from $`E`$. Let $`e`$ be an integer-valued function on the infinite places, and for each finite place $`v`$ let $`\psi_v`$ be a multiplicative character of the residue field $`k_v`$ of $`E_v`$, viewed as complex-valued and extended by zero at zero. Assume $`\nu`$ has weight $`e`$ and tame part $`(\psi_v)_v`$. This means that $`\psi_v`$ is trivial for all but finitely many $`v`$ and that for every norm-one adele $`u`$ whose finite part is integral,

```math
\nu(u)=\left(\prod_{w\mid\infty}u_w^{e(w)}\right)\prod_{v\nmid\infty}^{\mathrm f}\psi_v(u_v\bmod v),
```

where the superscript $`\mathrm f`$ denotes the finite-support product.

Equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. In particular, $`E`$ contains a primitive root of unity of order $`5040`$, and the data include an element $`\delta\in E`$ and a finite idele $`\alpha`$ with $`\bar\delta=-\delta`$, $`\mathrm{Im}\Phi_w(\delta)>0`$ for every infinite place $`w`$, and $`(1-\delta^{-1})/2`$ integral over $`\mathbb Z`$. At each finite place $`v`$, the multiplicative valuation of $`(\delta\alpha\bar\alpha)_v`$ equals $`\mathrm{exp}(\mathrm{mult}_v(\mathfrak D_{E/\mathbb Q}))`$, where $`\mathrm{exp}`$ is the value-group map used in the valuation and $`\mathfrak D_{E/\mathbb Q}`$ is the different ideal. The splitting character $`\upsilon`$ in the Weil data is a continuous circle-valued character of $`\mathbb A_E^\times`$, trivial on principal ideles. It satisfies $`\upsilon(\bar y)=\upsilon(y)^{-1}`$ and equals $`\prod_{w\mid\infty}y_w/|y_w|`$ when every finite component of $`y`$ is a local unit. At each finite place fixed by conjugation, $`\upsilon`$ takes the value $`-1`$ on the idele given by the chosen uniformizer at that place and $`1`$ in the other components.

For integers $`k`$ and $`j`$, in that order, we write $`\nu^{\mathrm{alg}}_{k,j}`$ for the algebraic Hecke character $`(\theta,m)`$ defined as follows. For a finite idele $`x\in\mathbb A_{E,f}^\times`$, put $`y=(1,x)\in\mathbb A_E^\times`$ and let $`\lvert x\rvert_{\mathbb A_f}`$ denote the adelic absolute value of $`y`$, the absolute value of the finite idele $`x`$. The finite character $`\theta:\mathbb A_{E,f}^\times\to\mathbb C^\times`$ is

```math
\theta(x)=\nu(y/\bar y)\,\upsilon(y)^{-k}\bigl(\sqrt{\lvert x\rvert_{\mathbb A_f}}\bigr)^{2j-k}.
```

The square root is positive real and is viewed as a complex unit. All powers in this formula have integer exponents. The infinity type $`m`$ is the integer-valued function on embeddings $`E\hookrightarrow\mathbb C`$ given, for each infinite place $`w`$, by

```math
m(\Phi_w)=j+e(w)-k,\qquad m(\overline{\Phi_w})=j-e(w),
```

where $`\overline{\Phi_w}`$ is the complex-conjugate embedding. As an element of $`\mathrm{Hecke}^{\mathrm{alg}}(E)`$, the [algebraic Hecke characters](../library/schappacher_periods_hecke_characters/definitions/lib_algebraic_hecke_character.md) of $`E`$, the pair satisfies the conditions that $`\ker\theta`$ is open in $`\mathbb A_{E,f}^\times`$ and that for every $`a\in E^\times`$,

```math
\theta(a_f)=\prod_{\sigma:E\hookrightarrow\mathbb C}\sigma(a)^{-m(\sigma)},
```

where $`a_f`$ is the principal finite idele of $`a`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeL/AutCharLFunction.lean#L88-L91)

```lean
/-- For a character ν of U(1) of weight e, the algebraic Hecke character ν(x/x̄) υ(x)^{−k}
|x|^{j−k/2}, of infinity type j + e − k on the CM type, j − e on its conjugate. -/
def toAlgebraic := IsHeckeOfType.toAlgebraic (m := fun σ ↦ j + ite (σ = Φ (.mk σ)) (e (.mk σ) - k)
  (-e (.mk σ))) (k := 2 * j - k) (by simp; lia) ((ν.baseChange * (υ ^ k)⁻¹).isHeckeOfType_finPart
  fun z ↦ by cases k <;> simp [h.baseChange_apply_inf, field, upsilon_eq_prod_mul_of_v_eq 1,
  two_mul, zpow_add₀, zpow_sub₀, (z.isUnit.apply _).ne_zero, prod_pow])
```
