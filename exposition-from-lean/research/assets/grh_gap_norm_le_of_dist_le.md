---
type: lemma
title: "A form is bounded by its oscillation on a compact fundamental set"
status: draft
source:
  kind: note
depends_on: [grh_integral_idem_mul_eq_zero, lib_cocompact_discrete_subgroup_lattice, lib_adelic_quotient_finite_volume_reductive, grh_is_haar_measure_haar_u]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g, grh_is_cusp_kernel, grh_space_is_form, grh_std_form_2, grh_dilation_group, grh_to_unitary, grh_space_move, grh_space_gamma, grh_g_inf_2, grh_haar_u]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.IsForm.norm_le_of_dist_le"
  module: "Lib.Adelic.CuspForms.Petersson"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Petersson.lean"
  lines: "99-132"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), let $`n`$ be a nonempty finite index set, $`s\colon n\to\mathbb Z^\times`$ a sign vector, and $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, with adelic unitary group $`G=G(E,s)`$ ([see here](../definitions/grh_g.md)). Let $`B\in\mathbb N`$, let $`e\colon G_\infty\to\mathbb C`$ be a [cusp kernel of order](../definitions/grh_is_cusp_kernel.md) $`B`$, and let $`F\in\mathcal A(V,e)`$ be a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e`$ on $`V`$. Here $`\mathcal A(V,e)`$ denotes the set of these forms.

Let $`a\in M_n(\mathbb A_E)`$ satisfy $`a^*J_{s,\mathbb A}\,a=0`$, where $`J_{s,\mathbb A}`$ is the [standard form](../definitions/grh_std_form_2.md), and assume that $`a_w\ne0`$ for every infinite place $`w`$, where $`a_w`$ is the entrywise evaluation of $`a`$ at $`w`$. Let $`N\le G`$ be the subgroup of those $`u\in G`$ such that $`(u,1)`$ lies in the [dilation subgroup](../definitions/grh_dilation_group.md) $`\mathrm{Dil}_{J_{s,\mathbb A}}(a)`$, where $`u`$ is viewed in $`U(J_{s,\mathbb A})`$ by the [identification](../definitions/grh_to_unitary.md) $`G\xrightarrow{\sim}U(J_{s,\mathbb A})`$. Let $`K\subseteq G`$ be compact, let $`g\in G`$ and $`D\in\mathbb R`$, and assume that $`|F(gx)-F(g)|\le D`$ for every $`x\in K`$.

If for every $`u\in N`$ there is $`\gamma\in\Gamma_{V\cdot g}\cap N`$ with $`\gamma u\in K`$, where $`\Gamma_{V\cdot g}`$ is the [image of the rational unitary group](../definitions/grh_space_gamma.md) of the [moved space](../definitions/grh_space_move.md) $`V\cdot g`$, then $`|F(g)|\le D`$.

## Proof

The idea: the oscillation bound on $`K`$ propagates to all of $`N`$ by $`\Gamma_{V\cdot g}`$-invariance. Averaging over the compact quotient $`(\Gamma_{V\cdot g}\cap N)\backslash N`$ then gives $`|F(g)-\overline F|\le D`$ for the mean $`\overline F`$ of $`v\mapsto F(gv)`$. This mean vanishes, because $`F`$ is reproduced by the cusp kernel $`e`$, and $`e`$ kills functions invariant under the dilated radical $`N`$ ([vanishing for idempotent kernels](grh_integral_idem_mul_eq_zero.md)).

**Notation.** Write $`J_s=\mathrm{diag}(s)\in M_n(\mathbb C)`$. It is Hermitian with $`J_s^2=1`$, hence unitary. Let $`\|\cdot\|`$ be the operator norm on complex matrices for the Euclidean norms. The group $`G_\infty=\prod_{w\mid\infty}U(J_s)`$ is the [archimedean unitary group](../definitions/grh_g_inf_2.md), and $`\mu_\infty`$ is its volume measure, the product of the [Cayley-chart measures](../definitions/grh_haar_u.md) $`\mu_{J_s}`$. For $`x\in G_\infty`$ put $`P(x)=\prod_w\|x_w\|`$. Since $`E`$ is a number field, it has an infinite place; fix one, $`w_0`$, and put $`M=a_{w_0}\in M_n(\mathbb C)`$, so $`M\ne0`$ by hypothesis. Let $`C`$ be a bound for $`|F|`$ (condition 4 of a form). For $`u\in G`$ we use the same letter for its matrix in $`U(J_{s,\mathbb A})`$ under the [identification](../definitions/grh_to_unitary.md). Since $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ is a product ring, an identity between adelic matrices holds if and only if it holds at each infinite place and in the finite component. Evaluation at an infinite place $`w`$ is a ring homomorphism commuting with the involution and sends $`J_{s,\mathbb A}`$ to $`J_s`$, while the finite projection sends $`J_{s,\mathbb A}`$ to $`1`$.

**Claim 1 (unitary norms).** For $`y\in U(J_s)`$ we have $`\|y^{-1}\|=\|y\|\ge1`$. Hence $`P(x)\ge1`$ and $`\|x_w\|\le P(x)`$ for every $`x\in G_\infty`$ and every $`w`$.

*Proof.* From $`y^*J_sy=J_s`$ and $`J_s^2=1`$ we get $`y^{-1}=J_sy^*J_s`$. Since $`J_s`$ is unitary, $`\|y^{-1}\|=\|y^*\|=\|y\|`$. As $`n`$ is nonempty, $`\|1\|=1`$, so $`1\le\|y\|\,\|y^{-1}\|=\|y\|^2`$. Every factor of $`P(x)`$ is therefore at least $`1`$, which gives both remaining assertions. $`\square`$

**Claim 2 (oscillation on $`N`$).** Put $`\Gamma'=\Gamma_{V\cdot g}\cap N`$. For every $`\gamma\in\Gamma_{V\cdot g}`$ and every $`h\in G`$ we have $`F(g\gamma h)=F(gh)`$. Moreover, for every $`v\in N`$,

