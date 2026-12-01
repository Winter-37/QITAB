---
id: ionization-potentials-second-order-self-energy
title: Ionization potentials from the second-order self-energy - orbital relaxation, pair relaxation and pair removal
summary: The simplest Green's-function correction to Koopmans' theorem, ε_k + Σ(2)_kk(ε_k), equals the difference of second-order energies of the N- and (N−1)-electron systems computed with N-electron Hartree-Fock orbitals. It splits into orbital relaxation (ORX), pair relaxation (PRX) and pair removal (PRM). Recomputed published tables for H2, the ten-electron series and N2, the correct N2 ordering of 3σg and 1πu, and a cc-pVTZ comparison with the Dyson solution and EOM-IP-CCSD.
status: in-progress
kind: derivation
level: advanced
tags: [ionization-potential, self-energy, orbital-relaxation, pair-relaxation, pair-removal, koopmans, green-function, n2]
prerequisites: [one-particle-greens-function, mp2, koopmans-theorem]
related: [hf-closed-shell-basis-set-trends, propagators-and-superoperators, linked-cluster-theorem]
conventions: [ia-letters, antisymmetrized-integrals]
order: 30
date: 2026-11-03
---

## Introduction

The simplest practical improvement on Koopmans' theorem adds the second-order self-energy to the orbital energy. Splitting this correction into physical pieces explains why it sometimes helps, sometimes overcorrects, and why it can change the order of ionization energies.

**The familiar picture.** When an electron is removed, the remaining electrons relax toward the hole, which lowers the ion's energy. The ion also has one fewer electron to correlate, which raises it relative to the neutral molecule. Koopmans' theorem ignores both effects.

**The result.** To second order, the correction $\varepsilon_k + \Sigma^{(2)}_{kk}(\varepsilon_k)$ equals the difference of the second-order energies of the $N$- and $(N-1)$-electron systems in the $N$-electron orbitals. It has three parts. **Orbital relaxation** (ORX) lowers the ionization energy. **Pair relaxation** (PRX) and **pair removal** (PRM) are correlation changes. For H₂ these nearly cancel. For the ten-electron series CH₄ to HF, the second-order formula overcorrects. For N₂, Koopmans' theorem puts the $1\pi_u$ level above $3\sigma_g$, contrary to experiment, and the pair-relaxation term restores the right order.

**How this note gets there.** It states the result, derives it from three classes of excitations, and works through H₂, the ten-electron series and N₂, with a cc-pVTZ comparison against the full Dyson solution and EOM-IP-CCSD.

## The result

Write the simplest Green's-function estimate ([[one-particle-greens-function]]) for removing an electron from spin orbital $\chi_k$:

$$
-\text{IP}_k \approx \varepsilon_k + \Sigma_{kk}^{(2)}(\varepsilon_k)
= \varepsilon_k + \frac12\sum_{i,ab}\frac{|\langle ab||ki\rangle|^2}{\varepsilon_k + \varepsilon_i - \varepsilon_a - \varepsilon_b} + \frac12\sum_{ij,a}\frac{|\langle ij||ka\rangle|^2}{\varepsilon_k + \varepsilon_a - \varepsilon_i - \varepsilon_j} .
$$

**Theorem.** This equals

$$
\varepsilon_k + \Sigma_{kk}^{(2)}(\varepsilon_k) = {}^NE^{(0+1+2)} - {}^{N-1}\tilde E^{(0+1+2)}(k),
$$

the difference of second-order energies. For $N$ electrons this is the ordinary MP partition ([[mp2]]). For $N-1$ electrons, $\mathscr H_0 = \sum_{i=1}^{N-1}\big(h(i) + v^{\text{HF},N}(i)\big)$ still contains the **$N$-electron** Hartree-Fock potential, so that $|{}^{N-1}\Psi_k\rangle = a_k|{}^N\Psi_0\rangle$ is its eigenfunction. Using the same orbitals for both systems lets common correlation terms cancel explicitly.

## Derivation in three classes of excitations

**Zeroth and first order.** ${}^NE^{(0)} - {}^{N-1}\tilde E^{(0)} = \varepsilon_k$ and the first-order energies are equal, which is Koopmans' theorem. The correction is the difference of second-order energies.

**Second order of the ion: three kinds of intermediate states.**

1. **Singles $i\to a$** ($i\ne k$). Brillouin's theorem does not hold for the ion in $N$-electron orbitals, so singles contribute
$$
{}^{N-1}\tilde E^{(2)}_{\text{ORX}} = \sum_{i\ne k,\,a}\frac{|\langle ik||ka\rangle|^2}{\varepsilon_i - \varepsilon_a} < 0 .
$$
They relax the orbitals toward the ion's own Hartree-Fock orbitals.

2. **Doubles $ij\to ab$ with $i, j\ne k$.** They are common to both systems and cancel in the difference:
$$
{}^{N-1}\tilde E^{(2)}_{\text{doubles}} = {}^NE^{(2)} - \sum_{i,\,a<b}\frac{|\langle ab||ki\rangle|^2}{\varepsilon_k + \varepsilon_i - \varepsilon_a - \varepsilon_b} .
$$
The subtracted pairs involve $k$, which no longer exists in the ion.

