---
type: lemma
title: "Integral of an automorphic function against an algebraic form on a standard unitary space"
status: draft
source:
  kind: note
depends_on: [grh_integral_eq_class_integral_of_is_level, grh_is_automorphic_alg_form_coeff, grh_is_haar_measure_haar_u, grh_is_probability_measure_haar_u, grh_weyl_norm_sq_weyl_eval_perm_array, grh_weyl_gram_pos_def, grh_scalar_of_commute_schur, grh_schur_map]
uses_definitions: [grh_conj_weyl_rep, grh_highest_vector, grh_of_alg_form, grh_space_quot_measure, grh_weyl_index, grh_std_level_index, grh_class_integral, grh_gram_form, grh_alg_form_coeff, grh_is_level_2, grh_haar_u, grh_weyl_norm_sq, grh_formalization_conventions, grh_schur_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.integral_mul_eq_classIntegral"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "58-62"
  statement_hash: "71e04aa4133b"
  proof_hash: "3f28253ee8df"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`S_\infty`$ be its set of infinite places, and let $`n`$ be a finite index set of cardinality $`N`$. Fix maps $`\kappa:S_\infty\to\mathbb N\to\mathbb N`$, $`e:S_\infty\to\mathbb Z`$, and $`l:S_\infty\to n\to\mathbb Z`$. Let $`s:n\to\mathbb Z^\times`$ and let $`V=(J,y)`$ be a space with signs $`s`$. Thus $`J`$ is a matrix over $`E`$ and $`y`$ is an invertible adelic matrix such that $`y^*J_{\mathbb A_E}y`$ is $`\mathrm{diag}(s)`$ at the infinite places and the identity at the finite places, where $`J_{\mathbb A_E}`$ is the adelic image of $`J`$. Assume $`V`$ is standard, meaning that $`s_i=1`$ for every $`i\in n`$ and $`y=1`$. The Gram condition then gives $`J=I_n`$ by injectivity of the adelic embedding.

Write $`G=G_\infty\times G_f`$, where $`G_\infty=\prod_{w\in S_\infty}U(\mathrm{diag}(s))`$ and $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$. Let $`T=I_{n,\kappa}`$ be the finite [Weyl index set](../definitions/grh_weyl_index.md) of families of chosen standard fillings, put $`W=\mathbb C^T`$ and $`d=|T|`$, and let $`\rho_s=\overline\rho_{\kappa,e}`$, the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) for the signs $`s`$, act on $`W`$ by the Weyl matrices of the entrywise complex conjugates of the archimedean components. Write $`\langle\cdot,\cdot\rangle_{G_{n,\kappa}}`$ for the [Gram form on Weyl coordinates](../definitions/grh_gram_form.md), conjugate-linear in its first argument and linear in its second. Let $`v^+=v^+_{\kappa,l}`$ be the [highest weight coordinate vector](../definitions/grh_highest_vector.md), the Weyl evaluation vector at the array whose row $`(w,i)`$ has a $`1`$ exactly in column $`\#\{j\in n:l(w,j)>l(w,i)\}`$ and zeros elsewhere.

Let $`\phi:G_f\to W`$ be a smooth algebraic form of weight $`(\kappa,e)`$. This means that its right stabilizer is open and that $`\phi(\gamma_f g)=\rho_1(\gamma_\infty)\phi(g)`$ for all $`\gamma\in U(I_n)(E)`$ and $`g\in G_f`$, where $`U(I_n)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^*\gamma=I_n\}`$ and $`\gamma_f`$ and $`\gamma_\infty`$ are the finite and archimedean images of $`\gamma`$ in the standard space. Let $`F_\phi(x,g)=\langle v^+,\rho_s(x^{-1})\phi(g)\rangle_{G_{n,\kappa}}`$ be its [highest-vector coefficient](../definitions/grh_of_alg_form.md). Assume that for every $`w\in S_\infty`$ the map $`l(w,\cdot)`$ is injective and that for every $`i\in n`$ there exists $`p\in\mathbb N`$ with $`p< N`$ such that

```math
l(w,i)=2\left(e(w)+\sum_{p< h< N}\kappa(w,h)\right)+N-1-2p,
```

where the expression on the right is evaluated in $`\mathbb Z`$.