```math
|F(gv)-F(g)|\le D.\qquad\text{(1)}
```

*Proof.* Write $`V=(J,x_V)`$. By the definition of the [moved space](../definitions/grh_space_move.md), $`V\cdot g=(J,x_Vg)`$, so by the definition of $`\Gamma`$ [↗](../definitions/grh_space_gamma.md) we have $`\gamma=(x_Vg)^{-1}\iota_n(\delta)(x_Vg)`$ for some $`\delta\in U(J)(E)`$. Hence $`g\gamma g^{-1}=x_V^{-1}\iota_n(\delta)x_V\in\Gamma_V`$. Conversely, every element of $`g^{-1}\Gamma_Vg`$ lies in $`\Gamma_{V\cdot g}`$, so $`\Gamma_{V\cdot g}=g^{-1}\Gamma_Vg`$. Condition 2 of a [form](../definitions/grh_space_is_form.md) gives $`F(g\gamma h)=F\bigl((g\gamma g^{-1})gh\bigr)=F(gh)`$. For $`v\in N`$, the hypothesis provides $`\gamma\in\Gamma'`$ with $`\gamma v\in K`$. Then $`|F(gv)-F(g)|=|F(g\gamma v)-F(g)|\le D`$. $`\square`$

**Claim 3 (the compact quotient).** $`N`$ is a closed subgroup of $`G`$, $`\Gamma'`$ is a discrete subgroup of $`N`$, and $`\Gamma'\backslash N`$ is compact. Consequently there is a nonzero finite Borel measure $`\bar\mu`$ on $`\Gamma'\backslash N`$ that is invariant under the right action of $`N`$. Put $`m=\bar\mu(\Gamma'\backslash N)\in(0,\infty)`$.

*Proof.* $`N`$ is a subgroup: it is the preimage of the subgroup $`\mathrm{Dil}_{J_{s,\mathbb A}}(a)`$ under the homomorphism $`u\mapsto(u,1)`$. It is closed in $`G`$, because it is cut out by the identities $`ua=a`$ and $`z_2^*J_{s,\mathbb A}uz_1=z_2^*J_{s,\mathbb A}z_1`$, for the pairs $`z_1,z_2`$ with $`a^*J_{s,\mathbb A}z_1=a^*J_{s,\mathbb A}z_2=0`$. Each identity is an equality between continuous functions of $`u`$, since the matrix entries of $`u`$ depend continuously on $`u\in G`$. The group $`G`$ is second countable, locally compact and Hausdorff, and hence so is its closed subgroup $`N`$.

