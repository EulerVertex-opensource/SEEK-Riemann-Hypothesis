---
type: lemma
title: "Invariance of the smooth pairing under simultaneous right translation"
status: draft
source:
  kind: note
depends_on: [grh_adelic_cutoff_finite_volume_level]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_smooth_pairing, grh_space_2, grh_emb_fin, grh_weyl_index, grh_weight_rep, grh_conj_weyl_rep, grh_space_forms, grh_class_integral, grh_is_level_2, grh_has_finite_type, grh_class_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "smoothPairing_formTranslation"
  module: "Lib.Adelic.CuspForms.SmoothFormPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/SmoothFormPairing.lean"
  lines: "58-59"
  statement_hash: "1f82d8a60520"
  proof_hash: "3189dcf44bcc"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`V=(J,x)`$ be a definite [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,1)`$, with all signs $`+1`$. Thus $`J\in\mathrm{Mat}_n(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfy $`x^*J_{\mathbb A}x=I_n`$, where $`J_{\mathbb A}`$ is the image of $`J`$ under the adelic embedding determined by those choices. Put $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\}`$, and write $`U(J)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^*J\gamma=J\}`$. Write $`\gamma\mapsto(x^{-1}\gamma x)_f`$ for the [finite component of the rational embedding](../definitions/grh_emb_fin.md), let $`\Gamma_f`$ be the image of $`U(J)(E)`$ under this map, and let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place.

Write $`\Phi`$ for the set of infinite places of $`E`$. Let $`\kappa=(\kappa_1,\kappa_2)\in(\Phi\to\mathbb N\to\mathbb N)\times(\Phi\to\mathbb Z)`$ be a weight. Let $`W=\mathbb C^{I_{n,\kappa_1}}`$ be its coefficient space, where $`I_{n,\kappa_1}`$ is the [Weyl index set](../definitions/grh_weyl_index.md), with $`\rho=\rho^V_{\kappa_1,\kappa_2}`$ the [weight representation](../definitions/grh_weight_rep.md) of $`U(J)(E)`$ obtained by applying the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) $`\overline\rho_{\kappa_1,\kappa_2}`$ to the infinite components of $`x^{-1}\gamma x`$. The space $`\mathcal A_\kappa(V)`$ of [algebraic modular forms of weight](../definitions/grh_space_forms.md) $`\kappa`$ consists of functions $`\phi:G_f\to W`$ with open right stabilizer satisfying $`\phi((x^{-1}\gamma x)_fg)=\rho(\gamma)\phi(g)`$ for every $`\gamma\in U(J)(E)`$ and $`g\in G_f`$.

Let $`\sigma:\mathbb C\to\mathbb C`$ be a unital ring homomorphism. Let $`B:W\times W\to\mathbb C`$ be $`\sigma`$-semilinear in its first variable and complex-linear in its second, and suppose that for every $`\gamma\in U(J)(E)`$ and $`v,v'\in W`$,

```math
B(\rho(\gamma)v,\rho(\gamma)v')=B(v,v').
```

Write $`\langle\phi,\phi'\rangle_B`$ for the [normalized pairing](../definitions/grh_smooth_pairing.md), the [class integral](../definitions/grh_class_integral.md) $`\int_{\Gamma_f\backslash G_f}B(\phi(g),\phi'(g))\,dg_{K_0}`$ on $`\Gamma_f\backslash G_f`$ at level $`K_0`$, normalized by $`\mathrm{vol}(K_0)=1`$. For every $`a\in G_f`$ and every $`\phi,\phi'\in\mathcal A_\kappa(V)`$, with the right translation $`(R_{V,\kappa}(a)\phi)(g)=\phi(ga)`$, one has

```math
\langle R_{V,\kappa}(a)\phi,R_{V,\kappa}(a)\phi'\rangle_B=\langle\phi,\phi'\rangle_B.
```

## Proof

We first verify that $`R_{V,\kappa}(a)\phi`$ and $`R_{V,\kappa}(a)\phi'`$ belong to $`\mathcal A_\kappa(V)`$. Write $`\gamma_f=(x^{-1}\gamma x)_f`$ for $`\gamma\in U(J)(E)`$. For either $`\psi\in\{\phi,\phi'\}`$, set $`\psi_a=R_{V,\kappa}(a)\psi`$, so $`\psi_a(g)=\psi(ga)`$ for $`g\in G_f`$. Then for every $`\gamma\in U(J)(E)`$ and $`g\in G_f`$,

