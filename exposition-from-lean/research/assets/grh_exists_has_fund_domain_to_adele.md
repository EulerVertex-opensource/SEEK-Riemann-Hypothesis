---
type: lemma
title: "A volume-one fundamental domain for a totally complex number field in its adeles"
status: draft
source:
  kind: note
depends_on: [lib_adele_fundamental_domain_volume]
uses_definitions: [grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_hasFundDomain_toAdele"
  module: "Lib.Adelic.Adeles.RationalPoints"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/RationalPoints.lean"
  lines: "104-105"
  statement_hash: "ebd1dffb7c68"
  proof_hash: "36d363b15ab7"
---

## Statement

Let $`E`$ be a totally complex number field. For each infinite place $`w`$ of $`E`$, fix a complex embedding $`\Phi_w\colon E\to\mathbb C`$ inducing $`w`$. Write $`V_E^\infty`$ for the set of infinite places, $`\mathbb A_{E,f}`$ for the finite adele ring, and $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ for the subring of finite adeles integral at every finite place. Equip $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ with product volume, using ordinary Lebesgue measure on $`\mathbb C^{V_E^\infty}`$ and additive Haar measure on $`\mathbb A_{E,f}`$ normalized by
```math
\mathrm{vol}_f(\widehat{\mathcal O}_E)=\frac{2^{r_2(E)}}{\sqrt{|\mathrm{disc}(E)|}},
```
where $`r_2(E)`$ is the number of complex places. Let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal map](../definitions/grh_to_adele_2.md) with infinite component $`(\Phi_w(a))_{w\in V_E^\infty}`$ and the canonical diagonal finite component. There exists a real $`R>0`$ such that
```math
C_R=\{z\in\mathbb C^{V_E^\infty}:\max_{w\in V_E^\infty}|z_w|\le R\}\times\widehat{\mathcal O}_E
```
is compact and contains a measurable set $`D`$ of volume $`1`$ with the following property. For every $`x\in\mathbb A_E`$, there exists exactly one $`a\in E`$ such that $`\iota(a)+x\in D`$.

## Proof

By [Fundamental domain and volume of the adele quotient](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md), applied to $`K=E`$, we obtain a fundamental domain, and it remains to compare the measures and to bound the domain. Identify $`E\otimes_{\mathbb Q}\mathbb R=\prod_{w\mid\infty}E_w`$ with $`\mathbb C^{V_E^\infty}`$ through the embeddings $`\Phi_w`$. Under this identification the diagonal embedding of $`E`$ in its adele ring becomes $`\iota`$. Let $`D_\infty\subseteq\mathbb C^{V_E^\infty}`$ be a fundamental parallelotope for the lattice $`\{(\Phi_w(a))_{w\in V_E^\infty}:a\in\mathcal O_E\}`$, and put $`D=D_\infty\times\widehat{\mathcal O}_E`$. The cited result says that every $`y\in\mathbb A_E`$ can be written uniquely as $`y=\iota(c)+z`$ with $`c\in E`$ and $`z\in D`$, and that $`\mu(D)=1`$ for the self-dual measure $`\mu`$ described there.

**Uniqueness of the translate.** Let $`x\in\mathbb A_E`$. For $`a\in E`$, the condition $`\iota(a)+x\in D`$ says exactly that $`x=\iota(-a)+z`$ with $`z\in D`$. By the unique decomposition of $`x`$, there is exactly one such $`a`$.

**The volume.** At each complex place the self-dual measure is $`2\,dx\,dy`$, twice Lebesgue measure. So the archimedean factor of $`\mu`$ is $`2^{r_2(E)}`$ times Lebesgue measure on $`\mathbb C^{V_E^\infty}`$. The finite factor $`\mu_f`$ of $`\mu`$ is a Haar measure on $`\mathbb A_{E,f}`$ with

```math
\mu_f(\widehat{\mathcal O}_E)=\prod_{\mathfrak p}\mathfrak N(\mathfrak D_{\mathfrak p})^{-1/2}=\mathfrak N(\mathfrak D_E)^{-1/2}=|\mathrm{disc}(E)|^{-1/2},
```

because the absolute norm of the different $`\mathfrak D_E=\prod_{\mathfrak p}\mathfrak D_{\mathfrak p}`$ is $`|\mathrm{disc}(E)|`$. Two Haar measures on $`\mathbb A_{E,f}`$ are proportional, and comparing their values on $`\widehat{\mathcal O}_E`$ gives $`\mathrm{vol}_f=2^{r_2(E)}\mu_f`$. Hence $`\mu`$ equals the product of Lebesgue measure on $`\mathbb C^{V_E^\infty}`$ with $`\mathrm{vol}_f`$, which is the volume of the statement, and $`D`$ has volume $`1`$ for it.

**Compactness.** The parallelotope $`D_\infty`$ is a bounded Borel set, so there is $`R>0`$ with $`D_\infty\subseteq\{z:\max_w|z_w|\le R\}`$, and then $`D\subseteq C_R`$. The set $`D`$ is measurable because $`\widehat{\mathcal O}_E`$ is open. Finally $`C_R`$ is compact, as the product of a closed bounded subset of $`\mathbb C^{V_E^\infty}`$ with the compact ring $`\widehat{\mathcal O}_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/RationalPoints.lean#L104-L105)

```lean
/-- For E totally complex there is R > 0 such that the compact set (closed ball of radius R in
ℂ^f) × Ô contains a measurable fundamental domain of volume one for E acting on its adeles
by translation. -/
lemma exists_hasFundDomain_toAdele : ∃ R > 0, HasFundDomain toAdele.toAddMonoidHom
  (closedBall 0 R ×ˢ Ô E) := exists_hasFundDomain _ exists_mixedEquiv
```
