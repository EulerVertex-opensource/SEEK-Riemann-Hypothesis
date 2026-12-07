---
type: lemma
title: "Ellipticity from a nonzero cusp-kernel orbital integral"
status: draft
source:
  kind: note
depends_on: [grh_le_prod_op_norm, grh_orbital_integral_unfold, grh_adelic_cutoff_finite_volume_level, grh_is_haar_measure_haar_u, grh_measure_preserving_haar_u]
uses_definitions: [grh_is_cusp_kernel, grh_rat_embed, grh_geometric_term, grh_is_elliptic_similitude, grh_g_inf_2, grh_numbered_roots, grh_subgroup_qms]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.elliptic_of_integral_ne_zero"
  module: "Lib.LocalGL.TraceFormula.TraceComparison"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/TraceComparison.lean"
  lines: "132-181"
  statement_hash: "93dd614e236f"
  proof_hash: "448018299259"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set and $`s:n\to\mathbb Z^\times`$ a vector of signs. Write $`U(J)(R)`$ for the group of invertible matrices over the ring with involution $`R`$ satisfying $`g^*Jg=J`$. Set $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}(s))(\mathbb C)`$, $`G_f=U(I)(\mathbb A_{E,f})`$, and $`G=G_\infty\times G_f`$. Fix a space $`V=(J,x_V)`$, with Gram matrix $`J=J_V\in M_n(E)`$ and $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$, such that $`x_V^*J_{\mathbb A_E}x_V`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite adeles. Denote by $`\rho:U(J)(E)\to G`$ the [homomorphism](../definitions/grh_rat_embed.md) $`\gamma\mapsto x_V^{-1}\gamma x_V`$ in adelic coordinates.

Let $`B\in\mathbb N`$ satisfy $`16[E:\mathbb Q](|n|+1)^3\le B`$. Let $`\Omega\subseteq G_f`$ be compact and assume that for every $`g\in\Omega`$ there is a finite place $`p`$ of $`E`$ such that the characteristic polynomial of the component $`g_p\in\mathrm{GL}_n(E_p)`$ is irreducible over $`E_p`$.

Assume $`n`$ is nonempty and let $`e:G_\infty\to\mathbb C`$ be a [cusp kernel of order](../definitions/grh_is_cusp_kernel.md) $`B`$. More explicitly, write $`v`$ for the designated Haar volume on $`G_\infty`$ and $`N(y)=\prod_{w\mid\infty}\|y_w\|_{\mathrm{op}}`$, using the Euclidean operator norm. The function $`e`$ is continuous and integrable, satisfies $`e(a^{-1})=\overline{e(a)}`$ for every $`a\in G_\infty`$, and has $`e(1)\ne0`$. For all $`a,b\in G_\infty`$ it satisfies

```math
\int_{G_\infty}e(z)e((za)^{-1}b)\,dv(z)=\frac{e(a^{-1})}{e(1)}e(b).
```

The function $`y\mapsto |e(y)|N(y)^{B+1}`$ is integrable, there is an $`\alpha\in C_c(G_\infty,\mathbb C)`$ such that $`\int_{G_\infty}\alpha(z)e(z^{-1}b)\,dv(z)=e(b)`$ for every $`b\in G_\infty`$, and there is a real constant $`C`$ such that $`|e(y)|N(y)^B\le C`$ for every $`y\in G_\infty`$.

Let $`\gamma\in U(J)(E)`$, set $`C_\gamma=\rho(Z_{U(J)(E)}(\gamma))`$, and let $`\mu_\gamma=\beta_{C_\gamma}v_G`$ be the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) for $`C_\gamma`$ and the designated Haar volume $`v_G`$ on $`G`$. This is the measure on $`G`$ obtained by weighting Haar volume by a chosen measurable cutoff $`\beta`$ for counting measure on $`C_\gamma`$, with $`\sum_{h\in C_\gamma}\beta(hx)=1`$ for every $`x\in G`$. If

```math
\int_G e\bigl((x^{-1}\rho(\gamma)x)_\infty\bigr)\,\mathbf 1_\Omega\bigl((x^{-1}\rho(\gamma)x)_f\bigr)\,d\mu_\gamma(x)\ne0,
```

then $`\gamma`$ is an [elliptic similitude](../definitions/grh_is_elliptic_similitude.md) of $`J`$ with multiplier $`1`$. Explicitly, $`P=\mathrm{charpoly}_E(\gamma)`$ is irreducible, $`1\ne0`$ in $`\mathbb Q`$, $`\gamma^*J\gamma=1\cdot J`$, and for every infinite place $`w`$ and every root $`r`$ of $`P`$ after applying $`\Phi_w`$ to its coefficients, $`r\overline r=1`$.

## Proof

Write $`g=\rho(\gamma)`$, $`c(x)=x^{-1}gx`$, $`A(x)=c(x)_\infty`$, and $`\chi(x)=\mathbf 1_\Omega(c(x)_f)`$. Denote the integral in the hypothesis by $`I_\gamma`$. Since it is nonzero, its integrand is nonzero at some $`x`$, so $`c(x)_f\in\Omega`$. At the finite place supplied by the hypothesis on $`\Omega`$, the characteristic polynomial of the component of $`c(x)_f`$ is the base change of $`P`$, by compatibility of the characteristic polynomial with base change and its invariance under conjugation. A factorization of $`P`$ over $`E`$ into positive-degree factors would retain those degrees over the completion. Thus $`P`$ is irreducible, as in irreducibility from a finite place, and it is separable because $`E`$ has characteristic zero. Membership in $`U(J)(E)`$ already gives the similitude equation with multiplier $`1`$.

Fix an infinite place $`w`$ and a complex root $`r`$ of $`P`$ under $`\Phi_w`$. The matrix $`g_{\infty,w}`$ is conjugate to the entrywise image of $`\gamma`$ under $`\Phi_w`$. Its characteristic polynomial therefore has $`|n|`$ distinct complex roots. By diagonalization from distinct roots of the characteristic polynomial, choose $`k\in\mathrm{GL}_n(\mathbb C)`$ such that $`k g_{\infty,w}k^{-1}`$ is diagonal, with $`r`$ at coordinate $`i`$. Let $`P_i`$ be the diagonal projection onto that coordinate, put $`Q=P_i k`$, and define

```math
H(a)=\log\|Qa_w\|_{\mathrm{op}},\qquad \lambda=\log|r|.
```

Here $`Q\ne0`$ and $`a_w`$ is invertible, so the norm inside the logarithm is positive. The root $`r`$ is nonzero since $`g_{\infty,w}`$ is invertible. If $`t\in G_\infty`$ has $`t_w`$ commuting with $`g_{\infty,w}`$, then $`kt_wk^{-1}`$ is diagonal. Indeed, each off-diagonal entry of a matrix commuting with a diagonal matrix with distinct entries is annihilated by a nonzero difference of diagonal entries. Taking its $`i`$th diagonal entry $`m_t\ne0`$ gives $`Qt_w=m_tQ`$, hence $`H(ta)=\log|m_t|+H(a)`$. In particular $`H(g_\infty a)=H(a)+\lambda`$. For $`h\in C_\gamma`$, the value $`H(h_\infty a)-H(a)`$ is independent of $`a`$. Consequently the differences of $`H`$ used below are invariant under left multiplication of $`x`$ by $`C_\gamma`$. The same is true of $`c(x)`$ because every such $`h`$ commutes with $`g`$.

Submultiplicativity of the operator norm bounds $`H(ab)-H(a)`$ above by $`\log\|b_w\|_{\mathrm{op}}`$. Applying the same inequality to $`ab`$ and $`b^{-1}`$ bounds the negative of that difference by $`\log\|(b^{-1})_w\|_{\mathrm{op}}`$. Put $`S=\mathrm{diag}(s)`$. Since $`s`$ takes values in $`\{\pm 1\}`$, the matrix $`S`$ is a Hermitian involution ($`S^*=S`$ and $`S^2=I`$), and hence unitary. Because $`b_w\in U(S)(\mathbb C)`$ satisfies $`b_w^*Sb_w=S`$, we have $`(b^{-1})_w=b_w^{-1}=Sb_w^*S`$; since left and right multiplication by a unitary matrix and taking the conjugate transpose preserve the Euclidean operator norm, $`\|(b^{-1})_w\|_{\mathrm{op}}=\|Sb_w^*S\|_{\mathrm{op}}=\|b_w^*\|_{\mathrm{op}}=\|b_w\|_{\mathrm{op}}`$, so the two norm bounds agree. Together with the [bounds for the product of archimedean operator norms](grh_le_prod_op_norm.md) and $`\log t\le t`$ for $`t>0`$, this gives

```math
|H(ab)-H(a)|\le N(b),\qquad 1\le N(b),\qquad N(ab)\le N(a)N(b).
```

The last inequality follows by multiplying the operator norm bounds at the infinite places.

On $`G\times G_\infty\times G_\infty`$, with measure $`M=\mu_\gamma\otimes v\otimes v`$, put $`z=u^{-1}y^{-1}A(x)`$ and define

```math
W(x,y,u)=e(y)e(u)e(z)\chi(x),\qquad D_1=H(x_\infty y)-H(x_\infty),\qquad D_{12}=H(x_\infty yu)-H(x_\infty).
```

We first justify absolute integrability. The function $`a\mapsto N(a)^{-B}`$ is measurable and satisfies the decay bound in [the unfolding of orbital integrals](grh_orbital_integral_unfold.md) with constant $`1`$. That result, applied with the given $`B`$ and $`\Omega`$, shows that $`x\mapsto N(A(x))^{-B}\chi(x)`$ is integrable for $`\mu_\gamma`$. If a measurable coefficient $`q`$ satisfies $`|q(x,y,u)|\le N(y)N(u)`$, then the decay of $`e`$ at $`z`$ and the inequality $`N(A(x))=N(yuz)\le N(y)N(u)N(z)`$ give

```math
|qW|\le C\,N(A(x))^{-B}\chi(x)\,\bigl(|e(y)|N(y)^{B+1}\bigr)\,\bigl(|e(u)|N(u)^{B+1}\bigr).
```

The right side is integrable by the moment hypothesis. The indicator is measurable because $`\Omega`$ is compact in the Hausdorff group $`G_f`$, and the other factors are measurable by continuity. The bound applies with $`q=1,D_1,D_{12}`$ by the inequalities for $`H`$ and $`N`$. Thus $`W`$, $`D_1W`$, and $`D_{12}W`$ are integrable.

The idempotence identity with $`a=1`$ is the self-convolution of an idempotent kernel. Integrating $`W`$ first in $`u`$ replaces $`\int e(u)e(u^{-1}y^{-1}A(x))\,dv(u)`$ by $`e(y^{-1}A(x))`$. Integrating next in $`y`$ gives $`e(A(x))\chi(x)`$. Hence $`\int W\,dM=I_\gamma`$. The same first integration gives

```math
\int D_1W\,dM=\int_G\int_{G_\infty} (H(x_\infty y)-H(x_\infty))e(y)e(y^{-1}A(x))\chi(x)\,dv(y)\,d\mu_\gamma(x).
```

For $`D_{12}W`$, make the substitution $`t=yu`$ at fixed $`y`$, using left invariance of $`v`$. The coefficient becomes $`H(x_\infty t)-H(x_\infty)`$ and the kernel factors become $`e(y)e(y^{-1}t)e(t^{-1}A(x))`$. Fubini and idempotence integrate the first two factors in $`y`$ to $`e(t)`$. The resulting integral is the displayed formula with $`t`$ in place of $`y`$. In particular, for $`D_2=D_{12}-D_1`$ we have $`\int D_2W\,dM=0`$.

Consider the cyclic substitution

```math
R(x,y,u)=(x(y,1),u,z),\qquad z=u^{-1}y^{-1}A(x).
```

It preserves integrals of measurable integrable functions invariant under left translation of $`x`$ by $`C_\gamma`$. To prove this, we first establish right-translation invariance of $`\mu_\gamma`$ for archimedean elements $`t=(y,1)`$ on left $`C_\gamma`$-invariant functions.

The group $`G=G_\infty\times G_f`$ is locally compact, second countable, and Hausdorff with its Borel measurable structure, so its product Haar measure $`v_G=v\otimes v_f`$ and the archimedean factor $`v`$ are $`\sigma`$-finite. The rational subgroup $`\rho(U(J)(E))`$ is discrete in $`G`$, since $`x\mapsto x_V x x_V^{-1}`$ embeds it continuously and injectively into the discrete space $`M_n(E)\subset M_n(\mathbb A_E)`$; hence its subgroup $`C_\gamma=\rho(Z_{U(J)(E)}(\gamma))`$ is discrete in the subspace topology and therefore countable by second countability. By [part 3 of the cutoff and finite-volume lemma](grh_adelic_cutoff_finite_volume_level.md), counting measure on $`C_\gamma`$ admits a measurable cutoff, so the chosen measurable function $`\beta:G\to[0,\infty]`$ defining $`\mu_\gamma=\beta v_G`$ satisfies $`\sum_{h\in C_\gamma}\beta(hx)=1`$ for every $`x\in G`$. Since $`1\in C_\gamma`$ and $`\beta\ge 0`$, we have $`\beta(x)\le 1`$ everywhere, so $`\mu_\gamma\le v_G`$ is $`\sigma`$-finite.

Since $`S=\mathrm{diag}(s)`$ is a Hermitian involution, by [the left-Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md), the designated measure $`\mu_S`$ on $`U(S)(\mathbb C)`$ is a left Haar measure. For any $`b\in U(S)(\mathbb C)`$, applying [Haar measure preservation under two-sided matrix multiplication](grh_measure_preserving_haar_u.md) to $`S`$ in both form slots with $`a=I`$, $`b`$, $`\varepsilon=1`$, and the bijection $`\phi(k)=kb`$ on $`U(S)(\mathbb C)`$ (noting $`b^*Sb=S`$) shows that $`\mu_S`$ is also right invariant. Hence $`\mu_S`$ is invariant under inversion: its pushforward under $`k\mapsto k^{-1}`$ is a left Haar measure by right invariance of $`\mu_S`$, therefore a positive scalar multiple of $`\mu_S`$ by uniqueness of Haar measure, and the scalar is $`1`$ because the two measures agree on $`O\cup O^{-1}`$ for any nonempty relatively compact open set $`O\subseteq U(S)(\mathbb C)`$ (which has $`0<\mu_S(O\cup O^{-1})<\infty`$). Taking the finite product over the infinite places of $`E`$, the Haar volume $`v`$ on $`G_\infty`$ is left invariant, right invariant, and inversion invariant. Consequently, for every $`y\in G_\infty`$, right multiplication by $`t=(y,1)`$ preserves $`v_G=v\otimes v_f`$.

We next show cutoff independence for nonnegative left $`C_\gamma`$-invariant integrands. Let $`\beta_1,\beta_2:G\to[0,\infty]`$ be any two measurable cutoffs for counting measure on $`C_\gamma`$, meaning $`\sum_{h\in C_\gamma}\beta_i(hx)=1`$ for all $`x\in G`$ ($`i=1,2`$), and let $`f:G\to[0,\infty]`$ be measurable and left $`C_\gamma`$-invariant. Inserting $`1=\sum_{h\in C_\gamma}\beta_2(hx)`$, using Tonelli's theorem for the countable sum over $`C_\gamma`$, substituting $`\xi=hx`$ in each term by left invariance of $`v_G`$ and left $`C_\gamma`$-invariance $`f(h^{-1}\xi)=f(\xi)`$, and applying Tonelli's theorem again gives

```math
\int_G f(x)\beta_1(x)\,dv_G(x)=\sum_{h\in C_\gamma}\int_G f(x)\beta_1(x)\beta_2(hx)\,dv_G(x)=\sum_{h\in C_\gamma}\int_G f(\xi)\beta_1(h^{-1}\xi)\beta_2(\xi)\,dv_G(\xi)=\int_G f(\xi)\beta_2(\xi)\left(\sum_{h\in C_\gamma}\beta_1(h^{-1}\xi)\right)dv_G(\xi)=\int_G f(\xi)\beta_2(\xi)\,dv_G(\xi),
```

since $`h\mapsto h^{-1}`$ permutes $`C_\gamma`$ and therefore $`\sum_{h\in C_\gamma}\beta_1(h^{-1}\xi)=1`$ for every $`\xi\in G`$. Now fix $`y\in G_\infty`$, put $`t=(y,1)`$, and define $`\beta_t(x')=\beta(x't^{-1})`$. Right translation by $`t^{-1}`$ is continuous and commutes with left multiplication by $`C_\gamma`$, so $`\beta_t:G\to[0,\infty]`$ is measurable and satisfies $`\sum_{h\in C_\gamma}\beta_t(hx')=\sum_{h\in C_\gamma}\beta(h(x't^{-1}))=1`$ for every $`x'\in G`$; thus $`\beta_t`$ is another cutoff. For any measurable left $`C_\gamma`$-invariant $`f:G\to[0,\infty]`$, changing variables $`x'=xt`$ by right invariance of $`v_G`$ under $`t`$ and applying cutoff independence to $`\beta_t`$ and $`\beta`$ yields

```math
\int_G f(xt)\,d\mu_\gamma(x)=\int_G f(xt)\beta(x)\,dv_G(x)=\int_G f(x')\beta_t(x')\,dv_G(x')=\int_G f(x')\beta(x')\,dv_G(x')=\int_G f(x')\,d\mu_\gamma(x').
```

For a measurable left $`C_\gamma`$-invariant function $`F:G\to\mathbb C`$, applying this identity to $`|F|`$ shows that $`x\mapsto F(xt)`$ is $`\mu_\gamma`$-integrable if and only if $`F`$ is $`\mu_\gamma`$-integrable. When $`F`$ is $`\mu_\gamma`$-integrable, applying the nonnegative identity to the positive and negative parts of $`\mathrm{Re}F`$ and $`\mathrm{Im}F`$ (each measurable, nonnegative, left $`C_\gamma`$-invariant, and $`\mu_\gamma`$-integrable) and combining linearly yields $`\int_G F(xt)\,d\mu_\gamma(x)=\int_G F(x')\,d\mu_\gamma(x')`$.

Now let $`F:G\times G_\infty\times G_\infty\to\mathbb C`$ be measurable, $`M`$-integrable, and invariant under left translation of $`x`$ by $`C_\gamma`$. Factor $`R=T_2\circ T_1`$ with the continuous (hence measurable) maps $`T_1(x,y,u)=(x(y,1),y,u)`$ and

```math
T_2(x',y,u)=\bigl(x',u,u^{-1}A(x')y^{-1}\bigr).
```

Setting $`x'=x(y,1)`$ gives $`A(x')=y^{-1}A(x)y`$, so $`u^{-1}A(x')y^{-1}=u^{-1}y^{-1}A(x)=z`$, confirming $`R=T_2\circ T_1`$. Because $`A(x')`$ is left $`C_\gamma`$-invariant, the composite $`F_2=F\circ T_2`$ is measurable and left $`C_\gamma`$-invariant in $`x'`$. At fixed $`x'\in G`$, the map $`(y,u)\mapsto (u,u^{-1}A(x')y^{-1})`$ preserves $`v\otimes v`$: for fixed $`u`$, $`y\mapsto u^{-1}A(x')y^{-1}`$ preserves $`v`$ by inversion invariance and left invariance of $`v`$, and exchanging the two coordinates preserves $`v\otimes v`$ by Tonelli's theorem. Using Tonelli's theorem on the $`\sigma`$-finite product measure $`M=\mu_\gamma\otimes(v\otimes v)`$, the nonnegative right-translation identity for $`|F_2(\cdot,y,u)|`$ at fixed $`(y,u)`$, and $`(v\otimes v)`$-invariance of $`(y,u)\mapsto (u,u^{-1}A(x')y^{-1})`$ at fixed $`x'`$, we obtain

```math
\int |F\circ R|\,dM=\int_{G_\infty\times G_\infty}\!\int_G |F_2(x(y,1),y,u)|\,d\mu_\gamma(x)\,d(v\otimes v)(y,u)=\int_{G_\infty\times G_\infty}\!\int_G |F_2(x',y,u)|\,d\mu_\gamma(x')\,d(v\otimes v)(y,u)=\int_G\!\int_{G_\infty\times G_\infty}|F_2(x',y,u)|\,d(v\otimes v)(y,u)\,d\mu_\gamma(x')=\int |F|\,dM<\infty.
```

Thus both $`F\circ R`$ and $`F_2`$ are $`M`$-integrable. By Fubini's theorem, for $`(v\otimes v)`$-almost every $`(y,u)`$ the section $`x'\mapsto F_2(x',y,u)`$ is $`\mu_\gamma`$-integrable, so the complex right-translation identity gives $`\int_G F(R(x,y,u))\,d\mu_\gamma(x)=\int_G F_2(x',y,u)\,d\mu_\gamma(x')`$. Integrating over $`(y,u)`$, applying Fubini's theorem to $`F_2`$, and using $`(v\otimes v)`$-invariance of $`(y,u)\mapsto (u,u^{-1}A(x')y^{-1})`$ for $`\mu_\gamma`$-almost every $`x'`$ yields $`\int F\circ R\,dM=\int F_2\,dM=\int F\,dM`$.

Under $`R`$, the three group factors $`(y,u,z)`$ become $`(u,z,y)`$ since $`A(x')=uzy`$. The finite part of $`c(x)`$ is unchanged, so $`W\circ R=W`$. Also $`D_1\circ R=D_2`$. Since $`x_\infty yuz=x_\infty A(x)=g_\infty x_\infty`$, we have

```math
D_2\circ R=H(x_\infty yuz)-H(x_\infty yu)=\lambda-D_{12}=:D_3.
```

The weighted functions $`D_jW`$ are left invariant in $`x`$ and integrable by the preceding bounds and linearity. Applying the cyclic substitution to $`D_1W`$ and $`D_2W`$ therefore gives $`\int D_1W\,dM=\int D_2W\,dM=\int D_3W\,dM=0`$. As $`D_1+D_2+D_3=\lambda`$, summing these equalities yields $`\lambda I_\gamma=0`$. Since $`I_\gamma\ne0`$, we get $`\log|r|=0`$, hence $`|r|=1`$ and $`r\overline r=1`$. The place and root were arbitrary, so these identities, irreducibility, and the unitary equation establish that $`\gamma`$ is an elliptic similitude of $`J_V`$ with multiplier $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/TraceComparison.lean#L132-L181)

```lean
/-- Let e be a cusp kernel of order B ≥ 16[E:ℚ](n+1)³, Ω ⊂ G_f compact, each point with irreducible
characteristic polynomial at some finite place. If the orbital integral of e·1_Ω at γ is nonzero, γ
has irreducible characteristic polynomial with complex roots of modulus one.

Known result: Selberg principle: orbital integrals of an idempotent vanish off the elliptic set. -/
lemma elliptic_of_integral_ne_zero [Nonempty n]
    {e} (he : IsCuspKernel B e) {γ} (hγ : ((centralizer {γ}).map
  V.ratEmbed).qms[V.geometricTerm e Ω γ] ≠ 0) : IsEllipticSimilitude 1 γ V.J := by
  obtain ⟨-, _, a⟩ := by simpa [geometricTerm] using exists_ne_zero_of_integral_ne_zero hγ
  have I := V.irreducible_charpoly_of_local hi a
  simp [IsEllipticSimilitude, I, ← mem_U, roots_eq_map_numberedRoots I.separable, mul_conj']
  intro w i
  rcases he.4, he.2, he.1.1.measurable, (isConj_diagonal_of_isRoot_charpoly (g := ((V.ratEmbed γ).1
    w).1.1) (by erw [charpoly_map]; simpa [← charpoly_map] using!
    isRoot_numberedRoots I.separable _)).symm with ⟨⟨C, dec⟩, J, _, k, d⟩
  let N (y : GInf E s) := ∏ w, ‖(y w).1.1‖
  let Q := diagonal (Pi.single i 1) * k.1
  have L0 : Q ≠ 0 ∧ (∀ y, 0 < N y) ∧ ∀ y, 1 ≤ N y := by simp [Q, N, prod_pos, le_prod_opNorm]
  let H (y : GInf E s) := ‖Q * (y w).1‖.log
  have hH {t} {m : ℂ} (e : Q * (t w).1.1 = m • Q) : m ≠ 0 ∧ ∀ y, H (t * y) = ‖m‖.log + H y := by
    by_cases m = 0 <;> simp_all [H, ← mul_assoc, norm_smul, Real.log_mul]
  have hQ {t} (e : Commute t _) : Q * t = (k * t * k⁻¹.1) i i • Q := k⁻¹.mul_left_inj.1 (by
    ext a b; have := congr($((d.mul_left e).mul_left d.units_inv_symm_left) i b)
    simp_all [Q, mul_assoc, diagonal_apply]; grind)
  have g := by simpa [d.eq] using hH (hQ rfl)
  have lip a b : |H (a * b) - H a| ≤ N b := .trans (by
    refine abs_sub_le_iff.2 ⟨?_, .trans_eq ?_ (U.norm_inv _)⟩ <;> grw [← log_div, log_le_self,
      div_le_iff₀', ← norm_mul_le] <;> simp [← mul_assoc, *, field]) ((le_prod_opNorm b).2 w)
  let v := @volume (GInf E s) _
  let m := ((centralizer {γ}).map V.ratEmbed).qms.prod (v.prod v)
  let c x := x⁻¹ * V.ratEmbed γ * x
  have mul a b : N (a * b) ≤ N a * N b := by simp [N]; grw [norm_mul_le]; simp
  have I {a : _ → ℝ} (ha : ∀ p, |a p| ≤ N p.2.1 * N p.2.2) (A : Measurable a := by fun_prop) :
    Integrable (fun p ↦ a p * (e p.2.1 * (e p.2.2 * e (p.2.2⁻¹ * (p.2.1⁻¹ * (c p.1).1))) *
    V.geometricTerm 1 Ω γ p.1)) m := .mono'
    ((((V.orbitalIntegral_unfold hB hΩ hi (k := (N · ^ B)⁻¹) ⟨1, by simp [N, inv_mul_le_one]⟩).1
    γ).2.1.norm.mul_prod (J.mul_prod J)).const_mul C) (by fun_prop) (.of_forall fun ⟨x, y, u⟩ ↦ by
    erw [geometricTerm, geometricTerm, ← mul_inv_cancel_left (y * u) (c x).1]; set z :=
      (y * u)⁻¹ * _
    simp [L0, abs_of_pos, field, mul_assoc]; grw [ha, mul, mul, ← dec z]; linear_combination)
  obtain ⟨h₁, h₂, O, S⟩ := I fun p ↦ (lip p.1.1 p.2.1).trans (by simp [*]), I (lip ·.1.1 _
    |>.trans (mul ..)), I (a := 1) (by simp; bound), measurePreserving_prod_inv_mul_swap v v
  have P {F : _ → ℂ} {T} h (t : MeasurePreserving T m m) := (t.fubini (f := F)
    h).2.symm.trans (integral_congr_ae ((t.fubini h).1.prod_right_ae.mono fun _ ↦ integral_prod _))
  have D := (integral_prod_symm _ ((((O.const_mul ‖numberedRoots (Φ w) γ.1.1.charpoly i‖.log).add
    h₁).sub h₂).sub h₂)).trans (.trans (congrArg _ (funext fun p ↦ .trans (by
    simp [c, geometricTerm, g, division_def, mul_assoc]; grind) (identDistrib_orbitMeasure_mul_right
    (p.1, 1) fun ⟨_, _, h, rfl⟩ y ↦ have h := Commute.map (h _ rfl) V.ratEmbed; by simp [c,
      ↓Pi.sub_apply, geometricTerm, Subgroup.smul_def, mul_assoc, h.left_comm,
      hH (hQ congr(($h.symm.1 w).1.1))]).integral_eq)) (integral_skew_product (fun x ↦
    (S.comp ((measurePreserving_div_left _ (c x).1).prod (.id _))).map_eq) ((h₂.sub h₁).sub h₁)).2)
  simp (disch := fun_prop) only [m, ← integral_prod, integral_sub', integral_add',
    integral_const_mul, P h₂ (.prod (.id _) S), P h₁ (.id _), P O (.id _)] at D
  simp [c, v, geometricTerm, he.convolution_self, ← mul_assoc _ (e (_ * _))] at D hγ
  grind [norm_nonneg]
```
