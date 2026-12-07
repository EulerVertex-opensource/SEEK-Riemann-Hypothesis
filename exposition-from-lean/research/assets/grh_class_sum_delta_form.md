---
type: lemma
title: "Class sum of a delta form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_class_sum, grh_delta_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "classSum_deltaForm"
  module: "Lib.Adelic.CuspForms.DeltaForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/DeltaForms.lean"
  lines: "122-127"
  statement_hash: "05e8b3c723f1"
  proof_hash: "d6f4ee6e8104"
---

## Statement

Let $`G`$ be a topological group, $`\Gamma`$ a group, $`K\le G`$ a subgroup, and $`W`$ a complex vector space. Let $`e\colon\Gamma\to G`$ be an injective group homomorphism, let $`\rho`$ be a complex linear representation of $`\Gamma`$ on $`W`$, and let $`\chi\colon K\to(\mathbb C,\cdot,1)`$ be a monoid homomorphism that equals $`1`$ on a neighborhood of the identity in $`K`$ with its induced topology. Put $`E=e(\Gamma)`$. Assume $`K`$ is open and compact in $`G`$, the double-coset set $`E\backslash G/K`$ is finite, and $`E\cap gKg^{-1}`$ is finite for every $`g\in G`$.

Let $`L=(L_g)_{g\in G}`$ be a family of additive maps $`L_g\colon W\to\mathbb C`$. Fix $`x\in G`$ and $`v\in W`$. Suppose that for every $`\gamma\in\Gamma`$ and every $`k\in K`$,

```math
L_{e(\gamma)xk}\bigl(\chi(k)\,\rho(\gamma)v\bigr)=L_x(v).
```

The underlying function of the [delta form](../definitions/grh_delta_form.md) $`\delta_x(v)`$, formed with $`e`$, $`\rho`$, and $`\chi`$, is given by

```math
\delta_x(v)(y)=\sum_{\substack{\gamma\in\Gamma\\x^{-1}e(\gamma)y\in K}}\chi\bigl(x^{-1}e(\gamma)y\bigr)\,\rho(\gamma^{-1})v,
```

where the index set is finite, the argument of $`\chi`$ is viewed as an element of $`K`$, and the empty sum is zero. For a fixed representative $`g_c`$ of each double coset $`c`$, the [stabilizer-weighted class sum](../definitions/grh_class_sum.md) satisfies

```math
\Sigma_{E\backslash G/K}\bigl(g\mapsto L_g(\delta_x(v)(g))\bigr)
=\sum_{c\in E\backslash G/K}\frac{L_{g_c}(\delta_x(v)(g_c))}{|E\cap g_cKg_c^{-1}|}
=L_x(v).
```

## Proof

For each $`y\in G`$, let $`S_{x,y}=\{\gamma\in\Gamma\mid x^{-1}e(\gamma)y\in K\}`$. If $`\gamma\in S_{x,y}`$, then setting $`k=x^{-1}e(\gamma)y\in K`$ gives $`e(\gamma^{-1})xk=e(\gamma)^{-1}x(x^{-1}e(\gamma)y)=y`$, so $`y\in ExK`$. In particular, if $`y\notin ExK`$, then $`S_{x,y}=\emptyset`$.

Suppose instead that $`y\in ExK`$, and write $`y=e(\eta)xk_0`$ with $`\eta\in\Gamma`$ and $`k_0\in K`$. For every $`\gamma\in\Gamma`$,

```math
x^{-1}e(\gamma)y=x^{-1}e(\gamma)e(\eta)xk_0=\bigl(x^{-1}e(\gamma\eta)x\bigr)k_0.
```

