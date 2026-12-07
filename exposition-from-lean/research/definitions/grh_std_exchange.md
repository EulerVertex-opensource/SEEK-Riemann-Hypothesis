---
type: definition
title: "Standard theta exchange for a pair of rapid Fock vectors"
status: draft
depends_on: [grh_space_2, grh_is_rapid_datum, grh_split_tame_char, grh_l_value_prod_int, grh_theta_large, grh_std_row_datum, grh_split_tame_char_chi, grh_theta_small, grh_std_col_datum, grh_weil_data, grh_aut_char_l]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "StdExchange"
  module: "New.Exchange.LowRankIdentity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LowRankIdentity.lean"
  lines: "96-99"
  statement_hash: "7da68b9824d1"
  proof_hash: "9127cbd73e63"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and fix [Weil data](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Let $`m,n,b`$ be finite index sets. Let $`X,V,V'`$ be [pointed Hermitian spaces](grh_space_2.md) over $`E`$ indexed by $`m,n,b`$ with sign vectors $`r,s,t'`$, respectively, taking values in $`\mathbb Z^\times=\{1,-1\}`$. A pointed space consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A_E}x`$ is the diagonal sign matrix at every infinite place and the identity at the finite adeles. Fix an integer weight function $`\mu`$ on the infinite places, a bijection $`\sigma:b\sqcup n\to m`$, and a function $`\ell`$ from the set of [split tame characters](grh_split_tame_char.md) $`\mathfrak c`$ of weight $`\mu`$ to $`\mathbb R`$.

Let $`v`$ and $`y`$ be Fock vectors on the coordinate sets $`V_E^\infty\times(n\times m)`$ and $`V_E^\infty\times(b\times m)`$, with respective signs $`s(i)r(j)`$ and $`t'(i)r(j)`$ at $`(w,(i,j))`$. For a coordinate set $`I`$ with signs $`\varepsilon`$, the Fock model consists of integrable complex-valued functions $`f`$ on $`\mathbb C^I`$ satisfying

```math
f(x)=\int_{\mathbb C^I} f(u)\,\beta_\varepsilon(u,x)\exp\!\left(-\tfrac12\sum_{i\in I}|x_i-u_i|^2\right)\,d\lambda_I(u),
\qquad
\beta_\varepsilon(u,x)=\exp\!\left(\frac{x^*\mathrm{diag}(\varepsilon)u-u^*\mathrm{diag}(\varepsilon)x}{2}\right),
```

where $`\lambda_I`$ is Lebesgue measure divided by $`\pi^{|I|}`$. Such a vector is [rapid](grh_is_rapid_datum.md) if, for every $`N\in\mathbb N`$, its extended nonnegative integral $`\int (1+\|u\|_\infty)^N |f(u)|\,d\lambda_I(u)`$ is finite.

A split tame character $`\mathfrak c`$ of weight $`\mu`$ consists of a continuous circle-valued character $`\nu`$ of the norm-one adeles, trivial on the rational norm-one points, a family of multiplicative residue-field characters $`(\psi_w)_w`$, and a finite nonempty set $`S`$ of finite places disjoint from its conjugate. It satisfies $`\psi_w\ne 1`$ exactly for $`w\in S`$ and $`\mu(w)>0`$ at each infinite place. The weight condition requires finite support for the nontrivial residue characters and requires that on norm-one adeles with integral finite part, $`\nu`$ equal the product of the infinite components raised to the powers $`\mu(w)`$ times the finite product of the $`\psi_w`$ evaluated at the corresponding reductions.

For each $`\mathfrak c`$, write $`F_{\mathfrak c}=\prod_{w\in S} E_w`$ and $`O_{\mathfrak c}=\prod_{w\in S}\mathcal O_{E_w}`$. Write $`\chi_{\mathfrak c}`$ for the [multiplicative character](grh_split_tame_char_chi.md) on $`F_{\mathfrak c}`$ attached to $`\mathfrak c`$, given on units by $`u\mapsto\nu(\widetilde u/\overline{\widetilde u})`$, where $`\widetilde u`$ is the idele with components $`u_w`$ at $`S`$ and $`1`$ elsewhere. It is zero on the nonunits of $`F_{\mathfrak c}`$. For $`z\in\mathrm{Mat}_{b\times m}(O_{\mathfrak c})`$, define the following two finite data. The [standard row datum](grh_std_row_datum.md) $`\phi^{\mathrm{row}}_{\chi_{\mathfrak c},z}`$ on $`\mathrm{Mat}_{n\times m}(F_{\mathfrak c})`$ stacks the rows of $`z`$ above those of its argument, then reindexes the rows by $`\sigma`$ to form an $`m\times m`$ matrix $`M`$. Its value is $`\chi_{\mathfrak c}(\det M)^{-1}`$ if $`M\in\mathrm{GL}_m(O_{\mathfrak c})`$ and zero otherwise. The [standard column datum](grh_std_col_datum.md) $`\phi^{\mathrm{col}}_{\chi_{\mathfrak c},z}`$ on $`\mathrm{Mat}_{m\times b}(F_{\mathfrak c})`$ takes the value $`\chi_{\mathfrak c}(\det(zB))^{-1}`$ at $`B`$ if every entry of $`B`$ lies in $`O_{\mathfrak c}`$ and $`\det(zB)\in O_{\mathfrak c}^\times`$. Its value is zero otherwise.

