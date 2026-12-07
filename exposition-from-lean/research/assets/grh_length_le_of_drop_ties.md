---
type: lemma
title: "Dropping the ties of a pencil at a twisted point costs only determinant valuations"
status: draft
source:
  kind: note
depends_on: [grh_tame_affine_action, grh_artin_map_surjective_2, grh_abelian_lift_symmetrise, grh_exists_local_artin_eq, grh_artin_at_eq_of_local_artin_eq, grh_artin_map_loc_idele, lib_length_additive_submodule_quotient]
uses_definitions: [grh_the_prime, grh_unram_cm_field, grh_selmer_module, grh_obeying, grh_id_or_conj_inv, grh_conj_gal_2, grh_is_from_u1, grh_is_auxiliary, grh_tame_generator, grh_dvr]
tags: [lean, gap-at-import]
formal:
  system: lean4
  decl: "IsPencil.length_le_of_drop_ties"
  module: "New.Selmer.TiltingLemma"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/TiltingLemma.lean"
  lines: "50-87"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md) and let $`E`$ be a [CM number field embedded](../definitions/grh_unram_cm_field.md) in $`\Omega`$ and containing a primitive $`5040`$th root of unity; put $`G=\mathrm{Gal}(\Omega/E)`$. For a valuation subring $`A`$ of $`\Omega`$ write $`I_A`$ for its inertia group in $`G`$, and for $`g\in G`$ and a Boolean $`b`$ write $`g^{[b]}`$ for the [identity-or-conjugate-inverse](../definitions/grh_id_or_conj_inv.md) of $`g`$ ($`g^{[\mathrm{true}]}=g`$, $`g^{[\mathrm{false}]}=(g^{\mathsf c})^{-1}`$ with $`g^{\mathsf c}`$ the [conjugate](../definitions/grh_conj_gal_2.md)). Auxiliary prime data, pencils and the tie relations $`\mathrm{Tie}_i(J,x)`$ are as in the statement of [pencils of tied primes](grh_exists_is_pencil.md).

Let $`O`$ be a commutative ring, $`\iota`$ an index set, $`V=(V_i)_{i\in\iota}`$ a family of predicates on $`G`$, $`W\subseteq G`$, $`S_0`$ a finite set of finite places, $`M,N\in\mathbb N`$, $`P_0`$ a finite place, $`J`$ a finite set of finite places, and $`x`$ a map assigning to each finite place $`v`$ a pair $`x(v)=(l_v,t_v)`$, with $`l_v=(A_v,\gamma_v,\varphi_v,h_v)`$ an auxiliary prime datum of modulus $`\ell^N`$ and $`t_v\in O^\iota`$, such that $`(P_0,J,x)`$ is a pencil for $`(S_0,V,W,N)`$. Let $`n`$ be a finite index set and $`\rho\colon G\to\mathrm{Mat}_n(O)`$ a monoid homomorphism; write $`\bar\rho(g)`$ for the image of $`\rho(g)`$ in $`\mathrm{Mat}_n(O/\ell^MO)`$. Let $`i\in\iota`$, and assume:

- $`\bar\rho(g)=1`$ for every $`g\in I_A`$ and every valuation subring $`A`$ of $`\Omega`$ lying over a finite place not in $`S_0`$;
- $`k\in\mathbb N`$ satisfies $`k+M+M\le N`$;
- $`\bar\rho(g)=1`$ for every $`g\in G`$ with $`V_i(g)`$;
- $`O'`$ is a [discrete valuation ring](../definitions/grh_dvr.md), $`e\colon O\to O'`$ a ring homomorphism, and $`u\in O'`$ satisfies $`u^{\ell^k}=1`$;
- $`I\subseteq J`$ is a finite set of finite places and $`w\colon I\times\{\mathrm{true},\mathrm{false}\}\to G`$ a map such that $`u=1`$ if $`P_0\in I`$, and $`\bar\rho\bigl(\varphi_v^{[b]}\bigr)=\bar\rho\bigl(w(v,b)\bigr)`$ for all $`(v,b)\in I\times\{\mathrm{true},\mathrm{false}\}`$.

