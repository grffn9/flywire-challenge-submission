# FlyWire Challenge: largest common connected induced subgraph

A submission to the FlyWire Challenge, which asks for the largest set of neurons whose wiring is
identical across several *Drosophila* connectomes. This repo holds the write-up, the final
neuron mapping and figures for a 10,672-neuron weakly connected subgraph that is induced and
isomorphic across three distinct animals: BANC, FAFB and MCNS.

Griffin Munhall wrote this as the qualification challenge for a summer 2026 internship with the
Princeton FlyWire group. The internship project that followed is
[flywire-copilot](https://github.com/grffn9/flywire-copilot), an MCP server that lets AI
assistants answer questions about the fly connectome.

![Directed network graph of the shared 10,672-neuron circuit](assets/figures/fig1-network-hierarchy.png)

## Results

| | |
| :--- | :--- |
| Connectomes | BANC 626, FAFB 783, MCNS 0.9 (three different flies) |
| Final subgraph size | **N = 10,672 neurons**, one weakly connected component |
| Mapping | [`network.csv`](network.csv): 10,672 rows, one neuron ID per dataset, no repeats in any column |
| Composition (FAFB annotations) | about 74% optic lobe cells, mostly repeating columnar types (R, L, Mi, Tm, T4/T5) |
| Best method | iterated local search with deterministic greedy repair and a 2% perturbation |

N is a lower bound. The search keeps only verified solutions and was still improving when it
stopped.

How the best weakly connected N grew as the method changed:

| Stage | Weakly connected N | Strongly connected N |
| :--- | ---: | ---: |
| McSplit-style matcher, seeded by rare signatures (greedy growth for weak, branch and bound for strong) | 6,386 | 108 (after 24 hours) |
| Randomized-restart greedy, parallel restarts | 7,325 | 202 |
| Iterated local search (ILS) | 7,325 | 229 nominal, about 95 once hub-and-pendant stars are forbidden |
| ILS with deterministic greedy repair | 8,459, then 9,436 | |
| Long parallel run, warm-started, workers sharing best motifs | **10,672** | |

The perturbation size was the parameter that mattered most. In a 12-minute window per setting:

| Fraction of nodes removed per ILS kick | Nodes gained |
| ---: | ---: |
| 0.02 | +977 |
| 0.10 | +19 |
| 0.15 | 0 |

Small kicks keep the backbone of the strand intact, so each cycle is cheap and can reroute
locally. Larger kicks break the tree-like structure and the search stalls.

## Approach

[`METHOD.md`](METHOD.md) covers the matching rule, the search and what did not work in more detail.

The maximum common induced subgraph problem over three directed graphs is NP-hard, so the
solver is an anytime search. It holds one verified solution in memory and replaces it only
with a larger verified one, so a valid answer exists whenever it is stopped.

1. **Choosing the three graphs.** All five available connectomes were profiled and checked for
   shared neuron IDs. MAOL shares 99.9% of its IDs with MCNS because it is a sub-volume of the
   same male fly, so a triple containing both would not span distinct animals. BANC and FAFB
   share no IDs and have the closest edge densities, which led to {BANC, FAFB, MCNS}.
2. **Seeding.** Each neuron gets a directed k-hop Weisfeiler-Lehman color combined with its in-
   and out-degree. Search starts only from colors that are rare in all three graphs at once,
   which cuts the branching factor during expansion.
3. **Growth.** From each seed, a deterministic minimum-degree walk adds a node only if the
   subgraph stays weakly connected and its induced edge set stays identical in all three graphs.
   This walk beat randomized growth (6,386 neurons against about 4,722), which produced shorter,
   bushier strands.
4. **Refinement.** Deterministic-repair ILS: remove about 2% of nodes, keep the largest valid
   connected component, regrow it deterministically, and accept the result if it has more
   nodes. The final run did this across parallel workers that shared their best motifs.
5. **Verification.** A separate verifier takes the node mapping, re-derives the induced edges
   from the three original graphs, and checks that they are mutually isomorphic and form a
   single component. No N was accepted without it.

### Which notion of connectivity

The challenge text first left connectivity open, so three variants were explored.

| Variant | Meaning | Best N |
| :--- | :--- | ---: |
| Strongly connected | every neuron reaches every other along edge direction | about 100 to 200, inflated by hub-and-pendant stars |
| Two-partner | every neuron has at least two distinct partners | in between (not recorded) |
| Weakly connected | connected when edge direction is ignored | **10,672** |

A strongly connected "N = 229" turned out to be 86% pendant nodes around one hub, a reciprocal
star rather than a recurrent circuit. With hub-stars forbidden, the true recurrent core was about
95 neurons, which suggests recurrent circuits conserved across three animals are rare. The
FlyWire team later confirmed by email that the target is weak connectivity, and the remaining
effort went there.

### Assumptions

- N counts a single weakly connected motif: no isolated nodes, no edgeless sets, and no
  disjoint tiling of separate columns.
- Graphs are directed and unweighted; synapse counts are not used.

## What the circuit is

Using FAFB annotations, about 74% of the 10,672 neurons are optic lobe cells. The best-connected
hub is an Mi1 neuron wired to all four T4 subtypes and Tm3, the core of the known motion
detection circuit. That fits expectations, since the optic lobe is the most repetitive part of
the fly brain, with roughly 800 near-identical columns. [`science.md`](science.md) has the
figures, the cell class legend, a hypothesis about why this circuit is conserved, and
references.

## Repo layout

```
README.md          this write-up: method, results, reproduction steps
METHOD.md          how the solver worked, and what did not work
science.md         biological interpretation, figures and references
network.csv        the final mapping (columns: BANC 626, FAFB 783, MCNS 0.9 root IDs)
assets/figures/    fig1 network graph (radial layout), fig2 sample neurons as Codex 3D meshes
assets/swatches/   color keys for the cell classes used in the figures
```

The column names in `network.csv` end in `_edge_list` but each row is one neuron: the IDs of the
matched neuron in BANC, FAFB and MCNS.

## Reproducing

The solver code is not in this repo; it holds the submission and write-up only. To rebuild the
result from the description above:

1. Load the BANC, FAFB and MCNS edge lists (from [FlyWire Codex](https://codex.flywire.ai)) as
   directed, unweighted graphs.
2. Compute a directed k-hop WL color plus in/out-degree for every neuron, and take colors that
   are rare in all three graphs as seeds.
3. Grow a common connected induced subgraph from each seed with a deterministic minimum-degree
   walk, adding a node only if weak connectivity holds and the induced edges match in all three.
4. Run deterministic-repair ILS with a 2% kick, warm-started from the best motif, across
   parallel workers that share their best solutions.
5. Verify the final mapping by re-deriving the induced edges in each graph and checking
   isomorphism and single-component connectivity.

To check `network.csv` itself, map each row's three IDs onto one another, take the induced
subgraph of each connectome on its column, and confirm the three edge sets agree under that
mapping and form one weakly connected component.

## Data and license

Connectome data and the Codex mesh renders in figure 2 come from
[FlyWire Codex](https://codex.flywire.ai) and the BANC, FAFB and MCNS projects, under their own
terms. The write-up and mapping are released under the MIT License; see [LICENSE](LICENSE).
