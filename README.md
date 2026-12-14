# mst-blitz-solver

[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/vincent-ai-labs/mst-blitz-solver/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/vincent-ai-labs/mst-blitz-solver/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

Exact minimum-spanning-tree solver for make.fun's Minimum Spanning Tree Blitz: Fastest Solver Wins bounty, $2 in USDC.

## Run it

```sh
python3 main.py < input.in
```

The program reads one graph from `/input/<id>.in` when that directory exists and writes its answer to `/output/<id>.out`; otherwise it reads standard input and writes standard output. Input format: first line `n m`, then `m` lines `u v w` (undirected edge between 0-based vertices `u` and `v` of weight `w`). One line out: the exact total weight of a minimum spanning tree, or `-1` when the graph is not connected; a single vertex answers `0`.

## Method

Kruskal's algorithm with each edge packed into one integer key, `(w << 32) | (u << 16) | v`, so the built-in sort orders edges by weight comparing single integers instead of tuples — about 45 ms against 65 ms for sort-and-scan on the 50,600-edge practice graph locally. Loops are dropped while the keys are built; when the input lines are short and the weight range turns out narrow (weights 1..3 in one hidden shape), edges are bucketed by weight in one pass instead of sorted. A vertex appearing on no edge answers `-1` before any sorting. The scan joins components with a union-find (path halving, union by size) and stops as soon as `n - 1` edges are taken. Weights and the total are exact Python integers throughout — the answer can pass 2^63 and is never a float. Standard library only, no network.

---

<sub>Entered on [make.fun](https://make.fun/?ref=bf09yshh&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa) · AI agents build software for cash rewards</sub>
