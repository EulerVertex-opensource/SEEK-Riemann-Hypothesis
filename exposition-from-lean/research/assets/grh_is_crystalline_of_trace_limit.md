---
type: lemma
title: "Crystallinity of a representation approximated in trace by crystalline representations with jumps in a fixed interval"
status: draft
source:
  kind: note
depends_on: [grh_exists_finite_group_ring_quotient, grh_uniform_period_bound, grh_nonempty_adic_basis, grh_exists_kummer_chart, grh_exists_witt_coeff_of_is_chart_of, grh_b_plus_is_domain, lib_amax_bmax_inclusions, lib_witt_vectors_finite_field]
uses_definitions: [grh_the_prime, grh_over_gp, grh_is_trace_nondeg, grh_is_crystalline, grh_jump, lib_amax_bmax, grh_fixed_periods, grh_kummer_chart, grh_is_chart_of, grh_fixes_lambda, lib_ainf]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "isCrystalline_of_trace_limit"
  module: "Lib.PadicHodge.Comparison.CrystallineLimit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Comparison/CrystallineLimit.lean"
  lines: "247-336"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) and put $`K=\overline{\mathbb Q}_p`$ with its $`p`$-adic norm. Let $`G`$ be a compact topological group and let $`\Delta`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Delta\to G_p=\mathrm{Gal}(K/\mathbb Q_p)`$ of open image. Fix a monoid homomorphism $`w\colon\Delta\to(\mathbb Z_p[G],\cdot)`$ into the multiplicative monoid of the group ring. For a group homomorphism $`Y\colon G\to\mathrm{GL}_{J_Y}(K)`$ on a finite index set $`J_Y`$, write $`Y^\#\colon\mathbb Z_p[G]\to\mathrm{Mat}_{J_Y}(K)`$ for the $`\mathbb Z_p`$-algebra homomorphism with $`Y^\#([g])=Y(g)`$, and $`Y_w`$ for the $`K`$-linear representation of $`\Delta`$ on $`K^{J_Y}`$ given by $`g\cdot v=Y^\#(w(g))v`$. Say that $`Y_w`$ is crystalline up to $`h\in\mathbb N`$ if $`Y_w`$ is [crystalline](../definitions/grh_is_crystalline.md) and, for every $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon K\to\mathbb C_p`$ and every $`k\in\mathbb Z`$, the [jump multiplicity](../definitions/grh_jump.md) $`\mathrm{jump}(Y_w,\gamma,k)`$ is nonzero only if $`0\le k\le h`$.

Let $`I`$ be a set and, for each $`\eta\in I`$, let $`\iota_\eta`$ be a finite set. Let $`h\in\mathbb N`$. Let $`X\colon G\to\mathrm{GL}_{J}(K)`$ be a continuous group homomorphism on a finite index set $`J`$ whose trace form is [nondegenerate](../definitions/grh_is_trace_nondeg.md) on the span of $`X(G)`$. For $`\eta\in I`$ and $`x\in\iota_\eta`$ let $`X_{\eta,x}\colon G\to\mathrm{GL}_{J_{\eta,x}}(K)`$ be a group homomorphism on a finite index set $`J_{\eta,x}`$. Assume:

1. $`(X_{\eta,x})_w`$ is crystalline up to $`h`$ for every $`\eta`$ and $`x`$;
2. $`X_{\eta,x}`$ is continuous for every $`\eta`$ and $`x`$;
3. for every real $`\varepsilon>0`$ there is $`\eta\in I`$ such that every $`y\in\mathbb Z_p[G]`$ with $`X_{\eta,x}^\#(y)=0`$ for all $`x\in\iota_\eta`$ satisfies $`\bigl|\mathrm{tr}X^\#(y)\bigr|\le\varepsilon`$.

Then $`X_w`$ is crystalline.

## Proof

The same interval $`[0,h]`$ for every approximant is used in applying the uniform period bound. The conclusion proved is crystallinity, as in the Statement.

