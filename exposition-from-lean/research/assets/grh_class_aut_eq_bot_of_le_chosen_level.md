---
type: lemma
title: "Trivial rational stabilizers below the chosen congruence level"
status: draft
source:
  kind: note
depends_on: [grh_nat_lt_of_has_log_bound, grh_class_aut_eq_bot, grh_q_eq_g, grh_is_chosen_star_iff, grh_prod_q_chosen_place, grh_finrank_eq_two_mul_card_infinite_place, grh_is_primitive_root_zeta, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_mem_kf_iff]
uses_definitions: [grh_chosen_level, grh_data_n, grh_is_conj_apart, grh_data_chosen, grh_is_chosen, grh_parameters_2, grh_data_2, grh_level_of_2, grh_g_prod, grh_has_log_bound, grh_stably_unram, grh_class_aut]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.classAut_eq_bot_of_le_chosenLevel"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "67-70"
  statement_hash: "68ef88234718"
  proof_hash: "627b35aab262"
---

## Statement

Let $`P`$ be a system of parameters and let $`D`$ be an admissible datum over $`P`$. Put $`E=E_D=\bigl(E(P,\cdot)\bigr)(s_D)`$ and let $`n`$ be a finite indexing set, possibly empty. Write $`G_f(E,n)`$ for the group of invertible $`n\times n`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=I_n`$, where $`*`$ is conjugate transpose. Let $`\Gamma`$ be the image in $`G_f(E,n)`$ of the unitary group of $`I_n`$ over $`E`$.

Let $`K_{\mathrm{ch}}`$ be the congruence subgroup at the chosen finite places, the subgroup of the standard integral level $`K_0`$ whose reduction is the identity at every chosen place. The chosen family is indexed by pairs $`(i,w)`$ with $`i\in\{0,1\}`$ and $`w`$ a finite place of $`E`$ whose prime ideal contains both $`\mathbf g_D(i)`$ and the conjugate of the level element $`\pi_G`$ of $`D`$ viewed in $`\mathcal O_E`$. Put $`n_m=n_D(m_D)`$, which is $`\max(r_D+1-m_D,0)+m_D(5r_D+1)`$.

If $`K`$ is a subgroup of $`G_f(E,n)`$ with $`K\subseteq K_{\mathrm{ch}}`$ and $`|n|\le 2n_m`$, then the stabilizer in $`\Gamma`$ of every coset $`gK`$ is trivial. Equivalently, for every $`g\in G_f(E,n)`$,

```math
\Gamma\cap gKg^{-1}=\{1\}.
```

## Proof

Let $`J`$ index the chosen places, let $`w_j`$ be the place for $`j\in J`$, and let $`f`$ be the number of infinite places of $`E`$. If $`n=\varnothing`$, the ambient matrix group is trivial. Assume henceforth that $`n\ne\varnothing`$. The two level primes are distinct, so a prime ideal cannot contain both of them. Thus $`j\mapsto w_j`$ is injective.

Fix $`i\in\{0,1\}`$ and put $`p=\mathbf g_D(i)`$. Since $`p\equiv1\pmod{N_1(s_D)d}`$, the cyclotomic splitting rule gives complete splitting in $`\mathbb Q(\zeta_{N_1(s_D)})`$. The parameter conditions $`18480\mid N_0`$ and $`N_0\mid 2(d+1)`$ give $`4\mid d+1`$. By quadratic reciprocity, $`\left(\frac{-d}{p}\right)=\left(\frac{p}{d}\right)=1`$, so $`p`$ splits in $`K_P=\mathbb Q(\sqrt{-d})`$. It splits completely in the compositum $`E=K_P(\zeta_{N_1(s_D)})`$. Indeed, in any completion of $`E`$ above $`p`$, both subfields have closure $`\mathbb Q_p`$, so their compositum has closure $`\mathbb Q_p`$ as well.

Write $`p\mathcal O_{K_P}=\mathfrak q\,\overline{\mathfrak q}`$, with conjugation exchanging the two primes. For a prime $`\mathfrak a`$ of $`\mathcal O_{K_P}`$ and $`x\ne0`$, let $`v_{\mathfrak a}(x)`$ be the exponent of $`\mathfrak a`$ in the principal fractional ideal of $`x`$. Conjugating ideals gives $`v_{\mathfrak q}(\pi_G)=v_{\overline{\mathfrak q}}(\overline{\pi_G})`$. Applying $`v_{\mathfrak q}`$ to the datum identity $`\pi_G\overline{\pi_G}=\mathbf g_D(0)\mathbf g_D(1)`$ gives

```math
v_{\overline{\mathfrak q}}(\overline{\pi_G})
+v_{\mathfrak q}(\overline{\pi_G})
=v_{\mathfrak q}\!\bigl(\mathbf g_D(0)\mathbf g_D(1)\bigr)=1.
```

On the right, $`p`$ has valuation one because it splits, and the other rational prime has valuation zero because it is distinct from $`p`$. Both summands on the left are nonnegative integers because $`\overline{\pi_G}`$ is integral. Hence exactly one of $`\mathfrak q`$ and $`\overline{\mathfrak q}`$ contains $`\overline{\pi_G}`$.

Since $`p`$ splits completely in $`E`$, there are $`[E:K_P]`$ primes of $`E`$ above that prime of $`K_P`$, all with residue cardinality $`p`$. These are exactly the chosen places tagged by $`i`$, since containment of $`\overline{\pi_G}`$ is tested by contracting the prime of $`\mathcal O_E`$ to $`\mathcal O_{K_P}`$. Put $`G=\mathbf g_D(0)\mathbf g_D(1)`$ and let $`q(w)`$ denote the residue-field cardinality of $`w`$. Since $`E`$ is totally complex, [Lemma A.36](grh_finrank_eq_two_mul_card_infinite_place.md) gives $`[E:\mathbb Q]=2f`$. As $`[K_P:\mathbb Q]=2`$, we have $`[E:K_P]=f>0`$. The chosen-place count therefore gives $`\prod_{j\in J}q(w_j)=G^f`$.

Put $`M=n_m`$ and write $`L_X,L_{X_1},L_B`$ for the logarithmic scales of $`D`$. The tower condition $`s_D=22(e+1)`$ for some $`e\in\mathbb N`$ and the inequality $`s_D\le32L_X`$ give $`L_X\ge22/32>1/2`$. From $`r_D\le3e^{5L_X}`$ and $`m_D\le2e^{L_X/2}`$ we get

```math
M\le (r_D+1)+m_D(5r_D+1)\le36e^{5.5L_X}<e^{5.5L_X+12}.
```

Each $`\mathbf g_D(i)`$ is at least $`e^{10L_B}`$, so $`e^{20L_B}\le G`$. The arithmetic rules and constants for logarithmic bounds give $`2\le e^2`$. Applying the product rule twice to $`2(2M)`$ and the power rule to its square gives

```math
(4M)^2\le e^{2(2+2+5.5L_X+12)}=e^{11L_X+32}.
```

The inequalities $`10^6L_X\le L_{X_1}`$ and $`10^6L_{X_1}\le L_B`$ yield

```math
11L_X+32\le75L_X<20\cdot10^{12}L_X\le20L_B.
```

Applying [Lemma A.344](grh_nat_lt_of_has_log_bound.md) to these logarithmic upper and lower bounds gives $`(4M)^2<G`$. Using $`|n|\le2M`$ and $`f>0`$, we obtain

```math
(2|n|)^{[E:\mathbb Q]}
=\bigl((2|n|)^2\bigr)^f
\le\bigl((4M)^2\bigr)^f
<G^f
=\prod_{j\in J}q(w_j).
```

Fix $`g\in G_f(E,n)`$ and $`\gamma\in\Gamma\cap gKg^{-1}`$. Choose $`k\in K`$ with $`\gamma=gkg^{-1}`$ and a rational unitary matrix $`h\in U(I_n)(E)`$ whose diagonal image is $`\gamma`$. At each finite place $`w`$, the image of $`h`$ over $`E_w`$ is $`g_w k_w g_w^{-1}`$. Since $`K\subseteq K_{\mathrm{ch}}\subseteq K_0`$, the place-by-place criterion of [Lemma A.133](grh_mem_kf_iff.md) gives that $`k_w`$ is integral. Invariance of trace under conjugation gives $`T=\mathrm{tr}(h)-|n|\in\mathcal O_{E_w}`$ at every $`w`$, hence $`T\in\mathcal O_E`$. At a chosen place $`w_j`$, the reduction of $`k_{w_j}`$ is the identity, so $`T`$ reduces to zero and lies in $`\mathfrak p_{w_j}`$.

If $`T\ne0`$, then $`(T)`$ is contained in every $`\mathfrak p_{w_j}`$. The chosen primes are distinct, so the Chinese remainder theorem gives a surjection from $`\mathcal O_E/(T)`$ onto the product of their residue fields. The absolute norm of a nonzero principal ideal is the absolute field norm of its generator, so

```math
\bigl|N_{E/\mathbb Q}(T)\bigr|\ge\prod_{j\in J}q(w_j).
```

At each complex embedding $`\sigma`$, CM conjugation becomes complex conjugation, so $`\sigma(h)`$ is unitary. All of its eigenvalues have modulus one, and hence $`|\sigma(T)|\le2|n|`$. The formula for the absolute field norm as a product of squared complex moduli over the $`f`$ infinite places gives $`\bigl|N_{E/\mathbb Q}(T)\bigr|\le(2|n|)^{2f}`$, contradicting the strict bound above. Hence $`T=0`$.

At any complex embedding $`\sigma`$, the eigenvalues of $`\sigma(h)`$ have modulus one and their real parts sum to $`|n|`$, so each eigenvalue is one. Unitary diagonalizability gives $`\sigma(h)=I_n`$. By injectivity of $`\sigma`$, we have $`h=I_n`$ and $`\gamma=1`$. Thus $`\Gamma\cap gKg^{-1}=\{1\}`$ for each $`g`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L67-L70)

```lean
/-- If n has at most 2𝗇_m elements, every subgroup K of the level `Data.chosenLevel` is a free level
for I_n: the stabiliser of each point gK in the rational unitary group is trivial. -/
lemma classAut_eq_bot_of_le_chosenLevel (hK : K ≤ chosenLevel) (h : Fintype.card n ≤ 2 * D.n D.m) :
  ∀ g, classAut stdRatPoints K g = ⊥ := classAut_eq_bot D.isConjApart_chosen.1
  (by grw [prod_q_chosenPlace, h, finrank_eq_two_mul_card_infinitePlace,
  pow_mul]; gcongr; use D.nat_lt_of_hasLogBound) hK
```
