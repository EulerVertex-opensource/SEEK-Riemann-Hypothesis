---
type: definition
title: "The Heisenberg datum on adelic space"
status: draft
depends_on: [grh_cm_type_2, grh_weil_data, grh_heisenberg_2, grh_a, grh_std_add_char, grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "adelicHeis"
  module: "Lib.Weil.Construction.AdelicHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/AdelicHeisenberg.lean"
  lines: "20-24"
  statement_hash: "395e52ac9646"
  proof_hash: "a39b30c618d4"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`j\in E`$ for its distinguished element, which satisfies $`\bar j=-j`$. Let $`I`$ be any finite index set and let $`s\colon I\to\mathbb Z^\times=\{-1,1\}`$. Put $`W=\mathbb A_E^I`$ with its additive group structure and product topology, where $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$. Write $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](grh_to_adele_2.md) using the chosen $`\Phi_w`$ at the infinite places and the usual diagonal map at the finite places. Conjugation is complex conjugation at the infinite places and the involution induced by CM conjugation on the finite adeles. On $`W`$ it acts coordinatewise.

Let $`J_{s,\mathbb A}`$ be the [standard diagonal adelic matrix](grh_std_form_2.md) whose $`i`$th diagonal entry has component $`s_i`$ at every infinite place and component $`1`$ in the finite adeles. For $`z=((z_w)_{w\mid\infty},z_f)\in\mathbb A_E`$, the [standard additive character](grh_std_add_char.md) is

```math
\psi_E(z)=\exp\!\left(-2\pi i\sum_{w\mid\infty}2\mathrm{Re}z_w\right)\psi_f(z_f),
```

where $`\psi_f(z_f)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ such that $`z_f-a`$ is integral at every finite place. The defining pairing $`\beta\colon W\times W\to\mathbb C`$ is the unit-circle value

```math
\beta(x,y)=\psi_E\!\left(\iota(j/2)\sum_{i\in I}\overline{y_i}(J_{s,\mathbb A}x)_i\right)
```

viewed as a complex number. In particular, if $`I`$ is empty, the sum is zero and the pairing is constantly $`1`$.

We write $`\mathsf H_{\mathbb A,s}`$ for the [Heisenberg datum](grh_heisenberg_2.md) on $`W`$ given by $`\beta`$. It is required that $`\beta`$ is multiplicative in each additive variable, equals $`1`$ on the diagonal, has unit modulus, and is jointly continuous. For all $`x,x',y,y'\in W`$ these identities are

```math
\begin{aligned}
\beta(x+x',y)&=\beta(x,y)\beta(x',y),\\
\beta(x,y+y')&=\beta(x,y)\beta(x,y'),\\
\beta(x,x)&=1,\\
|\beta(x,y)|&=1.
\end{aligned}
```

The continuity requirement is that $`(x,y)\mapsto\beta(x,y)`$ is continuous from $`W\times W`$ to $`\mathbb C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/AdelicHeisenberg.lean#L20-L24)

```lean
/-- The Heisenberg datum on adelic n-space with bicharacter β(x,y)=ψ(½ȷ h(y,x)), h being the
standard hermitian form of signs s. -/
noncomputable def adelicHeis E [Field E] [CMType E]
    [WeilData E] {n} [Fintype n] (s : n → ℤˣ) : Heisenberg (n → 𝔸 E) := by refine ⟨fun x y ↦
  stdAddChar E (toAdele (j / 2) * star y ⬝ᵥ stdForm E s *ᵥ x), ?_, ?_, fun x ↦
  stdAddChar_half (_ : 𝔸 E) ▸ ?_, ?_, .subtype_val (by fun_prop)⟩ <;> simp [mul_add, neg_div,
  AddChar.map_add_eq_mul, ← star_dotProduct, star_mulVec_dotProduct, Circle.norm_coe]
```
