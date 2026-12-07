---
type: lemma
title: "Automorphy of coefficients of algebraic forms on a standard unitary space"
status: draft
source:
  kind: note
depends_on: [grh_schur_map]
uses_definitions: [grh_alg_form_coeff, grh_weyl_rep, grh_space_gamma, grh_weyl_index, grh_conj_weyl_rep, grh_schur_2, grh_std_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.isAutomorphic_algFormCoeff"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "42-47"
  statement_hash: "88fb8b388127"
  proof_hash: "1f64f6a0cae4"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Write $`\Phi`$ for the set of infinite places of $`E`$. Fix maps $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ and $`e\colon\Phi\to\mathbb Z`$, and let $`s\colon n\to\mathbb Z^\times`$ be a vector of signs. Write $`U(H;R)`$ for the group of invertible matrices $`a`$ over a ring with involution $`R`$ satisfying $`a^*Ha=H`$, where $`a^*`$ denotes conjugate transpose. Set

```math
G_\infty(s)=\prod_{\tau\in\Phi}U(\mathrm{diag}(s);\mathbb C),\qquad G_f=U(I_n;\mathbb A_{E,f}),\qquad G(s)=G_\infty(s)\times G_f.
```

Let $`V=(J,x)`$ be a space with signs $`s`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x^*J_{\mathbb A_E}x`$ equals $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite adeles. Assume $`V`$ is standard, meaning $`s`$ is identically $`1`$ and $`x=1`$. Let $`\Gamma_V\subseteq G(s)`$ be the [image](../definitions/grh_space_gamma.md) of $`U(J;E)`$ under the rational embedding $`\gamma\mapsto x^{-1}\gamma x`$.

Let $`W=\mathbb C^{I_{n,\kappa}}`$, where the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n,\kappa}`$ consists of families of chosen standard fillings, one for each $`\tau\in\Phi`$, with row set $`n`$, heights below $`|n|`$, and column multiplicities $`\kappa(\tau)`$. Denote by $`\rho_s=\overline\rho_{\kappa,e}`$ the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) of $`G_\infty(s)`$ on $`W`$. It acts on column vectors by the [Schur matrix](../definitions/grh_schur_2.md) $`S_\kappa`$ of the entrywise conjugate matrices, multiplied by the determinant character. In other words, its matrix at $`u=(u_\tau)_\tau`$ is

```math
\left(\prod_{\tau\in\Phi}\det(\overline{u_\tau})^{e(\tau)}\right)S_\kappa((\overline{u_\tau})_\tau).
```

Let $`I_n`$ be the [standard space](../definitions/grh_std_space_2.md), with $`J=I_n`$ and $`x=1`$. Let $`\psi\colon G_f\to W`$ be an algebraic form of weight $`(\kappa,e)`$ on $`I_n`$. This means its right stabilizer $`\{k\in G_f\mid \forall y\in G_f,\ \psi(yk)=\psi(y)\}`$ is open and, for every $`(\gamma_\infty,\gamma_f)\in\Gamma_{I_n}`$ and every $`y\in G_f`$, one has $`\psi(\gamma_f y)=\rho_1(\gamma_\infty)\psi(y)`$. For every complex-linear functional $`L\colon W\to\mathbb C`$, the [coefficient](../definitions/grh_alg_form_coeff.md) $`F=F^L_\psi`$ of $`\psi`$ along $`L`$,

```math
F(g)=L\bigl(\rho_s(g_\infty^{-1})\psi(g_f)\bigr),\qquad g=(g_\infty,g_f)\in G(s),
```

is automorphic for $`V`$. That is, $`F`$ is continuous, $`F(\gamma g)=F(g)`$ for every $`\gamma\in\Gamma_V`$ and every $`g\in G(s)`$, and there exists an open subgroup $`K\leq G_f`$ such that $`F(g(1,k))=F(g)`$ for every $`k\in K`$ and every $`g\in G(s)`$.