Because $`k_0\in K`$ and $`K`$ is a subgroup of $`G`$, right multiplication by $`k_0`$ preserves membership in $`K`$, so $`x^{-1}e(\gamma)y\in K`$ if and only if $`x^{-1}e(\gamma\eta)x\in K`$, equivalently $`e(\gamma\eta)\in E\cap xKx^{-1}`$ (as $`e(\gamma\eta)\in E`$ automatically). Right translation $`\gamma\mapsto\gamma\eta`$ is a bijection on $`\Gamma`$ and $`e\colon\Gamma\to E`$ is bijective by injectivity of $`e`$, so their composite $`\gamma\mapsto e(\gamma\eta)`$ is a bijection from $`\Gamma`$ onto $`E`$ that restricts to a bijection from $`S_{x,y}`$ onto $`E\cap xKx^{-1}`$. Hence $`S_{x,y}`$ is finite of cardinality $`|S_{x,y}|=|E\cap xKx^{-1}|`$. Moreover, since $`k_0\in K`$ gives $`yKy^{-1}=e(\eta)(xKx^{-1})e(\eta)^{-1}`$ and $`e(\eta)\in E`$, conjugation $`h\mapsto e(\eta)he(\eta)^{-1}`$ preserves $`E`$ and maps $`xKx^{-1}`$ onto $`yKy^{-1}`$, restricting to a bijection from $`E\cap xKx^{-1}`$ onto $`E\cap yKy^{-1}`$. Thus $`|E\cap yKy^{-1}|=|E\cap xKx^{-1}|`$, and this finite cardinality is positive because the identity element of $`G`$ lies in $`E\cap xKx^{-1}`$.

For any $`y\in G`$ and any $`\gamma\in S_{x,y}`$, with $`k=x^{-1}e(\gamma)y\in K`$ we have $`e(\gamma^{-1})xk=y`$, so the hypothesis applied to $`\gamma^{-1}`$ and $`k`$ gives

```math
L_y\bigl(\chi(x^{-1}e(\gamma)y)\,\rho(\gamma^{-1})v\bigr)=L_{e(\gamma^{-1})xk}\bigl(\chi(k)\,\rho(\gamma^{-1})v\bigr)=L_x(v).
```

Since $`L_y`$ is an additive homomorphism, it preserves finite sums (including the empty sum), whence $`L_y(\delta_x(v)(y))=|S_{x,y}|\,L_x(v)`$. Therefore $`L_y(\delta_x(v)(y))`$ equals $`|E\cap xKx^{-1}|\,L_x(v)`$ if $`y\in ExK`$ and $`0`$ if $`y\notin ExK`$.

Because $`E\backslash G/K`$ and every stabilizer $`E\cap g_cKg_c^{-1}`$ are finite (and nonempty, containing the identity), the stabilizer-weighted class sum equals the finite sum $`\sum_{c\in E\backslash G/K}L_{g_c}(\delta_x(v)(g_c))/|E\cap g_cKg_c^{-1}|`$. For every double coset $`c\neq ExK`$, its representative $`g_c`$ lies in $`c`$ and therefore outside $`ExK`$, so its summand vanishes. Only the double coset $`c_0=ExK`$ remains; its representative $`g_{c_0}`$ lies in $`ExK`$, so $`|E\cap g_{c_0}Kg_{c_0}^{-1}|=|E\cap xKx^{-1}|>0`$ and

```math
\Sigma_{E\backslash G/K}\bigl(g\mapsto L_g(\delta_x(v)(g))\bigr)
=\frac{|E\cap xKx^{-1}|\,L_x(v)}{|E\cap g_{c_0}Kg_{c_0}^{-1}|}
=L_x(v).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/DeltaForms.lean#L122-L127)

```lean
/-- Let e be injective and `HasFiniteType` hold. If additive maps L(g): W → ℂ satisfy
L(e(γ)xk)(χ(k)ρ(γ)v) = L(x)(v) for all γ, k, the class sum of g ↦ L(g)(δ(g)) is L(x)(v),
where δ is `deltaForm` at x, v. -/
lemma classSum_deltaForm (L : G → W →+ ℂ) {x v} (hL : ∀ γ (k : K), L (e γ * x * k) (χ k • ρ γ v) =
  L x v) : classSum e.range K (fun g ↦ L g ((deltaForm e ρ χ x v).1.1 g)) = L x v := by
  have t y γ := (hL γ⁻¹ ⟨x⁻¹ * e γ * y, ·⟩)
  simp_all [-Nat.card_eq_fintype_card, Rat.smul_def]
  rw [sum_eq_single (DoubleCoset.mk _ _ x), sum_eq_card_nsmul (b := L x v), inv_mul_eq_iff_eq_mul₀
    (by simp)] <;> grind [card_classAut_out, DoubleCoset.out_eq', sum_eq_zero]
```
