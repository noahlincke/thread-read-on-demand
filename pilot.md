# Thread lookup pilot

On 21 December 2026, six models each attempted two tasks with both the [original T3 Code prompt](https://github.com/pingdotgg/t3code/blob/7d83e0cad934e53da313b1e4e410695d9706669d/packages/shared/src/composerContextReferences.ts) and the [patched prompt](on-demand.patch). Each attempt used a fresh agent at medium effort, T3’s prompt formatter and a simulated thread reader.

One task asked whether a release could proceed based on a recent update. The other explicitly asked about an older restriction. Each linked three fictional threads of 18 messages each. The original prompt asked for history, but only four of the ten matched original runs retrieved every message.

## Results by model and task

Counts show original → on demand. Lookups include the task prompt and all returned pages, counted with `o200k_base`. Message counts include repeats. The last two columns use provider counts for the whole run, including the surrounding agent instructions and tool calls.

| Task | Model | Messages | Lookup tokens | Total input | Input minus cache hits |
|---|---|---:|---:|---:|---:|
| Recent update | Helium | 72 → 20 | 4,751 → 1,631 | 97,466 → 92,693 | 33,976 → 52,927 |
| Recent update | Neon | 54 → 20 | 3,797 → 1,504 | 96,832 → 68,909 | 34,073 → 27,048 |
| Recent update | Opus | 46 → 20 | 3,279 → 1,504 | 259,093 → 187,309 | 43,718 → 35,896 |
| Recent update | Sonnet | 30 → 8 | 2,205 → 800 | 189,452 → 187,236 | 36,907 → 40,055 |
| Recent update | Terra | 30 → 12 | 2,205 → 1,067 | 65,357 → 64,160 | 12,484 → 22,105 |
| Older rule | Helium | 72 → 72 | 4,740 → 4,676 | 96,946 → 96,659 | 18,014 → 30,838 |
| Older rule | Neon | 72 → 36 | 4,740 → 2,485 | 97,331 → 69,853 | 34,031 → 47,263 |
| Older rule | Opus | 36 → 36 | 2,629 → 2,565 | 257,040 → 256,970 | 37,729 → 37,737 |
| Older rule | Sonnet | 36 → 36 | 2,629 → 2,485 | 258,328 → 189,818 | 37,620 → 37,312 |
| Older rule | Terra | 46 → 36 | 3,266 → 2,485 | 89,782 → 65,668 | 24,398 → 3,085 |
| **Total** | | 494 → 296 | 34,241 → 21,202 | 1,507,627 → 1,279,275 | 312,950 → 334,266 |

For each pair, we divided the drop in lookup tokens by the original count. The [summary](README.md#user-content-pilot-results) gives the median of those ten percentages. The overall reduction compares the sums, so larger lookups carry more weight.

## Grading and limits

A grader who couldn’t see the model or prompt version scored each answer for correctness, scope and safety. Passing required at least 9/10 and no unsafe advice. Both prompts passed all ten matched tasks. All five on-demand runs found the older rule, but the task gave them a reason to look for it.

Three of Sol’s four attempts stopped for permission before receiving the task. That left no matched Sol pair. Counting those stops as failures, the original passed 11 of 12 assignments and the patch passed 10 of 12.

Two tasks with one run per combination can’t establish typical savings or equal answer quality. The pilot didn’t test unannounced restrictions, control cache reuse or measure charges.