For $`j\in J`$ put $`y_j=1+\tau_j\,(u-1)\in O'`$, where $`\tau_{P_0}=1`$ and $`\tau_j=e(t_{j,i})`$ for $`j\ne P_0`$, and let $`r\colon G\to\mathrm{Mat}_n(O')`$ be
```math
r(g)=\Bigl(\prod_{j\in J}y_j^{\,[h_j(g)]}\Bigr)\,e(\rho(g)),
```
where $`[a]\in\{0,1,\ldots,\ell^N-1\}`$ is the least nonnegative representative of $`a\in\mathbb Z/\ell^N\mathbb Z`$ and $`e(\cdot)`$ applies $`e`$ to every entry. Then for every set $`S`$ of finite places of $`E`$ and every set $`\mathcal L`$ of finitely supported functions $`G\to\mathrm{Mat}_n(O)`$,
```math
\mathrm{length}_{O'}\mathrm{Sel}\bigl(r,S,e(\mathcal L),B\bigr)\le\mathrm{length}_{O'}\mathrm{Sel}\bigl(r,S,e(\mathcal L\cup\mathrm{Tie}_i(I,x)),B\bigr)+\sum_{(v,b)\in I\times\{\mathrm{true},\mathrm{false}\}}\mathrm{ord}_{O'}\det\bigl(u\,e(\rho(w(v,b)))-1\bigr)
```
in $`\mathbb N\cup\{\infty\}`$. Here $`B=O'/\ell^MO'`$, $`\mathrm{Sel}`$ is the [Selmer module](../definitions/grh_selmer_module.md), $`e(\mathcal L)`$ applies $`e`$ to every matrix entry of every relation, $`\mathrm{length}_{O'}`$ is the length of $`O'`$-modules, and $`\mathrm{ord}_{O'}`$ is the normalized additive valuation of $`O'`$ (with $`\mathrm{ord}_{O'}(0)=\infty`$).

## Proof

The auxiliary data, pencil conditions and tie formulas are those supplied in this statement. All module lengths below are over the [discrete valuation ring](../definitions/grh_dvr.md) $`O'`$. Write $`Q=\ell^N`$, $`a=(\ell^M:O')`$, $`B=O'/aO'`$, and let $`\pi:O'\to B`$ be reduction. Write $`\sigma(g)`$ for the matrix over $`B`$ obtained by applying $`e`$ to $`\rho(g)`$ and reducing. The congruences assumed over $`O/\ell^MO`$ remain true after this operation, since $`e(\ell^MO)\subseteq\ell^MO'`$.

**Character consequences of the pencil hypotheses.** For $`j\in J`$, write the finite character $`h_j:G\to\mathbb Z/Q\mathbb Z`$ additively, and choose its idele homomorphism $`\eta_j`$ from [coming](../definitions/grh_is_from_u1.md) from $`U(1)`$, relative to $`(L_\ell,\{j\})`$, where $`L_\ell`$ is the set of places dividing $`\ell`$. Thus, if $`\mathrm{Art}(z)`$ is the abelianized class of $`g`$, then
```math
h_j(g)=\eta_j(z/\bar z).
```
We first establish
```math
h_j(g^{[b]})=h_j(g)\quad(g\in G),\qquad
h_j(I_A)=0\quad\text{if }{A}\text{ lies over }{v\notin\{j,\bar j\}}. \qquad\text{(1)}
```
For parity, embed $`\mathbb Z/Q\mathbb Z`$ into $`\mathbb Q/\mathbb Z`$ by $`\nu+Q\mathbb Z\mapsto \nu/Q+\mathbb Z`$; this is well defined and injective, including $`Q=1`$. Composing it with $`h_j`$ gives a continuous character $`\theta_j`$ (the original character is locally constant). By [surjectivity of the global Artin map](grh_artin_map_surjective_2.md), for each $`g`$ there is a finite idele $`z`$ with $`\mathrm{Art}(z)=[g]`$. Apply [evaluation of a symmetrised character](grh_abelian_lift_symmetrise.md) to $`\theta_j,z`$. In additive notation the result is
```math
\theta_j(g)+\theta_j(g^{\mathsf c})
 =\theta_j^{\rm ab}(\mathrm{Art}(z))+
   \theta_j^{\rm ab}(\mathrm{Art}(\bar z))=0.
```
Indeed, by the defining idele identity the two terms on the right are the images of $`\eta_j(z/\bar z)`$ and $`\eta_j(\bar z/z)`$, which sum to zero. Injectivity gives $`h_j(g^{\mathsf c})=-h_j(g)`$, hence $`h_j((g^{\mathsf c})^{-1})=h_j(g)`$, proving the first assertion of (1).

