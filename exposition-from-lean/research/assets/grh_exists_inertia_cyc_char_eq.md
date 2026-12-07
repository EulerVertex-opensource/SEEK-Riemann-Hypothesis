---
type: lemma
title: "Prescribed values of the $\\ell$-adic cyclotomic character on inertia"
status: draft
source:
  kind: note
depends_on: [grh_valuation_comap_int_qp_bar_lt_one, lib_conjugacy_of_extended_valuations, lib_cyclotomic_prime_power_totally_ramified, grh_cyc_char_mod_eq_of_is_primitive_root, grh_cyc_char_mod_prime_pow_eq, grh_is_local_galois_of_finite]
uses_definitions: [grh_inertia_group, grh_cyc_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "exists_inertia_cycChar_eq"
  module: "Lib.Cyclotomic.Kolyvagin.ComponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/ComponentBound.lean"
  lines: "44-47"
---

## Statement

Let $`\ell`$ be a prime number, let $`B`$ be a valuation subring of the algebraic closure $`\Omega`$ of $`\mathbb{Q}`$ with $`v_B(\ell) < 1`$, and let $`a \in \mathbb{N}`$ be coprime to $`\ell`$. Then there exists an element $`\gamma`$ in the [inertia group](../definitions/grh_inertia_group.md) $`I_B \subseteq \mathrm{Gal}(\Omega/\mathbb{Q})`$ such that the $`\ell`$-adic [cyclotomic character](../definitions/grh_cyc_char.md) satisfies $`\chi_\ell(\gamma) = a`$ in $`\mathbb{Z}_\ell`$.

## Proof

Choose a $`\mathbb Q`$-embedding $`j:\Omega\hookrightarrow\overline{\mathbb Q}_\ell`$, which exists since the target is algebraically closed. Write $`\mathcal O`$ for its $`\ell`$-adic valuation ring and put $`A=j^{-1}(\mathcal O)`$. The [valuation of the prime in the pullback](grh_valuation_comap_int_qp_bar_lt_one.md) gives $`v_A(\ell)<1`$. Thus $`\ell`$ lies in the maximal ideals of both $`A`$ and $`B`$. Each maximal ideal contracts to the prime $`(\ell)`$ in $`\mathbb Z`$, so both valuation rings restrict to $`\mathbb Z_{(\ell)}`$ on $`\mathbb Q`$. Since $`\Omega/\mathbb Q`$ is normal and algebraic, [conjugacy of extensions of a valuation, part 1](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md) gives $`\sigma\in\mathrm{Gal}(\Omega/\mathbb Q)`$ with $`B=\sigma^{-1}(A)`$. Then $`e=j\circ\sigma`$ satisfies $`e^{-1}(\mathcal O)=B`$. By Galois restriction along $`e`$, there is a continuous homomorphism $`f : \mathrm{Gal}(\overline{\mathbb{Q}}_\ell / \mathbb{Q}_\ell) \to \mathrm{Gal}(\Omega/\mathbb{Q})`$ satisfying $`e(f(g) \cdot x) = g \cdot e(x)`$ for all $`g`$ and $`x`$. To prescribe the local character, fix $`n\ge1`$, put $`d=\varphi(\ell^n)`$ and choose a primitive $`\ell^n`$-th root $`\zeta`$ in $`\overline{\mathbb Q}_\ell`$. For the local valuation $`v`$, the [prime-power cyclotomic factorization](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_prime_power_totally_ramified.md) gives $`v(\zeta-1)^d=v(\ell)`$. The inertia orbit of $`\zeta-1`$ lies among the $`d`$ elements $`\xi-1`$ with $`\xi`$ primitive of order $`\ell^n`$. Write $`w`$ for the additive valuation normalized by $`w(\ell)=1`$. The valuation identity gives $`w(\zeta-1)=1/d`$. Let $`m`$ be the size of the inertia orbit and $`P`$ the product of its distinct elements. Inertia permutes the factors, so it fixes $`P`$. The field $`L=\mathbb Q_\ell(P)`$ is finite over $`\mathbb Q_\ell`$, and the open subgroup fixing $`L`$ contains inertia. By the [finite-extension theorem for a local Galois tower](grh_is_local_galois_of_finite.md) applied to this subgroup of the absolute Galois group of $`\mathbb Q_\ell`$, the ramification index of $`L/\mathbb Q_\ell`$ is one. Thus $`w`$ restricts to the normalized discrete valuation on $`L`$ and $`w(P)\in\mathbb Z`$. Every inertia element preserves $`w`$, so each factor has valuation $`1/d`$ and $`w(P)=m/d`$. Hence $`d\mid m`$. Since $`1\le m\le d`$, the orbit has size $`d`$ and fills the set. Since $`a`$ is coprime to $`\ell`$, the root $`\zeta^a`$ is primitive, so some local inertia element $`g_n`$ sends $`\zeta`$ to $`\zeta^a`$. By [evaluation on a primitive root](grh_cyc_char_mod_eq_of_is_primitive_root.md) and [reduction of the cyclotomic character](grh_cyc_char_mod_prime_pow_eq.md), $`\chi_\ell(g_n)\equiv a\pmod{\ell^n}`$. Local inertia is closed in the profinite local Galois group, hence compact. Its image under the continuous character is closed in $`\mathbb Z_\ell`$ and contains $`\lim_{n\to\infty}\chi_\ell(g_n)=a`$. Choose $`g`$ in local inertia with this value. Set $`\gamma=f(g)`$. Since $`g(\mathcal O)=\mathcal O`$ and $`e(\gamma x)=g(e(x))`$, we have $`\gamma x\in B`$ exactly when $`x\in B`$, so $`\gamma(B)=B`$. For $`0\ne y\in B`$, the condition $`y^{-1}\in B`$ is equivalent to $`e(y)^{-1}\in\mathcal O`$. Thus $`y`$ is a unit of $`B`$ exactly when $`e(y)`$ is a unit of $`\mathcal O`$, and $`e^{-1}(\mathfrak m_{\mathcal O})=\mathfrak m_B`$. For every $`x\in B`$, local inertia gives $`e(\gamma x-x)=g(e(x))-e(x)\in\mathfrak m_{\mathcal O}`$. Hence $`\gamma x-x\in\mathfrak m_B`$, so $`\gamma`$ acts trivially on $`B/\mathfrak m_B`$ and belongs to the [inertia group](../definitions/grh_inertia_group.md) $`I_B`$. The same equivariance identity applied to a primitive $`\ell^n`$-th root for each $`n\ge1`$ gives $`\chi_\ell(\gamma)\equiv\chi_\ell(g)\pmod{\ell^n}`$ for every $`n`$, hence $`\chi_\ell(\gamma)=\chi_\ell(g)=a`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/ComponentBound.lean#L44-L47)

```lean
lemma exists_inertia_cycChar_eq (h : B l < 1) (c : l.Coprime a) : ∃ γ ∈ inertiaGroup Gal(Ω/ℚ) B,
  (cycChar Ω l γ).1 = a := (exists_comap_intQpBar_eq h).rec fun e h ↦ (exists_galois_restrict _ _
  e).rec fun f k ↦ (@exists_inertia_cyclotomicGp_eq l {} _ c).imp' f fun _ ↦
  .imp (h ▸ .map k) (cycChar_eq_of_equivariant l (k _) ▸ ·)
```