By Claim 2, $`\Gamma_{V\cdot g}=g^{-1}\Gamma_Vg`$. By the definition of a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md), $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$ satisfies $`x_V^*J_{\mathbb A}x_V=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$. Thus $`J_{\mathbb A}=(x_V^*)^{-1}J_{s,\mathbb A}x_V^{-1}`$, which is invertible and Hermitian since $`J_{s,\mathbb A}`$ is invertible and Hermitian. Evaluating at the fixed infinite place $`w_0`$ via the injective complex embedding $`\Phi_{w_0}\colon E\hookrightarrow\mathbb C`$ (which commutes with CM conjugation and complex conjugation) gives $`\Phi_{w_0}(J^*)=\Phi_{w_0}(J)^*=\Phi_{w_0}(J)`$ and $`\Phi_{w_0}(\det J)=\det\Phi_{w_0}(J)\ne 0`$, so $`J^*=J`$ and $`\det J\ne 0`$. Conjugation by $`x_V`$ therefore carries $`U(J_{s,\mathbb A})`$, and hence $`G`$, isomorphically and homeomorphically onto the adelic points of the unitary group of the nondegenerate Hermitian matrix $`J`$ over the quadratic extension $`E/E^+`$, and it carries $`\Gamma_V`$ onto the rational points. By [finite volume of adelic quotients of reductive and unitary groups](../library/borel_finiteness_properties/assets/lib_adelic_quotient_finite_volume_reductive.md), the rational points form a discrete subgroup. Hence $`\Gamma_V`$ is discrete in $`G`$, and so are its conjugate $`\Gamma_{V\cdot g}`$ and the subgroup $`\Gamma'`$, which is discrete in $`N`$.

For $`u\in N`$ the hypothesis gives $`\gamma\in\Gamma'`$ with $`\gamma u\in K`$. Since $`\gamma u\in N`$, in fact $`\gamma u\in K\cap N`$. Thus the quotient map $`N\to\Gamma'\backslash N`$ maps the compact set $`K\cap N`$ ($`N`$ is closed) onto $`\Gamma'\backslash N`$, which is therefore compact. By [the cocompact lattice theorem](../library/raghunathan_discrete_subgroups/assets/lib_cocompact_discrete_subgroup_lattice.md), $`N`$ is unimodular and $`\Gamma'\backslash N`$ carries a nonzero finite Borel measure $`\bar\mu`$ invariant under the right action of $`N`$. $`\square`$

**Claim 4 (the averaged translate).** For $`v\in N`$ and $`x\in G_\infty`$ put $`\Phi(v,x)=F(gv(x,1))`$. Then $`\Phi`$ descends to a continuous function $`\bar\Phi`$ on $`\Gamma'\backslash N\times G_\infty`$ with $`|\bar\Phi|\le C`$. The function

```math
f(x)=\int_{\Gamma'\backslash N}\bar\Phi(\xi,x)\,d\bar\mu(\xi)\qquad(x\in G_\infty)
```

is bounded by $`Cm`$ and continuous.

*Proof.* $`\Phi`$ is continuous, because $`F`$ is continuous (condition 1 of a form) and multiplication in $`G`$ is continuous. It is bounded by $`C`$. By Claim 2, $`\Phi(\gamma v,x)=F(g\gamma v(x,1))=F(gv(x,1))=\Phi(v,x)`$ for $`\gamma\in\Gamma'`$. The map $`N\times G_\infty\to\Gamma'\backslash N\times G_\infty`$ is a surjective open map, being the product of the open quotient map with the identity. Hence $`\Phi`$ descends to a continuous $`\bar\Phi`$. The bound $`|f|\le C\bar\mu(\Gamma'\backslash N)=Cm`$ is clear. Since $`G_\infty`$ is metrizable, it suffices to check sequential continuity. If $`x_k\to x`$, then $`\bar\Phi(\xi,x_k)\to\bar\Phi(\xi,x)`$ for every $`\xi`$, with the constant bound $`C`$, which is $`\bar\mu`$-integrable because $`m<\infty`$. Dominated convergence gives $`f(x_k)\to f(x)`$. $`\square`$