Let $`K`$ be an open subgroup of $`G_f`$ contained in $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, and put $`m=[K_0:K]`$. Write $`\Gamma_V\subseteq G`$ for the rational subgroup of $`V`$ and $`\mu_V`$ for the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G`$, obtained by weighting Haar measure by a cutoff for counting measure on $`\Gamma_V`$. Let $`\Phi:G\to\mathbb C`$ be continuous, left $`\Gamma_V`$-invariant, and right invariant under $`\{1\}\times K'`$ for some open subgroup $`K'\subseteq G_f`$. Let $`L`$ assign to every $`g\in G_f`$ a complex-linear functional $`L_g:W\to\mathbb C`$. Assume that for every $`x\in G_\infty`$ and every $`g\in G_f`$,

```math
\Phi(x,g)=L_g(\rho_s(x)v^+).
```

Write $`\Gamma_f=\Gamma_{I_n,f}`$ for the image of $`U(I_n)(E)`$ in $`G_f`$. For a function $`u:G_f\to\mathbb C`$, write $`\int_{\Gamma_f\backslash G_f}u(g)\,dg_K`$ for the [class integral normalized](../definitions/grh_class_integral.md) at $`K`$. It is the class sum at $`K_u=K\cap\{k\in G_f:\forall g\in G_f,\ u(gk)=u(g)\}`$ divided by $`[K:K_u]`$. The class sum runs over double cosets $`c\in\Gamma_f\backslash G_f/K_u`$ and weights $`u(g_c)`$ by the inverse cardinality of $`\Gamma_f\cap g_cK_u g_c^{-1}`$ for a chosen representative $`g_c`$. Indices and stabilizer cardinalities are taken to be zero when infinite, and the sum is zero when its summands have infinite support. Then

```math
\int_G \Phi(a)F_\phi(a)\,d\mu_V(a)
=(dm)^{-1}\int_{\Gamma_f\backslash G_f}L_g(\phi(g))\,dg_K.
```

The natural-number factors $`d`$ and $`m`$ are viewed as complex numbers, with $`0^{-1}=0`$. The integral over $`G`$ uses item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

By the definition of the coefficient map, $`F_\phi`$ is the [coefficient](../definitions/grh_alg_form_coeff.md) $`F^{\lambda}_\phi`$ of $`\phi`$ along the fixed linear functional $`\lambda=\langle v^+,\cdot\rangle_{G_{n,\kappa}}`$. Hence, by [the automorphy of coefficients of algebraic forms](grh_is_automorphic_alg_form_coeff.md), $`F_\phi`$ is automorphic for $`V`$. The pointwise product $`P=\Phi F_\phi`$ is continuous because complex multiplication is continuous, and it is left $`\Gamma_V`$-invariant because both factors are. In particular, an open subgroup under which both factors are right invariant is obtained by intersecting their respective open subgroups.

Applying [the expression of adelic quotient integration as a finite-adelic class integral](grh_integral_eq_class_integral_of_is_level.md) to $`P`$ at the level $`K`$ gives

```math
\int_G P(a)\,d\mu_V(a)=m^{-1}\int_{\Gamma_f\backslash G_f}\left(\int_{G_\infty}P(x,g)\,d\nu_\infty(x)\right)dg_K,
```

where $`\nu_\infty`$ is the product of the measures fixed on the archimedean unitary groups. By the definition of the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) and standardness $`s=1`$, each archimedean factor of $`G_\infty=\prod_{w\in S_\infty}U(I_n;\mathbb C)`$ is the closed set of matrices satisfying $`x^*x=I_n`$, and it is compact because every column has norm one. Each factor carries the [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_{I_n}`$. The identity form is a Hermitian involution, so this is a left Haar measure by [the Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution](grh_is_haar_measure_haar_u.md) with total mass $`1`$ by [the Cayley-chart measure on the compact unitary group has total mass one](grh_is_probability_measure_haar_u.md). Hence $`G_\infty`$ is a compact topological group and $`\nu_\infty`$ is a left Haar probability measure on $`G_\infty`$, so $`\nu_\infty(G_\infty)=1`$.

