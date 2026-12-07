---
type: lemma
title: "Aptness of the rank-one auxiliary pair with labels $X-1$"
status: draft
source:
  kind: note
depends_on: [grh_is_chosen_chosen_place, grh_omega_zpow_ne_one]
uses_definitions: [grh_is_apt, grh_twisted_label, grh_chosen_equiv, grh_parameters_2, grh_data_2, grh_data_twist, grh_data_pair, grh_is_rank_one, grh_l_value_data_aux_pair, grh_data_level_places, grh_char_name, grh_faithful_char, grh_rank_diff, grh_chosen_place, grh_data_chosen, grh_is_chosen, grh_l_value_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isApt_rank_one"
  module: "New.Selmer.HeckeStableSubspaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/HeckeStableSubspaces.lean"
  lines: "34-38"
  statement_hash: "63f22cbe392f"
  proof_hash: "6ac698aeec6e"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for its CM field, $`m`$ for its number of theta lifts, $`r`$ for its row rank, and $`t=5r`$. Fix a [twist](../definitions/grh_data_twist.md) $`\vartheta\in\mathrm{Twist}`$ with underlying tame character $`\vartheta^{\mathrm{tame}}`$ and tame part $`\psi_\vartheta`$, a [pair](../definitions/grh_data_pair.md) $`p=(\nu,z)\in\mathrm{Pair}`$ with weight $`-c_p`$ and tame part $`\psi_p`$, and a natural number $`j`$. Put

```math
N_z=(\{0,\dots,11\}\sqcup\{0,\dots,3\}\sqcup\{0,\dots,3\})\sqcup\{0,\dots,\max(2z-20,0)-1\}.
```

Assume that $`|N_z|=2z`$ and $`2\le z`$, that $`m< z\le r`$, that $`1\le j\le m`$ and $`\psi_p=\omega^{j}`$ for the family $`\omega`$ of residue characters of $`D`$, with $`j`$ taken as an integer exponent, and that every infinite place $`v`$ of $`E`$ satisfies

```math
c_p(v)\le w_j(v),\qquad w_j(v)+r\le c_p(v)+t.
```

These hypotheses $`H`$ say that $`p`$ is [rank one](../definitions/grh_is_rank_one.md) at $`j`$. Use the first conjunct $`H_1`$ to form the [rank-one auxiliary pair](../definitions/grh_l_value_data_aux_pair.md) $`O=O_{\mathcal X}`$ of the $`L`$-value datum $`\mathcal X=\mathcal D_L(p,H_1,\vartheta^{\mathrm{tame}})`$ for the lift of $`\nu\vartheta`$ from $`U(1)`$ to the definite $`U(2z)`$, with jet degrees $`c_p(v)-z`$. For each chosen index $`i`$ of $`O`$, let $`w^{\mathrm{ch}}_i`$ be the chosen place and $`k_i=k_{w^{\mathrm{ch}}_i}`$ the residue field of the completion at $`w^{\mathrm{ch}}_i`$. Set $`f_i=X-1\in k_i[X]`$.

Then $`O`$ and $`(f_i)_i`$ are [apt](../definitions/grh_is_apt.md) for $`\vartheta`$. In detail, if $`R`$ is the source rank of $`O`$ and $`\Delta`$ its target rank minus its source rank, the following hold.

- The level-place data of $`O`$ equal the datum $`\mathsf P_{\vartheta^{\mathrm{tame}}}`$ of [level places](../definitions/grh_data_level_places.md).
- There exists $`a\in\mathbb N`$ with $`1\le a\le m`$ such that $`\psi_O=\omega^a\psi_\vartheta`$, with integer exponent and pointwise multiplication of residue characters.
- Both $`R`$ and $`\Delta`$ are odd, and $`R\le r`$ and $`\Delta\le t`$.
- For every chosen index $`i`$, the polynomial $`f_i`$ is monic and squarefree, has degree $`R`$, and has nonzero constant coefficient.
- For each $`k\in\{0,1\}`$ there exists a chosen index $`i`$ such that the prime $`g_k`$ of $`D`$ belongs to the prime ideal $`w^{\mathrm{ch}}_i`$ and either $`R=r`$ with $`f_i`$ a primitive label of degree $`R`$, or $`R=1`$ with $`f_i=X-1`$. A primitive label is an irreducible label with a root of multiplicative order $`|k_i|^R-1`$ in an algebraic closure of $`k_i`$.
- For every chosen index $`i`$, the twisted label has no root at $`1`$. This is the polynomial obtained by scaling the roots of $`f_i`$ by the inverse of the unit $`\mathrm{name}_{\omega_{k_i}}(\psi_O(w^{\mathrm{ch}}_i))`$ corresponding to $`\psi_O(w^{\mathrm{ch}}_i)`$ under the [character-naming isomorphism](../definitions/grh_char_name.md) formed using the [chosen faithful character](../definitions/grh_faithful_char.md) $`\omega_{k_i}`$ of $`\overline{k_i}`$.

## Proof

The datum $`\mathcal X=\mathcal D_L(p,H_1,\vartheta^{\mathrm{tame}})`$ is the [twisted](../definitions/grh_l_value_data_2.md) $`L`$-value datum obtained by applying the twisted $`L`$-value construction to the pair $`p`$, the finite index set $`n=N_z`$ (whose lift-rank condition $`|N_z|=2z`$ and $`z\ge 2`$ is given by $`H_1`$), and the underlying weight-zero tame character $`\vartheta^{\mathrm{tame}}`$ of $`\vartheta`$. By that definition, $`\mathcal X`$ has level-place datum $`\mathsf P_{\vartheta^{\mathrm{tame}}}`$ (the [level places](../definitions/grh_data_level_places.md) of $`\vartheta^{\mathrm{tame}}`$), jet degrees $`c_p(v)-z`$, and tame residue character $`\psi^{\mathcal X}_w=\psi_p(w)\psi_\vartheta(w)`$ at every finite place $`w`$ of $`E`$ (that is, $`\psi^{\mathcal X}=\psi_p\psi_\vartheta`$ pointwise). By the definition of the [rank-one auxiliary pair](../definitions/grh_l_value_data_aux_pair.md), $`O=O_{\mathcal X}`$ inherits both the level-place datum and the tame residue characters of $`\mathcal X`$ unchanged. Therefore the level-place datum of $`O`$ equals $`\mathsf P_{\vartheta^{\mathrm{tame}}}`$, establishing the first aptness condition, and $`\psi_O(w)=\psi^{\mathcal X}_w=\psi_p(w)\psi_\vartheta(w)`$ for every finite place $`w`$, that is, $`\psi_O=\psi_p\psi_\vartheta`$ pointwise. By the rank-one hypothesis $`H`$, we have $`1\le j\le m`$ and $`\psi_p=\omega^j`$ (with $`j`$ taken as an integer exponent), whence $`\psi_O=\omega^j\psi_\vartheta`$. Thus $`a=j`$ witnesses the second aptness condition with $`1\le j\le m`$.

The source index set of $`O_{\mathcal X}`$ is a singleton, so $`R=1`$. The target index set is $`N_z`$, which has cardinality $`2z`$ by $`H_1`$. Since $`z\ge2`$, the truncated subtraction in the [rank difference](../definitions/grh_rank_diff.md) gives $`\Delta=\Delta_O=2z-1=2(z-1)+1`$. Thus both ranks in the parity condition are odd. Also $`1\le z\le r`$ gives $`R\le r`$, and $`\Delta\le 2z\le 2r\le 5r=t`$.

Over every $`k_i`$, the polynomial $`X-1`$ is monic of degree one with nonzero constant coefficient $`-1`$. As a monic linear polynomial it is separable and hence squarefree. This shows that $`X-1`$ is a label of degree $`R=1`$ at every chosen index.

Fix $`k\in\{0,1\}`$. Applying the [chosen bijection](../definitions/grh_chosen_equiv.md) $`v\mapsto\mathfrak p_{k,v}`$ from infinite places to chosen places above $`g_k`$ to the identity element of the group of infinite places of $`E`$ gives a chosen place $`w`$ above $`g_k`$. Membership $`w\in\mathcal P_k`$ in the set of [chosen places above](../definitions/grh_chosen_place.md) $`g_k`$ gives $`\overline{\pi_G}\in w`$ and $`g_k\in w`$, with $`\overline{\pi_G}`$ understood in the ring of integers of $`E`$. The chosen index $`(k,w)`$ in the level-place data has [underlying place](../definitions/grh_data_chosen.md) $`w`$. At this index the degree-one alternative holds because $`R=1`$ and the label is $`X-1`$.

Finally, fix any chosen index $`i`$. By [the description of chosen level places](grh_is_chosen_chosen_place.md), $`w^{\mathrm{ch}}_i`$ is [chosen](../definitions/grh_is_chosen.md) and $`\psi_\vartheta(w^{\mathrm{ch}}_i)=1`$. Therefore $`\psi_O(w^{\mathrm{ch}}_i)=\omega(w^{\mathrm{ch}}_i)^j`$. Since $`1\le j\le m`$, the corresponding integer is nonzero and has absolute value at most $`8m`$. Since [small nonzero powers of residue characters detect the chosen places](grh_omega_zpow_ne_one.md), applied at $`w^{\mathrm{ch}}_i`$, we get $`\omega(w^{\mathrm{ch}}_i)^j\ne1`$.

To apply the [character-naming isomorphism](../definitions/grh_char_name.md) to $`\psi_O(w^{\mathrm{ch}}_i)`$, we first verify that $`k_i`$ is finite and that the [chosen faithful character](../definitions/grh_faithful_char.md) $`\omega_{k_i}`$ of $`K=\overline{k_i}`$ is injective. Since $`w^{\mathrm{ch}}_i`$ is a finite place of the number field $`E`$, the residue field $`k_i`$ of its completion is isomorphic to the quotient of $`\mathcal O_E`$ by the corresponding nonzero prime ideal, and is therefore a finite field of prime-power order $`q=|k_i|\ge 2`$, where $`p_i=\mathrm{char}(k_i)`$ divides $`q`$. For each integer $`n\ge 1`$, the map $`x\mapsto x^{q^{n!}}`$ is a power of the Frobenius endomorphism $`x\mapsto x^{p_i}`$ of $`K`$, hence a field endomorphism of $`K`$, so its fixed set

```math
F_n=\{x\in K : x^{q^{n!}}=x\}
```

is a subfield of $`K`$. In $`K[X]`$, the polynomial $`X^{q^{n!}}-X`$ has formal derivative $`q^{n!}X^{q^{n!}-1}-1=-1`$ (as $`p_i\mid q`$), so it has no repeated roots; because $`K`$ is algebraically closed, it splits into $`q^{n!}`$ distinct linear factors, whence $`|F_n|=q^{n!}`$ and $`|F_n^\times|=d_n:=q^{n!}-1\ge 1`$. Since $`(n+1)!=(n+1)\cdot n!`$, iterating $`x\mapsto x^{q^{n!}}`$ shows that $`F_n\subseteq F_{n+1}`$, and $`q^{n!}\equiv 1\pmod{d_n}`$ gives $`q^{(n+1)!}=(q^{n!})^{n+1}\equiv 1\pmod{d_n}`$, so $`d_n\mid d_{n+1}`$. Moreover $`K=\bigcup_{n\ge 1}F_n`$: every $`x\in K`$ is algebraic over $`k_i`$, so $`k_i(x)\subseteq K`$ has finite degree $`h=[k_i(x):k_i]\ge 1`$ over $`k_i`$ and cardinality $`q^h`$; by Lagrange's theorem in $`k_i(x)^\times`$, every nonzero element of $`k_i(x)`$ satisfies $`y^{q^h-1}=1`$, hence $`x^{q^h}=x`$ (also when $`x=0`$). Since $`h\mid h!`$, iterating $`y\mapsto y^{q^h}`$ gives $`x^{q^{h!}}=x`$, so $`x\in F_h`$. Thus $`K^\times=\bigcup_{n\ge 1}F_n^\times`$.

For each $`n\ge 1`$, the finite abelian group $`F_n^\times`$ is cyclic of order $`d_n`$. Indeed, let $`e`$ be the exponent of $`F_n^\times`$ (the least common multiple of the orders of its elements). Every element order divides $`d_n`$ by Lagrange's theorem, so $`e\mid d_n`$ and $`e\le d_n`$; conversely, every element of $`F_n^\times`$ is a root of $`X^e-1\in F_n[X]`$, which has at most $`e`$ roots in the field $`F_n`$, giving $`d_n\le e`$ and hence $`e=d_n`$. Writing the prime factorization $`e=\prod_\ell \ell^{v_\ell}`$ (an empty product if $`e=1`$, in which case $`1`$ has order $`1`$), for each prime $`\ell\mid e`$ some $`x_\ell\in F_n^\times`$ has order divisible by $`\ell^{v_\ell}`$ by definition of the least common multiple, so $`y_\ell=x_\ell^{\mathrm{ord}(x_\ell)/\ell^{v_\ell}}`$ has order $`\ell^{v_\ell}`$; since $`F_n^\times`$ is abelian and the orders $`\ell^{v_\ell}`$ are pairwise coprime, $`\prod_\ell y_\ell`$ has order $`\prod_\ell\ell^{v_\ell}=e=d_n`$ and generates $`F_n^\times`$.

We now construct by recursion a compatible sequence of injective group homomorphisms $`\chi_n\colon F_n^\times\to\mathbb C^\times`$ for $`n\ge 1`$ with $`\chi_{n+1}|_{F_n^\times}=\chi_n`$. For $`n=1`$, choose a generator $`\gamma`$ of $`F_1^\times`$ and define $`\chi_1(\gamma^s)=\exp(2\pi\mathrm i s/d_1)`$ for $`s\in\mathbb Z`$. Since $`\gamma^s=\gamma^{s'}\iff d_1\mid(s-s')\iff\exp(2\pi\mathrm i s/d_1)=\exp(2\pi\mathrm i s'/d_1)`$, this gives a well-defined injective group homomorphism $`\chi_1\colon F_1^\times\to\mathbb C^\times`$. Given an injective homomorphism $`\chi_n\colon F_n^\times\to\mathbb C^\times`$, choose a generator $`\gamma`$ of $`F_{n+1}^\times`$, put $`\delta_n=d_{n+1}/d_n\in\mathbb Z_{\ge 1}`$, and set $`\eta=\gamma^{\delta_n}`$. Then $`\eta^{d_n}=\gamma^{d_{n+1}}=1`$, so $`\eta^{q^{n!}}=\eta^{d_n}\eta=\eta`$ and hence $`\eta\in F_n^\times`$; moreover, for $`1\le s< d_n`$ we have $`1\le \delta_n s< d_{n+1}`$ and thus $`\eta^s=\gamma^{\delta_n s}\ne 1`$, so $`\eta`$ has exact order $`d_n=|F_n^\times|`$ and generates $`F_n^\times`$. Since $`\chi_n(\eta)^{d_n}=\chi_n(\eta^{d_n})=1`$, we may write $`\chi_n(\eta)=\exp(2\pi\mathrm i a/d_n)`$ for some integer $`a`$. Because $`\chi_n`$ is injective, $`\chi_n(\eta)`$ has exact order $`d_n`$ in $`\mathbb C^\times`$, which forces $`\gcd(a,d_n)=1`$: any positive common divisor $`c`$ of $`a`$ and $`d_n`$ satisfies $`\chi_n(\eta)^{d_n/c}=\exp(2\pi\mathrm i(a/c))=1`$, whence $`d_n\mid(d_n/c)`$ and $`c=1`$. Let $`M`$ be the product of the distinct primes dividing $`d_{n+1}`$ that do not divide $`d_n`$ (taking $`M=1`$ if no such prime exists). Then $`\gcd(d_n,M)=1`$, so by the Chinese remainder theorem there exists an integer $`b`$ such that

```math
b\equiv a\pmod{d_n},\qquad b\equiv 1\pmod{M}.
```

Every prime $`\ell\mid d_{n+1}`$ either divides $`d_n`$ (in which case $`b\equiv a\pmod\ell`$ and $`\ell\nmid a`$, so $`\ell\nmid b`$) or divides $`M`$ (in which case $`b\equiv 1\pmod\ell`$, so $`\ell\nmid b`$); therefore $`\gcd(b,d_{n+1})=1`$. Define $`\chi_{n+1}\colon F_{n+1}^\times\to\mathbb C^\times`$ by $`\chi_{n+1}(\gamma^s)=\exp(2\pi\mathrm i b s/d_{n+1})`$ for $`s\in\mathbb Z`$. This is a well-defined group homomorphism because $`\gamma^s=\gamma^{s'}\implies d_{n+1}\mid(s-s')\implies b(s-s')/d_{n+1}\in\mathbb Z`$. It is injective because $`\chi_{n+1}(\gamma^s)=1`$ gives $`d_{n+1}\mid b s`$, whence $`d_{n+1}\mid s`$ by $`\gcd(b,d_{n+1})=1`$ and thus $`\gamma^s=1`$. Finally, using $`b\equiv a\pmod{d_n}`$ and $`\delta_n/d_{n+1}=1/d_n`$, we obtain

```math
\chi_{n+1}(\eta)=\chi_{n+1}(\gamma^{\delta_n})=\exp\!\left(\frac{2\pi\mathrm i b\delta_n}{d_{n+1}}\right)=\exp\!\left(\frac{2\pi\mathrm i b}{d_n}\right)=\exp\!\left(\frac{2\pi\mathrm i a}{d_n}\right)=\chi_n(\eta).
```

Since $`\eta`$ generates $`F_n^\times`$, it follows that $`\chi_{n+1}|_{F_n^\times}=\chi_n`$.

Define $`\chi\colon K\to\mathbb C`$ by $`\chi(0)=0`$ and $`\chi(x)=\chi_n(x)`$ whenever $`x\in F_n^\times`$. This is well-defined because if $`x\in F_n^\times\cap F_{n'}^\times`$ with $`n\le n'`$, then induction on $`n'-n`$ gives $`\chi_{n'}|_{F_n^\times}=\chi_n`$, so $`\chi_{n'}(x)=\chi_n(x)`$. We have $`\chi(1)=\chi_1(1)=1`$, and for any $`x,y\in K`$, if $`x=0`$ or $`y=0`$ then $`\chi(xy)=0=\chi(x)\chi(y)`$, whereas if $`x,y\in K^\times`$ then taking $`n\ge 1`$ large enough that $`x,y\in F_n^\times`$ gives $`\chi(xy)=\chi_n(xy)=\chi_n(x)\chi_n(y)=\chi(x)\chi(y)`$. Hence $`\chi`$ is a complex-valued multiplicative character of $`K`$. Moreover, $`\chi`$ is injective on $`K`$: suppose $`\chi(x)=\chi(y)`$ for $`x,y\in K`$. Since $`\chi`$ takes nonzero values on $`K^\times`$ and vanishes at $`0`$, either $`x=y=0`$ or $`x,y\in K^\times`$; in the latter case, choosing $`n\ge 1`$ with $`x,y\in F_n^\times`$ gives $`\chi_n(x)=\chi_n(y)`$, so $`x=y`$ by injectivity of $`\chi_n`$.

Because an injective multiplicative character $`\chi\colon\overline{k_i}\to\mathbb C`$ exists, the defining choice property of the [chosen faithful character](../definitions/grh_faithful_char.md) $`\omega_{k_i}`$ ensures that $`\omega_{k_i}`$ is injective on $`\overline{k_i}`$. Hence the [character-naming isomorphism](../definitions/grh_char_name.md) $`\mathrm{name}_{\omega_{k_i}}\colon\widehat{k_i^\times}\simeq k_i^\times`$ is well-defined and is a group isomorphism. Let $`u_i=\mathrm{name}_{\omega_{k_i}}(\psi_O(w^{\mathrm{ch}}_i))\in k_i^\times`$. Since a group isomorphism sends the identity to the identity and is injective, $`\psi_O(w^{\mathrm{ch}}_i)=\omega(w^{\mathrm{ch}}_i)^j\ne 1`$ implies $`u_i\ne 1`$, and hence $`u_i^{-1}\ne 1`$. By the definition of the [twisted label](../definitions/grh_twisted_label.md) $`\tilde c_i`$, scaling the roots of the monic linear polynomial $`X-1`$ by $`u_i^{-1}`$ gives $`\tilde c_i(X)=u_i^{-1}(u_i X-1)=X-u_i^{-1}`$. Its value at $`1`$ is $`1-u_i^{-1}\ne 0`$. This proves the last condition of aptness and completes the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/HeckeStableSubspaces.lean#L34-L38)

```lean
/-- For a pair p = (ν, z) of rank one and a twist ϑ, the auxiliary pair of the lift of νϑ from
U(1) to U(2z), with every label equal to X − 1, is apt for ϑ (`IsApt`). -/
lemma isApt_rank_one : IsApt (p.lValueData H.1 ϑ).auxPair (fun _ ↦ X - 1) ϑ := by cases id H; refine
  ⟨rfl, ?_, ?_, ?_, by simp [IsLabel, ← C_1, Monic, -map_one, separable_X_sub_C.squarefree],
  (⟨⟨·, _⟩, (D.chosenEquiv _ 1).2.2, by simp⟩), by simp [MulEquiv.map_eq_one_iff, twistedLabel,
  ← C_1, *, -map_one, -map_pow, isChosen_chosenPlace
  rfl, by simpa using D.omega_zpow_ne_one j (by grind)]⟩ <;> grind [card_unique]
```