Write $`I^+_{\mathfrak c,z}=\theta^{\mathrm{lg}}_{\mathfrak c}(v,\phi^{\mathrm{row}}_{\chi_{\mathfrak c},z})`$ for the [theta integral with equal rank twists](grh_theta_large.md) attached to $`(X,V)`$, and $`I^-_{\mathfrak c,z}=\theta^{\mathrm{sm}}_{\mathfrak c}(y,\phi^{\mathrm{col}}_{\chi_{\mathfrak c},z})`$ for the [theta integral over the smaller unitary group](grh_theta_small.md) attached to $`(X,V')`$. These are functions on $`G(E,r)`$, the product of the infinite-place unitary groups of $`\mathrm{diag}(r)`$ and the finite adelic unitary group of the identity form on the $`m`$ coordinates. Put $`h=\lfloor |m|/2\rfloor`$ and let $`\upsilon_1`$ be the restriction of the Weil splitting character to norm-one ideles. The first function integrates the pair theta kernel for $`(X,V)`$ over the automorphic quotient of $`U(V)`$ with character pair $`(\nu^{-1}\upsilon_1^h,\nu^{-1}\upsilon_1^h)`$. Its datum has real part $`v`$, finite datum $`\phi^{\mathrm{row}}_{\chi_{\mathfrak c},z}`$ read by projection at $`S`$, and the vacuum at the other finite places. The second integrates the pair theta kernel for $`(X,V')`$ over the automorphic quotient of $`U(V')`$ with character pair $`(\nu\upsilon_1^h,\upsilon_1^{|b|})`$. Its datum has real part $`y`$, finite datum $`A\mapsto\phi^{\mathrm{col}}_{\chi_{\mathfrak c},z}(A^{\mathsf T})`$ read by conjugating before projection at $`S`$, and the vacuum at the other finite places. Both integrals use the corresponding quotient measures and the convention that a nonintegrable integrand gives zero.

For $`k\in\mathbb N`$, set

```math
P_{\mathfrak c}(k)=\left(\prod_{w\in S}Nw\right)^{k^2}\prod_{j=1}^{k}|L^S(j,\nu)|^2,
\qquad
\Pi_{\mathfrak c}(e)=\frac{P_{\mathfrak c}(\max(e,0))}{P_{\mathfrak c}(\max(-e,0))}\quad(e\in\mathbb Z),
```

where $`Nw`$ is the residue-field cardinality, $`L^S`$ is the [partial](grh_aut_char_l.md) $`L`$-function, the arguments of $`P_{\mathfrak c}`$ are read as natural numbers, and empty products equal $`1`$. The real quotient $`\Pi_{\mathfrak c}`$, the [integer-indexed](grh_l_value_prod_int.md) $`L`$-value product ratio, is zero if its denominator is zero.

We say that $`(v,y)`$ is a standard exchange for $`(X,V,V')`$ with weight $`\mu`$, for the data $`\sigma`$ and $`\ell`$, exactly when $`v`$ and $`y`$ are both rapid and there exists a real number $`C`$ such that for every split tame character $`\mathfrak c`$ of weight $`\mu`$ there exists $`c\in\mathbb C`$ satisfying

```math
C|c|^2=\Pi_{\mathfrak c}(|n|-h)\,\ell(\mathfrak c)
\qquad\text{and}\qquad
\forall z\in\mathrm{Mat}_{b\times m}(O_{\mathfrak c}),\quad I^+_{\mathfrak c,z}=c\,I^-_{\mathfrak c,z}.
```

The difference $`|n|-h`$ is taken in $`\mathbb Z`$. The last equality is pointwise on $`G(E,r)`$, with the same scalar $`c`$ for every integral $`z`$ for the given $`\mathfrak c`$. The definition permits every real value of $`C`$, including zero, and permits $`c=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LowRankIdentity.lean#L96-L99)

```lean
/-- v, y are rapid, and for some real C each tame character 𝔠 of weight μ has c with I(v) =
cI′(y) on standard pairs and C|c|² = Π(rk V − rk X/2)·ℓ(𝔠); I = `thetaLarge`, I′ = `thetaSmall`,
Π = `lValueProdInt`. -/
def StdExchange {t' r} (X : Space E m r) (V : Space E n s) (V' : Space E b t') μ σ v y (ℓ :
  _ → ℝ) := IsRapidDatum v ∧ IsRapidDatum y ∧ ∃ C, ∀ 𝔠 : SplitTameChar E μ, ∃ c : ℂ, C * ‖c‖ ^ 2 =
  lValueProdInt 𝔠 (card n - card m / 2) * ℓ 𝔠 ∧ ∀ z, IsIntMatrix O z →
  thetaLarge X V 𝔠 v (stdRowDatum σ 𝔠.χ z) = c • thetaSmall X V' 𝔠 y (stdColDatum 𝔠.χ z)
```