## Proof

Since $`V=(J,x)`$ is standard, $`s=1`$ and $`x=1`$. The defining relation $`x^*J_{\mathbb A_E}x=I_n`$ then gives $`J_{\mathbb A_E}=I_n`$, so $`J=I_n`$ by injectivity of the diagonal embedding $`E\hookrightarrow\mathbb A_E`$; hence $`V=I_n`$ and $`\Gamma_V=\Gamma_{I_n}`$.

We first verify that the matrix-valued map $`u\mapsto[\rho_1(u)]`$ on $`G_\infty(1)`$ is continuous. Let $`R=\mathbb C[X_{\tau,a,b}\mid\tau\in\Phi,\ a,b\in n]`$ be the polynomial ring over $`\mathbb C`$ in the matrix-entry variables, and let $`Z=(Z_\tau)_{\tau\in\Phi}`$ be the family of generic $`n\times n`$ matrices over $`R`$ with $`(Z_\tau)_{a,b}=X_{\tau,a,b}`$. For any family $`A=(A_\tau)_{\tau\in\Phi}\in\prod_{\tau\in\Phi}\mathrm{Mat}_{n\times n}(\mathbb C)`$, let $`\mathrm{ev}_A\colon R\to\mathbb C`$ be the $`\mathbb C`$-algebra homomorphism (in particular, unital ring homomorphism) sending each $`X_{\tau,a,b}`$ to $`(A_\tau)_{a,b}`$, so that applying $`\mathrm{ev}_A`$ entrywise to $`Z`$ gives $`Z^{\mathrm{ev}_A}=A`$. Because $`\Phi`$ and $`n`$ are finite and the source and target row sets at every $`\tau\in\Phi`$ are both equal to $`n`$ (so $`|n|\le|n|`$ and there is no natural number $`h`$ with $`|n|< h<|n|`$), [base change for Schur matrices](grh_schur_map.md) yields

```math
S_\kappa^{\mathbb C}(A)=S_\kappa^{\mathbb C}(Z^{\mathrm{ev}_A})=\mathrm{ev}_A\bigl(S_\kappa^R(Z)\bigr).
```

Hence each $`(i,j)`$-entry of $`S_\kappa^{\mathbb C}(A)`$ is the evaluation at $`A`$ of the fixed polynomial $`S_\kappa^R(Z)_{ij}\in R`$, which is a finite $`\mathbb C`$-linear combination of finite products of the entries $`(A_\tau)_{a,b}`$ and is therefore continuous in $`A`$ since $`\mathbb C`$ is a topological ring. As $`I_{n,\kappa}`$ is finite (being a finite product of finite chosen standard tableau sets), the map $`A\mapsto S_\kappa^{\mathbb C}(A)`$ is continuous on $`\prod_{\tau\in\Phi}\mathrm{Mat}_{n\times n}(\mathbb C)`$. On $`G_\infty(1)=\prod_{\tau\in\Phi}U(I_n;\mathbb C)`$, coordinate projection to each $`\tau\in\Phi`$, inclusion $`U(I_n;\mathbb C)\hookrightarrow\mathrm{GL}_n(\mathbb C)\hookrightarrow\mathrm{Mat}_{n\times n}(\mathbb C)`$, and entrywise complex conjugation $`u_\tau\mapsto\overline{u_\tau}`$ are continuous. For each $`\tau\in\Phi`$, the determinant is a polynomial in the matrix entries and takes nonzero values on $`\mathrm{GL}_n(\mathbb C)`$, so $`u_\tau\mapsto\det(\overline{u_\tau})^{e(\tau)}`$ is continuous (using continuity of inversion on $`\mathbb C^\times`$ when $`e(\tau)<0`$). Since $`\Phi`$ is finite, the scalar factor $`u\mapsto\prod_{\tau\in\Phi}\det(\overline{u_\tau})^{e(\tau)}`$ is continuous, and multiplying it by the continuous map $`u\mapsto S_\kappa^{\mathbb C}((\overline{u_\tau})_\tau)`$ shows that $`u\mapsto[\rho_1(u)]`$ is continuous.

