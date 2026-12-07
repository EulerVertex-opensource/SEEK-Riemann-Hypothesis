---
type: lemma
title: "Vanishing of a bounded coefficient map at a K-highest vector"
status: draft
source:
  kind: note
depends_on: [grh_gap_finite_filtration, grh_e_mem_filtration, grh_gap_casimir_k_bound_of_highest, grh_inner_casimir, lib_kak_decomposition]
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_is_unitary_casimir_ge, grh_filtration, grh_casimir_k_value]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.IsKHighest.coeffMap_eq_zero"
  module: "Lib.DiscreteSeries.Rigidity.AnalyticVectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/AnalyticVectors.lean"
  lines: "17-36"
---

## Statement

Let $`n`$ be a finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, $`h\in\mathbb R`$, and let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$. Let $`H`$ be a complex inner product space with a $`\mathfrak{gl}_n(\mathbb C)`$-module structure $`\rho`$ that is [infinitesimally unitary with Casimir bounded below](../definitions/grh_is_unitary_casimir_ge.md) by $`\mathrm{cas}(l)`$ for $`\varepsilon`$, and let $`x\in H`$ be a $`K`$-highest [weight vector](../definitions/grh_hc_param_is_k_highest.md) of some weight $`\nu`$ for $`l`$. Let $`c\colon U(J_\varepsilon)\to\mathrm{Hom}_{\mathbb C}(H,\mathbb C)`$ be a family of linear functionals on the [indefinite unitary group](../definitions/grh_u_sign.md) that is a coefficient map for $`\rho`$: for all $`g\in U(J_\varepsilon)`$, $`Y`$ in the Lie algebra of $`U(J_\varepsilon)`$, $`v\in H`$ and $`t\in\mathbb R`$, the function $`t\mapsto c_{g\exp(tY)}(v)`$ has derivative $`c_{g\exp(tY)}(\rho(Y)v)`$ at $`t`$. Assume that there is $`D\in\mathbb R`$ with $`|c_g(v)|\le D\lVert v\rVert`$ for all $`g,v`$, and that $`c_1(v)=0`$ for every $`v`$ in every step $`M_s`$ of the [filtration](../definitions/grh_filtration.md) associated with $`(\rho,\varepsilon,x)`$. Then $`c_g(x)=0`$ for every $`g\in U(J_\varepsilon)`$.

## Proof

Write $`N=|n|`$, $`E_{ab}=\rho(e_{ab})`$, $`\Omega=\sum_{a,b}E_{ab}E_{ba}`$, $`\Omega_{\mathfrak k}=\sum_{\varepsilon_a=\varepsilon_b}E_{ab}E_{ba}`$, $`M_\infty=\bigcup_sM_s`$ and $`C=2(N+1)^2`$. Since $`n`$ is finite, choose a nonnegative integer $`r`$ with $`|\nu_a|\le r`$ for every $`a\in n`$, taking $`r=0`$ when $`n`$ is empty.

**Step 1: growth on the filtration.** For $`y\in M_s`$ and every matrix $`X`$,

```math
\rho(X)y\in M_{s+1},\qquad\lVert\rho(X)y\rVert\le C\,(r+s+1)\,\lVert X\rVert\,\lVert y\rVert .
```

The first assertion is the definition of $`M_{s+1}`$. The space $`M_s`$ is [finite-dimensional](grh_gap_finite_filtration.md) and [stable under the equal-sign](grh_e_mem_filtration.md) $`E_{ab}`$. A word $`w`$ of length at most $`s`$ in index pairs changes each entry of $`\nu`$ by at most $`s`$, so every resulting [word weight](../definitions/grh_word_weight_2.md) $`\nu'=\nu+\mathrm{wt}(w)`$ satisfies $`|\nu'_a|\le r+s`$, and the [compact Casimir value](../definitions/grh_casimir_k_value.md) satisfies $`\mathrm{cas}_{\mathfrak k,l}(\nu')\le B:=N(r+s)(r+s+N)`$. The [Casimir bound on the filtration](grh_gap_casimir_k_bound_of_highest.md), applied with $`U=M_s`$, the single endomorphism $`J_1=\mathrm{id}`$ (its form $`\langle u,v\rangle`$ is [K-invariant](../definitions/grh_is_k_invariant_form.md), with the identity operator as witness), $`\alpha=-1`$ and $`\beta=-B`$, gives $`\mathrm{Re}\langle y,\Omega_{\mathfrak k}y\rangle\le B\lVert y\rVert^2`$. The [Casimir pairing identity](grh_inner_casimir.md) for the equal-sign relation and for the full relation, together with the Casimir lower bound, gives

