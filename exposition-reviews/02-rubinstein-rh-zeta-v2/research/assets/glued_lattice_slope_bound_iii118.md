---
type: proposition
title: "Lower bound for the slope of the glued lattice in the form of the Lean (III.118)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §2, (III.118), p. 103"
depends_on: [glued_lattice_theorem_l4]
uses_definitions: [glued_lattice_data, statement_lat_lattices, slope_bound_inputs_iii118]
tags: [part-iii, lattices, conditional]
---

# Lower bound for the slope of the glued lattice in the form of the Lean (III.118)

Under (Lat) and the statements (a)–(d),

$$
\mu(\Lambda^{\rm gl}_\alpha)\ge\mu_{0,\alpha}+G_{\rm top}+F_0-E_{\rm err}(\alpha)-\Big(C_{\rm pl}\sum_w\lambda_we_w\mathrm{io}(w)+C_{\rm pl}|\mathcal T|m\Big(\frac ak+b'\Big)\log\mathrm{Lv}_\alpha+C_{\rm pl}X''+1\Big).
$$

## Proof

Transcribed from the source (the passage that gives the argument):

**The Lean statement, and what it compares with.** The Lean statement of the slope bound (`SlopesN_at`, proved from `Places_at` by `lower_bound_simplified`) is not (III.112) word for word. It reads
$$
\mu(\Lambda^{\rm gl}_\alpha)\ \ge\ \mu_{0,\alpha}+G_{\rm top}+F_0-E_{\rm err}(\alpha)
-\Big(C_{\rm pl}\sum_w\lambda_we_w\mathrm{io}(w)+C_{\rm pl}\,|\mathcal T|\,m\Big(\frac ak+b'\Big)\log\mathrm{Lv}_\alpha
+C_{\rm pl}\,X''+1\Big), \tag{III.118}
$$
 where $C_{\rm pl}$ is a constant of the source (it is not the constant $C$ of (III.78)), and $\mu_{0,\alpha}$ is the slope of the *first lattice of the chain*, not of $\Lambda^{\rm src}_\alpha$, which is its preimage. It comes with an upper bound of the same shape for the largest slope of a sublattice of $\Lambda^{\rm gl}_\alpha$. The passage from (III.112) to (III.118) uses four statements of the source, which are assumed here (Lean: `adm26`, `HypLow2`, `places_at_of`).

1.  *The rank.* $\mathrm{rk}=(1-1/(\mathrm{Lv}_\alpha-1))^f\,\mathrm{rk}^*$ (`adm26`). Hence $(\mathrm{rk}^*-\mathrm{rk})/\mathrm{rk}^*\le2f/\mathrm{Lv}_\alpha$, which the source bounds by $\frac12$. So $\mathrm{rk}^*/\mathrm{rk}\le2$, and the part of the first term of (III.113) with $\mathrm{io}$ is at most $4\sum_w\lambda_we_w\mathrm{io}(w)$. This factor is absorbed in the constant $C_{\rm pl}$ of (III.118); it is not part of the "$+1$".

2.  *The places above the level.* There $\tau(w)=0$; this is the hypothesis `htauT` of `places_at_of`, not a clause of `adm26`. The second term of (III.113) is then at most $C_{\rm pl}|\mathcal T|m(a/k+b')\log\mathrm{Lv}_\alpha$ (the last clause of `adm26`). This is the second term of (III.118).

3.  *The rounding.* $2\sum_{p\in\mathrm{Rd}_\alpha}\log p\le C_{\rm pl}X''$. The theorem `places_at_of` does not prove this: it has the bound as a hypothesis (`NprimeMuR`, the statement that $\mu(\Lambda^{\rm gl}_\alpha)-\mu(\Lambda^{\rm div}_\alpha)$ differs from $\sum_w\mathrm{sz}_w(\mathrm{sg}_\alpha(w))$ by at most $C_{\rm pl}X''$). The source proves that hypothesis elsewhere (`round_le`, `nprimeMu_at`, `nprimeMuR_at`, `linkMu`). There the rounding is counted at every place with $\mathrm{sg}_\alpha(w)\ne0$; the primes below these places include $\mathrm{Rd}_\alpha$. The set $\mathrm{Rd}_\alpha$ is not contained in $[1,X'']$. By two statements of the source (`ZeroAbove` for $\mathrm{gain}$ and $\mathrm{err}$, the field `F_above` for $\phi$; together `sg_eq_zero`), $\mathrm{sg}_\alpha(w)=0$ if $p_w>X''$, unless $p_w$ is $\mathrm{Lv}_\alpha$, $g_0$, $g_1$, $d$ or a prime factor of the denominator $D_\alpha$ of §3. So
    $$
    \sum_{p\in\mathrm{Rd}_\alpha}\log p\ \le\ X''\log4+\log\mathrm{Lv}_\alpha+\log g_0+\log g_1+\log d+\log D_\alpha , \tag{III.119}
    $$
     by Chebyshev's bound for the primes up to $X''$ (`sum_log_primes_le`), and because the sum of $\log p$ over the prime factors of $D_\alpha$ is at most $\log D_\alpha$ (`sum_log_primeFactors_le`). This display is the statement `nprimeMu_at`. The source then uses that each of $\log g_0,\log g_1,\log d$ is at most $X''$ (from the size conditions `SizeG`, `SizeQD`), and two further hypotheses on the family: $\log\mathrm{Lv}_\alpha\le C_{\rm lv}X''$ and $\log D_\alpha\le C_{\rm den}X''$ (`MuTu`, `MuDGam`). This gives the constant $2(\log4+3+C_{\rm lv}+C_{\rm den})$ in `NprimeMuR` (`nprimeMuR_at`, `linkMu`). It also assumes that the glued lattices are finitely generated and have positive rank (`MuFG`, `MuRank`). These hypotheses are assumed here. The names of this item were not put to the dependency computation.

4.  *The first lattice of the chain, and the "$+1$".* The source has $\mu(\Lambda^{\rm src}_\alpha)=\mu_{0,\alpha}-f\log(\mathrm{Lv}_\alpha-1)/(\mathrm{Lv}_\alpha-2)$ exactly (`adm26`), and $\sum_w\mathrm{sz}_w(\tau(w))\le b^2$ (a hypothesis of `places_at_of`; the source proves it as `ta_le`). With (a), the part of the first term of (III.113) with $\tau$ is at most $4fb^2/\mathrm{Lv}_\alpha$. The source requires $4fb^2/\mathrm{Lv}_\alpha+f\log(\mathrm{Lv}_\alpha-1)/(\mathrm{Lv}_\alpha-2)\le1$ (`HypLow2`). So the cost of the rank on $\tau$ and the change from $\mu(\Lambda^{\rm src}_\alpha)$ to $\mu_{0,\alpha}$ are together at most $1$. This is the single "$+1$" of (III.118). There is one such term, not two.
