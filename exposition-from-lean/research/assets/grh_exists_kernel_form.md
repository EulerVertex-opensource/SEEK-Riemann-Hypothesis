---
type: lemma
title: "Existence of a level-fixed Poincaré series for a cusp kernel"
status: draft
source:
  kind: note
depends_on: [grh_exists_form_eq_tsum, grh_exists_has_fund_domain_to_adele, lib_integral_finite_adeles_compact_open]
uses_definitions: [grh_space_2, grh_is_cusp_kernel, lib_unitary_group_hermitian_adelic, grh_space_gamma, grh_form_rep, grh_is_level_2, grh_to_adele_2, grh_to_rat_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_kernel_form"
  module: "Lib.Adelic.CuspForms.ReproducingKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ReproducingKernel.lean"
  lines: "98-114"
  statement_hash: "1ef17df7bc41"
  proof_hash: "8c8992b76e6c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set and $`s\colon n\to\mathbb Z^\times`$ a sign vector. Write $`G=G_\infty\times G_f`$, where $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}s)(\mathbb C)`$ and $`G_f=U(I_n)(\mathbb A_{E,f})`$. Let $`V=(J,p)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md): a matrix $`J`$ over $`E`$ and a point $`p\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`p^*J_{\mathbb A}p`$ equals $`\mathrm{diag}s`$ at every infinite place and $`I_n`$ at the finite adeles. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$. Put $`\Gamma=\Gamma_V=p^{-1}U(J)(E)p\subseteq G`$, the [image of the rational unitary group](../definitions/grh_space_gamma.md), using the diagonal adelic embedding of the rational points.

Let $`e\colon G_\infty\to\mathbb C`$ and $`B\in\mathbb N`$ be such that $`e`$ is a [cusp kernel of order](../definitions/grh_is_cusp_kernel.md) $`B`$. Thus $`e`$ is continuous and integrable for the fixed Haar measure on $`G_\infty`$, $`e(1)\ne0`$, and $`e(u^{-1})=\overline{e(u)}`$ for all $`u\in G_\infty`$. For all $`a,b\in G_\infty`$ it satisfies

```math
\int_{G_\infty}e(z)e((za)^{-1}b)\,dz=\frac{e(a^{-1})}{e(1)}e(b).
```

Writing $`N(u)=\prod_{w\mid\infty}\|u_w\|`$ using the matrix operator norm in the cusp-kernel definition, the function $`|e(u)|N(u)^{B+1}`$ is integrable and $`|e(u)|N(u)^B`$ is bounded above. There is also an $`\alpha\in C_c(G_\infty,\mathbb C)`$ such that for every $`y\in G_\infty`$,

```math
\int_{G_\infty}\alpha(v)e(v^{-1}y)\,dv=e(y).
```

For every $`x\in G`$ and every open subgroup $`K\le G_f`$ contained in $`K_f=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, there exists a form $`k`$ of type $`e`$ on $`V`$ fixed by right translation by $`K`$ such that for every $`g\in G`$,

```math
\overline{k(g)}=\sum_{\gamma\in\Gamma}e\bigl((x\gamma g)_\infty\bigr)\,\mathbf 1_K\bigl((x\gamma g)_f\bigr).
```

Here a form of type $`e`$ is a bounded continuous function $`G\to\mathbb C`$ that is left $`\Gamma`$-invariant, is right invariant under some open subgroup of $`G_f`$, and satisfies $`R_\infty(e)k=k`$ whenever $`e`$ is integrable, with the right convolution $`(R_\infty(e)F)(g)=\int_{G_\infty}e(u)F(g(u,1))\,du`$. Being fixed by $`K`$ means $`k(g(1,a))=k(g)`$ for all $`a\in K`$ and $`g\in G`$, that is, $`k`$ lies in the level subspace $`\mathcal A(V,e)^{K,1}`$ of the finite-adelic right translation $`R_{V,e}`$. The indicator is complex-valued, and the sum is an unordered sum, with the convention that it is zero for a nonsummable family.

## Proof

Fix $`x`$ and $`K`$. Choose the compactly supported continuous $`\alpha`$ supplied by the cusp-kernel condition. Let $`S=\mathrm{supp}\alpha`$, the closure of its nonzero set, and set $`C=x^{-1}(S\times K)`$. By part 1 of [the compactness and openness of the integral finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md), $`\widehat{\mathcal O}_E`$ is compact in the Hausdorff topological ring $`\mathbb A_{E,f}`$. Hence $`M_n(\widehat{\mathcal O}_E)`$ is compact, the invertible integral matrices $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ form a compact subset of $`\mathrm{GL}_n(\mathbb A_{E,f})`$ (identified via $`A\mapsto(A,A^{-1})`$ with a closed subset of $`M_n(\widehat{\mathcal O}_E)^2`$), and $`K_f=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ is compact because the unitary condition $`A^*A=I_n`$ defines a closed subset of $`\mathrm{GL}_n(\mathbb A_{E,f})`$ (the involution on $`\mathbb A_{E,f}`$ is continuous by part 3 of the same result). Since $`K\le K_f`$ is open in $`G_f`$, it is also closed in $`G_f`$ (being the complement of the union of its non-identity cosets) and therefore compact. Since $`S`$ is compact and left multiplication by $`x^{-1}`$ is continuous, $`C=x^{-1}(S\times K)`$ is compact, hence closed and Borel in the Hausdorff group $`G`$. Define

```math
c(h)=\mathbf 1_C(h)\,\overline{\alpha((xh)_\infty)}=\overline{\alpha((xh)_\infty)}\,\mathbf 1_K((xh)_f).
```

The second equality uses the vanishing of $`\alpha`$ off $`S`$. The function $`c`$ is measurable because $`C`$ is Borel and $`h\mapsto\overline{\alpha((xh)_\infty)}`$ is continuous. For $`a\in K`$, replacing $`h`$ by $`h(1,a)`$ leaves $`(xh)_\infty`$ unchanged and replaces $`(xh)_f`$ by $`(xh)_fa`$. Since $`K`$ is a subgroup, $`\mathbf 1_K((xh)_fa)=\mathbf 1_K((xh)_f)`$. Thus $`c`$ has level $`K`$.

For $`\gamma\in\Gamma`$ set $`W_\gamma(g)=c(\gamma g)`$. Each $`W_\gamma`$ is measurable because left translation is continuous. The index set $`\Gamma`$ is countable because it is the image of a group of matrices over the countable field $`E`$. The periodization of $`c`$ is exactly $`g\mapsto\sum_{\gamma\in\Gamma}W_\gamma(g)`$ by definition.

To bound this family uniformly, let $`A=\sup_{u\in G_\infty}|\alpha(u)|<\infty`$ and $`D=\Gamma\cap CC^{-1}`$. We first verify that $`\Gamma`$ is discrete in $`G`$. Because $`E`$ is a CM number field, it is totally complex, so [the existence of a volume-one fundamental domain for a totally complex number field in its adeles](grh_exists_has_fund_domain_to_adele.md) yields a measurable subset $`\Omega_0\subseteq\mathbb A_E`$ of additive Haar volume $`1`$ (contained in a compact set) such that for every $`a\in\mathbb A_E`$ there is a unique $`q\in E`$ with $`\iota(q)+a\in\Omega_0`$, where $`\iota\colon E\to\mathbb A_E`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md). Let $`\iota_n\colon M_n(E)\to M_n(\mathbb A_E)`$ be the entrywise diagonal embedding and put $`\Omega=\Omega_0^{n\times n}\subseteq M_n(\mathbb A_E)`$. Since $`n`$ is finite, $`\Omega`$ is a measurable subset of the locally compact Hausdorff topological abelian group $`M_n(\mathbb A_E)=\mathbb A_E^{n\times n}`$ with product additive Haar volume $`1^{|n|^2}=1`$ (contained in a compact product), and entrywise for every $`M\in M_n(\mathbb A_E)`$ there is a unique $`Q\in M_n(E)`$ with $`\iota_n(Q)+M\in\Omega`$. By Steinhaus's theorem for a measurable set of positive finite Haar measure, the difference set $`\Omega-\Omega`$ is a neighbourhood of $`0`$ in $`M_n(\mathbb A_E)`$. If $`Q\in M_n(E)`$ satisfies $`\iota_n(Q)\in\Omega-\Omega`$, write $`\iota_n(Q)=X-Y`$ with $`X,Y\in\Omega`$; then both $`\iota_n(Q)+Y=X`$ and $`\iota_n(0)+Y=Y`$ lie in $`\Omega`$, so uniqueness gives $`Q=0`$ and thus $`\iota_n(Q)=0`$. Hence $`(\Omega-\Omega)\cap\iota_n(M_n(E))=\{0\}`$, so $`\{0\}`$ is open in $`\iota_n(M_n(E))`$ for the subspace topology; by translation invariance of the subspace topology on this additive subgroup, $`\iota_n(M_n(E))`$ is discrete. Composing [the change to rational coordinates](../definitions/grh_to_rat_coords.md) $`g\mapsto p\widetilde g p^{-1}`$ with the inclusion $`U(J_{\mathbb A})(\mathbb A_E)\hookrightarrow M_n(\mathbb A_E)`$ gives a map $`\varphi\colon G\to M_n(\mathbb A_E)`$, where $`\widetilde g\in\mathrm{GL}_n(\mathbb A_E)`$ is assembled entrywise from the infinite and finite components of $`g`$. Because entrywise assembly into $`M_n(\mathbb A_E)`$ and conjugation by the fixed invertible matrix $`p\in\mathrm{GL}_n(\mathbb A_E)`$ are continuous and injective, $`\varphi`$ is continuous and injective; moreover, for every $`g\in\Gamma=p^{-1}\iota_n(U(J)(E))p`$ we have $`\varphi(g)\in\iota_n(U(J)(E))\subseteq\iota_n(M_n(E))`$. Thus $`\varphi`$ restricts to a continuous injection from $`\Gamma`$ into the discrete space $`\iota_n(M_n(E))`$, so $`\Gamma`$ is discrete. Choose an identity neighbourhood $`U`$ with $`U\cap\Gamma=\{1\}`$ and an open identity neighbourhood $`O`$ with $`O^{-1}O\subseteq U`$. Each translate $`zO`$ contains at most one element of $`\Gamma`$, since the quotient $`\gamma_1^{-1}\gamma_2`$ of any two elements of $`\Gamma`$ in $`zO`$ lies in $`U\cap\Gamma`$. The compact set $`CC^{-1}`$ is covered by finitely many such translates, so $`D`$ is finite. For each $`g\in G`$, let $`T_g=\{\gamma\in\Gamma:\gamma g\in C\}`$. If $`T_g`$ is nonempty, choose $`\gamma_0\in T_g`$. The injection $`\gamma\mapsto\gamma\gamma_0^{-1}`$ sends $`T_g`$ into $`D`$, since $`\gamma\gamma_0^{-1}=(\gamma g)(\gamma_0g)^{-1}`$. The same bound on cardinality holds when $`T_g`$ is empty. As $`W_\gamma(g)`$ vanishes off $`T_g`$ and has absolute value at most $`A`$, we obtain