3. **Doubles $ij\to ka$.** $\chi_k$ is empty in the ion, so it can serve as a virtual orbital:
$$
{}^{N-1}\tilde E^{(2)}_{\text{PRX}} = \frac12\sum_{i,j\ne k,\,a}\frac{|\langle ij||ka\rangle|^2}{\varepsilon_i + \varepsilon_j - \varepsilon_k - \varepsilon_a} < 0 .
$$

**Correction to Koopmans' IP.** Combining these gives $\text{IP} = \text{IP}_{\text{Koopmans}} + \Delta\text{IP}$ with

$$
\Delta\text{IP} = \underbrace{\sum_{i\ne k,\,a}\frac{|\langle ik||ka\rangle|^2}{\varepsilon_i - \varepsilon_a}}_{\text{ORX}<0}
+ \underbrace{\frac12\sum_{i,j\ne k,\,a}\frac{|\langle ij||ka\rangle|^2}{\varepsilon_i + \varepsilon_j - \varepsilon_k - \varepsilon_a}}_{\text{PRX}<0}
- \underbrace{\frac12\sum_{i,ab}\frac{|\langle ab||ki\rangle|^2}{\varepsilon_k + \varepsilon_i - \varepsilon_a - \varepsilon_b}}_{\text{PRM}>0} .
$$

| Excitation | In $N$ | In $N-1$ | Effect on Koopmans' IP | Name |
|---|---|---|---|---|
| $i\to a$ | no (Brillouin) | yes | lowers | orbital relaxation (ORX) |
| $ij\to ab$, $i,j\ne k$ | yes | yes | none (cancels) | |
| $ij\to ka$ | no ($k$ occupied) | yes | lowers | pair relaxation (PRX) |
| $ki\to ab$ | yes | no ($k$ empty) | raises | pair removal (PRM) |

**Interpretation.**

- **ORX.** The ion's orbitals contract around the hole.
- **PRX.** Pairs in the ion gain correlation from the newly vacant orbital $k$.
- **PRM.** The neutral has correlating pairs involving $k$ that the ion has lost.

The same three-term reading follows from the diagonal second-order electron propagator. The first two stabilize the ion and lower the IP; the third stabilizes the neutral and raises it. Koopmans' theorem works when these cancel. For a two-electron system PRX = 0 and PRM $= -{}^NE^{(2)}$.

## H₂: near cancellation

!!! example "H₂, R = 1.4 bohr (computed for this note)"
    | Basis | Koopmans | $\Sigma^{(2)}(\varepsilon)$ | Full CI | ORX | ORX exact | PRM | PRM exact |
    |---|---:|---:|---:|---:|---:|---:|---:|
    | STO-3G | 0.578 | 0.591 | 0.599 | 0.000 | 0.000 | 0.013 | 0.021 |
    | 4-31G | 0.596 | 0.593 | 0.595 | −0.020 | −0.026 | 0.017 | 0.025 |
    | 6-31G** | 0.595 | 0.598 | 0.600 | −0.023 | −0.029 | 0.026 | 0.034 |

    - **Agreement.** Every entry equals the published one.
    - **Exact references.** "Full CI" is $E(\text{H}_2^+) - E_{\text{FCI}}(\text{H}_2)$ in the basis. "ORX exact" is $E(\text{H}_2^+)$ minus its frozen-orbital energy ($h_{11} + V_{nn}$). "PRM exact" is $-E_{\text{corr}}(\text{H}_2)$. Experiment: 0.584.
    - **Near cancellation.** In the larger bases Koopmans is nearly exact because relaxation and pair removal cancel. The second-order terms are each about 75% of the exact ones, so their balance is reproduced.
    - **Dyson.** Iterating the diagonal Dyson equation changes these values by less than 0.001.

## The ten-electron series: overcorrection

!!! example "Lowest (HOMO) IPs in hartree (computed for this note)"
    Koopmans / $\Sigma^{(2)}(\varepsilon)$ / iterated Dyson, standard geometries, Cartesian $d$ functions.

    | Molecule | STO-3G | 4-31G | 6-31G* | 6-31G** | Exp. |
    |---|---|---|---|---|---:|
    | CH₄ (1t₂) | .520/.495/.496 | .544/.503/.506 | .546/.508/.511 | .545/.512/.514 | 0.529 |
    | NH₃ (3a₁) | .353/.275/.279 | .414/.331/.338 | .421/.352/.358 | .421/.353/.359 | 0.400 |
    | H₂O (1b₁) | .391/.299/.304 | .500/.388/.398 | .498/.394/.404 | .497/.395/.405 | 0.463 |
    | FH (1π) | .464/.396/.399 | .628/.507/.517 | .629/.509/.520 | .627/.509/.519 | 0.581 |

    - **Agreement.** NH₃, H₂O and FH match the published $\Sigma^{(2)}$ values to 0.001. CH₄ is 0.001-0.002 higher; its HOMO is triply degenerate, and any rotation within the degenerate set gives the same diagonal element here.
    - **Overcorrection.** Koopmans overestimates every IP, and the second-order correction overshoots by more: at 6-31G** the error moves from +0.02 to +0.05 hartree to −0.02 to −0.07. Iterating the Dyson equation recovers only 0.002-0.010 of this.