**Claim 5 (reproduction by $`e`$).** We have

```math
\int_{\Gamma'\backslash N}\bar\Phi(\xi,1)\,d\bar\mu(\xi)=\int_{G_\infty}e(x)\,f(x)\,d\mu_\infty(x).
```

*Proof.* The kernel $`e`$ is $`\mu_\infty`$-integrable (condition 2 of a [cusp kernel](../definitions/grh_is_cusp_kernel.md)). So condition 5 of a form gives $`F(h)=\int_{G_\infty}e(x)F(h(x,1))\,d\mu_\infty(x)`$ for all $`h\in G`$. With $`h=gv`$ this reads $`\Phi(v,1)=\int e(x)\Phi(v,x)\,d\mu_\infty(x)`$, that is, $`\bar\Phi(\xi,1)=\int e(x)\bar\Phi(\xi,x)\,d\mu_\infty(x)`$. The function $`(\xi,x)\mapsto e(x)\bar\Phi(\xi,x)`$ is continuous on a product of second countable spaces, hence measurable for the product $`\sigma`$-algebra. Its absolute integral is at most $`Cm\int|e|\,d\mu_\infty<\infty`$. The measure $`\bar\mu`$ is finite, and $`\mu_\infty`$ is $`\sigma`$-finite, being a Haar measure (see Step 6) on a second countable locally compact group. Fubini's theorem therefore lets us integrate the last identity over $`\xi`$ and exchange the integrals, which gives the claim. $`\square`$

**Claim 6 (dilations near the identity).** Let $`J\in M_n(\mathbb C)`$ satisfy $`J^*=J`$ and $`J^2=1`$. Let $`A`$ be a complex $`n\times m'`$ matrix with $`A^*JA=0`$, let $`x\in U(J)`$ and $`\delta>0`$. Then there is $`y\in U(J)`$ with $`\|y-1\|\le\delta`$ and $`(xyx^{-1},1+\delta)\in\mathrm{Dil}_J(A)`$ (the [dilation subgroup](../definitions/grh_dilation_group.md) over $`\mathbb C`$ with complex conjugation).

*Proof.* Put $`A'=x^{-1}A`$. Since $`x^{-1}\in U(J)`$, we have $`A'^*JA'=A^*(x^{-1})^*Jx^{-1}A=A^*JA=0`$. Let $`L\subseteq\mathbb C^n`$ be the column space of $`A'`$, let $`p`$ be the orthogonal projection onto $`L`$, and let $`q=JpJ`$. Since $`J`$ is unitary and self-adjoint, $`q`$ is the orthogonal projection onto $`JL`$. The space $`L`$ is $`J`$-isotropic, that is, $`u'^*Ju=0`$ for all $`u,u'\in L`$. Hence $`pJp=0`$, and therefore $`pq=(pJp)J=0`$ and $`qp=J(pJp)=0`$. Moreover $`Jp=qJ`$ and $`Jq=pJ`$. Put $`\delta'=\delta/(1+\delta)\in(0,\delta)`$ and

```math
y=1+\delta p-\delta' q.
```

Then $`y^*=y`$. Using $`J(1+\delta p-\delta'q)=(1+\delta q-\delta'p)J`$, $`p^2=p`$, $`q^2=q`$ and $`pq=qp=0`$, we get

```math
y^*Jy=(1+\delta p-\delta'q)(1+\delta q-\delta'p)J=\bigl(1+(\delta-\delta'-\delta\delta')(p+q)\bigr)J=J,
```

because $`\delta'(1+\delta)=\delta`$. In particular $`yJyJ=1`$, so $`y`$ is invertible and $`y\in U(J)`$. The ranges of $`p`$ and $`q`$ are orthogonal, so for every vector $`u`$ we have $`\|(y-1)u\|^2=\delta^2\|pu\|^2+\delta'^2\|qu\|^2\le\delta^2\|u\|^2`$, and hence $`\|y-1\|\le\delta`$.