```math
\sum_{\gamma\in\Gamma}|W_\gamma(g)|\le A\,|D|\qquad(g\in G).
```

Apply [the construction of Poincaré series at fixed level via archimedean convolution](grh_exists_form_eq_tsum.md) to the idempotent kernel underlying $`e`$, the open subgroup $`K`$, and this family with the finite bound $`A|D|`$. The measurability, level, periodization, and uniform-bound hypotheses have just been verified. It gives a $`K`$-fixed form $`k`$ of type $`e`$ with

```math
k(g)=\sum_{\gamma\in\Gamma}(R_\infty(e)W_\gamma)(g).
```

For fixed $`g`$ and $`\gamma`$, put $`y=(x\gamma g)_\infty`$ and $`b=(x\gamma g)_f`$. Right multiplication by $`(u,1)`$ changes the archimedean coordinate from $`y`$ to $`yu`$ and leaves $`b`$ fixed. Consequently

```math
(R_\infty(e)W_\gamma)(g)=\mathbf 1_K(b)\int_{G_\infty}e(u)\overline{\alpha(yu)}\,du.
```

The integrand is absolutely integrable because $`e`$ is integrable and $`\alpha`$ is bounded. Complex conjugation commutes with the integral. The inversion property of the kernel gives $`\overline{e(u)}=e(u^{-1})`$, and the substitution $`v=yu`$ preserves left Haar measure. Therefore

