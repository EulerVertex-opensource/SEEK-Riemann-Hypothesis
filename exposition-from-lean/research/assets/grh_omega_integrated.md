---
type: lemma
title: "Equivariance of the integrated Fock action under the adelic Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_real_multiplier_block_u, grh_mat_mul_vec_adelic_sum, grh_ext_of_vac_elem, grh_space_omega_u3f1, grh_integrated_integrated]
uses_definitions: [grh_space_omega, grh_integrated, grh_real_weil, grh_adelic_action, grh_real_action, grh_fin_action, grh_vac_elem, grh_adelic_sum, grh_weil_data, grh_space_2, grh_real_heis, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_weil_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.omega_integrated"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "91-96"
  statement_hash: "ba6a0d202d9e"
  proof_hash: "5d070e0a55fc"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and let $`s:n\to\mathbb Z^\times=\{\pm1\}`$. Fix a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and a matrix $`x\in\mathrm{GL}_n(\mathbb A_E)`$ for which $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite adeles. Here $`J_{\mathbb A_E}`$ uses the diagonal embedding of $`E`$ determined by the chosen embeddings.

Let $`g=(g_\infty,g_f)\in G(E,s)=G_\infty(E,s)\times G_f(E,n)`$, where $`G_\infty(E,s)=\prod_{\tau\mid\infty}U(\mathrm{diag}(s))`$ and $`G_f(E,n)=\{h\in\mathrm{GL}_n(\mathbb A_{E,f}):h^*h=1\}`$. Write $`\bigoplus_\tau g_\infty(\tau)`$ for the block-diagonal matrix with blocks $`g_\infty(\tau)`$. It acts on $`W_\infty=\mathbb C^{V_E^\infty\times n}`$ with signs $`\varepsilon(\tau,i)=s(i)`$.

Let $`v`$ belong to the Fock vacuum model for the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$, and let $`f\in\mathcal S(V)`$, the vacuum model for the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ on $`\mathbb A_E^n`$. Each model consists of integrable complex-valued functions $`c`$ satisfying $`c(z)=\int c(y)\beta(y,z)e(z-y)\,d\mu(y)`$ at every $`z`$, with its specified bicharacter, vacuum, and measure. On the Fock side, the vacuum is $`\exp(-\lVert z\rVert^2/2)`$ and the measure $`\mu_\infty`$ is Lebesgue measure divided by $`\pi^{|V_E^\infty\times n|}`$. On the adelic side the vacuum and measure are the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ and the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$.

Write $`\Sigma_s`$ for the coordinate isomorphism of the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md), $`\varrho_V`$ for the adelic Heisenberg operators, and $`I_V(v)f=\int_{W_\infty}v(y)\varrho_V(\Sigma_s(y,0))f\,d\mu_\infty(y)`$ for the [integrated Archimedean Heisenberg action](../definitions/grh_integrated.md). With $`\omega_V`$ the [adelic Weil representation](../definitions/grh_space_omega.md) and $`\omega^\infty_\varepsilon`$ the [Fock Weil representation](../definitions/grh_real_weil.md), one has the following equality in $`\mathcal S(V)`$.

```math
\omega_V(g)\bigl(I_V(v)f\bigr)
=I_V\Bigl(\omega^\infty_\varepsilon\bigl(\textstyle\bigoplus_\tau g_\infty(\tau)\bigr)v\Bigr)\bigl(\omega_V(1,g_f)f\bigr).
```

## Proof

Write $`W_f=\mathbb A_{E,f}^n`$. Let $`p\boxtimes q`$ denote the external product $`p\boxtimes_{\Sigma_s}q`$ for the orthogonal sum $`\Sigma_s`$, with $`p`$ in the Fock model and $`q`$ in the finite vacuum model. If $`\varphi^\circ_V`$ is the adelic [vacuum vector](../definitions/grh_vac_elem.md) and $`J_f(q)`$ is the integrated operator for the restricted Heisenberg action $`b\mapsto\varrho_V(\Sigma_s(0,b))`$, the definition of the external product gives $`p\boxtimes q=I_V(p)J_f(q)\varphi^\circ_V`$. Applying the [composition rule for integrated Archimedean Heisenberg operators](grh_integrated_integrated.md) to $`J_f(q)\varphi^\circ_V`$ gives

```math
I_V(v)(p\boxtimes q)=p(0)\,(v\boxtimes q).
```

