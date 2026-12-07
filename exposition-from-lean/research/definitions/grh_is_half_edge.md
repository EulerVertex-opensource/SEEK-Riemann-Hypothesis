---
type: definition
title: "Half-edge condition for theta lifts"
status: draft
depends_on: [grh_is_cusp_kernel, grh_real_inner, grh_space_2, grh_theta_kernel, grh_integrated, grh_weil_data, grh_fock_space, grh_poly_vector, grh_space_lift, grh_space_quot_measure, grh_space_is_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsHalfEdge"
  module: "Lib.Weil.Lift.Edge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Edge.lean"
  lines: "29-35"
  statement_hash: "fd3046cffeab"
  proof_hash: "d5a40d4a6486"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',\iota`$ be finite index sets, with sign functions $`s:n\to\{\pm1\}`$, $`t:n'\to\{\pm1\}`$, and $`\eta:\iota\to\{\pm1\}`$. Write $`G_{s,\infty}=G_\infty(E,s)`$ and $`G_s=G_{s,\infty}\times G_f(E,n)`$, and use the corresponding notation for $`t`$ and $`n'`$. The archimedean group is the product, over the infinite places of $`E`$, of the complex unitary groups for the indicated diagonal sign matrix. The finite adelic group is the unitary group for the identity matrix. Put $`I=V_E^\infty\times\iota`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and $`\varepsilon(w,i)=\eta(i)`$. Let $`\mathcal F_\varepsilon`$ be the [Fock model](grh_fock_space.md) for $`\varepsilon`$ on $`\mathbb C^I`$, equipped with its $`L^1`$ norm for the measure $`\mu=\pi^{-|I|}`$ times Lebesgue measure. Fix a family $`\Omega:G_{s,\infty}\times G_{t,\infty}\to\mathcal L_{\mathbb C}(\mathcal F_\varepsilon,\mathcal F_\varepsilon)`$ of continuous complex-linear operators, functions $`e:G_{s,\infty}\to\mathbb C`$ and $`e':G_{t,\infty}\to\mathbb C`$, and $`\Phi\in\mathcal F_\varepsilon`$.

We say that $`\Phi`$ is a half edge for $`\Omega`$ from $`e`$ to $`e'`$ if the following three conditions hold.

1. **Cusp kernel at the source.** The function $`e`$ is a [cusp kernel of order zero](grh_is_cusp_kernel.md). In detail, it is continuous and integrable, $`e(g^{-1})=\overline{e(g)}`$ for every $`g`$, $`e(1)\ne0`$, and for all $`a,b\in G_{s,\infty}`$,

   $`\displaystyle \int_{G_{s,\infty}} e(z)e((za)^{-1}b)\,dz=\frac{e(a^{-1})}{e(1)}e(b).`$

   The function $`e`$ is bounded, $`x\mapsto |e(x)|\prod_w\|x_w\|_{\mathrm{op}}`$ is integrable, and there exists $`\beta\in C_c(G_{s,\infty},\mathbb C)`$ such that $`\int_{G_{s,\infty}}\beta(x)e(x^{-1}b)\,dx=e(b)`$ for every $`b\in G_{s,\infty}`$. Here $`x_w`$ is the underlying complex matrix at the infinite place $`w`$.

2. **Nonvanishing inner product.** Using the [sesquilinear pairing](grh_real_inner.md) $`\langle u,v\rangle_{\mathcal F}=\int_{\mathbb C^I}\overline{u(z)}v(z)\,d\mu(z)`$, the following integral is nonzero:

   $`\displaystyle \int_{G_{s,\infty}}\langle\Phi,\Omega(x,1)\Phi\rangle_{\mathcal F}\,\frac{\overline{e(x)}}{e(1)}\,dx\ne0.`$

3. **Lifts are forms and convolutions.** For every $`v`$ in the image of the [polynomial vector map](grh_poly_vector.md) for $`\varepsilon`$, there exists $`\alpha\in C_c(G_{t,\infty},\mathbb C)`$ with the following property. The polynomial vectors are the functions $`z\mapsto P(\zeta(z))\exp(-\sum_{i\in I}|z_i|^2/2)`$ for complex polynomials $`P`$ in variables indexed by $`I`$, where $`\zeta(z)_i=\overline{z_i}`$ when $`\varepsilon(i)=1`$ and $`\zeta(z)_i=z_i`$ when $`\varepsilon(i)=-1`$.

   For this same $`\alpha`$, take any [Hermitian spaces with a chosen adelic point](grh_space_2.md) $`V`$ for $`(E,\iota,\eta)`$, $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',t)`$, any $`y:G_s\to\mathbb C`$, $`f\in\mathcal S(V)`$, and any [theta kernel](grh_theta_kernel.md) $`K\in\mathcal K^{S,T}(\mathcal S(V))`$. Here such a space for $`(E,m,u)`$ consists of a pair $`(J,a)`$ with $`J`$ an $`m\times m`$ matrix over $`E`$ and $`a\in\mathrm{GL}_m(\mathbb A_E)`$ for which $`a^*Ja`$, with $`J`$ embedded adelically, equals $`\mathrm{diag}(u)`$ at every infinite place and the identity at the finite places. The space $`\mathcal S(V)`$ is the adelic Heisenberg vacuum model for $`V`$. Write $`(u,h)\mapsto I_V(u)h`$ for the [integrated Heisenberg action](grh_integrated.md), the bounded bilinear map $`\mathcal F_\varepsilon\times\mathcal S(V)\to\mathcal S(V)`$ given by integration against the real part of the Heisenberg representation in Fock coordinates. Write $`\omega_K`$ for the action of $`G_s\times G_t`$ and $`\theta_K`$ for the continuous linear functional of the theta kernel.

   Assume the following identity holds for every $`a\in G_{s,\infty}`$, $`b\in G_{t,\infty}`$, $`u\in\mathcal F_\varepsilon`$, and $`h\in\mathcal S(V)`$:

   $`\displaystyle \omega_K\bigl((a,1),(b,1)\bigr)I_V(u)h=I_V\bigl(\Omega(a,b)u\bigr)h.`$

   Assume also that $`y`$ is a form of type $`e`$ for $`S`$. Define the [theta lift](grh_space_lift.md) $`\Theta_K(\varphi,y):G_t\to\mathbb C`$ and $`F:G_t\to\mathbb C`$ by

   $`\displaystyle \Theta_K(\varphi,y)(g')=\int_{G_s}\theta_K\bigl(\omega_K(g,g')\varphi\bigr)y(g)\,d\mu_S(g),\qquad F=\Theta_K(I_V(\Phi)f,y),`$

   where $`\mu_S`$ is the [cutoff-weighted measure](grh_space_quot_measure.md) on $`G_s`$ used for quotient integration. Both of the following must hold. For every open subgroup $`L\le G_f(E,n')`$, if $`F`$ is right $`L`$-invariant, that is, $`F(g'(1,k))=F(g')`$ for all $`k\in L`$ and $`g'\in G_t`$, then $`F`$ is a form of type $`e'`$ for $`T`$. Also, for every $`g'\in G_t`$,

   $`\displaystyle \Theta_K(I_V(v)f,y)(g')=\int_{G_{t,\infty}}\alpha(b)F(g'(b,1))\,db.`$

   The open-subgroup implication applies to the first conclusion. The convolution equality holds under the two preceding assumptions on the action and on $`y`$.

A [form of type](grh_space_is_form.md) $`k`$ for a space $`U`$ is a continuous bounded function $`H`$ on its adelic group, left invariant under the embedded rational unitary subgroup of $`U`$ and right invariant under some open subgroup of its finite adelic group. It also satisfies $`R_\infty(k)H=H`$ if $`k`$ is integrable, where the right archimedean convolution is $`(R_\infty(k)H)(g)=\int k(x)H(g(x,1))\,dx`$. The archimedean integrals use the groups' fixed Haar measures. The displayed integrals are Bochner integrals, which are zero for a nonintegrable integrand.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Edge.lean#L29-L35)

```lean
/-- e is a cusp kernel of order 0; ∫ ⟨Φ, Ω(x,1)Φ⟩ ē(x)/e(1) dx ≠ 0; for theta kernels over Ω,
lifts of forms of type e by Φ⊗f with a level have type e', and lifts by v⊗f, v polynomial,
are R(α_v) of them, α_v in C_c. -/
structure IsHalfEdge where
  isCuspKernel_source : IsCuspKernel 0 e
  inner_ne_zero : ∫ x, realInner Φ (Ω (x, 1) Φ) * (conj (e x) / e 1) ≠ 0
  lift_isForm_and_eq_realConv : ∀ v ∈ range (polyVector _), ∃ α : C_c(_, ℂ), ∀ {V : Space E ι η} {S
    T y f} (Θ : ThetaKernel _ S T), (∀ x y v f, Θ.ω ((x, 1), y, 1) (V.integrated v f) =
    V.integrated (Ω (x, y) v) f) → S.IsForm e y → let F := S.lift Θ (V.integrated Φ f) y; (∀ K :
      OpenSubgroup _, HasLevel F K → T.IsForm e' F) ∧ S.lift Θ (V.integrated v f) y = realConv α F
```
