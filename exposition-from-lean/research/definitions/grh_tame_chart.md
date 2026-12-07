---
type: definition
title: "Tame Kummer chart over a group mapping to the absolute Galois group"
status: draft
depends_on: [grh_kummer_chart, grh_fixes_lambda, grh_fixes_theta_z, grh_eps_tilt]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.TameChart"
  module: "New.Lift.SparseThickLetters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/SparseThickLetters.lean"
  lines: "27-33"
  statement_hash: "5a8660779e77"
  proof_hash: "c5f1f1407bab"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon \Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. A tame Kummer chart on $`\Gamma`$ is a [Kummer chart](grh_kummer_chart.md) on $`\Gamma`$ together with additional data $`\zeta_E,s,\varpi`$ satisfying the conditions below.

The underlying chart consists of a positive natural number $`f`$, a $`\Lambda`$-algebra homomorphism $`\psi\colon\Lambda[[X]]\to A_{\inf}`$, a unit $`U\in\Lambda[[X]]^\times`$, an element $`u\in\mathcal O^\flat`$, and a natural number $`e`$. Here $`\mathcal O^\flat`$ is the inverse limit of $`\mathcal O_{\mathbb C_p}/p`$ under Frobenius, $`A_{\inf}=W(\mathcal O^\flat)`$, and $`\Lambda=W(\mathbb F_{p^f})`$ is the ring of $`p`$-typical Witt vectors of $`\mathbb F_{p^f}=\{a\in\mathcal O^\flat:a^{p^f}=a\}`$. Write $`S=\mathrm{im}(\psi)`$ and $`z=\psi(X)`$, with $`z`$ viewed in $`A_{\inf}`$ in action and multiplication formulas. The element $`z`$ is a nonunit in $`A_{\inf}`$ and equals the Teichmüller lift $`[u]`$. The element $`\psi(X^e U+p)`$ is associated to the distinguished element $`\xi`$ of $`A_{\inf}`$, meaning that it differs from $`\xi`$ by multiplication by a unit of $`A_{\inf}`$.

The Kummer chart also specifies a subgroup $`\Gamma'\le\Gamma`$ whose index is coprime to $`p`$, with the convention that an infinite index counts as zero. The subgroup $`j(\Gamma')`$ equals the set of elements of $`G_p`$ that [fix both the image](grh_fixes_theta_z.md) of $`\Lambda`$ in $`A_{\inf}`$ pointwise and the element $`\theta(z)`$, where $`\theta`$ is Fontaine's map. The subgroup $`\Gamma'`$ contains $`j^{-1}(V)`$ for some neighborhood $`V`$ of $`1`$ in $`G_p`$. For every $`\ell\in\mathbb N`$ there exists $`g\in\Gamma'`$ such that

```math
j(g)\cdot z=[\varepsilon]^\ell z,
```

where $`[\varepsilon]`$ is the Teichmüller lift of the project’s [chosen tilt element](grh_eps_tilt.md) $`\varepsilon\in\mathcal O^\flat`$.

The additional data are $`\zeta_E\in\Lambda`$, $`s\in\Gamma`$, and $`\varpi\in\overline{\mathbb Q}_p`$. They satisfy the following conditions.

- The zeroth Witt coordinate $`(\zeta_E)_0`$ of $`\zeta_E`$ is a primitive $`e`$th root of unity in $`\mathbb F_{p^f}`$. Thus its $`e`$th power is $`1`$, and if its $`n`$th power is $`1`$ for $`n\in\mathbb N`$, then $`e\mid n`$.
- For every $`k\in\mathbb N`$, the element $`j(s^k)`$ [fixes the image](grh_fixes_lambda.md) of $`\Lambda`$ in $`A_{\inf}`$ pointwise, and

  $`\displaystyle j(s^k)\cdot z=\iota(\zeta_E^k)z,`$

  where $`\iota\colon\Lambda\to A_{\inf}`$ is the structure map.
- The pair $`(j(s),0)`$ is a Weil pair. Equivalently, $`j(s)^{-1}`$ stabilizes the valuation ring of $`\overline{\mathbb Q}_p`$ and acts as the identity on its residue field.
- For every $`g\in\Gamma'`$, one has $`j(g)(\varpi)=\varpi`$, and $`\varpi^e=p`$ in $`\overline{\mathbb Q}_p`$.
- The prime $`p`$ does not divide $`e`$, and $`\Gamma'`$ is normal in $`\Gamma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/SparseThickLetters.lean#L27-L33)

```lean
/-- A tame Kummer chart: Γ' is normal, p ∤ e, j(Γ') fixes some ϖ with ϖ^e = p, and some s in
inertia has s^k z = ξ^k z, ξ ∈ Λ of order e modulo p. -/
class TameChart extends KummerChart Γ where
  (zetaE : WittFq f) (tameGen : Γ) primitive : IsPrimitiveRoot (zetaE.coeff 0) e
  tameGen_pow_smul_z k : toGp (tameGen ^ k) • chart.z.1 = ↑(zetaE ^ k) * chart.z
  (isWeilPair_tameGen : IsWeilPair (toGp tameGen) 0) fixesLambda_tameGen_pow k :
    FixesLambda f (toGp (tameGen ^ k))
  (ϖ) apply_varpi (g : Γ') : toGp g.1 ϖ = ϖ
  (varpi_pow_eq : ϖ ^ e = p) (tame : ¬p ∣ e) [normal : Γ'.Normal]
```