```math
\psi_a(\gamma_f g)=\psi(\gamma_f ga)=\rho(\gamma)\psi(ga)=\rho(\gamma)\psi_a(g),
```

giving left equivariance. Moreover, for any $`k\in G_f`$, writing $`g'=ga`$ (which ranges over all of $`G_f`$ as $`g`$ varies over $`G_f`$), we have $`\psi_a(gk)=\psi(gka)=\psi(g'(a^{-1}ka))`$, so $`\psi_a(gk)=\psi_a(g)`$ for all $`g\in G_f`$ if and only if $`\psi(g'(a^{-1}ka))=\psi(g')`$ for all $`g'\in G_f`$, i.e. $`a^{-1}ka\in\mathrm{Stab}_R(\psi)`$. Thus

```math
\mathrm{Stab}_R(\psi_a)=a\mathrm{Stab}_R(\psi)a^{-1}.
```

Since $`\mathrm{Stab}_R(\psi)`$ is open in the topological group $`G_f`$ and conjugation by $`a`$ is a homeomorphism of $`G_f`$, the right stabilizer $`\mathrm{Stab}_R(\psi_a)`$ is open in $`G_f`$. Hence $`R_{V,\kappa}(a)\phi,R_{V,\kappa}(a)\phi'\in\mathcal A_\kappa(V)`$, so both pairings in the statement are well-defined.

Now put $`f(g)=B(\phi(g),\phi'(g))`$ and $`F(g)=f(ga)=B((R_{V,\kappa}(a)\phi)(g),(R_{V,\kappa}(a)\phi')(g))`$ for $`g\in G_f`$. For every $`\gamma\in U(J)(E)`$ and $`g\in G_f`$, the transformation laws of $`\phi,\phi'\in\mathcal A_\kappa(V)`$ and the $`\rho`$-invariance of $`B`$ give

```math
f(\gamma_f g)=B(\phi(\gamma_f g),\phi'(\gamma_f g))=B(\rho(\gamma)\phi(g),\rho(\gamma)\phi'(g))=B(\phi(g),\phi'(g))=f(g).
```

Hence $`f`$ is left $`\Gamma_f`$-invariant, and therefore $`F(\gamma_f g)=f(\gamma_f ga)=f(ga)=F(g)`$ is left $`\Gamma_f`$-invariant as well. Since $`\phi`$ and $`\phi'`$ have open right stabilizers in the topological group $`G_f`$, the intersection $`\mathrm{Stab}_R(\phi)\cap\mathrm{Stab}_R(\phi')`$ is an open subgroup of $`G_f`$; for every $`k\in\mathrm{Stab}_R(\phi)\cap\mathrm{Stab}_R(\phi')`$ and $`g\in G_f`$ one has $`f(gk)=B(\phi(gk),\phi'(gk))=B(\phi(g),\phi'(g))=f(g)`$, so $`\mathrm{Stab}_R(\phi)\cap\mathrm{Stab}_R(\phi')\le\mathrm{Stab}_R(f)`$. Being a union of open left cosets of $`\mathrm{Stab}_R(\phi)\cap\mathrm{Stab}_R(\phi')`$, the subgroup $`\mathrm{Stab}_R(f)`$ is open in $`G_f`$. Setting $`H_0=\mathrm{Stab}_R(f)\cap K_0`$ and $`H_F=\mathrm{Stab}_R(F)\cap K_0`$, the definitions of the [normalized pairing](../definitions/grh_smooth_pairing.md) and the [class integral](../definitions/grh_class_integral.md) yield

```math
\langle\phi,\phi'\rangle_B=\int_{\Gamma_f\backslash G_f}f\,dg_{K_0}=[K_0:H_0]^{-1}\Sigma_{\Gamma_f\backslash G_f/H_0}(f),
```

```math
\langle R_{V,\kappa}(a)\phi,R_{V,\kappa}(a)\phi'\rangle_B=\int_{\Gamma_f\backslash G_f}F\,dg_{K_0}=[K_0:H_F]^{-1}\Sigma_{\Gamma_f\backslash G_f/H_F}(F),
```

