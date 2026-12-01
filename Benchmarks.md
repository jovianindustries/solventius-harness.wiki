# Benchmarks

## Terminal-Bench 2.0: solv vs terminus-2 (2026-11-30)

[Terminal-Bench 2.0](https://www.tbench.ai) has 89 terminal tasks, each checked by a hidden test. It was run with
[Harbor](https://harborframework.com). The comparison is solv against **terminus-2**, Harbor's own reference agent,
both on the same model.

| | solv | terminus-2 |
|---|---|---|
| Score | **62.9 %** (95 % range 53.9–71.7 %) | **62.9 %** (95 % range 53.9–71.7 %) |
| Tasks where it did better | 18 | 19 |
| Trials that hit the task time limit | 13 | 32 |
| Model cost (list prices) | **$4.75** ($0.011 per trial) | $8.42 ($0.019 per trial) |

**Result:** the same score at about 56 % of the model cost. The difference is +0.0 points (95 % range −5.4 to +5.2),
so neither harness is better on this run.

All trials are public on Harbor Hub, so anyone can check them:
[solv](https://hub.harborframework.com/jobs/1df9e296-2ea8-4949-b030-90b059958e38) ·
[terminus-2](https://hub.harborframework.com/jobs/e6be61a8-2681-4e2b-afb7-957aaf21f9e1).

### Conditions

- Model: OpenAI `gpt-6-luna`, context 1,050,000 tokens, default thinking, the same for both harnesses.
- 5 attempts per task (`-k 5`), 4 at once, 445 trials per harness. Setup errors were retried (`-r 2`).
- Task time limits and resources unchanged.
- `filter-js-from-html` was not scored (the verifier ran out of time: solv 3 trials, terminus-2 1).
- solv ran inside each task container; terminus-2 ran in the Harbor process and typed into the container.
  The Harbor adapter is in [`source/bench/`](https://github.com/jovianindustries/solventius-harness/tree/main/source/bench) (published with the next release).

### Known issue

In one passing solv trial (`mteb-leaderboard__P7KzzSm`), `web_search` and `web_fetch` found and read the task's README in
the Terminal-Bench repository. Under the leaderboard rules that trial scores 0, which lowers solv's score by about
0.2 points. Future runs block the benchmark's own sites.

### Leaderboard

This run is not on the tbench.ai leaderboard: Terminal-Bench 2.0 submissions are closed while a new submission process
is prepared.
