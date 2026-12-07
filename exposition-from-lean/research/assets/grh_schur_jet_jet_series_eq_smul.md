---
type: lemma
title: "Scaling of Schur jets of the formal Taylor series"
status: draft
source:
  kind: note
depends_on: [grh_map_schur, grh_schur_smul]
uses_definitions: [grh_schur_jet, grh_jet_series, grh_boxes, grh_weil_data, grh_space_hom, grh_integrated, grh_weyl_index_fam]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schurJet_jetSeries_eq_smul"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "124-130"
  statement_hash: "6f87e7960a66"
  proof_hash: "221e87a439fe"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\Phi`$ for the set of infinite places. Let $`n,n'`$ be finite index sets with cardinalities $`r,r'`$, respectively. Let $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$ and $`\bar e,e:\Phi\to\mathbb Z`$ satisfy $`r< r'`$, $`\kappa_\tau(h)=0`$ for every $`\tau\in\Phi`$ and every $`h\in\mathbb N`$ with $`r< h< r'`$, and $`e_\tau=\bar e_\tau+\kappa_\tau(r)`$ for every $`\tau\in\Phi`$.

Let $`I_n`$ and $`I_{n'}`$ be the standard definite spaces with identity Gram matrices and identity adelic frames, and set $`V=\mathrm{Hom}(I_n,I_{n'})`$, the [Hermitian Hom space](../definitions/grh_space_hom.md). For $`c\in\mathbb C`$ and $`f\in\mathcal S(V)`$, where $`\mathcal S(V)`$ is the adelic Heisenberg model of $`V`$, let $`T_{V,c}f`$ be the [scaled theta jet series](../definitions/grh_jet_series.md), the formal power series in variables $`z_{\tau,b,a}`$ indexed by $`\Phi\times(n'\times n)`$. Its coefficient at the monomial $`z^\alpha`$ is $`c^{|\alpha|}\theta_V(I_V(v_\alpha)f)/\alpha!`$, where $`I_V`$ is the [integrated Heisenberg action](../definitions/grh_integrated.md), $`v_\alpha`$ is the Fock vector attached to $`z^\alpha`$ and $`\alpha!=\prod_{\tau,b,a}\alpha_{\tau,b,a}!`$. Let $`\mathcal J_\kappa(F)`$ be the [Schur jet matrix](../definitions/grh_schur_jet.md), obtained by applying each entry of the polynomial Schur matrix $`S_\kappa(z)`$ as a constant-coefficient differential operator to $`F`$ at zero. Its rows and columns are indexed by the [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md) $`I_{n',\kappa}`$ and $`I_{n,\kappa}`$ for the constant families $`n'`$ and $`n`$, respectively, with weight data $`\kappa`$.

Put $`L=\sum_{\tau\in\Phi}\sum_{0\le h< r'}h\,\kappa_\tau(h)`$. Then for every $`c\in\mathbb C`$ and every $`f\in\mathcal S(V)`$,
```math
\mathcal J_\kappa(T_{V,c}f)=c^L\mathcal J_\kappa(T_{V,1}f).
```
The power uses the convention $`c^0=1`$, including at $`c=0`$.

## Proof

Set $`R=\mathbb C[z_u\mid u\in\Phi\times(n'\times n)]`$, and let $`D_c\colon R\to R`$ be the $`\mathbb C`$-algebra endomorphism sending each variable $`z_u`$ to $`cz_u`$. Since the coefficient of $`z^\alpha`$ in $`T_{V,c}f`$ is $`c^{|\alpha|}`$ times that in $`T_{V,1}f`$ (with $`c^0=1`$, including at $`c=0`$) and $`D_c(z^\alpha)=c^{|\alpha|}z^\alpha`$, linearity of the jet pairing in the polynomial gives

```math
P(\partial)(T_{V,c}f)\rvert_0=(D_cP)(\partial)(T_{V,1}f)\rvert_0
```

for every $`P\in R`$. Let $`Z=(Z_\tau)_{\tau\in\Phi}`$ be the family of matrices over $`R`$ with entries $`Z_\tau(b,a)=z_{\tau,b,a}`$. Since $`r< r'`$ gives $`r\le r'`$ and $`\kappa_\tau(h)=0`$ for all $`r< h< r'`$ at every $`\tau\in\Phi`$, the hypotheses of [entrywise compatibility of Schur matrices with ring homomorphisms](grh_map_schur.md) hold for the constant row families $`n,n'`$ and the ring endomorphism $`D_c\colon R\to R`$. Applying it entrywise yields

```math
D_c\bigl(S_\kappa(Z)_{ij}\bigr)=S_\kappa(cZ)_{ij}
```

for all $`i\in I_{n',\kappa}`$ and $`j\in I_{n,\kappa}`$, where $`(cZ)_\tau(b,a)=D_c(z_{\tau,b,a})=cz_{\tau,b,a}`$. Under the same rank and multiplicity hypotheses over $`R`$, [homogeneity of the Schur matrix under blockwise scaling](grh_schur_smul.md) applied with every block scalar equal to $`c\in R`$ gives

```math
S_\kappa(cZ)=\left(\prod_{\tau\in\Phi} c^{\sum_{0\le h< r'}h\,\kappa_\tau(h)}\right)S_\kappa(Z)=c^LS_\kappa(Z),
```

using that the exponents sum across $`\tau\in\Phi`$ to $`L`$ and that $`c^0=1`$ even when $`c=0`$. Applying the jet identity to $`P=S_\kappa(Z)_{ij}`$ and using $`\mathbb C`$-linearity of the jet pairing in the polynomial therefore gives

```math
\bigl(\mathcal J_\kappa(T_{V,c}f)\bigr)_{ij}
=\bigl(D_c\bigl(S_\kappa(Z)_{ij}\bigr)(\partial)\bigr)(T_{V,1}f)\rvert_0
=\bigl(c^LS_\kappa(Z)_{ij}(\partial)\bigr)(T_{V,1}f)\rvert_0
=c^L\bigl(\mathcal J_\kappa(T_{V,1}f)\bigr)_{ij}
```

for every $`(i,j)\in I_{n',\kappa}\times I_{n,\kappa}`$, proving the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L124-L130)

```lean
/-- Let κ satisfy `IsLiftWeight`. For f in 𝒮(Hom(I_n, I_n′)), the matrix of jets of the scaled
Taylor series T_c f along the Schur matrix S_κ(z) is c^L times that of T_1 f, L the number of boxes
of κ in columns of height below |n′|. -/
lemma schurJet_jetSeries_eq_smul : schurJet κ (jetSeries _ c f) =
  c ^ boxes κ (card n') • schurJet κ (jetSeries _ 1 f) := by
  ext; simp [schurJet, map_schur hκ.1, ← C_mul']
  erw [schur_smul hκ.1, prod_pow_eq_pow_sum]
  simp [C_eq_smul_one, smul_pow]; tauto
```