Next, compute $`\langle v^+,v^+\rangle_{G_{n,\kappa}}`$. By the Harish–Chandra parameter hypothesis, each $`l(w,\cdot)\colon n\to\mathbb Z`$ is injective on the finite set $`n`$ of cardinality $`N`$. Sorting $`n`$ in decreasing order of $`l(w,\cdot)`$ shows that $`f_w(i)=\#\{j\in n:l(w,j)>l(w,i)\}`$ is a bijection from $`n`$ onto $`\{0,\dots,N-1\}`$ (with empty target when $`N=0`$). By definition of the [highest weight coordinate vector](../definitions/grh_highest_vector.md), $`v^+`$ is the Weyl evaluation vector at the indicator array $`\delta_f`$ of $`f=(f_w)_{w\in S_\infty}`$. By [Weyl evaluation at a permutation array has squared Gram norm one](grh_weyl_norm_sq_weyl_eval_perm_array.md), its [Weyl squared norm](../definitions/grh_weyl_norm_sq.md) is $`\|v^+\|_{G_{n,\kappa}}^2=\mathrm{Re}\langle v^+,v^+\rangle_{G_{n,\kappa}}=1`$. By [positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md), $`G_{n,\kappa}`$ is Hermitian and positive definite, so $`\langle v^+,v^+\rangle_{G_{n,\kappa}}`$ is real and equals $`\|v^+\|_{G_{n,\kappa}}^2=1`$. Since an empty sum is zero, this also shows that $`T=I_{n,\kappa}`$ is nonempty, so $`d=|T|\ge 1`$.

Fix $`g\in G_f`$. The hypothesis on $`\Phi`$ and the formula for $`F_\phi`$ (with $`s=1`$) give $`P(x,g)=L_g(\rho_1(x)v^+)\langle v^+,\rho_1(x^{-1})\phi(g)\rangle_{G_{n,\kappa}}`$. Write $`R(x)\in\mathrm{Mat}_{T\times T}(\mathbb C)`$ for the matrix representing $`\rho_1(x)`$ on $`W=\mathbb C^T`$, so that $`x\mapsto R(x)`$ is a monoid homomorphism (satisfying $`R(1)=\mathbf 1_T`$ and $`R(xy)=R(x)R(y)`$, whence $`R(x^{-1})=R(x)^{-1}`$), and let $`M\in\mathrm{Mat}_{T\times T}(\mathbb C)`$ be the matrix of the rank-one linear map $`u\mapsto\langle v^+,u\rangle_{G_{n,\kappa}}v^+`$ on $`W`$. By definition of the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md), $`R(x)=\bigl(\prod_{w\in S_\infty}\det(\overline{x_w})^{e(w)}\bigr)S_\kappa((\overline{x_w})_{w\in S_\infty})`$. To see that $`x\mapsto R(x)`$ is continuous on $`G_\infty`$, let $`\mathcal P=\mathbb C[X_{w,a,b}\mid w\in S_\infty,\ a,b\in n]`$ be the complex polynomial ring in one indeterminate per matrix entry at each infinite place, and let $`Z=(Z_w)_{w\in S_\infty}`$ be the tuple of generic $`n\times n`$ matrices over $`\mathcal P`$ with $`(Z_w)_{a,b}=X_{w,a,b}`$. For any $`x=(x_w)_{w\in S_\infty}\in G_\infty`$, let $`\mathrm{ev}_{\overline x}\colon\mathcal P\to\mathbb C`$ be the $`\mathbb C`$-algebra homomorphism (in particular, unital ring homomorphism) sending each $`X_{w,a,b}`$ to $`\overline{(x_w)_{a,b}}`$, so that applying $`\mathrm{ev}_{\overline x}`$ entrywise to $`Z`$ gives $`Z^{\mathrm{ev}_{\overline x}}=(\overline{x_w})_{w\in S_\infty}`$. Since $`S_\infty`$ and $`n`$ are finite and the source and target row sets at every $`w\in S_\infty`$ both equal $`n`$, we have $`|n|\le |n|`$ and the intermediate-height condition (for $`|n|< h<|n|`$) is vacuous. Applying [Schur matrices commute with extension of coefficients](grh_schur_map.md) to $`Z`$ and $`\mathrm{ev}_{\overline x}`$ therefore yields