For the second, let $`g\in I_A`$ with $`A`$ over $`v\notin\{j,\bar j\}`$. Its inverse acts trivially on the residue field at $`A`$. By [local Artin preimages](grh_exists_local_artin_eq.md), applied with residue exponent $`1=q_v^0`$, there is a unit $`z_v\in E_v^\times`$ whose local Artin class at $`A`$ is $`[g]`$. By [comparison of local Artin maps](grh_artin_at_eq_of_local_artin_eq.md) and [the global Artin map on a local idele](grh_artin_map_loc_idele.md), the idele $`z=[z_v]_v`$ has global Artin class $`[g]`$. Both $`z`$ and $`\bar z`$ have unit components everywhere. Their components at $`j`$ equal $`1`$, since $`v\ne j`$ and $`\bar v\ne j`$. The triviality condition for $`\eta_j`$ therefore gives $`\eta_j(z)=\eta_j(\bar z)=0`$, whence $`h_j(g)=\eta_j(z/\bar z)=0`$. This proves (1).

Since $`J`$ is [auxiliary](../definitions/grh_is_auxiliary.md), no conjugate of an element of $`J`$ belongs to $`J`$. The datum at $`v\in J`$ gives $`\gamma_v\in I_{A_v}`$ and $`h_v(\gamma_v)=1`$. For $`j\ne v`$, (1) gives $`h_j(\gamma_v)=0`$. Together with parity and pencil condition 4 this proves
```math
h_j(\gamma_v^{[b]})=\begin{cases}1&j=v,\\0&j\ne v,\end{cases}
\qquad
h_j(\varphi_v^{[b]})=\begin{cases}1&j=P_0,\\0&j\ne P_0\end{cases}
\quad(v\ne P_0). \qquad\text{(2)}
```
The symbols $`0,1`$ here are classes modulo $`Q`$; the formulas are meaningful even when $`Q=1`$.

**The reduced twist and affine commutation.** For any $`t\in O'`$ put $`z=1+t(u-1)`$. In the ring $`O'/\ell O'`$, the $`\ell^k`$-power map is a ring endomorphism: the binomial coefficients $`\binom\ell r`$ for $`0< r<\ell`$ are divisible by the prime $`\ell`$, and iteration proves the assertion. Thus
```math
z^{\ell^k}=1+t^{\ell^k}(u^{\ell^k}-1)=1\pmod{\ell O'}.
```
If $`v\equiv1\pmod{\ell^sO'}`$ with $`s\ge1`$, expansion of $`v^\ell`$ shows $`v^\ell\equiv1\pmod{\ell^{s+1}O'}`$: the linear term is divisible by $`\ell^{s+1}`$ and every higher term by $`\ell^{sr}`$ with $`r\ge2`$, hence by $`\ell^{s+1}`$. Iteration gives
```math
z^{\ell^{k+M}}\equiv1\pmod{\ell^MO'}.
```
This last assertion also holds for $`M=0`$, when the quotient ring is zero. Apply it to each $`y_j`$. Put $`m=\ell^{k+M}`$ and $`\bar y_j=\pi(y_j)`$. Since $`k+M\le N`$, we have $`m\mid Q`$, so $`\bar y_j^Q=1`$. Consequently
```math
\chi(g)=\prod_{j\in J}\bar y_j^{[h_j(g)]},\qquad R(g)=\chi(g)\sigma(g)
```
define a character $`\chi:G\to B`$ and a matrix monoid homomorphism $`R:G\to\mathrm{Mat}_n(B)`$. To check multiplicativity, the representatives of $`h_j(gh)`$ and $`h_j(g)+h_j(h)`$ differ by a multiple of $`Q`$, and powers of $`\bar y_j`$ depend only on the exponent modulo $`Q`$. This also proves $`\chi(g)^m=1`$. The action of the original function $`r(g)`$ on $`B^n`$ is exactly $`R(g)`$, so every cocycle in the untied Selmer module satisfies the cocycle identity for $`R`$. By (2),
```math
\chi(\gamma_v^{[b]})=\bar y_v,\qquad
\chi(\varphi_v^{[b]})=\pi(u)\quad(v\ne P_0). \qquad\text{(3)}
```
Here $`y_{P_0}=u`$. Even when $`Q=1`$, these equalities follow because $`\bar y_j^Q=1`$.