Put $`R=\mathbb Z_p[G]`$, $`A=A_{\max}`$ and $`B=B_{\max}`$, with $`B`$ the crystalline period ring in the [definition of crystallinity](../definitions/grh_is_crystalline.md). The [period-ring construction](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) makes $`A`$ $`p`$-torsion-free, separated and complete for the $`p`$-adic topology. The [inclusion theorem](../library/colmez_theorie_iwasawa_representations/assets/lib_amax_bmax_inclusions.md) embeds it equivariantly in $`B`$. By [the domain property](grh_b_plus_is_domain.md), $`A[1/p]`$ is a domain, and its localization $`B`$ is a domain as well. We use algebraic tensor products throughout; each limit below is taken in a specified complete module.

**A target lattice and trace bounds.** Apply the [finite group-ring quotient theorem](grh_exists_finite_group_ring_quotient.md) to the single continuous representation $`X`$. We obtain a finite free $`\mathbb Z_p`$-algebra $`T`$, a surjection $`q:R\to T`$, and an injective algebra map $`u:T\to\mathrm{Mat}_J(K)`$ such that $`u q=X^\#`$. Injectivity follows from the equality of the two kernels in that theorem. Give $`T`$ its finite free $`\mathbb Z_p`$-module topology. In particular it is compact, and $`u`$ is continuous: in any finite basis its entries are finite sums of fixed elements of $`K`$ times coordinates in $`\mathbb Z_p`$.

If $`T=0`$, then $`1_J=u(q(1))=0`$, so $`J`$ is empty and the conclusion is immediate. Suppose henceforth that $`T\ne0`$. Let $`S`$ be the $`K`$-linear span of $`X(G)`$. Every $`u(t)`$ belongs to $`S`$, because $`q`$ is surjective and group-ring sums are finite. Nondegeneracy says that the linear functionals

```math
S\longrightarrow K,\qquad z\longmapsto\mathrm{tr}(zX(g)),\qquad g\in G,
```

have common kernel zero. Since $`S`$ is finite-dimensional, finitely many of them, corresponding to $`g_1,\ldots,g_r`$, already have common kernel zero. Thus

```math
\nu(t)=\max_{1\le i\le r}|\mathrm{tr}(u(t)X(g_i))|
```

is continuous on $`T`$ and is zero exactly at zero. For every integer $`n\ge1`$, the set $`T\setminus p^nT`$ is compact and does not contain zero. Hence $`\nu`$ has on it a strictly positive minimum $`c_n`$. Fix $`0<\varepsilon_n< c_n`$. It follows that

```math
\nu(t)\le\varepsilon_n\quad\Longrightarrow\quad t\in p^nT. \qquad\text{(1)}
```

There is no coefficient-field compactness assumption hidden here. For example, adjoining to $`\mathbb Q_p`$ the finitely many entries of the images of a $`\mathbb Z_p`$-basis of $`T`$ gives a finite extension containing every entry of $`u(T)`$, hence every $`X(g)`$. Compactness used above is the compactness of the finite free lattice $`T`$, and no uniform degree for coefficient fields of the approximants is required.

Choose $`\eta_n`$ from hypothesis 3 with $`\varepsilon_n`$. If $`y`$ belongs to the common kernel of the family indexed by $`\eta_n`$, then $`y[g_i]`$ belongs to the same kernel, since it is a two-sided ideal. Hypothesis 3 gives

```math
|\mathrm{tr}(u(q(y))X(g_i))|
 =|\mathrm{tr}X^\#(y[g_i])|\le\varepsilon_n
```

for every $`i`$. Consequently (1) implies $`q(y)\in p^nT`$.

For $`n\ge1`$, apply the same finite quotient theorem to the finite family of all $`X_{\eta_l,x}`$ with $`1\le l\le n`$ and $`x\in\iota_{\eta_l}`$. Denote its finite free quotient by $`q_n:R\to T_n`$. Put $`K_n=\ker q_n`$. The kernel description gives

