---
type: definition
title: "Definition (Hypothesis O21: Gaussian size and periods)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Hypothesis O21, p. 183"
depends_on: [hypothesis_o19_maps_of_chain, hypothesis_o20_algebraicity_integrality, normalized_period_omega_e, size_input_s1, reference_mean_square_inputs_i1_i5]
tags: [part-iii, objects, hypothesis, quoted]
---

# Definition (Hypothesis O21: Gaussian size and periods)

Assumed in the paper, taken from the Lean development (not proved). Transcribed from the source:

*Let $j$, $L$, $L'$ and $F=F_{L,L'}$ be as in O19.*

1.  *For every embedding of $L_0$ in $\mathbb C$ the function $F$, with its Taylor coefficients embedded, satisfies $|F(\sqrt\pi\,z)|\le S\,e^{\|z\|^2/2}$ for all $z$, with a constant $S$ of the form (III.52) of §III.4, in which $N=N_j$, $N'=N_{j+1}$, $g=2nN_jN_{j+1}$, and $\beta>0$, the modulus $c\ge1$ and $\Theta_0>0$ are the numbers so named there.*

2.  *There are numbers $\Omega_\tau(v)>0$, for $\tau\in\Phi$ and $v$ an embedding of $L_0$ in $\mathbb C$ up to complex conjugation, which are the periods in (S1) of §III.7, and for every $\tau$ the mean of $\log\Omega_\tau(v)$ over $v$ is $\log\Omega_E$, with $\Omega_E$ defined by Part II, (II.54). This is input (S4) of §III.7.*

By Lemma O17(a) the series (III.293) is an entire function with a Gaussian majorant; this is the setting of the block estimate of §III.4 for one pair $(L,L')$. O21 is what §III.4 needs beyond it: item (vi) of the list at the end of §III.4, and (S4). In (b) the letter $v$ is the place of §III.4 and §III.7, not a row. In the record $\log\Omega_E$ is defined by the formula of (II.54), and the statement about the mean occurs in the source as a hypothesis of two theorems (§9, row 23). O21 is not proved here.

*The constant $S$ (from §III.4, (III.52)).* $S=\beta\,c^{\,2[E:\mathbb Q]NN'}\sqrt{3(2g\,\mathrm{rd}_E+1)^g}\;\Theta_0^{1/2}$, where, as §III.4 describes them, $c$ is a modulus, $\beta$ bounds the coefficients of the finite combination of translates of a reference theta function that forms the kernel, and $\Theta_0$ is the mean square of that reference theta function at the given embedding (for its average §III.4 proves $\langle\log\Theta_{0,\rho}\rangle\le\frac{fNN'}2(\log\sqrt d-\gamma+c_d)$ under (I1)–(I5)). *Gap in the source:* the paper does not define $\beta$ and $c$ beyond this description, and lists "the bounds for $\beta$ and $c$ in the constant $S$" among the inputs taken from the Lean development and not stated (§III.4, "What remains to be written", item 1). So (a) is only as precise as the source.

*Equivariance*, the third property: Lemma O17(c) and Lemma O18, proved here for kernels of the form (III.293). For the kernels of the construction it is contained in O19, in the assertion that (III.291) maps $V_j$ to $V_{j+1}$.