Fix such a cocycle $`c`$ and a place $`v\in I`$. Both $`v`$ and $`\bar v`$ lie outside $`S_0`$ and outside $`L_\ell`$; the first assertion follows from auxiliaryness, and the second from the anticyclotomic datum and invariance of divisibility by $`\ell`$ under conjugation. At any valuation subring $`A`$ over either place, $`\sigma(g)=1`$ for $`g\in I_A`$ by hypothesis. Hence $`R(g^m)=\chi(g)^m\sigma(g)^m=1`$ on inertia. Each $`h_j`$ is locally constant and $`h_j(1)=0`$. A finite intersection of their identity neighborhoods makes $`\chi=1`$, and thus $`R=1`$ on inertia in that neighborhood. Moreover $`\ell^M`$ annihilates $`B`$, and $`v_A(m\ell^M)=1`$ because the residue characteristic is different from $`\ell`$.

The datum gives a $`q_v`$-Frobenius $`\varphi_v`$ at $`A_v`$, with $`q_v\equiv1\pmod{\ell^N}`$, and $`\gamma_v\in I_{A_v}`$. Since $`m\ell^M=\ell^{k+2M}\mid\ell^N`$, [tame affine commutation](grh_tame_affine_action.md), applied over $`B`$ to $`R`$ and the locally constant cocycle $`c`$, gives commutation of the affine maps
```math
T_{\varphi_v}(z)=c(\varphi_v)+R(\varphi_v)z,
\qquad T_{\gamma_v}(z)=c(\gamma_v)+R(\gamma_v)z.
```
For the false Boolean, conjugation sends $`A_v`$ to a valuation subring over $`\bar v`$, sends $`\gamma_v`$ into its inertia, and sends $`\varphi_v`$ to a $`q_v`$-Frobenius: for $`z`$ in the conjugate valuation ring apply the residue identity at $`A_v`$ to $`\mathsf c(z)`$ and conjugate it back. The norm of the conjugate place is $`q_v`$. The same argument therefore gives commutation of $`T_{\varphi_v^{\mathsf c}}`$ and $`T_{\gamma_v^{\mathsf c}}`$. The cocycle identity makes $`g\mapsto T_g`$ a group action, and inverses of commuting permutations commute. Thus for both Booleans,
```math
T_{\varphi_v^{[b]}}T_{\gamma_v^{[b]}}
=T_{\gamma_v^{[b]}}T_{\varphi_v^{[b]}}. \qquad\text{(4)}
```