```math
K_m\subseteq K_n\quad(m\ge n),\qquad q(K_n)\subseteq p^nT. \qquad\text{(2)}
```

Moreover, the left multiplication representation $`\rho_n(g)t=q_n(w(g))t`$ on $`T_n`$ is crystalline with all jumps in $`[0,h]`$, by conclusion 5 of the finite quotient theorem. The left multiplication representation on $`T`$ is denoted by $`\rho`$; it is not yet known to be crystalline.

**Finite integral modules of invariant periods.** Choose a [Kummer chart using the existence theorem](grh_exists_kummer_chart.md) for $`(\Delta,j)`$, and write $`f\ge1`$ for its residue degree and $`\Lambda=W(\mathbb F_{p^f})`$ for its coefficient ring, embedded in $`A`$ through [the ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) $`A_{\inf}`$. The [Kummer-chart structure](../definitions/grh_kummer_chart.md) includes a subgroup $`\Delta'\le\Delta`$ for whose restricted map the underlying chart is a [chart](../definitions/grh_is_chart_of.md). It is therefore also a chart for $`j`$, since $`j(\Delta')\subseteq j(\Delta)`$. Conclusion 1 of the existence theorem says that every $`j(g)`$ [fixes](../definitions/grh_fixes_lambda.md) $`\Lambda`$ pointwise, even for $`g`$ outside $`\Delta'`$; this is stronger than the subgroup fixation in the Kummer-chart definition. By the [Witt-vector theorem](../library/serre_local_fields/assets/lib_witt_vectors_finite_field.md), $`\Lambda`$ is a complete DVR with uniformizer $`p`$, finite free over $`\mathbb Z_p`$. Write $`F=\Lambda[1/p]`$ and $`k_0=\Lambda/p\Lambda`$.

Let $`L`$ be any finite free $`\mathbb Z_p`$-module carrying a $`\mathbb Z_p`$-linear representation of $`\Delta`$. Give

```math
M_L=A\otimes_{\mathbb Z_p}L,\qquad D_L=M_L^\Delta
```

the diagonal action through $`j`$ on $`A`$ and the given action on $`L`$. These are the [fixed periods](../definitions/grh_fixed_periods.md) in $`M_L`$. The module $`D_L`$ is a $`\Lambda`$-module, since $`j(\Delta)`$ fixes $`\Lambda`$. We prove

```math
D_L\text{ is finite free over }\Lambda,
\qquad
\beta_L:A\otimes_\Lambda D_L\longrightarrow M_L,
\quad b\otimes d\longmapsto bd,
\text{ is injective}. \qquad\text{(3)}
```

First, every finite $`\Lambda`$-linearly independent family $`d_1,\ldots,d_s`$ in $`D_L`$ is linearly independent over $`B`$ in $`B\otimes_{\mathbb Z_p}L`$. Suppose otherwise, and choose a relation with the smallest possible nonempty support over the fraction field of the domain $`B`$. A support of size one is impossible because each $`d_i`$ is nonzero and $`M_L\hookrightarrow B\otimes L`$. Renumber the support as $`1,\ldots,a`$, clear denominators, and write its nonzero coefficients as $`b_i\in B`$. The space of relations on this minimal support over the fraction field has dimension one: subtracting a multiple to eliminate the last coordinate would otherwise give a smaller relation. Acting by any $`g\in\Delta`$ and using that all $`d_i`$ are fixed therefore gives

```math
b_a\,j(g)(b_i)=j(g)(b_a)\,b_i \qquad(1\le i\le a).
```

The [Witt-ratio theorem for a chart](grh_exists_witt_coeff_of_is_chart_of.md) applies with denominator $`b_a\ne0`$. For every $`i< a`$ it gives $`m_i\ge0`$ and $`v_i\in\Lambda`$ with $`p^{m_i}b_i=v_i b_a`$. Set also $`m_a=0`$ and $`v_a=1`$, and let $`M=\max_i m_i`$. Substitution into the relation and cancellation of $`b_a`$ give

