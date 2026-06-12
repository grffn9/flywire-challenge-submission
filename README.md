# FlyWire Challenge: Largest Common Connected Induced Subgraph

**Network Size:** *N* = 10,672 Neurons  
**Datasets:** BANC, FAFB, MCNS  

---

## Technical Strategy

The Maximum Common Induced Subgraph (MCIS) problem over three directed graphs is NP-hard. To tackle this, I utilized an **anytime search** algorithm, where a valid, independently verified solution is held in memory and only replaced when an improved one is found. This ensures that a valid motif is submittable at any arbitrary stopping point.

* **Selecting the Graph Triple:** I profiled all five available connectomes and executed an ID-overlap test. The MAOL dataset shares 99.9% of its neuron IDs with MCNS because it represents a sub-volume of the exact same male specimen. Consequently, triples containing both would not be truly distinct. BANC and FAFB share zero common IDs and exhibit the closest edge densities, making the triple **{BANC, FAFB, MCNS}** the most robust, distinct-specimen option.
* **Seeding via Rare Structural Signatures:** Every neuron is assigned a directed *k*-hop Weisfeiler-Lehman (WL) color combined with its in- and out-degree. The search anchors exclusively on colors that appear rarely across all three graphs simultaneously. This leverages the WL graph-isomorphism heuristic to drastically lower the branching factor during expansion.
* **Independent Verification Pipeline:** Candidates are only appended to the solution if they preserve structural connectivity and maintain identical induced edge sets across all three graphs. A decoupled verifier re-derives the induced edges from scratch to check mutual isomorphism and single-component connectivity. No reported *N* is accepted without this independent confirmation.

---

## A Note on Connectivity

Because the challenge instructions initially left connectivity constraints open-ended, I looked at each variant:

| Motif Variant | Definition / Structural Behavior | Maximum Size (*N*) Attained |
| :--- | :--- | :--- |
| **Strongly Connected** | Highly recurrent circuits; every node can reach every other node. | ~100–200 nodes (Stalled by hub-and-pendant star anomalies) |
| **Two-Partner Variant** | Intermediate constraint requiring every node to have at least two distinct partners. | Intermediate scale |
| **Weakly Connected** | Directed strands and components where connectivity is tracked ignoring edge direction. | **10,672 nodes** (Validated target) |

Initially, what looked like a promising, massive strongly connected motif turned out to be a classic "hub-and-pendants" star graph rather than a genuine, recurrent biological circuit. A clarification email from the FlyWire team later confirmed that the target graph should be **weakly connected**. Final optimization efforts were shifted entirely toward maximizing weakly connected *N*.

---

## Chronological Progression of Approaches

### 1. McSplit-Style Branch-and-Bound
My initial matcher, seeded by rare WL colors, grew a connected strand to *N* = 6,386 before hitting a computational plateau. In strongly connected mode, it reached only *N* = 108 within 24 hours, averaging tens of millions of dead-end visits per seed due to the lack of an effective upper bound. Exhaustive search proved completely intractable at this scale.

### 2. Randomized-Restart Greedy Search
Swapping the heavy branch-and-bound machinery for cheap, randomized greedy dives hit the same ~105-node bottleneck in just two minutes instead of a full day, confirming that the prior approach was thrashing. Introducing parallel restarts pushed the weak strand to *N* = 7,325 and the strong motif to *N* = 202. For the weak strand, a deterministic minimum-degree walk consistently outperformed pure randomization, generating shorter, bushier, and more resilient motifs.

### 3. Iterated Local Search (ILS)
To escape greedy local plateaus, I implemented a perturb-and-repair cycle: remove a small fraction of nodes, isolate the largest remaining valid component, and regrow. This phase exposed a major structural illusion: the strong "*N* = 229" solution consisted of 86% pendant nodes hanging off a single central hub (a reciprocal star rather than a functional circuit). Implementing a stricter recurrent mode that explicitly forbids hub-stars dropped the true recurrent core down to ~95 nodes, demonstrating that genuine recurrent circuits conserved across three distinct animals are remarkably rare.

### 4. Deterministic-Repair ILS (The Winning Method)
Integrating a *deterministic* greedy regrowth mechanism inside each ILS cycle finally broke through the weak connectivity ceiling of 7,325:

$$\text{7,325} \rightarrow \text{8,459} \rightarrow \text{9,436 (and continuing to climb)}$$

The perturbation size emerged as the critical hyperparameter. A gentle kick (removing ~2% of nodes) keeps the backbone of the strand intact, enabling fast cycles and highly productive reroutes. Larger kicks fragment the underlying tree structure and stall progression entirely. A parameter sweep confirmed that a drop rate of 0.02 performed best: a 12-minute window yielded +977 nodes at 0.02, compared to a meager +19 at 0.10 and 0 at 0.15.

### 5. Final Distributed Parallel Run
A cooperative, long-horizon run was warm-started using the best saved motif. Multiple parallel workers utilized the 2% gentle-kick perturbation strategy while dynamically sharing their best-found motifs. This optimization run ultimately pushed the final node count to ***N* = 10,672**.

---

## Underlying Assumptions

* ***N* represents a strict lower bound:** This number would continue to scale upward given more compute time. The architecture prevents regression because candidate subgraphs must pass independent verification before acceptance.
* **Single connected circuit topology:** *N* strictly counts a single, weakly connected motif with no isolated nodes, no edgeless sets, and no disjoint tiling of independent neural columns.
* **Triple Validity:** The chosen triple—{BANC, FAFB, MCNS}—remains structural bedrock, twice re-confirmed via comparative graph profiling as the largest available combination of distinct-specimen connectomes.

---

## Reproducing the Results

1. **Load Edge Lists:** Parse the three edge lists (BANC, FAFB, MCNS) as directed, unweighted graphs.
2. **Generate Structural Signatures:** Compute a directed *k*-hop Weisfeiler-Lehman signature combined with local in/out-degree for every neuron. Isolate signatures that appear rarely across all three datasets to serve as seed anchors.
3. **Greedy Expansion:** Expand a common connected induced subgraph from each seed using a deterministic minimum-degree walk. Append a node if and only if it preserves weak connectivity and maintains identical induced edge sets across all three graphs.
4. **Metaheuristic Refinement:** Execute the deterministic-repair ILS pipeline:
    * Perturb the graph by removing ~2% of its nodes.
    * Isolate the largest remaining valid connected component.
    * Deterministically regrow the component and accept the mutation if it yields a net positive node increase.
    * Run this process warm-started from the best motif across parallel workers sharing state.
5. **Independent Validation:** Extract the final node mapping, re-derive the induced edges across all three original graphs, and explicitly verify mutual isomorphism and single-component connectivity.