**Tie defects are fixed by the required Frobenii.** Fix $`(v,b)\in I\times\{\mathrm{true},\mathrm{false}\}`$ and put $`\gamma=\gamma_v^{[b]}`$, $`\varphi=\varphi_v^{[b]}`$, $`t=e(t_{v,i})`$, and
```math
d_{v,b}(c)=c(\gamma)-\pi(t)c(\varphi),\qquad
D_{v,b}=u\,e(\rho(w(v,b)))-1\in\mathrm{Mat}_n(O').
```
The inertial hypothesis gives $`\sigma(\gamma)=1`$: for $`b=\mathrm{false}`$ its inertia lies over $`\bar v\notin S_0`$. Set $`F=R(\varphi)`$. Evaluating (4) at zero and using (3) yields
```math
(F-1)c(\gamma)=(\bar y_v-1)c(\varphi). \qquad\text{(5)}
```
If $`v\ne P_0`$, then $`\bar y_v-1=\pi(t)(\pi(u)-1)`$ and $`F=\pi(u)\sigma(\varphi)`$. If the original slope $`t_{v,i}=0`$, then $`t=0`$, so (5) gives $`(F-1)d_{v,b}(c)=0`$. If $`t_{v,i}\ne0`$, pencil condition 6 gives $`V_i(\varphi)`$; by hypothesis $`\sigma(\varphi)=1`$, hence $`F=\pi(u)\,1`$. Subtracting $`\pi(t)(F-1)c(\varphi)`$ from (5) again gives $`(F-1)d_{v,b}(c)=0`$. This case split uses the original slope in $`O`$, so it does not require $`e`$ or reduction to preserve nonzero elements.

If $`v=P_0`$, the hypothesis on $`I`$ gives $`u=1`$. All the $`y_j`$ are then $`1`$, so $`R=\sigma`$, $`\bar y_v=1`$ and $`F=\sigma(\varphi)`$. Formula (5) gives $`(F-1)c(\gamma)=0`$. A zero original slope gives the desired equation directly, while a nonzero original slope gives $`F=1`$ by pencil condition 6. Thus $`(F-1)d_{v,b}(c)=0`$ in this case too.

Finally the assumed Frobenius congruence, transported to $`B`$, gives $`\sigma(\varphi)=\sigma(w(v,b))`$. In the first case $`F=\pi(u)\sigma(w(v,b))`$ by (3); in the helper case this remains true because $`u=1`$. Therefore
```math
d_{v,b}(c)\in\ker\bigl(\overline D_{v,b}:B^n\to B^n\bigr), \qquad\text{(6)}
```
where the bar reduces matrix entries modulo $`a`$.

**A matrix-kernel bound over a DVR.** For every square matrix $`D`$ over $`O'`$,
```math
\mathrm{length}\ker(\bar D:B^n\to B^n)
\le\mathrm{ord}_{O'}\det D. \qquad\text{(7)}
```
If $`\det D=0`$, the right side is infinite. Suppose $`\det D\ne0`$. For $`n`$ empty the assertion is immediate. Otherwise choose a nonzero matrix entry of minimum valuation and move it to the upper left by row and column permutations. In a DVR this entry divides every other entry. Subtract suitable multiples of the first row from the other rows to kill its column, and then suitable multiples of its column from the other columns to kill its row. This gives a block diagonal matrix with upper-left entry $`d_1\ne0`$. The remaining block has nonzero determinant. Induction diagonalizes $`D`$ by invertible row and column operations to $`\mathrm{diag}(d_1,\ldots,d_r)`$, where $`r=|n|`$ and every $`d_j\ne0`$. These operations remain invertible after reduction, preserve kernel length, and change the determinant by a unit. Thus $`\mathrm{ord}\det D=\sum_j\mathrm{ord}d_j`$.

If $`a=0`$, then $`B=O'`$ and each multiplication map by $`d_j`$ is injective, so the kernel is zero. If $`a\ne0`$, choose a uniformizer $`\varpi`$ and write $`a`$ as a unit times $`\varpi^s`$, $`d_j`$ as a unit times $`\varpi^{r_j}`$. The scalar kernel is
```math
\ker(d_j:O'/\varpi^sO'\to O'/\varpi^sO')
=\varpi^{\max\{s-r_j,0\}}O'/\varpi^sO'.
```
It has length $`\min\{s,r_j\}`$: the successive powers of $`\varpi`$ in this quotient form a filtration of that many steps, each quotient isomorphic to the residue field, which is a simple module. The same filtration with $`s=0`$ has length zero. By [length additivity](../library/eisenbud_commutative_algebra/assets/lib_length_additive_submodule_quotient.md), the diagonal matrix kernel has length $`\sum_j\min\{s,r_j\}\le\sum_jr_j`$. This proves (7), with all coefficient characteristics covered.

