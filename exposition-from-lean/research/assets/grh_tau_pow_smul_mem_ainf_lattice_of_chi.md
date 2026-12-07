---
type: lemma
title: "The integral lattice bound for a cyclotomic power"
status: draft
source:
  kind: note
depends_on: [grh_frame_theorem, grh_frob_kisin_ainf_zero, grh_mem_with_exponents_std_exponent_iff, grh_mem_span_same_weight]
uses_definitions: [lib_ainf_cyclotomic_elements, grh_with_exponents, grh_std_exponent, grh_ainf_lattice, grh_frob_kisin_ainf, grh_kisin_ainf, grh_jump_bound, grh_has_jumps, grh_kummer_chart, grh_over_gp, grh_hodge_tate_maps, grh_jump]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.tau_pow_smul_mem_ainfLattice_of_chi"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "46-51"
  statement_hash: "5118f5b985e8"
  proof_hash: "5d015d16efe6"
---

## Statement

Let $`p`$ be prime, let $`G`$ be a group equipped with a homomorphism $`j:G\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for this data, with subgroup $`\Gamma'`$ and residue degree $`f`$. Let $`O`$ be a coefficient object for $`k`$ and $`L`$ a jump lattice over $`O`$. Write $`T`$ for the underlying module of $`L`$, $`\rho`$ for its representation, and $`\chi=\chi_{\mathrm{cyc}}\circ j:G\to\mathbb Z_p^\times`$. The ambient module is $`W(C^\flat)\otimes_{\mathbb Z_p}T`$, and $`A_{\inf}\otimes_{\mathbb Z_p}T`$ is its $`A_{\inf}`$-submodule [↗](../definitions/grh_ainf_lattice.md) spanned by the tensors $`1\otimes y`$ for $`y\in T`$. Here $`A_{\inf}=W(\mathcal O^\flat)`$ and $`\tau=[\varepsilon^{1/p}]-1\in A_{\inf}`$ is the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md).

Let $`c\in\mathbb N`$, let $`x\in W(C^\flat)\otimes_{\mathbb Z_p}T`$, and let $`i`$ be a letter of $`k`$, an element of the multiplicative group of the chart's field with $`p^{f}`$ elements. Assume $`x\in X^{(0)}_i(L)`$, the [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md) for the [standard exponent](../definitions/grh_std_exponent.md) of level $`0`$, which is $`-u`$ at $`(a,u)`$ for every $`a\in\mathbb N`$ and $`u\in\mathbb Z`$. Assume also that for every $`g\in G`$ and every $`y\in T`$,
```math
\rho(g)y=\chi(g)^{c}\cdot y,
```
where the power, with $`c`$ viewed as an integer, is taken in $`\mathbb Z_p^\times`$ and the unit acts through its underlying scalar in $`\mathbb Z_p`$. Then
```math
\tau^c\cdot x\in A_{\inf}\otimes_{\mathbb Z_p}T.
```

## Proof