Write $`B=\bigoplus_\tau g_\infty(\tau)`$, set $`R=\omega^\infty_\varepsilon(B)`$, and let $`F=\omega_{\mathcal A_f}(g_f)`$ be the operator at $`g_f`$ in the [Weil representation](../definitions/grh_weil_rep.md) of the [finite adelic multiplier action](../definitions/grh_fin_action.md) $`\mathcal A_f`$. Write $`\beta_{\mathbb A},\beta_\infty,\beta_f`$ for the adelic, Fock, and finite bicharacters, $`\varphi^\circ_{\mathbb A},\varphi^\circ_\infty,\varphi^\circ_f`$ for the corresponding vacuum functions, $`\mu_f`$ for the finite Haar measure, and $`K_i(u,z)=\beta_i(u,z)\varphi^\circ_i(z-u)`$ for $`i\in\{\infty,f\}`$. In each vacuum model, the bicharacter has modulus $`1`$ and the vacuum satisfies $`|e|\le 1`$, so the reproducing identity gives $`|c(z)|\le\int|c(y)|\,d\mu(y)=\|c\|`$ at every point $`z`$; hence point evaluation is a bounded linear functional and commutes with the model-valued Bochner integrals defining $`I_V(p)`$, $`J_f(q)`$, and the Weil operators.

We first evaluate $`p\boxtimes q=I_V(p)J_f(q)\varphi^\circ_V`$ at $`\Sigma_s(a,b)`$ for $`(a,b)\in W_\infty\times W_f`$. By the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md), $`\Sigma_s`$ is additive and splits both the bicharacter and the vacuum:

```math
\beta_{\mathbb A}\bigl(\Sigma_s(y,t),\Sigma_s(a,b)\bigr)=\beta_\infty(y,a)\,\beta_f(t,b),
\qquad
\varphi^\circ_{\mathbb A}\bigl(\Sigma_s(a-y,b-t)\bigr)=\varphi^\circ_\infty(a-y)\,\varphi^\circ_f(b-t).
```

In particular, $`\bigl(\varrho_V(\Sigma_s(y,t))\varphi^\circ_V\bigr)\bigl(\Sigma_s(a,b)\bigr)=K_\infty(y,a)\,K_f(t,b)`$. Commuting point evaluation with $`I_V(p)`$ and then with $`J_f(q)`$, and using $`\beta_f(0,b)=1`$ and $`\beta_\infty(0,a-y)=1`$, we obtain

```math
\bigl(J_f(q)\varphi^\circ_V\bigr)\bigl(\Sigma_s(a-y,b)\bigr)
=\varphi^\circ_\infty(a-y)\int_{W_f}q(t)\,K_f(t,b)\,d\mu_f(t)
=\varphi^\circ_\infty(a-y)\,q(b)
```

by the reproducing identity for $`q`$, and therefore

```math
(p\boxtimes q)\bigl(\Sigma_s(a,b)\bigr)
=q(b)\int_{W_\infty}p(y)\,K_\infty(y,a)\,d\mu_\infty(y)
=p(a)\,q(b)
```

by the reproducing identity for $`p`$.

The [compatibility of adelic matrix multiplication with the archimedean–finite decomposition](grh_mat_mul_vec_adelic_sum.md) gives $`g\cdot\Sigma_s(y,t)=\Sigma_s(By,g_ft)`$ for all $`(y,t)\in W_\infty\times W_f`$. The adelic multiplier $`\Delta(g)`$ is the product of the archimedean multipliers times the finite multiplier $`\Delta_f(g_f)`$, and by the [formula for the real multiplier of a block-diagonal matrix](grh_real_multiplier_block_u.md), the archimedean product equals the real multiplier $`\Delta_\infty(B)`$, so $`\Delta(g)=\Delta_\infty(B)\,\Delta_f(g_f)`$. Evaluating the defining Bochner integral of $`\omega_V(g)(p\boxtimes q)`$ at $`\Sigma_s(a,b)`$ and changing variables via $`w=\Sigma_s(y,t)`$—under which the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$ is the pushforward of $`\mu_\infty\otimes\mu_f`$ since $`\Sigma_s`$ has the same underlying coordinate map as $`\Sigma_{\mathbf 1}`$—gives

```math
\bigl(\omega_V(g)(p\boxtimes q)\bigr)\bigl(\Sigma_s(a,b)\bigr)
=\Delta(g)\int_{W_\infty\times W_f}p(y)\,q(t)\,K_\infty(By,a)\,K_f(g_ft,b)\,d(\mu_\infty\otimes\mu_f)(y,t).
```