**Combining the defects.** Put
```math
X=\mathrm{Sel}(r,S,e(\mathcal L),B),\qquad
X_0=\mathrm{Sel}(r,S,e(\mathcal L\cup\mathrm{Tie}_i(I,x)),B).
```
The assignment $`c\mapsto(d_{v,b}(c))_{(v,b)}`$ is an $`O'`$-linear map from $`X`$ into the finite product of the kernels in (6). Its kernel is exactly $`X_0`$: each mapped tie evaluates to $`c(\gamma_v^{[b]})-\pi(e(t_{v,i}))c(\varphi_v^{[b]})`$, and all other defining conditions for the two Selmer modules agree. Let $`Z`$ be the image of this map. The induced isomorphism $`X/X_0\cong Z`$ follows directly from the map: two elements have the same image exactly when their difference lies in $`X_0`$.

Length additivity gives $`\mathrm{length}X=\mathrm{length}X_0+\mathrm{length}Z`$. It also implies monotonicity for submodules and, by induction on the number of factors, additivity for finite products. Consequently (6) and (7) give
```math
\begin{aligned}
\mathrm{length}X
&\le\mathrm{length}X_0+
\sum_{(v,b)\in I\times\{\mathrm{true},\mathrm{false}\}}
\mathrm{length}\ker\overline D_{v,b}\\
&\le\mathrm{length}X_0+
\sum_{(v,b)\in I\times\{\mathrm{true},\mathrm{false}\}}
\mathrm{ord}_{O'}\det\bigl(u\,e(\rho(w(v,b)))-1\bigr).
\end{aligned}
```
All comparisons take place in $`\mathbb N\cup\{\infty\}`$, so they require no finiteness assumption on the Selmer modules or cancellation of infinite lengths. This is the asserted inequality.

## Formalization

```lean
lemma IsPencil.length_le_of_drop_ties i (hu : ∀ g ∈ inertiaAbove S₀ᶜ, reduceModPow ℓ M ρ g = 1) k
  (hk : k + M + M ≤ N) (hU : ∀ g, V i g → reduceModPow ℓ M ρ g = 1) O' [CommRing O'] [DVR O'] (e :
  O →+* O') {u} (h : u ^ ℓ ^ k = 1) I (w : _ → _) (hI : I ⊆ J) (h₀ : P₀ ∈ I → u = 1)
  (hF : ∀ p : I × _, reduceModPow ℓ M ρ (idOrConjInv p.2 (x p.1).1.φ) =
  reduceModPow ℓ M ρ (w p)) {S L} : let y (j : J) := 1 + ite (j = P₀) 1 (e ((x j).2 i)) * (u - 1)
  let r := twistAtPoint (x ·.1 |>.1.h) y e ρ
  let B := QuotSpan (ℓ ^ M : O')
  length O' (selmerModule r S (mapRel e '' L) B) ≤
    length O' (selmerModule r S (mapRel e '' (L ∪ tieRelations I x i)) B) +
    ∑ p, IsDiscreteValuationRing.addVal _ (u • (ρ (w p)).map e - 1).det := by
```

The section variables supply `{ℓ} {E} {ι} {O} [ThePrime ℓ] [Field E] [UnramCMField E] [CommRing O] {V W S₀ M N P₀ J} {x : _ → AuxPrimeData E _ × (ι → O)} (hp : IsPencil ℓ S₀ V W N P₀ J x) {n : Type} [Fintype n] {ρ : Gal(Ω/E) →* Matrix n n O}`.