```math
\overline{(R_\infty(e)W_\gamma)(g)}=\mathbf 1_K(b)\int_{G_\infty}\alpha(v)e(v^{-1}y)\,dv=\mathbf 1_K(b)e(y),
```

where the last equality is the defining identity for the chosen $`\alpha`$.

For every finite subset $`I\subseteq\Gamma`$, the integral triangle inequality and the uniform bound at $`g(u,1)`$ give

```math
\sum_{\gamma\in I}|(R_\infty(e)W_\gamma)(g)|\le\int_{G_\infty}|e(u)|\sum_{\gamma\in I}|W_\gamma(g(u,1))|\,du\le A|D|\int_{G_\infty}|e(u)|\,du.
```

Thus the convolution series is absolutely summable. Conjugating it term by term and substituting the computed summand yields the claimed identity for every $`g\in G`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ReproducingKernel.lean#L98-L114)

```lean
/-- Poincaré series: for a cusp kernel e, x ∈ G and a level K (`IsLevel`), there is a
K-fixed form k of type e on V with conj k(g) = ∑_{γ∈Γ} e((xγg)_∞)·1_K((xγg)_f) for all g ∈
G. -/
lemma Space.exists_kernel_form {s} (V : Space E n s) {e B} (he : IsCuspKernel B e) x (K : Subgroup
  (Gf E n)) [l : IsLevel K] : ∃ k : levelSpace (V.formRep e) K, ∀ g, starRingEnd ℂ (k.1 g) = ∑' γ :
  V.Γ, e (x * γ * g).1 * indicator K 1 (x * γ * g).2 := have ⟨α, H⟩ := he.exists_bump
  have s := (α.2.prod l.isCompact).preimage_smul x
  (exists_form_eq_tsum he.1 ⟨K, l.2⟩ (c := indicator _ (star α.toBoundedContinuousFunction <| x.1 *
    ·.1)) (by fun_prop (disch := exact s.measurableSet)) (fun _ k ↦ by simp [indicator, ← mul_assoc,
    K.mul_mem_cancel_right k]) (congrFun rfl) (mul_ne_top coe_ne_top
    (ProperSMul.isCompact_setOfPred_inter_nonempty s s).measure_ne_top) fun g ↦ by
    grw [← lintegral_count, ← lintegral_mul_right_eq_self, ← lintegral_indicator_const_le]
    gcongr; delta indicator; split
    grw [enorm_eq_nnnorm, ite_eq_left ⟨_, ⟨_, epsilon_spec_aux ⟨1⟩ (· • g ∈ _) ⟨_, ‹_›⟩,
      smul_smul ..⟩, ‹_›⟩, BoundedContinuousFunction.nnnorm_coe_le_nnnorm]
    simp).imp fun k h g ↦ by
    rw [h, Complex.conj_tsum]; congr with γ
    rw [← H, ← integral_mul_const, ← integral_mul_left_eq_self _ (x * γ * g).1]
    simp [realConv, indicator, mul_assoc, he.apply_inv, apply_ite, ← integral_conj]
    grind -ac [image_eq_zero_of_notMem_tsupport]
```