where $`\Sigma_{\Gamma_f\backslash G_f/M}`$ denotes the [stabilizer-weighted class sum](../definitions/grh_class_sum.md) at a subgroup $`M\le G_f`$.

Because $`\widehat{\mathcal O}_E`$ is open in $`\mathbb A_{E,f}`$ in the restricted product topology, the subgroup $`\mathrm{GL}_n(\widehat{\mathcal O}_E)\le\mathrm{GL}_n(\mathbb A_{E,f})`$ of matrices whose entries and inverse entries lie in $`\widehat{\mathcal O}_E`$ is open, being a finite intersection of preimages of $`\widehat{\mathcal O}_E`$ under the continuous entry maps of $`g`$ and $`g^{-1}`$. Its preimage $`K_0`$ under the continuous inclusion $`G_f\hookrightarrow\mathrm{GL}_n(\mathbb A_{E,f})`$ is therefore open in $`G_f`$, so $`K_0`$ is a [level subgroup](../definitions/grh_is_level_2.md). Since $`V`$ is definite (all signs $`+1`$), part 6 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) shows that $`(\Gamma_f,K_0)`$ has [finite type](../definitions/grh_has_finite_type.md): $`\Gamma_f\backslash G_f/K_0`$ is finite, every stabilizer $`\Gamma_f\cap gK_0g^{-1}`$ is finite, and $`K_0`$ is open and compact.

Finite type passes to every open subgroup $`M\le K_0`$. Indeed, the left cosets of $`M`$ form a disjoint open cover of the compact nonempty group $`K_0`$, so $`[K_0:M]`$ is finite and positive. Writing any $`g\in G_f`$ as $`g=\gamma g_c k`$ with $`\gamma\in\Gamma_f`$, $`g_c`$ a representative of $`\Gamma_f gK_0`$, and $`k\in K_0`$, and then $`k=rm`$ with $`r`$ in a set of left coset representatives of $`K_0/M`$ and $`m\in M`$, gives $`\Gamma_f gM=\Gamma_f g_c rM`$; thus $`(\Gamma_f\backslash G_f/K_0)\times(K_0/M)`$ surjects onto $`\Gamma_f\backslash G_f/M`$, making $`\Gamma_f\backslash G_f/M`$ finite. For every $`g\in G_f`$, the stabilizer $`\Gamma_f\cap gMg^{-1}\subseteq\Gamma_f\cap gK_0g^{-1}`$ is finite. Finally, being an open subgroup of $`G_f`$, $`M`$ is also closed (its complement is a union of open cosets), hence compact as a closed subset of $`K_0`$.

Define the refined open subgroups

```math
K'=K_0\cap aH_0a^{-1},
\qquad
L=a^{-1}K'a=a^{-1}K_0a\cap H_0.
```

Since $`H_0=\mathrm{Stab}_R(f)\cap K_0`$ is open in $`G_f`$ and conjugation is a homeomorphism of $`G_f`$, both $`K'\le K_0`$ and $`L\le H_0`$ are open subgroups of $`G_f`$. For every $`k\in K'`$ and $`g\in G_f`$, we have $`a^{-1}ka\in L\le H_0\le\mathrm{Stab}_R(f)`$, so

```math
F(gk)=f(gka)=f(ga(a^{-1}ka))=f(ga)=F(g).
```

Hence $`K'\le\mathrm{Stab}_R(F)\cap K_0=H_F\le K_0`$. Since $`H_F`$ contains the open subgroup $`K'`$, it is a union of open left cosets of $`K'`$ and is therefore open in $`G_f`$. Thus $`(\Gamma_f,K_0)`$, $`(\Gamma_f,H_0)`$, $`(\Gamma_f,H_F)`$, and $`(\Gamma_f,K')`$ all have finite type.

We next establish the general level-change identity: if $`M,M'\le K_0`$ are open subgroups, $`b\in G_f`$ satisfies $`N:=b^{-1}M'b\le M`$, and $`u,U:G_f\to W_0`$ take values in a $`\mathbb Q`$-vector space $`W_0`$ with $`u`$ left $`\Gamma_f`$-invariant and right $`M`$-invariant and $`U(g)=u(gb)`$ for all $`g\in G_f`$, then