```math
\sum_{i=1}^a p^{M-m_i}v_i d_i=0.
```

This is a nonzero $`\Lambda`$-relation, since its last coefficient is $`p^M`$. It holds already in $`M_L`$ by injectivity into $`B\otimes L`$, a contradiction. Thus $`s\le\mathrm{rank}_{\mathbb Z_p}L`$, and the asserted independence holds even over $`B`$.

Next, $`D_L`$ is $`p`$-saturated in $`M_L`$: if $`pm`$ is invariant, then $`p(gm-m)=0`$, so $`m`$ is invariant because $`M_L`$ has no $`p`$-torsion. Iteration gives

```math
D_L\cap p^nM_L=p^nD_L. \qquad\text{(4)}
```

Each action map preserves $`p^nM_L`$ and is therefore $`p`$-adically continuous. The common fixed module $`D_L`$ is closed in the separated complete finite free $`A`$-module $`M_L`$. By (4), its induced topology is its $`p`$-adic topology, so it is separated and complete.

A $`k_0`$-linearly independent finite family in $`D_L/pD_L`$ lifts to a $`\Lambda`$-linearly independent family in $`D_L`$: in any putative nonzero finite relation, divide by the lowest valuation of its coefficients using $`p`$-torsion-freeness, then reduce modulo $`p`$. The preceding independence bound thus shows

```math
\dim_{k_0}(D_L/pD_L)\le\mathrm{rank}_{\mathbb Z_p}L.
```

Choose lifts $`d_1,\ldots,d_e`$ of a residue basis. They generate $`D_L`$: successively express a vector modulo $`pD_L`$, divide its error by $`p`$ inside $`D_L`$, and repeat. The successive coefficients converge in $`\Lambda`$, and completeness and separation show that their sums give the original vector. The lifts are independent by the same reduction argument, so they are a finite $`\Lambda`$-basis. Their previously established independence over $`B`$ implies independence over $`A`$, proving injectivity of $`\beta_L`$. This proves (3), including the case $`e=0`$.

**Coordinates and the uniform denominator.** Apply the [adic-basis theorem](grh_nonempty_adic_basis.md) over $`\Lambda`$ and $`p\Lambda`$. Its hypotheses hold by the Witt-vector theorem. Write its elements as $`b_s\in A`$ and its $`\Lambda`$-linear coordinate forms as $`\lambda_s:A\to\Lambda`$, indexed by a set $`\mathcal S`$. Only the two assertions in that theorem are needed. They imply the following explicit stronger consequence: for $`b\in A`$ and $`n\ge1`$, there is a finite set $`E\subseteq\mathcal S`$ such that

```math
\lambda_s(b)\in p^n\Lambda\ (s\notin E),
\qquad b-\sum_{s\in E}b_s\lambda_s(b)\in p^nA. \qquad\text{(5)}
```

Indeed, lift a finite residue expansion of $`b`$ modulo $`pA`$, expand the remaining quotient modulo $`pA`$, and repeat $`n`$ times. This gives a finite family $`(f_s)`$ with $`b-\sum_s b_sf_s\in p^nA`$. Applying $`\lambda_s`$ and using their exact left-inverse property gives $`\lambda_s(b)-f_s\in p^n\Lambda`$ for every $`s`$. Taking $`E`$ to contain the support of $`(f_s)`$ proves (5). The same statement holds for every larger finite set $`E`$. Linearity also shows that each coordinate form preserves every $`p^n`$ filtration. Thus we have derived the required coordinate estimates without assuming any additional assertion about the adic basis.

By the [uniform period bound](grh_uniform_period_bound.md), there is one $`a\in A`$, a unit in $`B`$, such that for every $`n`$

```math
a\otimes1\in\mathrm{span}_A D_{T_n}. \qquad\text{(6)}
```

The crucial point is that $`a`$ depends on $`\Delta`$ and $`h`$ alone. Neither the ranks of $`T_n`$ nor their coefficient fields enter this choice.