Dilation: we have $`pA'=A'`$, and $`qA'=J(pJA')=0`$, because the columns of $`JA'`$ are orthogonal to $`L`$ by $`A'^*JA'=0`$. So $`yA'=(1+\delta)A'`$ and $`xyx^{-1}A=xyA'=(1+\delta)A`$. Orthogonality: let $`z_1,z_2\in M_n(\mathbb C)`$ with $`A^*Jz_1=A^*Jz_2=0`$, and put $`z_i'=x^{-1}z_i`$. From $`x^*Jx=J`$ we get $`Jx=(x^{-1})^*J`$, so $`A^*Jz_i=A^*Jxz_i'=A'^*Jz_i'`$. Hence $`A'^*Jz_i'=0`$, that is, every column of $`Jz_i'`$ is orthogonal to $`L`$, so $`pJz_i'=0`$. Then

```math
z_2^*J(xyx^{-1})z_1=z_2'^*x^*Jxyz_1'=z_2'^*Jyz_1'=z_2'^*Jz_1'+\delta\,(pJz_2')^*z_1'-\delta'\,z_2'^*(pJz_1')=z_2'^*Jz_1'=z_2^*Jz_1,
```

where we used $`z_2'^*Jp=(pJz_2')^*`$ and $`Jq=pJ`$. $`\square`$

**Step 6 (applying the vanishing lemma).** We apply [the vanishing lemma for idempotent kernels](grh_integral_idem_mul_eq_zero.md) on the group $`G_\infty`$ with the measure $`\mu_\infty`$. Its data are the kernel $`e`$, the function $`f`$ of Claim 4 and the following $`H,\ell,D_0`$:

```math
H(x)=\log\bigl\|x_{w_0}^{-1}M\bigr\|,\qquad \ell(x)=P(x)^{B+1},\qquad D_0=\bigl\{(r,c)\in G_\infty\times\mathbb C^\times:(r_w,c)\in\mathrm{Dil}_{J_s}(a_w)\text{ for every }w\bigr\}.
```

(We write $`D_0`$ to avoid a clash with the real number $`D`$.) We check its hypotheses.