```math
\Sigma_{\Gamma_f\backslash G_f/M'}(U)=[M:N]\cdot\Sigma_{\Gamma_f\backslash G_f/M}(u).
```

Because $`M`$ is compact and $`N=b^{-1}M'b`$ is open, $`[M:N]`$ is finite and positive; choose a set $`R_N\subseteq M`$ of left coset representatives for $`M/N`$, so $`M=\bigsqcup_{q\in R_N}qN`$ and $`\#R_N=[M:N]`$. For any open subgroup $`P\le K_0`$ and $`y,z\in G_f`$, consider the transporter set $`T_P(y,z)=\{\gamma\in\Gamma_f:y^{-1}\gamma z\in P\}`$. If $`\Gamma_f yP\ne\Gamma_f zP`$, then $`T_P(y,z)=\varnothing`$; if $`\Gamma_f yP=\Gamma_f zP`$, then $`y=\gamma_0 zp`$ for some $`\gamma_0\in\Gamma_f`$ and $`p\in P`$, so $`\gamma_0\in T_P(y,z)`$, and $`y^{-1}\gamma z\in P`$ holds if and only if $`y^{-1}(\gamma\gamma_0^{-1})y=(y^{-1}\gamma z)(y^{-1}\gamma_0 z)^{-1}\in P`$, giving a bijection $`\Gamma_f\cap yPy^{-1}\xrightarrow{\sim}T_P(y,z)`$ via right multiplication by $`\gamma_0`$. Hence $`T_P(y,z)`$ is finite, of cardinality $`\#(\Gamma_f\cap yPy^{-1})`$ when $`\Gamma_f yP=\Gamma_f zP`$ and $`0`$ otherwise. Moreover, if $`y'=\gamma yp`$ with $`\gamma\in\Gamma_f`$ and $`p\in P`$, then conjugation by $`\gamma`$ maps $`\Gamma_f\cap yPy^{-1}`$ isomorphically onto $`\Gamma_f\cap y'P(y')^{-1}`$, so their cardinalities agree and are finite and positive (both contain $`1`$).

For any $`x,y\in G_f`$, $`\gamma\in\Gamma_f`$, and $`q\in R_N`$, we have $`\gamma\in T_{M'}(yqb^{-1},x)`$ if and only if $`bq^{-1}y^{-1}\gamma x\in M'`$, which holds if and only if $`q^{-1}y^{-1}\gamma xb\in b^{-1}M'b=N`$, i.e. $`y^{-1}\gamma xb\in qN`$. Since the cosets $`qN`$ ($`q\in R_N`$) partition $`M`$, the sets $`T_{M'}(yqb^{-1},x)`$ partition $`T_M(y,xb)`$, giving

```math
\#T_M(y,xb)=\sum_{q\in R_N}\#T_{M'}(yqb^{-1},x).
```

Let $`\{g_c:c\in\Gamma_f\backslash G_f/M\}`$ and $`\{h_d:d\in\Gamma_f\backslash G_f/M'\}`$ be the chosen double-coset representatives. For every $`x\in G_f`$, the left $`\Gamma_f`$-invariance and right $`M`$-invariance of $`u`$ imply $`u(g_{c_0})=u(xb)=U(x)`$ for the unique double coset $`c_0=\Gamma_f(xb)M`$, while $`\#T_M(g_c,xb)`$ equals $`\#(\Gamma_f\cap g_cMg_c^{-1})>0`$ for $`c=c_0`$ and $`0`$ otherwise. Thus

```math
U(x)=\sum_{c\in\Gamma_f\backslash G_f/M}\frac{\#T_M(g_c,xb)}{\#(\Gamma_f\cap g_cMg_c^{-1})}\cdot u(g_c).
```

Substituting this at $`x=h_d`$ into the finite sum $`\Sigma_{\Gamma_f\backslash G_f/M'}(U)`$, interchanging the finite sums, and applying the transporter partition identity gives