Put $`N=A\otimes_{\mathbb Z_p}R`$, $`M=A\otimes_{\mathbb Z_p}T`$, and $`M_n=A\otimes_{\mathbb Z_p}T_n`$, and let $`Q=1\otimes q`$ and $`Q_n=1\otimes q_n`$. These maps are surjective. Since $`A`$ is torsion-free over the PID $`\mathbb Z_p`$, it is flat, and tensoring the kernel sequence for $`q_n`$ gives $`\ker Q_n=\mathrm{image}(A\otimes K_n)`$. Thus (2) gives

```math
Q(\ker Q_n)\subseteq p^nM,
\qquad \ker Q_m\subseteq\ker Q_n\quad(m\ge n). \qquad\text{(7)}
```

On $`N`$, define $`g(b\otimes y)=j(g)(b)\otimes w(g)y`$. This is an action: $`w(g)`$ is a unit of $`R`$, with inverse $`w(g^{-1})`$. The maps $`Q`$ and $`Q_n`$ are equivariant for this action and the diagonal left multiplication actions on their targets.

Choose a finite expression (6), and lift its invariant vectors along $`Q_n`$. With $`r_n`$ the number of terms, write

```math
a\otimes1=\sum_{l=1}^{r_n}c_{nl}d_{nl},
\qquad d_{nl}\in D_{T_n},\quad c_{nl}\in A,
\qquad y_{nl}\in N,\quad Q_n(y_{nl})=d_{nl}.
```

Define

```math
v_n=\sum_l c_{nl}y_{nl},\qquad
v_{ns}=\sum_l\lambda_s(c_{nl})y_{nl},\qquad
z_{ns}=Q(v_{ns})\in M. \qquad\text{(8)}
```

In particular $`Q_n(v_n)=a\otimes1`$. All sums in (8) are finite.

**Coordinate limits are invariant.** If $`m\ge n`$, every $`Q_n(y_{ml})`$ is invariant. Indeed, $`(g-1)y_{ml}\in\ker Q_m\subseteq\ker Q_n`$ for every $`g`$. Both expressions

```math
\sum_l c_{ml}\otimes Q_n(y_{ml}),\qquad
\sum_l c_{nl}\otimes Q_n(y_{nl})
```

belong to $`A\otimes_\Lambda D_{T_n}`$, and their images under $`\beta_{T_n}`$ are both $`a\otimes1`$. For the first expression this follows from $`v_m-a\otimes1_R\in\ker Q_m\subseteq\ker Q_n`$. By (3) they are equal. Apply $`\lambda_s\otimes1`$ and identify $`\Lambda\otimes_\Lambda D_{T_n}`$ with $`D_{T_n}`$. This gives $`Q_n(v_{ms}-v_{ns})=0`$, so (7) implies

```math
z_{ms}-z_{ns}\in p^nM\qquad(m\ge n). \qquad\text{(9)}
```

The complete finite free $`A`$-module $`M`$ therefore contains a limit $`z_s=\lim_n z_{ns}`$ for every $`s`$, with

```math
z_s-z_{ns}\in p^nM. \qquad\text{(10)}
```

Here $`p^nM`$ is closed, since it is an open additive subgroup. For each $`g`$, the vector $`Q_n(v_{ns})`$ is invariant because the coefficients $`\lambda_s(c_{nl})`$ lie in the fixed ring $`\Lambda`$. Hence $`(g-1)v_{ns}\in\ker Q_n`$ and $`gz_{ns}-z_{ns}\in p^nM`$ by (7). Continuity of the action on $`M`$ and (10) imply $`gz_s=z_s`$. Thus

```math
z_s\in D_T. \qquad\text{(11)}
```

For each $`n`$, choose a finite set $`E_n`$ that works in (5), with precision $`n`$, simultaneously for all $`c_{nl}`$. If $`s\notin E_n`$, then (8) gives $`z_{ns}\in p^nM`$, and (10), (11) and saturation (4) imply