By [the characterization of Frobenius translates of the Kisin lattice by standard exponents](grh_mem_with_exponents_std_exponent_iff.md) at level zero, the exponent hypothesis gives $`x\in\varphi^0(\mathfrak M_{\inf}(L))`$, the [Frobenius translate](../definitions/grh_frob_kisin_ainf.md) of the Kisin module. [The description of the zeroth Frobenius translate](grh_frob_kisin_ainf_zero.md) identifies this submodule with the [Kisin module](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}(L)`$.

First check that $`j'=j|_{\Gamma'}\colon\Gamma'\to G_p`$ has open image in $`G_p`$, making $`\Gamma'`$ a [group](../definitions/grh_over_gp.md) over $`G_p`$. By the neighborhood condition in the definition of a [Kummer chart](../definitions/grh_kummer_chart.md), there is a neighborhood $`V`$ of $`1`$ in $`G_p`$ with $`j^{-1}(V)\subseteq\Gamma'`$. Since $`j(G)`$ is open in $`G_p`$ and contains $`1=j(1)`$, the intersection $`V\cap j(G)`$ is a neighborhood of $`1`$ in $`G_p`$. Every element of $`V\cap j(G)`$ has the form $`j(g)`$ for some $`g\in G`$ with $`j(g)\in V`$, so $`g\in j^{-1}(V)\subseteq\Gamma'`$ and therefore $`j(g)\in j(\Gamma')`$. Thus $`V\cap j(G)\subseteq j(\Gamma')`$. Because $`j(\Gamma')`$ is a subgroup of the topological group $`G_p`$ containing a neighborhood of $`1`$, it is open in $`G_p`$ (every element $`h\in j(\Gamma')`$ has the neighborhood $`h(V\cap j(G))\subseteq j(\Gamma')`$).

Let $`b=w_{\max}(L)`$ be the [jump bound](../definitions/grh_jump_bound.md), and let $`\rho'`$ be the restriction of $`\rho`$ to $`\Gamma'`$ viewed as a $`\mathbb Z_p`$-linear representation on $`T`$, with $`\iota\colon\mathbb Z_p\to\mathbb C_p`$ the canonical $`\mathbb Z_p`$-algebra map. Then $`b`$ is the infimum over natural numbers $`a`$ such that every integer $`u`$ with nonzero [jump multiplicity](../definitions/grh_jump.md) for $`\rho'`$ at $`\iota`$ satisfies $`-a\le u\le a`$. Restriction of scalars leaves each action map unchanged, and the cyclotomic character on $`\Gamma'`$ is $`\chi|_{\Gamma'}`$ because $`j'`$ is the composite of the inclusion $`\Gamma'\hookrightarrow G`$ with $`j`$. Thus $`\rho'(g)y=\chi(g)^{c}\cdot y`$ for every $`g\in\Gamma'`$ and $`y\in T`$.

The module $`T`$ is finite free over the coefficient ring and hence finite free over $`\mathbb Z_p`$, since the coefficient ring is finite free over $`\mathbb Z_p`$. Let $`d=\mathrm{rank}_{\mathbb Z_p}T`$ and choose a $`\mathbb Z_p`$-basis $`e_1,\dots,e_d`$ of $`T`$ (empty if $`d=0`$). For each $`r\in\{1,\dots,d\}`$, let $`\psi_r\colon T\to\mathbb C_p`$ be the $`r`$-th coordinate functional $`T\to\mathbb Z_p`$ composed with $`\iota`$, so that $`\psi_r`$ is $`\mathbb Z_p`$-linear and $`\psi_r(e_s)=\delta_{rs}`$. Every $`\mathbb Z_p`$-linear map $`\psi\colon T\to\mathbb C_p`$ agrees with $`\sum_{r=1}^d\psi(e_r)\psi_r`$ on every $`e_s`$, hence on all of $`T`$, so $`\{\psi_1,\dots,\psi_d\}`$ spans the $`\mathbb C_p`$-vector space of $`\mathbb Z_p`$-linear maps $`T\to\mathbb C_p`$. Evaluating $`\sum_{r=1}^d a_r\psi_r=0`$ at each $`e_s`$ shows that $`\psi_1,\dots,\psi_d`$ are $`\overline{\mathbb Q}_p`$-linearly independent. Moreover, for every $`r\in\{1,\dots,d\}`$, every $`y\in T`$, and every $`g\in\Gamma'`$, $`\mathbb Z_p`$-linearity of $`\psi_r`$ gives

```math
\psi_r(\rho'(g)y)=\psi_r(\chi(g)^c\cdot y)=\chi(g)^c\psi_r(y)=\chi(g)^{-(-c)}\,j'(g)(\psi_r(y)),
```

because $`\psi_r(y)`$ lies in $`\iota(\mathbb Z_p)\subseteq\mathbb Q_p\subseteq\mathbb C_p`$ and is therefore fixed by $`j'(g)\in G_p`$. Taking the neighborhood $`G_p`$ of $`1`$ shows that each $`\psi_r`$ lies in $`\mathrm{HT}_{-c}(\rho',\iota)`$, the [space of Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md) of weight $`-c`$.

Now let $`u\in\mathbb Z`$ and $`\psi\in\mathrm{HT}_u(\rho',\iota)`$. Since $`\Gamma'`$ with $`j'`$ is a group over $`G_p`$, $`T`$ is finitely generated over $`\mathbb Z_p`$, each $`\psi_r`$ lies in $`\mathrm{HT}_{-c}(\rho',\iota)`$, and $`\psi`$ lies in $`\mathrm{span}_{\mathbb C_p}\{\psi_1,\dots,\psi_d\}`$, [the same-weight spanning lemma](grh_mem_span_same_weight.md) gives

```math
\psi\in\mathrm{span}_{\overline{\mathbb Q}_p}\{\psi_r:1\le r\le d,\ -c=u\}.
```

When $`u\ne -c`$, this spanning set is empty, so $`\mathrm{HT}_u(\rho',\iota)=\{0\}`$ and its jump multiplicity is $`0`$. When $`u=-c`$, the containment together with $`\psi_r\in\mathrm{HT}_{-c}(\rho',\iota)`$ and the $`\overline{\mathbb Q}_p`$-linear independence of $`\psi_1,\dots,\psi_d`$ shows that $`(\psi_1,\dots,\psi_d)`$ is a $`\overline{\mathbb Q}_p`$-basis of $`\mathrm{HT}_{-c}(\rho',\iota)`$, so the jump multiplicity at $`-c`$ is $`d`$. Hence $`\rho'`$ at $`\iota`$ [has prescribed Hodge–Tate jumps](../definitions/grh_has_jumps.md) consisting of $`\mathrm{rank}_{\mathbb Z_p}T`$ copies of $`-c`$. A nonzero jump multiplicity therefore forces $`u=-c`$, which lies in $`[-c,c]`$ because $`c\ge0`$ (if $`d=0`$, all multiplicities vanish and the bound holds vacuously). Thus $`c`$ belongs to the set of natural numbers defining $`b`$, so $`b\le c`$.

The inclusion $`\tau^b\mathfrak M_{\inf}(L)\subseteq A_{\inf}\otimes_{\mathbb Z_p}T`$ of the [frame theorem](grh_frame_theorem.md) now gives $`\tau^b\cdot x\in A_{\inf}\otimes_{\mathbb Z_p}T`$ from $`x\in \mathfrak M_{\inf}(L)`$. Since $`b\le c`$, the integer difference $`c-b`$ is a natural number and $`c=b+(c-b)`$. Closure of the $`A_{\inf}`$-submodule under scalar multiplication gives
```math
\tau^c\cdot x=\tau^{c-b}\cdot(\tau^b\cdot x)\in A_{\inf}\otimes_{\mathbb Z_p}T.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L46-L51)

```lean
lemma Lift.KummerChart.JumpLattice.tau_pow_smul_mem_ainfLattice_of_chi (c : ℕ) {x i} (hx :
  x ∈ L.withExponents i (stdExponent 0)) (hc : ∀ g x, L.ρ g x =
  χ g ^ (c : ℤ) • x := by simp) : tau ^ c • x ∈ L.ainfLattice := pow_mem_of_pow_mem
  (L.ainfLattice.comap (.toSpanSingleton ..)) (frame_theorem.2.1 _
  (frobKisinAinf_zero.le (mem_withExponents_stdExponent_iff.1 hx).1)) (Nat.sInf_le (by
  simp [hasJumps_of_cyclotomicGp_zpow c _ _, *, Units.smul_def, Multiset.mem_replicate]))
```