```math
\sum_{a,b}\lVert E_{ab}y\rVert^2=2\langle y,\Omega_{\mathfrak k}y\rangle-\langle y,\Omega y\rangle\le\bigl(2B-\mathrm{cas}(l)\bigr)\lVert y\rVert^2\le\bigl(2B+\tfrac14N^3\bigr)\lVert y\rVert^2\le3N(N+1)^2(r+s+1)^2\lVert y\rVert^2 .
```

With $`\rho(X)=\sum X_{ab}E_{ab}`$, Cauchy–Schwarz and $`\sum|X_{ab}|^2\le N\lVert X\rVert^2`$ give the bound, as $`\sqrt3\,N(N+1)\le C`$.

**Step 2: local propagation.** Let $`g'\in U(J_\varepsilon)`$ with $`c_{g'}(v)=0`$ for all $`v\in M_\infty`$, let $`Y`$ be in the Lie algebra and let $`0\le t<(C\lVert Y\rVert)^{-1}`$ (any $`t\ge0`$ if $`Y=0`$). For $`v\in M_s`$ put $`\phi(\tau)=c_{g'\exp(\tau Y)}(v)`$. By the coefficient-map property, $`\phi`$ is smooth with $`\phi^{(j)}(\tau)=c_{g'\exp(\tau Y)}(\rho(Y)^jv)`$. Since $`\rho(Y)^jv\in M_{s+j}`$, all derivatives of $`\phi`$ vanish at $`0`$. By Taylor's formula, the uniform bound $`|c_g(u)|\le D\lVert u\rVert`$ for all $`g\in U(J_\varepsilon)`$ and $`u\in H`$, and Step 1,

```math
|\phi(t)|\le\frac{t^m}{m!}\sup_{0\le\tau\le t}|\phi^{(m)}(\tau)|\le D\lVert v\rVert\,(C\lVert Y\rVert t)^m\binom{r+s+m}{m}\le D\lVert v\rVert\,(C\lVert Y\rVert t)^m(m+1)^{r+s}
```

for every $`m`$. Letting $`m\to\infty`$ gives $`\phi(t)=0`$. Hence $`c_{g'\exp(tY)}`$ vanishes on $`M_\infty`$ for $`0\le t<(C\lVert Y\rVert)^{-1}`$.

**Step 3: conclusion.** Fix $`\delta>0`$ with $`C\lVert Y\rVert\delta<1`$. Applying Step 2 repeatedly at the base points $`g'\exp(k\delta Y)`$, $`k=0,1,2,\dots`$, shows that if $`c_{g'}`$ vanishes on $`M_\infty`$ then so does $`c_{g'\exp(tY)}`$ for every $`t\ge0`$, in particular for $`t=1`$. The group $`U(J_\varepsilon)`$ is connected, and by the [KAK decomposition](../library/knapp_lie_groups_beyond/assets/lib_kak_decomposition.md) every $`g`$ is $`k_1ak_2=(k_1ak_1^{-1})(k_1k_2)`$. Here $`k_1ak_1^{-1}=\exp(X)`$ with $`X`$ Hermitian in the Lie algebra, and $`k_1k_2=\exp(Y)`$ with $`Y`$ in the Lie algebra of the compact connected group $`K_\varepsilon`$, whose exponential map is onto. Since $`c_1`$ vanishes on $`M_\infty`$ by hypothesis, the propagation along $`X`$ from $`1`$ and then along $`Y`$ from $`\exp(X)`$ shows that $`c_g`$ vanishes on $`M_\infty`$. As $`x\in M_0`$, $`c_g(x)=0`$.

## Formalization

```lean
lemma HCParam.IsKHighest.coeffMap_eq_zero [InnerProductSpace ℂ H] {ρ ν} {x : H} {D h} [l.HasGap h]
    (hx : l.IsKHighest ρ ν x) (i : IsUnitaryCasimirGe l ρ) {c : USign ε → _ →ₗ[ℂ] ℂ} (hd :
  ρ.IsCoeffMap c) (hb : ∀ g v,
  ‖c g v‖ ≤ D * ‖v‖) (hy : ∀ s, ∀ v ∈ ρ.filtration ε x s, c 1 v = 0) g :=
```