- *The group and measure.* Since $`E`$ is a number field, it has finitely many infinite places, so $`G_\infty=\prod_{w\mid\infty}U(J_s)`$ is a finite product of closed subgroups of $`\mathrm{GL}_n(\mathbb C)`$, hence a second countable, locally compact group whose Borel $`\sigma`$-algebra equals the product of the Borel $`\sigma`$-algebras of the factors. Because $`n`$ is finite and $`J_s=\mathrm{diag}(s)`$ is a Hermitian involution ($`J_s^*=J_s`$ and $`J_s^2=1`$), [the left Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md) shows that each factor measure $`\mu_{J_s}`$ is a left Haar measure on $`U(J_s)`$: it is left invariant, finite on compact sets, and positive on nonempty open sets. Since $`U(J_s)`$ is second countable and locally compact, it is covered by countably many relatively compact open sets, each of finite $`\mu_{J_s}`$-measure; thus each $`\mu_{J_s}`$ is $`\sigma`$-finite, and the finite product measure $`\mu_\infty=\bigotimes_{w\mid\infty}\mu_{J_s}`$ is a well-defined $`\sigma`$-finite Borel measure on $`G_\infty`$. It is left invariant: for $`h=(h_w)_w\in G_\infty`$, the Borel measure $`S\mapsto\mu_\infty(hS)`$ agrees with $`\mu_\infty`$ on the $`\pi`$-system of measurable rectangles $`\prod_{w\mid\infty}A_w`$ by left invariance of each $`\mu_{J_s}`$, and both measures agree and are finite on each set of the countable cover by products of relatively compact open sets, so they coincide on all Borel sets. For any compact $`Q\subseteq G_\infty`$, each coordinate projection $`Q_w\subseteq U(J_s)`$ is compact, so $`\mu_\infty(Q)\le\prod_{w\mid\infty}\mu_{J_s}(Q_w)<\infty`$. Every nonempty open $`U\subseteq G_\infty`$ contains a product $`\prod_{w\mid\infty}U_w`$ of nonempty open sets $`U_w\subseteq U(J_s)`$, so $`\mu_\infty(U)\ge\prod_{w\mid\infty}\mu_{J_s}(U_w)>0`$. Thus $`\mu_\infty`$ is a left Haar measure on $`G_\infty`$.
- *Idempotent kernel.* The first five conditions of a cusp kernel are exactly the idempotent-kernel conditions of the lemma.
- *Hypothesis 1.* $`x\mapsto|e(x)|P(x)^{B+1}`$ is $`\mu_\infty`$-integrable; this is the moment condition of a cusp kernel.
- *$`H`$ is well defined and continuous (hypothesis 2).* The matrix $`x_{w_0}^{-1}`$ is invertible and $`M\ne0`$, so $`\|x_{w_0}^{-1}M\|>0`$. The map $`x\mapsto x_{w_0}^{-1}=J_sx_{w_0}^*J_s`$ is continuous, and $`\log`$ is continuous on $`(0,\infty)`$.
- *Hypothesis 3.* Let $`x,h\in G_\infty`$ and write $`\alpha=\|x_{w_0}^{-1}M\|`$ and $`\beta=\|(xh)_{w_0}^{-1}M\|=\|h_{w_0}^{-1}x_{w_0}^{-1}M\|`$, both positive. Then $`\beta\le\|h_{w_0}^{-1}\|\alpha=\|h_{w_0}\|\alpha`$ and $`\alpha=\|h_{w_0}h_{w_0}^{-1}x_{w_0}^{-1}M\|\le\|h_{w_0}\|\beta`$, by Claim 1. Hence $`|H(xh)-H(x)|=|\log\beta-\log\alpha|\le\log\|h_{w_0}\|`$. Since $`\log t\le t`$ for $`t>0`$, and since $`\|h_{w_0}\|\le P(h)\le P(h)^{B+1}`$ by Claim 1 and $`P(h)\ge1`$, we get $`|H(xh)-H(x)|\le\ell(h)`$.
- *$`D_0`$ is a subgroup.* It is the intersection over $`w`$ of the preimages of the subgroups $`\mathrm{Dil}_{J_s}(a_w)\le U(J_s)\times\mathbb C^\times`$ under the homomorphisms $`(r,c)\mapsto(r_w,c)`$.
- *Hypothesis 4.* Let $`(r,c)\in D_0`$. Then $`r_{w_0}M=cM`$, hence $`r_{w_0}^{-1}M=c^{-1}M`$. For $`h\in G_\infty`$, $`H(rh)=\log\|h_{w_0}^{-1}r_{w_0}^{-1}M\|=\log\bigl(|c|^{-1}\|h_{w_0}^{-1}M\|\bigr)=-\log|c|+H(h)`$.
- *Hypothesis 5.* Let $`W`$ be a neighbourhood of $`1`$ in $`G_\infty`$. As $`G_\infty`$ carries the product of the topologies induced from $`M_n(\mathbb C)`$, there is $`\delta>0`$ with $`\{b:\|b_w-1\|\le\delta\text{ for all }w\}\subseteq W`$. Take $`c=1+\delta`$, so $`\log|c|=\log(1+\delta)\ne0`$. Let $`x\in G_\infty`$. For each $`w`$ we have $`a_w^*J_sa_w=(a^*J_{s,\mathbb A}a)_w=0`$. Claim 6, applied with $`J=J_s`$, $`A=a_w`$, $`x_w`$ and $`\delta`$, gives $`y_w\in U(J_s)`$ with $`\|y_w-1\|\le\delta`$ and $`(x_wy_wx_w^{-1},1+\delta)\in\mathrm{Dil}_{J_s}(a_w)`$. Then $`b=(y_w)_w\in W`$, and $`(xbx^{-1},c)\in D_0`$, since $`(xbx^{-1})_w=x_wy_wx_w^{-1}`$.
- *$`f`$ is bounded and continuous* by Claim 4.
- *Invariance of $`f`$.* Let $`r\in G_\infty`$ with $`(r,1)\in D_0`$, and put $`\rho=(r,1)\in G`$, whose matrix has components $`r_w`$ at the infinite places and $`1`$ in the finite component. We first show $`\rho\in N`$. At each $`w`$ we have $`r_wa_w=a_w`$, and the finite components of $`\rho a`$ and $`a`$ agree, so $`\rho a=a`$. Let $`z_1,z_2\in M_n(\mathbb A_E)`$ with $`a^*J_{s,\mathbb A}z_1=a^*J_{s,\mathbb A}z_2=0`$. At each $`w`$ this gives $`a_w^*J_s(z_i)_w=0`$, so $`(z_2)_w^*J_sr_w(z_1)_w=(z_2)_w^*J_s(z_1)_w`$ by $`(r_w,1)\in\mathrm{Dil}_{J_s}(a_w)`$. In the finite component both sides of the required identity equal $`(z_2)_f^*(z_1)_f`$. Hence $`z_2^*J_{s,\mathbb A}\rho z_1=z_2^*J_{s,\mathbb A}z_1`$, and $`(\rho,1)\in\mathrm{Dil}_{J_{s,\mathbb A}}(a)`$, that is, $`\rho\in N`$. Now $`(rx,1)=\rho(x,1)`$, so $`\Phi(v,rx)=\Phi(v\rho,x)`$ and $`\bar\Phi(\xi,rx)=\bar\Phi(\xi\rho,x)`$. By the right $`N`$-invariance of $`\bar\mu`$ (Claim 3), $`f(rx)=\int\bar\Phi(\xi\rho,x)\,d\bar\mu(\xi)=\int\bar\Phi(\xi,x)\,d\bar\mu(\xi)=f(x)`$.