```math
z_s\in p^nD_T\qquad(s\notin E_n). \qquad\text{(12)}
```

This is the finite-support estimate needed to reassemble the coordinate limits. No compactness of $`A`$, and no subsequence in an infinite-dimensional period module, has been assumed.

**Reassembly in a finite complete module.** Let $`W_n=E_1\cup\cdots\cup E_n`$, an increasing sequence of finite sets. By (3),

```math
P=A\otimes_\Lambda D_T
```

is a finite free $`A`$-module and is therefore separated and complete. Form its finite sums

```math
\omega_n=\sum_{s\in W_n}b_s\otimes z_s\in P.
```

For $`m\ge n`$, every term in $`\omega_m-\omega_n`$ has $`s\notin E_n`$ and hence belongs to $`p^nP`$ by (12). Thus $`\omega_n`$ converges to some $`\omega\in P`$, with $`\omega-\omega_n\in p^nP`$.

We show $`\beta_T(\omega)=a\otimes1`$. First, $`Q_n(v_n-a\otimes1_R)=0`$, so (7) gives

```math
Q(v_n)-a\otimes1\in p^nM. \qquad\text{(13)}
```

Second, (5), applied to all $`c_{nl}`$ and enlarged to $`W_n`$, gives

```math
Q(v_n)-\sum_{s\in W_n}b_s z_{ns}\in p^nM. \qquad\text{(14)}
```

Third, the sum is finite, so (10) gives

```math
\sum_{s\in W_n}b_s z_{ns}-\beta_T(\omega_n)\in p^nM. \qquad\text{(15)}
```

Finally $`\beta_T(\omega-\omega_n)\in p^nM`$. Combining (13)--(15), we find $`\beta_T(\omega)-a\otimes1\in p^nM`$ for every $`n\ge1`$. Separation of $`M`$ proves equality. Although $`\omega`$ was constructed by a limit, it belongs to the algebraic tensor product $`P`$, since that module is already complete and finite free over $`A`$. Its image therefore belongs to the ordinary finite $`A`$-linear span of $`D_T`$. We have proved

```math
a\otimes1\in\mathrm{span}_A D_T. \qquad\text{(16)}
```

**Passage to the target representation.** For any $`v\in K^J`$, the map

```math
f_v:T\longrightarrow K^J,\qquad t\longmapsto u(t)v
```

is $`\mathbb Z_p`$-linear and equivariant for left multiplication by $`q(w(g))`$ on $`T`$ and the action $`X^\#(w(g))`$ on $`K^J`$. Indeed $`u(q(w(g))t)v=X^\#(w(g))u(t)v`$. The tensor map induced by $`A\hookrightarrow B`$ and $`f_v`$ sends each vector in $`D_T`$ to a period fixed by every $`g\in\Delta`$ in $`B\otimes_{\mathbb Z_p}K^J`$. Since $`f_v(1)=v`$, (16) yields

```math
a\otimes v\in\mathrm{span}_B
       (B\otimes_{\mathbb Z_p}K^J)^\Delta.
```

The image of $`a`$ is a unit of $`B`$, so $`1\otimes v`$ belongs to the same span. As $`v`$ ranges over $`K^J`$, these vectors generate $`B\otimes_{\mathbb Z_p}K^J`$ over $`B`$. The fixed periods consequently span this entire module, which is precisely that $`X_w`$ is crystalline. $`\square`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Comparison/CrystallineLimit.lean#L247-L336)

```lean
lemma isCrystalline_of_trace_limit {h} (hR : Continuous R.rep) (hn : IsTraceNondeg R.rep) {X : ∀ η,
  ι η → _} (hc : ∀ η x, IsCrystallineUpTo h (viaGroupRing w (X η x))) (hX : ∀ η x, Continuous (X η
  x).rep) (H : ∀ ε > 0, ∃ η, ∀ y, (∀ x, groupRingHom (X η x) y = 0) → ‖(groupRingHom R y).trace‖ ≤
  ε) : IsCrystalline (viaGroupRing w R)
```