```math
\Sigma_{\Gamma_f\backslash G_f/M'}(U)
=\sum_{c\in\Gamma_f\backslash G_f/M}\frac{1}{\#(\Gamma_f\cap g_cMg_c^{-1})}\left(\sum_{q\in R_N}\sum_{d\in\Gamma_f\backslash G_f/M'}\frac{\#T_{M'}(g_cqb^{-1},h_d)}{\#(\Gamma_f\cap h_dM'h_d^{-1})}\right)\cdot u(g_c).
```

For each $`c`$ and $`q\in R_N`$, write $`y'=g_cqb^{-1}`$; in the inner sum over $`d`$, the only nonzero term is $`d_0=\Gamma_f y'M'`$, where $`\#T_{M'}(y',h_{d_0})=\#(\Gamma_f\cap y'M'(y')^{-1})=\#(\Gamma_f\cap h_{d_0}M'h_{d_0}^{-1})>0`$. Each inner sum over $`d`$ is therefore $`1`$, so the sum over $`q\in R_N`$ equals $`\#R_N=[M:N]`$, proving the level-change identity.

Applying this identity to the constant function $`\mathbf 1:G_f\to\mathbb Q`$ with $`(M,M',b)=(K_0,K',1)`$, $`(K_0,H_0,1)`$, and $`(H_0,K',a)`$ yields

```math
[K_0:K']\cdot\Sigma_{\Gamma_f\backslash G_f/K_0}(\mathbf 1)
=\Sigma_{\Gamma_f\backslash G_f/K'}(\mathbf 1)
=[H_0:L]\cdot\Sigma_{\Gamma_f\backslash G_f/H_0}(\mathbf 1)
=[H_0:L][K_0:H_0]\cdot\Sigma_{\Gamma_f\backslash G_f/K_0}(\mathbf 1).
```

Since $`\Gamma_f\backslash G_f/K_0`$ is finite and nonempty (containing $`\Gamma_f\cdot 1\cdot K_0`$) and every stabilizer $`\Gamma_f\cap g_cK_0g_c^{-1}`$ is finite and nonempty, we have $`\Sigma_{\Gamma_f\backslash G_f/K_0}(\mathbf 1)>0`$, so canceling gives $`[K_0:K']=[K_0:H_0][H_0:L]>0`$. Applying the level-change identity to $`(M,M',b)=(H_0,K',a)`$ with $`u=f`$ and $`U=F`$ gives $`\Sigma_{\Gamma_f\backslash G_f/K'}(F)=[H_0:L]\cdot\Sigma_{\Gamma_f\backslash G_f/H_0}(f)`$, and dividing by $`[K_0:K']=[K_0:H_0][H_0:L]`$ yields

```math
[K_0:K']^{-1}\Sigma_{\Gamma_f\backslash G_f/K'}(F)=[K_0:H_0]^{-1}\Sigma_{\Gamma_f\backslash G_f/H_0}(f)=\int_{\Gamma_f\backslash G_f}f\,dg_{K_0}.
```

Finally, applying the level-change identity to $`(M,M',b)=(H_F,K',1)`$ with $`u=U=F`$ gives $`\Sigma_{\Gamma_f\backslash G_f/K'}(F)=[H_F:K']\cdot\Sigma_{\Gamma_f\backslash G_f/H_F}(F)`$. Since $`K'\le H_F\le K_0`$ are open subgroups of the compact group $`K_0`$, the finite indices satisfy $`[K_0:K']=[K_0:H_F][H_F:K']>0`$, and dividing gives

```math
\int_{\Gamma_f\backslash G_f}F\,dg_{K_0}=[K_0:H_F]^{-1}\Sigma_{\Gamma_f\backslash G_f/H_F}(F)=[K_0:K']^{-1}\Sigma_{\Gamma_f\backslash G_f/K'}(F).
```

Combining the last two equations yields $`\langle R_{V,\kappa}(a)\phi,R_{V,\kappa}(a)\phi'\rangle_B=\langle\phi,\phi'\rangle_B`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/SmoothFormPairing.lean#L58-L59)

```lean
lemma smoothPairing_formTranslation a φ φ' : smoothPairing B hB (V.formTranslation κ a φ)
  (V.formTranslation κ a φ') = smoothPairing B hB φ φ' := map_classIntegral (.id _) a
```