## N₂: the ordering is fixed by pair relaxation

**The problem.** Koopmans' theorem predicts the wrong order for N₂ in large bases. Experiment has 3σg (0.573) below 1πu (0.624); Koopmans has 3σg at 0.630 and 1πu at 0.612 in 6-31G*.

!!! example "N₂, R = 2.074 bohr (computed for this note)"
    | Basis | 3σg: KT | $\Sigma^{(2)}$ | ORX | PRX | PRM | 1πu: KT | $\Sigma^{(2)}$ | ORX | PRX | PRM |
    |---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
    | STO-3G | 0.539 | 0.463 | −0.005 | −0.091 | 0.020 | 0.573 | 0.620 | −0.001 | −0.008 | 0.056 |
    | 4-31G | 0.629 | 0.517 | −0.051 | −0.098 | 0.037 | 0.621 | 0.643 | −0.044 | −0.008 | 0.074 |
    | 6-31G* | 0.630 | 0.534 | −0.055 | −0.096 | 0.055 | 0.612 | 0.626 | −0.055 | −0.016 | 0.086 |

    - **Agreement.** These match the published values to 0.001.
    - **Mechanism.** Orbital relaxation is about the same for both holes. The order is restored mainly by the much larger **pair relaxation** of the 3σg hole: double excitations that put an electron into the vacated 3σg orbital lower the ion's energy far more than for 1πu.

!!! example "N₂ in cc-pVTZ (computed for this note)"
    | Method | 3σg | 1πu |
    |---|---:|---:|
    | Koopmans | 0.632 | 0.612 |
    | $\Sigma^{(2)}(\varepsilon)$ | 0.543 | 0.633 |
    | $\Sigma^{(2)}$, Dyson root (diagonal) | 0.553 | 0.631 |
    | EOM-IP-CCSD | 0.573 | 0.632 |
    | Experiment | 0.573 | 0.624 |

    **Published comparison (Cederbaum and Domcke, near-HF-limit Gaussian basis; literature values, not recomputed).** For 3σg / 1πu: Koopmans 0.635/0.615; $\Sigma^{(2)}(\varepsilon)$ 0.538/0.626; $\Sigma^{(2)}(E)$ 0.546/0.626; $\Sigma^{(2)}(E) + \Sigma^{(3)}(E)$ 0.584/0.613. The perturbation series in the self-energy oscillates; quantitative IPs need at least third order or a renormalized self-energy. EOM-IP-CCSD, a modern alternative (general knowledge), is within 0.01 hartree of experiment here.

## Code

```python
def sigma_ii(g, e, no, i, E):          # closed shell, chemists' g[p,q,r,s] = (pq|rs), spatial orbitals
    o, v = slice(0, no), slice(no, None); eo, ev = e[o], e[v]
    X = g[i, v, o, v]                  # (i r | a s): 2p1h
    t1 = np.einsum("ras,ras->", X, (2*X - X.transpose(2, 1, 0)) / (E + eo[None, :, None] - ev[:, None, None] - ev[None, None, :]))
    Y = g[i, o, v, o]                  # (i a | r b): 2h1p
    t2 = np.einsum("arb,arb->", Y, (2*Y - Y.transpose(2, 1, 0)) / (E + ev[None, :, None] - eo[:, None, None] - eo[None, None, :]))
    return t1 + t2
ip_koopmans = -e[i]; ip_2 = -(e[i] + sigma_ii(g, e, no, i, e[i]))
E = e[i]
for it in range(50): E = e[i] + sigma_ii(g, e, no, i, E)      # diagonal Dyson equation
```

The spatial-orbital code and an independent spin-orbital implementation (used for the ORX/PRX/PRM split) agree to all printed digits.

## Source

Szabo and Ostlund, *Modern Quantum Chemistry* (Dover, 1996; reprint of the revised first edition, McGraw-Hill, 1989), Sec. 7.4-7.5, pp. 398-409, Eqs. (7.69)-(7.87), Tables 7.1-7.7, Ex. 7.13-7.16. Jørgensen and Simons, *Second Quantization-Based Methods in Quantum Chemistry* (Academic Press, New York, 1981), Ch. 6, Sec. D.2b, pp. 138-139, Eq. (6.80). Experimental IPs and Table 7.7 quoted from Szabo; everything else computed for this note with PySCF 2.14.

Book items referred to in the text (Szabo): Sec. 7.4, after Pickup and Goscinski (The result); Ex. 7.13 (Derivation in three classes of excitations); Ex. 7.16 (Derivation in three classes of excitations).

The recomputed tables are Szabo and Ostlund's Tables 7.2-7.6 at their geometries, and the Cederbaum-Domcke comparison is their Table 7.7. The same three-term reading is Jørgensen and Simons's Eq. (6.80).