```math
S_\kappa\bigl((\overline{x_w})_{w\in S_\infty}\bigr)
=S_\kappa^{\mathbb C}\bigl(Z^{\mathrm{ev}_{\overline x}}\bigr)
=\mathrm{ev}_{\overline x}\bigl(S_\kappa^{\mathcal P}(Z)\bigr).
```

Thus each $`(i,j)`$-entry of $`S_\kappa((\overline{x_w})_{w\in S_\infty})`$ is the evaluation at $`(\overline{x_w})_{w\in S_\infty}`$ of the fixed polynomial $`S_\kappa^{\mathcal P}(Z)_{ij}\in\mathcal P`$. Since coordinate projection, inclusion into $`\mathrm{Mat}_{n\times n}(\mathbb C)`$, entrywise complex conjugation, and polynomial evaluation over $`\mathbb C`$ are continuous, every entry of $`S_\kappa((\overline{x_w})_{w\in S_\infty})`$ varies continuously with $`x\in G_\infty`$; as $`T`$ is finite, the matrix-valued map $`x\mapsto S_\kappa((\overline{x_w})_{w\in S_\infty})`$ is continuous. Likewise, for each $`w\in S_\infty`$, $`\det(\overline{x_w})`$ is a continuous, nowhere-vanishing function of $`x\in G_\infty`$, so $`x\mapsto\det(\overline{x_w})^{e(w)}`$ is continuous (using continuity of inversion on $`\mathbb C^\times`$ when $`e(w)<0`$), and since $`S_\infty`$ is finite their product $`x\mapsto\prod_{w\in S_\infty}\det(\overline{x_w})^{e(w)}`$ is continuous. Hence $`x\mapsto R(x)`$ is continuous on $`G_\infty`$. Because inversion on the topological group $`G_\infty`$ and matrix multiplication on $`\mathrm{Mat}_{T\times T}(\mathbb C)`$ are continuous, the map $`x\mapsto R(x)MR(x^{-1})`$ is continuous on the compact group $`G_\infty`$, and therefore bounded and Borel measurable, hence $`\nu_\infty`$-integrable with respect to the finite Borel measure $`\nu_\infty`$.

Set $`B=\int_{G_\infty}R(x)MR(x^{-1})\,d\nu_\infty(x)\in\mathrm{Mat}_{T\times T}(\mathbb C)`$. Every complex-linear functional $`\ell\colon\mathrm{Mat}_{T\times T}(\mathbb C)\to\mathbb C`$ is continuous on this finite-dimensional space and commutes with the Bochner integral, giving $`\ell(B)=\int_{G_\infty}\ell(R(x)MR(x^{-1}))\,d\nu_\infty(x)`$. For any $`y\in G_\infty`$ and any complex-linear functional $`\eta`$ on $`\mathrm{Mat}_{T\times T}(\mathbb C)`$, applying this to $`\ell(A)=\eta(AR(y))`$ and $`\ell(A)=\eta(R(y)A)`$ and using left invariance of $`\nu_\infty`$ under $`x\mapsto yx`$ together with $`R(yx)=R(y)R(x)`$ and $`R((yx)^{-1})R(y)=R(x^{-1})`$ yields $`\eta(BR(y))=\eta(R(y)B)`$. Since linear functionals separate matrices, $`BR(y)=R(y)B`$ for all $`y\in G_\infty`$.

Now let $`u=(u_w)_{w\in S_\infty}`$ be any tuple of $`n\times n`$ complex matrices satisfying $`u_w^*u_w=\mathbf 1_n`$ for every $`w\in S_\infty`$. Because $`n`$ is finite, each $`u_w`$ is invertible with $`u_w^{-1}=u_w^*`$, and taking entrywise complex conjugates gives $`\overline{u_w}^*\overline{u_w}=\overline{u_w^*u_w}=\mathbf 1_n`$, so $`y=(\overline{u_w})_{w\in S_\infty}\in G_\infty`$. Since $`\overline{y_w}=u_w`$, the definition of $`\rho_1`$ gives $`R(y)=\bigl(\prod_{w\in S_\infty}\det(u_w)^{e(w)}\bigr)S_\kappa(u)`$. Each $`u_w`$ is invertible, so the scalar factor $`c=\prod_{w\in S_\infty}\det(u_w)^{e(w)}\in\mathbb C`$ is nonzero; cancelling $`c`$ from $`BR(y)=R(y)B`$ yields $`BS_\kappa(u)=S_\kappa(u)B`$. The [Schur matrices](../definitions/grh_schur_2.md) for the set of infinite places $`S_\infty`$, the constant family of finite row sets $`w\mapsto n`$, and $`\kappa`$ have exactly the same row and column set $`T`$ as $`B`$. Since the commutation holds for every unitary tuple, [Schur’s lemma for tuples of unitary matrices](grh_scalar_of_commute_schur.md) gives $`B=z\,\mathbf 1_T`$ for some $`z\in\mathbb C`$.

