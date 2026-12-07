---
type: lemma
title: "Existence of split primes realizing Selmer cocycle relations"
status: draft
source:
  kind: note
depends_on: [grh_exists_sup_ideles_unit_off_eq_top, grh_dirichlet_fixed_s_units, grh_chebotarev, grh_exists_is_tame_generator_for, grh_finite_unramified_cocycles, grh_card_mul_pow_le, grh_power_residue_reciprocity, grh_snd_mem_z1, grh_apply_inertia_eq_zero]
uses_definitions: [grh_is_complex_conj, grh_selmer_z1, grh_split_places, grh_has_few_cocycles, grh_z1, grh_frobenii_detect_roots, grh_is_tame_generator_for, grh_root_pow_hom, grh_trivialised_cocycles, grh_is_pro_galois, grh_fin_place, grh_inertia_above, grh_is_frob_2, grh_is_place_over_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "selmerZ1.exists_split_primes_relations"
  module: "Lib.ClassField.GreenbergWiles.SelmerRelations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GreenbergWiles/SelmerRelations.lean"
  lines: "56-141"
  statement_hash: "02437e4a1be8"
  proof_hash: "2587dc32a1f6"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`K`$ be a number field with a chosen embedding into $`\Omega`$, and put $`G=\mathrm{Gal}(\Omega/K)`$ with its profinite topology. Let $`R`$ be a commutative ring and $`M`$ a discrete $`R`$-module with a continuous $`R`$-linear action $`\rho`$ of $`G`$. Write $`\Sigma_f(K)`$ for the finite places of $`K`$, identified with the nonzero prime ideals of $`\mathcal O_K`$, and $`q_v`$ for the size of the residue field at $`v`$. For a valuation subring $`B`$ of $`\Omega`$, write $`D_B`$ for its stabilizer in $`G`$ and $`I_B`$ for the subgroup of $`D_B`$ acting trivially on its residue field. Write $`B\mid v`$ when the maximal ideal of $`B`$ contracts to $`v`$ in $`\mathcal O_K`$. An arithmetic Frobenius at $`B\mid v`$ is an element of $`D_B`$ acting on the residue field of $`B`$ by the $`q_v`$-power map. A complex conjugation is an element $`c\in G`$ for which some field embedding $`j\colon\Omega\to\mathbb C`$ satisfies $`j(ca)=\overline{j(a)}`$ for every $`a\in\Omega`$.

Let $`S\subseteq\Sigma_f(K)`$ be finite. Assume that $`\rho(g)=1`$ for every $`g`$ in every inertia group above a place outside $`S`$. For every $`v\in\Sigma_f(K)`$, choose $`A_v\mid v`$ and an $`R`$-submodule $`L_v\subseteq\mathrm{Map}(D_{A_v},M)`$. For $`v\in S`$, assume that $`L_v`$ contains every map $`g\mapsto\rho(g)a-a`$ on $`D_{A_v}`$ with $`a\in M`$. Assume also that $`\rho(c)=1`$ for every complex conjugation $`c\in G`$. For $`P\subseteq\Sigma_f(K)`$, let $`Y(P)`$ be the $`R`$-module of continuous $`1`$-cocycles $`x\colon G\to M`$ satisfying $`x|_{D_{A_v}}\in L_v`$ for $`v\in S`$, vanishing at all complex conjugations, and vanishing on every inertia group above a place outside $`S\cup P`$; that is, $`Y(P)=Z^1_{\mathcal L_P}(M)`$ is the [Selmer submodule](../definitions/grh_selmer_z1.md) for the local data $`\mathcal L_P=(S,P,(A_v)_v,(L_v)_v)`$. Write $`Z^1(\rho|_{D_{A_v}})`$ for the [continuous](../definitions/grh_z1.md) $`1`$-cocycles for the restricted action.

Fix a nonzero natural number $`m`$ and an additive abelian group $`N`$, and equip the additive group of $`M`$ with a $`\mathbb Z/m\mathbb Z`$-module structure. Write $`\bar\chi_m\colon G\to(\mathbb Z/m\mathbb Z)^\times`$ for the cyclotomic character modulo $`m`$ and use its values as scalars via the inclusion into $`\mathbb Z/m\mathbb Z`$. Let $`U\trianglelefteq G`$ be open and normal. Assume that $`U`$ acts trivially on $`M`$, that $`\bar\chi_m(g)=1`$ for all $`g\in U`$, and that $`U`$ contains no complex conjugation. Put $`E=\Omega^U`$. For a positive integer $`q`$, a $`q`$-unit of $`E`$ means an element of $`E^\times`$ that is a unit in every valuation subring $`B`$ of $`\Omega`$ with $`|q|_B=1`$, where $`|\cdot|_B`$ is the multiplicative valuation attached to $`B`$. Call $`\delta`$ a [tame generator](../definitions/grh_is_tame_generator_for.md) modulo $`m`$ for $`C\mid v`$ if $`\delta\in I_C`$ and there are $`t\in K^\times`$ and $`y\in\Omega^\times`$ with $`y^m=t`$ and $`\delta(y)/y=\zeta_m`$, where $`\zeta_m=\zeta_m^{1}`$ is the image of $`1`$ under the [chosen embedding](../definitions/grh_root_pow_hom.md) $`k\mapsto\zeta_m^{k}`$. Here $`t`$ is a uniformizer for the restricted valuation in the sense that, for every $`a\in K`$, $`|a|_C<1`$ if and only if $`|a|_C\le |t|_C`$.

There exist a nonzero natural number $`q`$, a finite index set $`\iota`$, a subset $`I\subseteq G`$, split-prime data $`(v_i,B_i,F_i)_{i\in\iota}`$ as described below, a map $`\gamma\colon\iota\to G`$, a locally constant map $`\pi\colon G\to\iota`$, and a finite set $`T\subseteq\Sigma_f(K)`$, with the following properties. The split-prime data satisfy $`m\mid q`$, and $`U`$ fixes the $`m`$-th roots of unity. The $`v_i`$ are distinct, $`q\notin v_i`$, $`B_i\mid v_i`$, and $`F_i\in U`$ is an arithmetic Frobenius at $`B_i`$. Put $`P_0=\{v_i\mid i\in\iota\}`$. The set $`I`$ is the union of the inertia groups at all $`B\mid w`$ with $`q\notin w`$ and $`w\notin P_0`$. Every inertia group above any $`w`$ with $`q\notin w`$ is contained in $`U`$. For every intermediate number field $`K\subseteq F\subseteq E`$, the finite idele group of $`F`$ is generated by the principal ideles and the finite ideles whose components at all finite places $`w`$ with $`q\notin w`$ are local units.

Every $`v\in S`$ contains $`q`$ (viewed in $`\mathcal O_K`$), and $`S\subseteq T`$. If $`y\in\Omega^\times`$ has $`y^m`$ a $`q`$-unit of $`E`$ and $`F_i(y)=y`$ for every $`i\in\iota`$, then $`g(y)=y`$ for every $`g\in U`$.

Write $`\#_0`$ for ordinary cardinality on finite sets, with $`\#_0`$ of an infinite set equal to zero. Let $`X_q=\Sigma_\Omega(q\infty)`$ be the set of places of $`\Omega`$ above $`q`$ and $`\infty`$, the disjoint union of the valuation subrings $`B`$ of $`\Omega`$ with $`|q|_B<1`$ and the infinite places of $`\Omega`$, with their natural $`G`$-actions. Let $`\mathcal C_q=\widetilde Z^1_I(X_q,M)`$ be the [group of trivialised cocycles](../definitions/grh_trivialised_cocycles.md), the group of pairs $`(f,z)`$ with $`f\colon X_q\to M`$ and $`z\colon G\to M`$ continuous, such that $`z|_I=0`$ and $`\rho(g)f(p)=f(gp)+z(g)`$ for every $`g\in G`$ and $`p\in X_q`$. Write $`V_K^\infty`$ for the set of infinite places of $`K`$. Write $`V_K^\infty`$ for the set of infinite places of $`K`$. For $`M`$ finite, if $`0<\#_0\mathcal C_q\le(\#_0 M)^{|\iota|+1}`$, then

```math
\#_0Y(\varnothing)\,(\#_0 M)^{|S|+|V_K^\infty|}
\le \#_0\mathcal A\,\#_0 M\prod_{v\in S}\#_0\bigl(L_v\cap Z^1(\rho|_{D_{A_v}})\bigr),
```

where

```math
\mathcal A=\left\{(n_i)_{i\in\iota}\in\mathrm{Hom}_{\mathbb Z}(M,\mathbb Q/\mathbb Z)^\iota\ \middle|\ \forall x\in Y(P_0),\ \sum_{i\in\iota} n_i(x(\gamma_i))=0\right\}.
```

For every family of additive homomorphisms $`n_i\colon M\to N`$ indexed by $`\iota`$ satisfying $`\sum_{i\in\iota}n_i(x(\gamma_i))=0`$ for every $`x\in Y(P_0)`$, all three conclusions below hold.

1. For every $`i\in\iota`$, $`n_{\pi(F_i)}=n_i`$ as homomorphisms.
2. For every $`g\in G`$, $`a\in U`$, $`b\in U`$, and $`u\in M`$,

   $`\displaystyle n_{\pi(a(gbg^{-1}))}(u)=n_{\pi(a)}(u)+n_{\pi(b)}\bigl(\bar\chi_m(g)\,\rho(g^{-1})u\bigr).`$

3. For every finite set $`J`$ and maps $`w\colon J\to\Sigma_f(K)`$, $`C\colon J\to\{\text{valuation subrings of }\Omega\}`$, and $`\phi,\delta\colon J\to G`$, suppose $`w`$ is injective and, for every $`j\in J`$, $`w_j\notin T`$, $`C_j\mid w_j`$, $`\delta_j`$ is a tame generator modulo $`m`$ for $`C_j`$, and $`\phi_j\in U`$ is an arithmetic Frobenius at $`C_j`$. Then, for every $`x\in Y(\{w_j\mid j\in J\})`$,

```math
\sum_{j\in J}n_{\pi(\phi_j)}(x(\delta_j))=0.
```

## Proof

The modules $`Y(P)`$ are monotone in $`P`$ since enlarging $`P`$ weakens the inertia vanishing condition. Put $`E=\Omega^U`$. This is a finite Galois extension of $`K`$ by the open normal subgroup correspondence, so it has finitely many intermediate fields. It is totally complex. Indeed, a real infinite place of $`E`$ would give a complex conjugation in $`\mathrm{Gal}(\Omega/E)=U`$ by the existence of a complex conjugation at a real place, applied over $`E`$.

Choose an integer $`r\ge m`$ and put $`q=r!`$, as follows. By the containment of inertia groups in an open subgroup at almost all finite places, only finitely many places of $`K`$ have some inertia group above them that is not contained in $`U`$. Include those places and $`S`$ among the places that must contain $`q`$. For every $`K\subseteq F\subseteq E`$, use [principal representatives with a common finite set of exceptional places](grh_exists_sup_ideles_unit_off_eq_top.md) to choose a finite set of places of $`F`$ such that principal ideles and ideles unit outside that set generate the finite idele group of $`F`$. Require each of those places to contain $`q`$ as well. These requirements are met once $`r`$ is at least every residue field size in the finitely many sets just selected. Indeed, the order of a residue field is zero in that field and divides $`r!`$ when it is at most $`r`$. Thus $`q\ne0`$, $`m\mid q`$, every place of $`S`$ contains $`q`$, and inertia off $`q`$ lies in $`U`$. Enlarging each of the chosen idele sets to the set of places containing $`q`$ preserves the generation property by monotonicity of the subgroup of finite ideles that are units outside a set of places.

Let $`H`$ be the group of $`q`$-units of $`E`$ and let $`D=\{y\in\Omega^\times\mid y^m\in H\}`$. The first conclusion of the [equivariant Dirichlet theorem for fixed](grh_dirichlet_fixed_s_units.md) $`S`$-units gives finite generation of $`H`$. The $`m`$-th power map from $`D`$ to $`H`$ has finite kernel $`\mu_m`$. Its image is a subgroup of the finitely generated abelian group $`H`$, hence is finitely generated. Lifting generators of the image and adjoining generators of the kernel shows that $`D`$ is finitely generated. The group $`G`$ preserves $`H`$ because $`U`$ is normal and the valuation condition defining $`q`$-units is invariant under transport by $`G`$. It therefore preserves $`D`$. Let $`O`$ be the pointwise stabilizer of $`D`$ in $`G`$. This subgroup is normal by that invariance and open because the stabilizer of each of a finite set of generators is open. The latter fact is the open-stabilizer property of a [profinite Galois group](../definitions/grh_is_pro_galois.md), also expressed by local constancy of the orbit maps. Take $`\iota=G/O`$ and $`\pi`$ to be the quotient map. The set $`\iota`$ is finite by compactness and openness of $`O`$, and $`\pi`$ is locally constant. If $`\pi(g)=\pi(k)`$, then $`g`$ and $`k`$ act identically on $`D`$.

For every $`i\in\iota`$, choose $`u_i\in U`$ with $`\pi(u_i)=i`$ when $`i\in\pi(U)`$, and choose $`u_i=1`$ otherwise. Apply the [Chebotarev density theorem](grh_chebotarev.md) to the nonempty open set $`U\cap\pi^{-1}(\pi(u_i))`$, excluding all places containing $`q`$ and the places already chosen. The first set of excluded places is finite by finiteness of the finite places containing a nonzero natural number, and a finite iteration gives distinct $`v_i`$, with $`B_i\mid v_i`$ and arithmetic Frobenii $`F_i\in U\cap\pi^{-1}(\pi(u_i))`$. In particular,

```math
\pi(F_{\pi(a)})=\pi(a)\qquad(a\in U).
```

Define $`I`$ as in the statement. The level, inertia, and idele properties established above furnish all the requirements of a [splitting datum](../definitions/grh_split_places.md) in $`\mathrm{Split}_\iota(m,q,I,U)`$. Choose $`\gamma_i`$ at $`B_i`$ by [the existence of a tame generator at a place above a finite prime](grh_exists_is_tame_generator_for.md). Set $`T=S\cup\{v\in\Sigma_f(K)\mid q\in v\}\cup P_0`$. If $`y\in D`$ is fixed by all $`F_i`$, then any $`a\in U`$ acts on $`y`$ as $`F_{\pi(a)}`$ does, hence fixes $`y`$. This proves the root-detection property. Each $`v_i`$ lies outside $`S`$, because it does not contain $`q`$. In particular every $`x\in Y(\varnothing)`$ has $`x(\gamma_i)=0`$.

Suppose $`M`$ is finite and the bound on $`\mathcal C_q`$ holds. Put $`d=|\iota|`$, $`e=|S|+|V_K^\infty|`$ (where $`V_K^\infty`$ is the set of infinite places of $`K`$), $`h=|M|`$, and $`C_L=\prod_{v\in S}\#_0(L_v\cap Z^1(\rho|_{D_{A_v}}))`$. The group $`Y(P_0)`$ is finite by [finiteness of continuous Galois cocycles unramified outside a finite set](grh_finite_unramified_cocycles.md), with ramification allowed in the finite set $`S\cup P_0`$. Pair $`Y(P_0)`$ with $`B=\mathrm{Hom}_{\mathbb Z}(M,\mathbb Q/\mathbb Z)^\iota`$ by $`(x,n)\mapsto\sum_i n_i(x(\gamma_i))`$. Let $`Y_0`$ be the subgroup of cocycles in $`Y(P_0)`$ that pair to zero with every member of $`B`$. The cardinality identity for the annihilator of a subgroup and the count of homomorphisms to $`\mathbb Q/\mathbb Z`$ give

```math
|\mathcal A|\,|Y(P_0)|=|B|\,|Y_0|=h^d|Y_0|.
```

By monotonicity and the vanishing at $`\gamma_i`$ just proved, $`Y(\varnothing)\subseteq Y_0`$. Consequently $`h^d|Y(\varnothing)|\le|\mathcal A|\,|Y(P_0)|`$. On the other hand, [the cardinality bound for Selmer cocycles with auxiliary ramification](grh_card_mul_pow_le.md), applied to the split-prime data at level $`q`$ with exponent $`d+1`$, gives $`|Y(P_0)|h^e\le h^{d+1} C_L`$. Multiplying the first inequality by $`h^e`$ and using the second gives the desired inequality after cancelling $`h^d>0`$. The product $`C_L`$ uses $`\#_0`$ throughout.

For the remaining conclusions, we first derive a consequence of [power residue reciprocity for trivialised cocycles at split primes](grh_power_residue_reciprocity.md) that applies to any finite split-prime datum with the same $`m,q,U`$. Denote its index set by $`\Lambda`$, its prime set by $`P_*`$, its chosen Frobenii by $`F'_\ell`$, its chosen valuation subrings by $`B'_\ell`$, and its inertia set by $`I_*`$. Choose tame generators $`\eta_\ell`$ at $`B'_\ell`$. Suppose that $`i,j,k\in\Lambda`$ and $`g\in G`$ satisfy

```math
\pi(F'_i)=\pi(F'_j g F'_k g^{-1}).
```

For every $`u\in M`$, we claim that there is $`z\in Y(P_*)`$ with

```math
z(\eta_\ell)=\mathbf 1_{\ell=i}u-\mathbf 1_{\ell=j}u-\mathbf 1_{\ell=k}\bar\chi_m(g)\,\rho(g^{-1})u\qquad(\ell\in\Lambda).
```

The contributions in this formula are added even when indices coincide. To prove it, write $`\Omega^\times`$ additively for the reciprocity calculation and let $`\theta\colon\mathbb Z/m\mathbb Z\to\Omega^\times`$, $`k\mapsto\zeta_m^{k}`$, be the chosen embedding in this notation. Put $`Q=G/U`$. For $`y\in H`$ and $`mx=y`$, reciprocity supplies an additive map $`b\colon H\to(\mathbb Z/m\mathbb Z)^\Lambda`$ with $`\theta(b(y)_\ell)=F'_\ell x-x`$. The group $`Q`$ acts on $`H`$ through $`G`$ because $`U`$ fixes $`H`$. Define a coefficient function $`f\colon\Lambda\times Q\to\mathbb Z/m\mathbb Z`$ by

```math
f=\mathbf 1_{(i,1)}-\mathbf 1_{(j,1)}-\bar\chi_m(F'_j g)\,\mathbf 1_{(k,g^{-1}U)}.
```

For each $`y\in H`$, choose an $`m`$-th root $`x`$ in the algebraically closed field $`\Omega`$, so $`x\in D`$. To evaluate the reciprocity pairing with $`y`$, use $`g^{-1}x`$ as the root of $`g^{-1}y`$ in the third term. By equivariance of additive homomorphisms under the cyclotomic character, applying $`\theta`$ to the pairing gives

```math
\begin{aligned}
\theta\left(\sum_{(\ell,t)\in\Lambda\times Q} b(ty)_\ell f(\ell,t)\right)
&=(F'_i x-x)-(F'_j x-x)-F'_j g(F'_k g^{-1}x-g^{-1}x)\\
&=F'_i x-F'_j g F'_k g^{-1}x=0.
\end{aligned}
```

The last equality uses equality of the two classes in $`G/O`$ and the fact that $`O`$ fixes $`D`$. Since $`\theta`$ is injective, the coefficient function annihilates every $`y\in H`$ in the reciprocity pairing. The converse clause of power residue reciprocity applies because $`E`$ is totally complex and $`U`$ acts trivially on $`M`$. It gives a trivialised cocycle $`(p,z)`$ on $`X_q`$ vanishing on $`I_*`$, whose value at $`\eta_\ell`$ is $`\sum_{t\in Q}\rho(\widetilde t)(f(\ell,t)u)`$ for representatives $`\widetilde t`$ of $`t`$. The action on $`M`$ is independent of the representative. Also $`\bar\chi_m(F'_j g)=\bar\chi_m(g)`$ because $`F'_j\in U`$. Every additive endomorphism of $`M`$ commutes with the $`\mathbb Z/m\mathbb Z`$-scalars, since each scalar acts by an integer multiple. This gives the claimed formula for $`z(\eta_\ell)`$.

To see that $`z\in Y(P_*)`$, first apply [the fact that the second component of a trivialised cocycle is a continuous](grh_snd_mem_z1.md) $`1`$-cocycle, using the nonemptiness of $`X_q`$. At a point $`p_0\in X_q`$ fixed by $`h\in G`$, the trivialisation gives $`z(h)=\rho(h)p(p_0)-p(p_0)`$. If $`v\in S`$, the point given by $`A_v`$ lies in $`X_q`$, since $`q\in v`$ and the criterion for valuations of natural numbers below one identifies this with $`|q|_{A_v}<1`$. The point is fixed by $`D_{A_v}`$, so $`z|_{D_{A_v}}`$ is a coboundary and belongs to $`L_v`$. Each complex conjugation fixes the infinite place represented by the embedding that witnesses it. The same formula, with $`\rho(c)=1`$, gives $`z(c)=0`$. Finally let $`h\in I_B`$ for $`B\mid v`$ with $`v\notin S\cup P_*`$. If $`q\notin v`$, then $`h\in I_*`$ and $`z(h)=0`$. If $`q\in v`$, the point given by $`B`$ belongs to $`X_q`$ and is fixed by $`h`$. Since $`\rho(h)=1`$ by the inertia hypothesis off $`S`$, the formula again gives $`z(h)=0`$. This proves the claim.

Now fix a family $`(n_i)`$ with the stated vanishing on $`Y(P_0)`$. Apply the claim to the original system and then apply the vanishing condition to its cocycle. For every $`i,j,k\in\iota`$ and $`g\in G`$ with $`\pi(F_i)=\pi(F_jgF_kg^{-1})`$, additivity gives

```math
n_i(u)=n_j(u)+n_k\bigl(\bar\chi_m(g)\rho(g^{-1})u\bigr)\qquad(u\in M).
```

Put $`i_0=\pi(1)`$. Then $`\pi(F_{i_0})=i_0`$, so taking $`i=j=k=i_0`$ and $`g=1`$ gives $`n_{i_0}=0`$. For an arbitrary $`i`$, take $`j=\pi(F_i)`$, $`k=i_0`$, and $`g=1`$. The quotient equality holds since $`F_i\in U`$, $`\pi(F_j)=\pi(F_i)`$, and $`\pi(F_{i_0})=i_0`$. This yields $`n_{\pi(F_i)}=n_i`$. For the twisted identity, take $`i=\pi(a(gbg^{-1}))`$, $`j=\pi(a)`$, and $`k=\pi(b)`$. All three classes are in $`\pi(U)`$ by normality of $`U`$. Their chosen Frobenii have these same classes. Since $`\pi`$ is the quotient homomorphism, the required equality of classes follows and the displayed identity gives conclusion 2.

Finally, take $`J,w,C,\phi,\delta`$ as in conclusion 3, put $`P_1=\{w_j\mid j\in J\}`$, and fix $`x\in Y(P_1)`$. The primes of $`P_1`$ lie outside $`T`$, so they are disjoint from $`P_0`$ and do not contain $`q`$. The combined family on $`\iota\sqcup J`$ is a split-prime datum with the same $`m,q,U`$. Its inertia set is the union off $`q`$ and $`P_0\cup P_1`$, and its remaining level-wide properties are inherited from the original datum. For each $`j\in J`$, apply the claim to the new index $`j`$, the old index $`k_j=\pi(\phi_j)`$, and the old index $`i_0`$, using $`g=1`$ and $`u=x(\delta_j)`$. The class equality is $`\pi(\phi_j)=\pi(F_{k_j}F_{i_0})`$, which holds because $`\phi_j\in U`$. This gives $`z_j\in Y(P_0\cup P_1)`$ with

```math
z_j(\delta_l)=\mathbf 1_{l=j}x(\delta_j),\qquad
z_j(\gamma_i)=-\mathbf 1_{i=k_j}x(\delta_j)-\mathbf 1_{i=i_0}x(\delta_j).
```

By monotonicity, $`y=x-\sum_{j\in J}z_j`$ belongs to $`Y(P_0\cup P_1)`$. It vanishes on each $`\delta_j`$. [Vanishing of a cocycle on inertia from vanishing at a tame generator](grh_apply_inertia_eq_zero.md), for the combined datum, now gives vanishing of $`y`$ on every inertia group above each $`w_j`$, including inertia at valuation subrings other than $`C_j`$. Indeed, that lemma applies to the global cocycle $`y`$, the tame generator $`\delta_j`$ at $`C_j`$, and the triviality of the action of $`U`$ on $`M`$. The remaining vanishing and local conditions for $`Y(P_0)`$ already hold, so $`y\in Y(P_0)`$. Also $`x(\gamma_i)=0`$ for each old index because $`v_i\notin S\cup P_1`$. Substituting the values of $`z_j(\gamma_i)`$ into the relation for $`y`$ therefore gives

```math
0=\sum_{i\in\iota}n_i(y(\gamma_i))
=\sum_{j\in J}\bigl(n_{\pi(\phi_j)}(x(\delta_j))+n_{i_0}(x(\delta_j))\bigr)
=\sum_{j\in J}n_{\pi(\phi_j)}(x(\delta_j)).
```

All these conclusions use the same witnesses $`q,\iota,I,(v_i,B_i,F_i),\gamma,\pi,T`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GreenbergWiles/SelmerRelations.lean#L56-L141)

```lean
/-- Relations at split primes. For U fixing M and μ_m, without complex conjugations, there are
split primes, Frobenii φ_i and elements γ_i such that each family (n_i) with ∑ n_i(x(γ_i)) =
0 on Selmer cocycles x extends to an equivariant homomorphism on U giving such relations at
other split primes. A bound on trivialised cocycles bounds their number below.

Known result: Greenberg–Wiles formula, as a lower bound for the dual side. -/
lemma exists_split_primes_relations N [AddCommGroup N] [Module (ZMod m) M] U (hU :
  M.TrivialOn U.1.1) (hUm : ∀ g ∈ U, cycCharMod Ω m g = 1) (hc : ∀ {c}, IsComplexConj c →
  c ∉ U) : let Y := selmerZ1 M S A L; ∃ q ι I, ∃ (_ : NeZero q) (_ : Fintype ι) (s :
    SplitPlaces m q I U ι) (γ : ι → _), ∃ π T, (∀ v ∈ S, ↑q ∈ v.1) ∧ S ⊆ T ∧ IsLocallyConstant π ∧
    (∀ [Finite M], M.HasFewCocycles (PlaceAboveS q) I (card ι + 1) → .card (Y ∅) * .card M ^ (#S
    + card (InfinitePlace K)) ≤ .card {n : ι → M →+ QZ | ∀ x ∈ Y (.range s.v), ∑ i, n i (x (γ i)) =
    0} * .card M * ∏ v ∈ S, Nat.card ↥(L v ⊓ Z1 (M.restrictTo _).ρ)) ∧ s.FrobeniiDetectRoots ∧ ∀ n :
    ι → M →+ N, (∀ x ∈ Y (.range s.v), ∑ i, n i (x (γ i)) = 0) → (∀ i, n (π (s.φ i)) = n i) ∧
    (∀ g, ∀ a ∈ U, ∀ b ∈ U, ∀ x, n (π (a * (g * b * g⁻¹))) x = n (π a) x + n (π b)
    ((cycCharMod Ω m g).1 • M.ρ g⁻¹ x)) ∧ ∀ {J : Type} [Fintype J] (v C φ δ : J → _), Injective v →
    (∀ j, v j ∉ T ∧ IsPlaceOver (C j) (v j) ∧ IsTameGeneratorFor m (C j) (δ j) ∧
    IsFrob (C j) (v j).q (φ j) ∧ φ j ∈ U) → ∀ x ∈ Y (.range v), ∑ j, n (π (φ j)) (x (δ j)) = 0 := by
  intro Z
  have o : Monotone Z := fun _ _ _ _ ↦ by simp [Z, selmerZ1, inertiaAbove]; grind
  have h {F} [Field F] [NumberField F] {T} (t : Set.Finite T) := t.eventually_all.2 fun
    (v : FinPlace F) _ ↦ .mono (mem_atTop _) fun _ h ↦ v.1.mem_of_dvd
    (Nat.dvd_factorial v.one_lt_q.le h).natCast v.1.absNorm_mem
  obtain ⟨r, hT, hr, i, d⟩ := ((h S.finite_toSet).and (.and (mem_atTop m) (.and (h (finite_ramified
    U.1.2)) ((@finite_range _ _ (fixedFieldOf U.1.1).lift (.of_equiv _
    IsGalois.intermediateFieldEquivSubgroup.1.symm)).eventually_all.2 fun F _ ↦ .all fun
    _ : NumberField F ↦ (exists_sup_idelesUnitOff_eq_top finite_empty).elim fun _ ⟨e, _, _, f⟩ ↦ (h
    e).mono fun _ k ↦ eq_top_mono (sup_le_sup_left (idelesUnitOff_mono (K := F) k) _) f)))).exists
  have n := mk r.factorial_ne_zero
  -- the m-th roots of the U-fixed r!-units form a finitely generated group
  obtain ⟨T, j⟩ := fg_of_fg_map_of_fg_inf_ker (m • .id) (.of_le (Module.Finite.iff_fg.1
    (dirichlet_fixedSUnits _ r.factorial U).1) (map_comap_le ..)) (.of_le
    (fg_range (rootPowHom Ω m).1.toIntLinearMap) fun _ h ↦ by exact ((rootPowHom ..).2.2 _).2 h.2)
  obtain ⟨⟨O, h⟩, F⟩ := exists_openNormalSubgroup_apply_eq (Y := T) ((unitsModule
    Gal(Ω/K)).continuous.comp (f := Prod.map id (↑)) (by fun_prop)), @finite_natCast_mem K _ _ _ n
  let ι := _ ⧸ O.1.1
  have hN {g k} (e : (⟦g⟧ : ι) = ⟦k⟧) y (m : m • y ∈ fixedSUnits _ U) : unitsRep k y =
    unitsRep g y := LinearMap.eqOn_span (by simpa using!
    (congr(unitsRep g $(h _ (QuotientGroup.eq.1 e) ·)))) (j.ge m)
  obtain ⟨_, ⟨e, _⟩, u, H⟩ := ofFinite ι, exists_injective_nat ι, seq_of_forall_finite_exists
    fun t f ↦ skolem.1 fun c ↦ chebotarev (U.1.2.inter (isOpen_discrete {(@invFun U ι _ (↑)
    c : ι)})) ⟨_, by simp, rfl⟩ (F.union (f.seq finite_univ))
  choose a _ P hP φ b hφ _ using fun c ↦ by simpa using H (e c) c
  let s : SplitPlaces .. := ⟨hUm, Nat.dvd_factorial one_le hr, _, by grind [Injective], by grind, P,
    hP, φ, (⟨hφ ·, (b _).1⟩), by congr!, by grind, fun F i ↦ (d F ⟨_, F.lift_restrict ·⟩ i)⟩
  have hκ g h : (s.φ ⟦g⟧ : ι) = g := (b _).2.trans (@apply_invFun_apply U ι (↑) ⟨g, h⟩)
  obtain ⟨_, γ, hγ⟩ := by simpa using hκ 1, skolem.1 (exists_isTameGeneratorFor Gal(Ω/K) m <| hP ·)
  have z {P x} (h : x ∈ Z P) i n : _ = _ := h.1.2 _ ⟨_, (·.elim (s.level_notMem i ∘ hT _) n), _,
    hP i, (hγ i).1⟩
  refine ⟨_, ι, _, n, ‹_›, s, γ, (↑), S ∪ F.toFinset ∪ univ.image s.v, hT, by simp,
    isOpen_discrete, fun k ↦ ?_, by grind, fun ν hν ↦ ?_⟩
  have := by simpa [pairingAnnihilator, Nat.card_pi] using (card_pairingAnnihilator_mul_card (∑ i,
    (evalAddMonoidHom _ i).flip.comp (evalAddMonoidHom _ (γ i))) (.refl _) (Z (range
    s.v)).toAddSubgroup).ge.trans' (mul_le_mul_right (Nat.card_mono ((finite_unramified_cocycles
    M).subset fun _ ↦ (·.2.1)) fun x h ↦ .intro (by simp [z h]) (o bot_le h)) _)
  grw [← mul_le_mul_iff_right₀, ← mul_assoc, this, mul_assoc,
    card_mul_pow_le hu hA L hL @hcM s k hT, pow_succ]
  ac_nf
  simp
  have fam {J I} [Fintype J] (s : SplitPlaces m r.factorial I U J) (γ : J → _) hγ i j k g (E :
    (s.φ i : ι) = ↑(s.φ j * (g * s.φ k * g⁻¹))) a : ∃ z ∈ Z (range s.v), ∀ n, z (γ n) = ite (n =
    i) a 0 - ite (n = j) a 0 - ite (n = k) ((cycCharMod Ω m g).1 • M.ρ g⁻¹ a) 0 :=
    (s.power_residue_reciprocity γ hγ hU).rec fun b ⟨h, t⟩ ↦ by
    obtain ⟨⟨P, hP, _⟩, _, _⟩ := t.2 ⟨fun _ ↦ not_isReal_iff_isComplex.1 (exists_isComplexConj
      U.1.1 · |>.rec (flip hc ·.2))⟩ (Pi.single (i, 1) 1 - Pi.single (j, 1) 1 - Pi.single (k,
      mk g⁻¹) ↑(cycCharMod Ω m (s.φ j * g))) (fun y ↦ (y.1.exists_nsmul (ne m)).rec fun x q ↦
      (rootPowHom Ω m).2.1 (by simp [q, sub_mul, mul_comm (b _ _), map_cycCharMod_mul, h _ x,
      ← hN E, -map_mul, unitsRep.map_mul, h (fixedSUnitsRep _ U g⁻¹ y) _
      (q ▸ map_nsmul (unitsRep _) ..).symm])) a, skolem.1 (mk_out_eq_mul U.1.1)
    have c x g (e : g • x = x) := sub_eq_of_eq_add' (e ▸ hP.2.1 ..)
    have f B h g e := c (.inl ⟨B, h⟩) g congr(.inl ⟨$e, _⟩)
    use P.2, ⟨⟨trivialisedCocycles.snd_mem_Z1 hP, fun g ⟨v, n, B, k⟩ ↦ byCases (hP.2.2 g) fun _ ↦ f
      B (by grind [s.mem_inertia_iff, k.1.valuation_natCast_lt_one_iff]) g k.2.1 ▸ by simp [hu g ⟨v,
      n ∘ .inl, _, k⟩]⟩, fun v h ↦ hL v h ⟨_, funext (f _ ((hA v).valuation_natCast_lt_one_iff.2
      (hT v h)) _ ·.2)⟩, fun g h ↦ c (.inr _) g (congrArg _
      ((mem_stabilizer_mk_iff ..).2 (.inr (RingHom.ext h.choose_spec).symm))) ▸ by simp [hcM h]⟩
    simp [*, apply_ite (M.ρ _), ite_and, -mk_inv, ← mk_one, ZMod.map_smul, s.isFrob, sub_smul]
  have T i j k g E a := (fam s _ hγ i j k g E a).elim fun _ h ↦ by simpa [h, apply_ite (ν _), ι,
    sub_eq_iff_eq_add'] using (hν _ h.1)
  have := by simpa [*] using T 1 1 1 1
  refine ⟨fun i ↦ by ext; simp [*, T i (s.φ i) 1 1, s.isFrob], fun g a ha b hb ↦ T _ _ _ g (by simp
        [↓hκ, mul_mem ha (U.2.1 _ hb _), *]), fun v C φ δ hv H x hx ↦ ?_⟩
  choose _ n m c d f using by simpa [and_assoc] using H
  let s' : SplitPlaces .. := ⟨hUm, s.2, _, s.4.sumElim hv (swap m), Sum.rec s.level_notMem n,
    Sum.rec P C, Sum.rec hP
    c, Sum.rec _ φ, Sum.rec s.isFrob f, by congr!, s.inertiaGroup_le, s.principal_sup_idelesUnitOff⟩
  choose u hw _ _ using fun j ↦ by simpa using (fam s' (Sum.rec γ δ)
    (Sum.rec hγ d) (.inr j) (.inl (φ j)) (.inl 1) 1 (by simp [s', *]) (x (δ j)))
  simpa [*, apply_ite (ν _), @sum_comm _ _ ι, ι, z hx, Ne.symm (m _ _)] using hν _ ((sub_mem (o (by
    simp [s']) hx) (sum_mem fun _ _ ↦ hw _)).imp_left fun ⟨y, z⟩ ↦ ⟨y, fun τ ⟨w, h, B, b, c⟩ ↦ if o
    : w ∈ range v then o.rec (s'.apply_inertia_eq_zero b (i := .inr ·) · (d _) ⟨_,
    y⟩ hU (by simp [*]) c) else z τ ⟨w, h ∘ by simp [s', o], B, b, c⟩⟩)
```
