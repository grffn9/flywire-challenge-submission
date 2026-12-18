# Method summary

How the solver found the 10,672-neuron mapping in [`network.csv`](network.csv). The solver code
is not in this repo, so this summary is written from the notes kept while building it. The
[README](README.md) has the results by stage.

```mermaid
flowchart TD
    A[BANC, FAFB, MCNS edge lists] --> B[Seed: one rare matching neuron per graph]
    B --> C[Grow greedily, lowest degree first]
    C --> D[Verify from the original edges]
    D --> E[Save as best if larger]
    E --> F[Kick: remove 2% of neurons, keep the largest connected piece]
    F --> C
```

## The matching rule

The solver builds a list of triples, each holding one neuron from each connectome. A new triple
can join only if two things hold:

- **Same wiring.** For every triple already in the list, the edges to and from the new neuron
  (none, in, out or both) are the same in all three graphs. This keeps the subgraph induced, so
  a missing edge has to match as well as a present one.
- **Still connected.** The new neuron touches at least one neuron already in the list.

Only graph structure decides a match. Cell types and other annotations were used afterwards, to
interpret the result.

## Search

**Seeds.** A seed is a structural signature that is rare in all three graphs. One-hop
Weisfeiler-Lehman colors left only about 3 usable anchors. In- and out-degree alone (k = 0) gave
2,353, and the long runs used those.

**Growth.** Candidates come from the frontier of the current match, and the lowest-degree ones go
first. Low-degree neurons add few constraints, so the match grows as a long, sparse strand.
Comparing a candidate only against its own neighbors, and updating the frontier incrementally,
took growth from 914 neurons in 900 seconds to 2,936 in 31 seconds.

**Iterated local search.** Greedy growth never undoes a choice, and it stalled at 7,325. The fix
was to remove a small share of neurons, keep the largest connected piece, regrow it with
the same deterministic rule, and keep the result if it was larger. That took the match to 8,459,
then 9,436, and it was still rising.

The configuration recorded for the long run was five parallel workers with a 2% kick, all starting
from the best saved match and syncing with it periodically. A merge step re-verified every
candidate and never replaced the best match with a smaller one.

## Verification

A separate verifier reads only the final mapping and the original edge lists. It rebuilds the
induced edges in each graph, checks that the three sets are identical, and checks that they form
one connected component. For the stricter variants it also checks strong connectivity and the
minimum number of distinct partners. That last check was added after a 229-neuron "recurrent
circuit" turned out to be mostly a hub with two-way links to single neurons.

## What did not work

| Tried | Outcome |
| :--- | :--- |
| Backtracking branch and bound (strong mode) | 108 neurons in 24 hours. Randomized greedy reached about 105 in 2 minutes. |
| Randomized growth (weak mode) | About 4,722 neurons, against 6,386 for deterministic growth |
| Larger kicks | +19 neurons at 10%, none at 15% or 30%, against +977 at 2% |
| Seeding from two-way connections (strong mode) | 54 neurons, against 105 from rare signatures |
| BANC + FAFB + MAOL | 2,177 neurons, when the chosen triple had reached 9,436 |
| BANC + FAFB + MANC | 837 neurons, at the same point |

## Limits

- 10,672 is a lower bound. The search gives no upper bound and no proof of optimality.
- Maximizing N with weak connectivity favors sparse, tree-like strands. Requiring a
  recurrent circuit without hub stars cuts the result to about 95 neurons, so N mostly measures
  how far a thin matching strand can extend.
- The edge lists use different synapse thresholds (at least 3 synapses for BANC, 5 for FAFB and
  MCNS). An edge can therefore be missing from one graph because of its cutoff.