Since the kernels $`y\mapsto K_\infty(By,a)`$ and $`t\mapsto K_f(g_ft,b)`$ are continuous and bounded in modulus by $`1`$, and since $`p\in L^1(\mu_\infty)`$ and $`q\in L^1(\mu_f)`$, the two factors $`y\mapsto p(y)K_\infty(By,a)`$ and $`t\mapsto q(t)K_f(g_ft,b)`$ are measurable and integrable, and their product is bounded in modulus by the integrable majorant $`|p(y)|\,|q(t)|`$. By Fubini's theorem, the multiplier factorization $`\Delta(g)=\Delta_\infty(B)\,\Delta_f(g_f)`$, and the defining Weil integrals for $`Rp`$ and $`Fq`$ evaluated at $`a`$ and $`b`$,

```math
\bigl(\omega_V(g)(p\boxtimes q)\bigr)\bigl(\Sigma_s(a,b)\bigr)
=\left(\Delta_\infty(B)\int_{W_\infty}p(y)\,K_\infty(By,a)\,d\mu_\infty(y)\right)
\left(\Delta_f(g_f)\int_{W_f}q(t)\,K_f(g_ft,b)\,d\mu_f(t)\right)
=(Rp)(a)\,(Fq)(b)
=(Rp\boxtimes Fq)\bigl(\Sigma_s(a,b)\bigr).
```

Since $`\Sigma_s`$ is surjective, this proves the first identity below; specializing $`g_\infty`$ to the identity (so $`B=1`$ and $`\omega^\infty_\varepsilon(1)=\mathrm{id}`$) gives the second:

```math
\omega_V(g)(p\boxtimes q)=Rp\boxtimes Fq,
\qquad
\omega_V(1,g_f)(p\boxtimes q)=p\boxtimes Fq.
```

For fixed $`g`$ and $`v`$, the two sides are continuous complex-linear operators in $`f`$. By [extensionality on Weil transforms of Heisenberg translates of the vacuum](grh_ext_of_vac_elem.md) applied at the identity, it suffices to compare them on every vector $`\varrho_V(y)\varphi^\circ_V`$ with $`y\in\mathbb A_E^n`$. Write $`y=\Sigma_s(a,b)`$ and let $`p`$ and $`q`$ be the translates of the real and finite vacuum vectors by their respective Heisenberg operators at $`a`$ and $`b`$. By the pointwise product formula $`(u\boxtimes w)(\Sigma_s(a',b'))=u(a')w(b')`$ and the vacuum and bicharacter factorizations, $`\varphi^\circ_\infty\boxtimes\varphi^\circ_f=\varphi^\circ_V`$ and Heisenberg operators act factorwise on external products, so $`\varrho_V(y)\varphi^\circ_V=p\boxtimes q`$.

On this vector, the left-hand operator gives $`\omega_V(g)\bigl(p(0)\,(v\boxtimes q)\bigr)=p(0)\,(Rv\boxtimes Fq)`$ by complex linearity and the first tensor action identity. The right-hand operator gives $`I_V(Rv)(p\boxtimes Fq)=p(0)\,(Rv\boxtimes Fq)`$ by the second tensor action identity and the integrated composition identity. Thus the operators agree on every translated vacuum, and extensionality gives their equality on all of $`\mathcal S(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L91-L96)

```lean
/-- For g = (g_∞, g_f) in the adelic unitary group, ω(g)(v⊗f) = (ω(g_∞)v) ⊗ ω(g_f)f, where g_∞
acts on the real datum v in the Fock model. -/
lemma omega_integrated : V.ω g (V.integrated v f) = V.integrated (realWeil (blockU g.1) v)
  (V.ω g.2 f) := have k g := weilRep_tmul _ adelicAction (realAction _)
                   finAction congr($(realMultiplier_blockU _) * _).symm (mat_mulVec_adelicSum g)
  by congrm $((V.ext_of_vacElem 1 fun _ ↦ ?_ : _ * _ =
    V.integrated _ * _)) f; simp [-ω_ϱ]; erw [vacElem, ← (adelicSum ..).tmul_vacElem, heisOp_tmul,
    integrated_integrated, k, map_smul, k, eq_comm, integrated_integrated]; simp; rfl
```
