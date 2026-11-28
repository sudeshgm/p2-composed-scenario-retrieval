# P2: Composed driving-scenario retrieval ("like this, but…")

**Status: killed.** Agent-judged precision on the mutation oracle was 87 %, below the 90 % stop rule. See [results/mutation_oracle/VERDICT.md](results/mutation_oracle/VERDICT.md) and [PLAN.md](PLAN.md).

Composed retrieval for spatio-temporal driving data: the query is a reference scenario segment plus modification text, and the target is scenarios that match a mutated program. Ground truth is executable. Take a RefAV program `P` (a composition of RefAV atomic functions over Argoverse 2 tracks), mutate one predicate to get `P'`, and execute both. Positives and negatives are then correct by construction, relative to the atomic-function oracle.

## Planned contributions

1. **CoScenario** benchmark: multi-answer ground truth, explicit and near-miss negatives, paraphrase sets, difficulty by mutation family (relational, directional, agent class, state, context, compositional) and by trajectory-visible vs appearance-only.
2. Method: training-free CLAY-style conditional similarity modulation over a scenario embedding (from P1), versus a trained fusion head and an MLLM reranker.
3. PinPoint-style measurements: false-positive rate, paraphrase variance, multi-reference queries.

**Baselines / controls:** text-only, reference-only, late fusion; ignore-reference, ignore-modification, random-modification controls.

**Metrics:** Recall@K / mAP over multi-answer sets, FP rate on explicit negatives, paraphrase variance, per-family breakdown.

**Data:** RefAV scenario-mining val annotations (AV2 sensor val, 150 logs) plus AV2 val maps and poses (no sensor data).

The 1,000-triplet file was moved out of git to the release asset at https://github.com/sudeshgm/p2-composed-scenario-retrieval/releases/tag/e-minus-1-results.