Taking $`\ell=\mathrm{tr}`$ gives

```math
dz=\mathrm{tr}(B)=\int_{G_\infty}\mathrm{tr}\bigl(R(x)MR(x^{-1})\bigr)\,d\nu_\infty(x)=\int_{G_\infty}\mathrm{tr}(M)\,d\nu_\infty(x)=\nu_\infty(G_\infty)\mathrm{tr}(M)=1,
```

using cyclicity of the trace, $`\nu_\infty(G_\infty)=1`$, and $`\mathrm{tr}(M)=\langle v^+,v^+\rangle_{G_{n,\kappa}}=1`$ (as $`M`$ represents $`u\mapsto\langle v^+,u\rangle_{G_{n,\kappa}}v^+`$). Since $`d\ge 1`$, we get $`z=d^{-1}`$ and $`B=d^{-1}\mathbf 1_T`$. Applying $`\ell(B)=\int_{G_\infty}\ell(R(x)MR(x^{-1}))\,d\nu_\infty(x)`$ to $`\ell(A)=L_g(A\phi(g))`$ then gives

```math
\int_{G_\infty}P(x,g)\,d\nu_\infty(x)
=\int_{G_\infty}L_g\bigl(R(x)MR(x^{-1})\phi(g)\bigr)\,d\nu_\infty(x)
=L_g\bigl(B\phi(g)\bigr)
=d^{-1}L_g(\phi(g)),
```

since $`R(x)MR(x^{-1})\phi(g)=\langle v^+,\rho_1(x^{-1})\phi(g)\rangle_{G_{n,\kappa}}\,\rho_1(x)v^+`$ and $`L_g`$ is complex-linear.

Substitute this pointwise equality in the class integral. Since $`d^{-1}\ne 0`$, the functions $`g\mapsto d^{-1}L_g(\phi(g))`$ and $`g\mapsto L_g(\phi(g))`$ have the same right stabilizer. Thus their class integrals use the same level, index, representatives and stabilizer weights. Scaling the summands by $`d^{-1}`$ preserves their support, so the finite-support sum scales by $`d^{-1}`$ in both the finite- and infinite-support cases. The resulting scalar is $`m^{-1}d^{-1}=(dm)^{-1}`$ in $`\mathbb C`$, including when either factor is zero by item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L58-L62)

```lean
/-- On a standard space, for l = 2λ the parameter of (κ, e), φ a smooth algebraic form and Φ
automorphic with Φ(x, g) = L_g(ρ(x)v⁺), L_g linear: ∫_{[G]} ΦF_φ = (dim ρ)⁻¹ ∫_{Γ\G_f}
L_g(φ(g)) dg, with F_φ = `ofAlgForm` and vol K₀ = 1. -/
lemma integral_mul_eq_classIntegral K [IsLevel K] {Φ} (hΦ : V.IsAutomorphic Φ) (L : _ →
  _ →ₗ[ℂ] ℂ) (H : ∀ x g, Φ (x, g) = L g (conjWeylRep κ e x (highestVector κ l))) : ∫ g,
  Φ g * ofAlgForm l s φ g ∂V.quotMeasure = (Fintype.card (WeylIndex n κ) * stdLevelIndex K :
  ℂ)⁻¹ * classIntegral stdRatPoints K fun g ↦ L g (φ.1 g) := by cases i.1; simp [H, h _,
  ↓integral_eq_classIntegral_of_isLevel (hΦ.map₂ (isAutomorphic_algFormCoeff φ) (· * ·)) ‹_›]
```