All hypotheses hold. The lemma, at the point $`1\in G_\infty`$, gives $`\int_{G_\infty}e(x)f(x)\,d\mu_\infty(x)=0`$. By Claim 5,

```math
\int_{\Gamma'\backslash N}\bar\Phi(\xi,1)\,d\bar\mu(\xi)=0.\qquad\text{(2)}
```

**Step 7 (conclusion).** For $`\xi=\Gamma'v`$ we have $`\bar\Phi(\xi,1)=F(gv)`$, so (1) says $`|F(g)-\bar\Phi(\xi,1)|\le D`$ for every $`\xi\in\Gamma'\backslash N`$. By (2),

```math
m\,|F(g)|=\Bigl|\int_{\Gamma'\backslash N}\bigl(F(g)-\bar\Phi(\xi,1)\bigr)\,d\bar\mu(\xi)\Bigr|\le\int_{\Gamma'\backslash N}\bigl|F(g)-\bar\Phi(\xi,1)\bigr|\,d\bar\mu(\xi)\le mD.
```

Since $`0< m<\infty`$ (Claim 3), $`|F(g)|\le D`$. $`\blacksquare`$

*Remark on the Lean route.* The Lean proof works on $`N`$ itself with the cutoff-weighted quotient measure of $`\Gamma'`$ rather than with a measure on $`\Gamma'\backslash N`$. Cocompactness makes this cutoff-weighted measure finite, and finite covolume gives right invariance of the underlying Haar measure on $`N`$; from this, Lean obtains equality in distribution (and hence equality of integrals) under right translation by elements of $`N`$, restricted to left $`\Gamma'`$-invariant measurable functions on $`N`$. Choosing $`\bar\mu`$ in Claim 3 to be the pushforward of this cutoff-weighted measure under $`N\to\Gamma'\backslash N`$ gives equality of integrals for left $`\Gamma'`$-invariant measurable functions (and their descents to $`\Gamma'\backslash N`$), while for an arbitrary choice of $`\bar\mu`$ in Claim 3 the integrals can differ by a positive constant factor and the normalized averages agree. It phrases Step 7 as "the average lies in the closed ball of radius $`D`$ about $`F(g)`$".

## Formalization

```lean
lemma Space.IsForm.norm_le_of_dist_le {E n s} [Field E] [CMType E] [Fintype n] [Nonempty n]
    {V : Space E n s} {F B e a K g D} (he : IsCuspKernel B e) (hA : aᴴ * (stdForm E s * a) = 0)
  (z : ∀ w, a.map (evalInf w) ≠ 0) (hK : IsCompact K) (d : ∀ x ∈ K, dist (F (g * x)) (F g) ≤ D) (k :
  V.IsForm e F) : let N := (dilationGroup (m := n) a).comap (_root_.G.toUnitary.toMonoidHom.prod 1)
  (∀ u : N, ∃ γ ∈ (V.move g).Γ.subgroupOf N, γ.1 * u ∈ K) → ‖F g‖ ≤ D :=
```