Because group inversion on $`G_\infty(1)`$ and the projections $`(g_\infty,g_f)\mapsto g_\infty`$ and $`(g_\infty,g_f)\mapsto g_f`$ are continuous, the map $`g\mapsto[\rho_1(g_\infty^{-1})]`$ is continuous on $`G(1)`$. Moreover, the right stabilizer $`K=\mathrm{Stab}_R(\psi)`$ is an open subgroup of $`G_f`$, so for every $`y\in G_f`$ the open neighborhood $`yK`$ of $`y`$ satisfies $`\psi(yk)=\psi(y)`$ for all $`k\in K`$; thus $`\psi`$ is locally constant, hence continuous, and $`g\mapsto\psi(g_f)`$ is continuous on $`G(1)`$. Since $`I_{n,\kappa}`$ is finite, matrix–vector multiplication $`\mathrm{Mat}_{I_{n,\kappa}\times I_{n,\kappa}}(\mathbb C)\times W\to W`$ and the $`\mathbb C`$-linear functional $`L\colon W\to\mathbb C`$ are continuous (each coordinate of the product and the value of $`L`$ are finite sums of products of entries and constants), so $`F(g)=L(\rho_1(g_\infty^{-1})\psi(g_f))`$ is continuous on $`G(1)`$.

For left invariance, let $`\gamma=(\gamma_\infty,\gamma_f)\in\Gamma_V=\Gamma_{I_n}`$ and $`g=(g_\infty,g_f)\in G(1)`$. By equivariance of $`\psi`$ we have $`\psi(\gamma_fg_f)=\rho_1(\gamma_\infty)\psi(g_f)`$, and since $`\rho_1`$ is a group homomorphism,

```math
F(\gamma g)=L\bigl(\rho_1((\gamma_\infty g_\infty)^{-1})\psi(\gamma_fg_f)\bigr)=L\bigl(\rho_1(g_\infty^{-1})\rho_1(\gamma_\infty)^{-1}\rho_1(\gamma_\infty)\psi(g_f)\bigr)=L\bigl(\rho_1(g_\infty^{-1})\psi(g_f)\bigr)=F(g).
```

Finally, $`K=\mathrm{Stab}_R(\psi)`$ is an open subgroup of $`G_f`$, and for every $`k\in K`$ and $`g=(g_\infty,g_f)\in G(1)`$ we have $`\psi(g_fk)=\psi(g_f)`$, whence

```math
F(g(1,k))=L\bigl(\rho_1(g_\infty^{-1})\psi(g_fk)\bigr)=L\bigl(\rho_1(g_\infty^{-1})\psi(g_f)\bigr)=F(g).
```

Thus $`F`$ is automorphic for $`V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L42-L47)

```lean
/-- Let V be standard and φ an algebraic form of weight (κ, e) with open stabiliser under right
translation. For every linear functional L, the function g ↦ L(ḡ_∞⁻¹ φ(g_f)) on G
(`algFormCoeff`) is automorphic. -/
lemma isAutomorphic_algFormCoeff {L} : V.IsAutomorphic (algFormCoeff s L ψ) := i.std_induction
    ⟨L.continuous_on_pi.comp (.matrix_mulVec (by simp [weylRep, -Pi.inv_apply]; fun_prop)
    (isLocallyConstant_of_eventually_mul (OpenSubgroup.mem_nhds_one ⟨rightStab ψ.1,
  ψ.2.1⟩)).continuous.snd'), by
    rintro _ ⟨γ, rfl⟩ g; erw [algFormCoeff_apply, ψ.2.2]; simp [weightRep], ⟨_, ψ.2.1⟩, fun _ ↦
  (by simp [· _])⟩
```
