# Thread Read on Demand

Mention a thread with `@` in T3 Code and the agent can look up just the part it needs. This unofficial patch suggests starting with the four most recent messages. The agent can skip the lookup, read further back or fetch the whole thread.

## Which should I use?

**For a quick lookup**, mention the thread and say what you need.

> Who’s testing the next build in @Release?

**For a review that depends on earlier decisions**, type `(read full history)` immediately after the thread chip.

> Check every requirement in @Design (read full history) against the latest update in @Release.

Here the agent is asked to read all of Design. It can look up just the relevant parts of Release. The request applies to this message only.

## Is it worth trying?

A quick status check can skip pages of old discussion. If an earlier decision could change the answer, ask for the full history.

In a small pilot, the prompt and retrieved pages together used **38% fewer tokens** with the patch. Both approaches passed all ten matched tests. The effect on cost is unknown.<sup>[\[1\]](#user-content-pilot-results "Pilot results and limitations")</sup>

## Install on the host

The machine that runs the agent prepares the prompt. If you connect to a background service, apply the patch there. Updating the desktop or phone app alone has no effect.

Use a clean checkout of [T3 Code v0.1.17](https://github.com/pingdotgg/t3code/tree/7d83e0cad934e53da313b1e4e410695d9706669d). Save [on-demand.patch](on-demand.patch) beside the checkout. From the checkout root, run

```sh
git apply --check ../on-demand.patch
git apply ../on-demand.patch
vp test run packages/shared/src/composerContextReferences.test.ts
```

Follow the [development guide](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/operations/00_development.md) to build and test the host with an isolated profile. Try the two examples above. The first prompt should suggest `"limit":4`. In the second, only Design should request a read from the beginning.

To uninstall from an otherwise unchanged checkout, run `git apply -R ../on-demand.patch` and rebuild the host.

[MIT license](LICENSE) · [T3 Code trademarks](https://github.com/pingdotgg/t3code/blob/v0.1.17/TRADEMARK.md) · Independent of T3 Tools, Inc.

<details>
<summary>[1] How much context did the patch save?</summary>

<a name="pilot-results"></a>

We compared five models on two fictional release questions. Each model answered each question once with T3’s original prompt and once with the patch. Each question linked three 18-message threads. We counted the prompt and every page the simulated reader returned, including repeats.

| Observed result | Fewer lookup tokens | What happened |
|---|---:|---|
| Best | 65.7% | Recent messages were enough. The original run read all 54 messages and reread 18. The patched run read 20. |
| Median | 49.6% | In the two middle pairs, one agent skipped a thread and a reread (47.6%). Another read four messages per thread instead of ten (51.6%). |
| Worst | 1.4% | Both runs fetched identical pages to check an older rule. The shorter prompt saved 64 tokens. |

Across all ten pairs, the total fell from **34,241 to 21,202 tokens**. The reduction was 60% for the recent update and 18% for the older rule.

**Did that lower costs?** We didn’t measure charges. Across the full runs, total input fell 15%, but fewer tokens came from cache. Input excluding cache hits rose 7% overall and increased in six of ten pairs.

[Paired counts, grading and limitations](pilot.md) · 21 December 2026

</details>
