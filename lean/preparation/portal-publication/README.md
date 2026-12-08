# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Fair multicolour necklace splitting with envy-freeness up to one bead (Alon–Grabarz–Grytczuk–Więcławska Conjecture 1.2)

## Original statement

    Let $t \geq 3$ and $k \geq 2$ be integers. Consider a finite open necklace $x_1,\ldots,x_n$ with each bead coloured in one of $k$ colours and with the number of beads of each colour divisible by $t$. Each bead $x$ has a nonnegative real value $v(x)$ shared by all recipients.
    
    Show that the beads can be partitioned into $t$ labelled bundles $B_1,\ldots,B_t$ with the same number of beads of each colour in every bundle and with at most $(t-1)(k+1)$ cuts. A cut is counted at each pair of consecutive positions $x_r,x_{r+1}$ assigned to different bundles, for $1 \leq r < n$.
    
    The partition must also be envy-free up to one bead (EF1), meaning that for every ordered pair of recipients $i,j$,
    $$v(B_i) \geq v(B_j)-M(B_j),$$
    where $v(B)=\sum_{x\in B}v(x)$ and $M(B)$ is the largest bead value in $B$, with $M(\varnothing)=0$.

## Source or original work

    Noga Alon, Zuzanna Grabarz, Jarosław Grytczuk, and Marta Więcławska, Fair splitting of necklaces with valued beads, arXiv:2612.09956v1, 6 December 2026. Definition 1.1 and Conjecture 1.2 (p. 2), restricted to the open range in §6.2 (p. 24).

## Definitions and assumptions

    $t,k$ are integers with $t\geq 3$ and $k\geq 2$. The beads are linearly ordered, each colour count is a multiple of $t$, and all recipients use the same additive valuation with $v(x)\geq 0$ for every bead.
