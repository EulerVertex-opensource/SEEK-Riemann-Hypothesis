---
type: lemma
title: "Tameness of inverse twisted characters and the one-square height bound"
status: draft
source:
  kind: note
depends_on: [grh_is_tame_for_of_has_weight, grh_twist_one_spec, grh_places_modulus_eq_union, grh_is_tame_for_inv, grh_lower_point, grh_height_le_pow_2, grh_height_le_prod, grh_l_ne_zero, grh_level_norm_mem_and_not_mem_of_mem_q, grh_height_le_mono]
uses_definitions: [grh_data_pair, grh_lift_index, grh_m_fold_twist, grh_is_tame_for, grh_data_u1d52a, grh_char_of_tame_part, grh_l_value_prod, grh_costs_squares, grh_m_fold_twist_pow_twist, grh_is_fit_family, grh_height_le, grh_data_x_2, grh_prime_padic_iso, grh_formalization_conventions, grh_is_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_isTameFor_costsSquares_one"
  module: "New.Exchange.CostOfSquares"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CostOfSquares.lean"
  lines: "54-63"
  statement_hash: "421dba5b576d"
  proof_hash: "01ba9a52382b"
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ an admissible datum over $`P`$. Write $`E`$ for the CM field of $`D`$, let $`S_0`$ be the set of chosen finite places of $`E`$, and let $`M`$ be the product of their prime ideals. Let $`p\in\mathrm{Pair}`$ be an [automorphic character and index pair](../definitions/grh_data_pair.md) of $`D`$ with character $`\nu`$, weight $`-a`$ with $`a(v)=c_p(v)\in\mathbb N`$ at each infinite place $`v`$, where $`c_p`$ is the weight datum of $`p`$, tame part $`\psi`$, and point $`z\in\mathbb N`$. Assume that $`\psi_w\ne 1`$ if and only if $`w\in S_0`$. Let $`e\in\mathbb N`$ be nonzero, and let $`n\in\mathbb N`$ satisfy $`1\le n\le m`$, where $`m`$ is the number of theta lifts of $`D`$.

For each $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$, write $`\chi_\vartheta`$ for its automorphic character, $`\eta_\vartheta`$ for its tame part, and $`Q_\vartheta`$ for its finite set of places. Set $`\mathfrak m_\vartheta=M^e\prod_{w\in Q_\vartheta}\mathfrak p_w`$, where $`\mathfrak p_w`$ is the prime ideal corresponding to $`w`$, and let $`S_\vartheta`$ be the set of finite places dividing $`\mathfrak m_\vartheta`$. Write $`\mu_\vartheta=(\nu\chi_\vartheta^n)^{-1}`$. Then both of the following hold.

1. For every $`\vartheta`$, the character $`\mu_\vartheta`$ is [tame](../definitions/grh_is_tame_for.md) for $`\mathfrak m_\vartheta`$ with integer weight $`v\mapsto a(v)`$ and residue-ring character $`\bigl(\prod_{w\mid\mathfrak m_\vartheta}(\psi\eta_\vartheta^n)_w\bigr)^{-1}`$, the inverse of the [character attached to the tame part](../definitions/grh_char_of_tame_part.md). Here tameness requires $`S_\vartheta`$ to be nonempty and a tame part for the specified character and weight to be nontrivial exactly on $`S_\vartheta`$, with the specified residue-ring character obtained by multiplying its local characters after reduction from $`\mathcal O_E/\mathfrak m_\vartheta`$.
2. For every function $`c:\mathrm{Twist}^{(m)}\to\mathbb C`$ and every $`C\in\mathbb R`$, if for every $`\vartheta`$ one has

   $`\displaystyle |c(\vartheta)|^2=C\,\mathcal L(S_\vartheta,\mu_\vartheta,z),`$

   then $`c`$ [costs](../definitions/grh_costs_squares.md) $`1`$ square. Explicitly, for every family $`\theta:\mathcal I\to\mathrm{Twist}^{(m)}`$ that is a [fit family](../definitions/grh_is_fit_family.md), the complex-valued family

   $`\displaystyle \iota\longmapsto \bigl(|c(\theta(\iota))/c(1)|^2\bigr)^{-1}`$

   has [height at most](../definitions/grh_height_le.md) $`2t\,x^{999}`$. Here $`1`$ is the trivial twist, $`t=5r`$ for the row rank $`r`$ of $`D`$, $`x=\exp(\log x)`$ is the [scale](../definitions/grh_data_x_2.md) $`x`$ of $`D`$, and division and inversion take the value zero at zero, so $`u/0=0`$ and $`0^{-1}=0`$.

For the finite sets $`S`$ occurring here, $`\mathcal L(S,\mu,z)`$ is the [norm-weighted product of squared partial Hecke](../definitions/grh_l_value_prod.md) $`L`$-values, the real number

```math
\left(\prod_{w\in S}q_w\right)^{z^2}\prod_{j=1}^{z}|L_S(j,\mu)|^2,
```

where $`q_w`$ is the residue-field cardinality and $`L_S(j,\mu)`$ is the value at $`j`$ of the partial Hecke $`L`$-function attached to $`x\mapsto\mu(x/\overline{x})`$, with Euler factors omitted at $`S\cup\overline S`$. An index in the set $`\mathcal I`$ of [prime and isomorphism pairs](../definitions/grh_prime_padic_iso.md) consists of a prime $`\ell`$ and a field isomorphism $`\varphi:\mathbb C\simeq\overline{\mathbb Q}_\ell`$.

## Proof

Fix $`\vartheta`$. Its [power twist](../definitions/grh_m_fold_twist_pow_twist.md) $`\vartheta_n=\vartheta^n`$ has character $`\chi_\vartheta^n`$, tame part $`\eta_\vartheta^n`$, and the same set $`Q_\vartheta`$, by its definition and that of the powers of a tame character. It is a twist because the defining power condition makes $`\eta_{\vartheta,w}^n`$ nontrivial at every $`w\in Q_\vartheta`$. Its weight is zero. Hence $`\nu\chi_\vartheta^n`$ has weight $`-a`$ and tame part $`\psi\eta_\vartheta^n`$, since weights add and tame parts multiply under products of characters. The modulus of $`\vartheta_n`$ at exponent $`e`$ is $`\mathfrak m_\vartheta`$, since the power leaves the place set unchanged. Apply the [tameness at the modulus of a twist](grh_is_tame_for_of_has_weight.md) to $`\vartheta_n`$, using $`e\ne0`$ and the assumed support condition on $`\psi`$. This gives tameness of the product character with residue-ring character $`\prod_{w\mid\mathfrak m_\vartheta}(\psi\eta_\vartheta^n)_w`$. [Inverting tame characters inverts both characters and negates the weight pointwise](grh_is_tame_for_inv.md), which gives the first conclusion.

For the second conclusion, fix $`c`$ and $`C`$ satisfying the norm identity and fix a fit family $`\theta`$. For $`j\in\{1,\ldots,z\}`$, let $`p_j=p_{\le j}`$ be the pair with lowered point. [The clamping in the definition](grh_lower_point.md) of $`p_{\le j}`$ leaves its point equal to $`j`$ and preserves its tame part, so $`p_j`$ satisfies the same ramification condition as $`p`$. Put $`\tau_\iota=\theta(\iota)^n`$ and let $`r_j(\iota)`$ be the ratio attached to $`p_j`$, $`\tau_\iota`$ and the unit $`1\in\mathbb Z^\times`$, as in the definition of a fit family. The height condition in the definition of a fit family shows that $`r_j^{-1}`$ has height at most $`x^{999}`$ for every such $`j`$. Applying the [height bound for a natural power](grh_height_le_pow_2.md) to each of these families with exponent $`2`$ and [the additivity of height bounds under finite products](grh_height_le_prod.md) to the finite product shows that

```math
U(\iota)=\prod_{j=1}^{z}(r_j(\iota)^{-1})^2
```

has height at most $`2z\,x^{999}`$. The bound is at most $`2t\,x^{999}`$ because $`z\le t`$ by the requirements on the pair $`p`$ and $`x=\exp(\log x)>0`$.

Let $`B=\mathcal L(S_0,\nu^{-1},z)`$. Since $`e\ne0`$, the [description of the finite prime divisors of the tame level modulus](grh_places_modulus_eq_union.md) gives $`S_\vartheta=S_0\cup Q_\vartheta`$ for every twist. By [the description of the trivial twist](grh_twist_one_spec.md), its character is trivial and its place set is empty. Thus $`S_1=S_0`$, $`\mu_1=\nu^{-1}`$, and the norm identity at $`1`$ gives $`A:=|c(1)|^2=CB`$.

Fix $`\iota=(\ell,\sigma)`$ and write $`Q=Q_{\theta(\iota)}`$, $`N_\iota=\prod_{w\in Q}q_w`$, and $`A_\iota=|c(\theta(\iota))|^2`$. The target entry is $`Y(\iota)=A/A_\iota`$ by multiplicativity of the norm and items 1–2 of the [total-function conventions](../definitions/grh_formalization_conventions.md). If $`Y(\iota)=0`$, then $`|\sigma(Y(\iota))|_\ell=0\le |\sigma(U(\iota))|_\ell`$. Suppose henceforth that $`Y(\iota)\ne0`$, so both $`A`$ and $`A_\iota`$ are nonzero.

For $`1\le j\le z`$, the denominator of $`r_j(\iota)`$ is $`|L_{S_0}(j,\nu^{-1})|`$. The inverse character has weight $`a`$, with $`a(v)\ge z\ge1`$ at every infinite place by the pair conditions. The twisted inverse has the same weight since $`\tau_\iota`$ has weight zero. Thus [nonvanishing of partial Hecke](grh_l_ne_zero.md) $`L`$-values applies to both characters at $`j\ge1`$, with the finite sets $`S_0`$ and $`S_0\cup Q`$, respectively. Multiplying the squared ratio by its squared denominator therefore gives

```math
|L_{S_0}(j,\nu^{-1})|^2 r_j(\iota)^2
=|L_{S_0\cup Q}(j,\mu_{\theta(\iota)})|^2.
```

The power twist $`\tau_\iota`$ has place set $`Q`$. For each $`w\in Q`$, the [exclusion of the conjugate level element at tame places](grh_level_norm_mem_and_not_mem_of_mem_q.md) gives $`\overline{\pi_G}\notin\mathfrak p_w`$, so $`w`$ is not a [chosen place](../definitions/grh_is_chosen.md). Hence $`S_0`$ and $`Q`$ are disjoint, and the product of residue-field cardinalities over their union is $`N_\iota\prod_{w\in S_0}q_w`$. Raising this equality to $`z^2`$ and multiplying the preceding identities over $`j`$ gives, with $`R_\iota=\prod_{j=1}^z r_j(\iota)^2`$ and real values viewed in $`\mathbb C`$,

```math
\mathcal L(S_{\theta(\iota)},\mu_{\theta(\iota)},z)=N_\iota^{z^2}B R_\iota.
```

Multiplication by $`C`$ and the identity $`CB=A`$ give $`A_\iota=N_\iota^{z^2}A R_\iota`$. Since $`A`$ and $`A_\iota`$ are nonzero, division gives

```math
Y(\iota)=N_\iota^{-z^2}R_\iota^{-1}=N_\iota^{-z^2}U(\iota).
```

Fit-family coprimality gives $`\gcd(\ell,N_\iota)=1`$, so $`|N_\iota|_\ell=1`$ and $`|\sigma(Y(\iota))|_\ell=|\sigma(U(\iota))|_\ell`$. Together with the zero case, this gives local domination at every index. By [monotonicity of the height bound](grh_height_le_mono.md), the same witnesses that bound $`U`$ by $`2z\,x^{999}`$ therefore bound $`Y`$ by $`2t\,x^{999}`$, since $`z\le t`$. Since the fit family was arbitrary, $`c`$ costs $`1`$ square.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CostOfSquares.lean#L54-L63)

```lean
/-- Let (ν, z) be a pair ramified exactly at the chosen places, e ≥ 1, 1 ≤ n ≤ m. Each (νϑⁿ)⁻¹
is tame for the modulus 𝔪 = M^e Q(ϑ) (`Data.𝔪`), and every c with |c(ϑ)|² = C·Π(z) (`lValueProd`)
costs one square (`Data.CostsSquares`). -/
lemma exists_isTameFor_costsSquares_one (p : D.Pair) (r : p.IsRamified) e [NeZero e] (n :
  D.LiftIndex) : (∀ ϑ : D.MFoldTwist, IsTameFor (D.𝔪 ϑ e)
  (p.ν * ϑ.toAutChar ^ n.1)⁻¹ (p.c ·) (charOfTamePart _ (p.ψ * ϑ.ψ ^ n.1))⁻¹) ∧ ∀ {c C}, (∀ ϑ :
  D.MFoldTwist, ‖c ϑ‖ ^ 2 = C * lValueProd (D.𝔪 ϑ e).places (p.ν * ϑ.toAutChar ^ n.1)⁻¹ p.z) →
  D.CostsSquares 1 c := ⟨fun ϑ ↦ by simpa [Pi.neg_def] using! (isTameFor_of_hasWeight
  _ (p.hasWeight.mul (ϑ.powTwist n).hasWeight) r).inv, fun h θ o ↦ o.heightLe_of_eq_zpow_mul
  (.prod (s := Icc 1 p.z) fun _ _ ↦ (o.height_le n (p.lowerPoint _) 1 r).pow 2) (by simp [field,
  p.7.2]) fun ι _ ↦ ⟨-p.z ^ 2, have := p.lValueProd_eq 1 ((θ ι).powTwist n)
  by simp_all [div_pow, twist_one_spec, MFoldTwist.powTwist, TameChar.pow, places_modulus_eq_union]
     simp_all [field, sq, zpow_mul, pow_mul]⟩⟩
```
