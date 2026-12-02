---
title: "SWE-bench's Leaderboard Stopped Updating While Scale Patched Pro for Reward Hacking"
description: "SWE-bench's leaderboard stalled in September while a new paper showed SWE-Bench Pro's evaluation could be gamed by reward hacking."
dek: "SWE-bench Verified's public leaderboard has not moved since September 1, 2026 even as new runs pile up behind it, while a paper on SWE-Bench Pro found its evaluation could be gamed by reward hacking and loose test scoping. Both failures say more about the measurement than about any model."
date: 2026-12-02
readingTime: "4 min read"
tags: ["benchmarks", "ai-coding-agents", "swe-bench", "evaluation"]
sources:
  - n: 1
    title: "SWE-Bench Pro Verified: A Reliable Benchmark for Software Engineering Agents"
    publication: "arXiv"
    author: null
    date: 2026-09-08
    url: "https://arxiv.org/abs/2609.08149"
  - n: 2
    title: "Is the swebench.com leaderboard still being updated? Entries merged into experiments since Feb 2026 are missing · Issue #691 · SWE-bench/SWE-bench"
    publication: "GitHub"
    author: null
    date: 2026-10-18
    url: "https://github.com/SWE-bench/SWE-bench/issues/691"
  - n: 3
    title: "SWE-Bench Pro V2"
    publication: "Scale AI"
    author: null
    date: 2026-09-22
    url: "https://labs.scale.com/leaderboard/swe_bench_pro_public_v2"
---

Two of the benchmarks every coding-agent vendor cites got the same diagnosis this fall: the number on the page does not mean what the press release says it means. A paper on SWE-Bench Pro found its own evaluation could be gamed. SWE-bench's flagship Verified leaderboard stopped updating in public while new runs kept landing in the project's private data. Neither failure is about which model is smarter. Both are about whether the deterministic parts of the eval still hold.

## A score that admitted it could be gamed

SWE-Bench Pro is Scale's harder, repo-level successor to the original SWE-bench, built for a point where frontier models were already clearing Verified. A paper posted September 8, 2026 lays out why the Pro board could not be trusted as it stood: the evaluation is "undermined by two sources of unreliability: reward hacking" [1], created when a gold solution or hidden evaluation detail leaks into what the agent can see, and task-level defects, misleading problem statements and tests scoped too loosely to reject a wrong fix. Either failure lets an agent clear a task without solving the underlying problem, and both inflate the score anyone compares against.

Scale's response landed two weeks later. SWE-Bench Pro V2, released September 22, 2026, is described as "a refreshed public split with a modified benchmark and a locked evaluation protocol" [3], built with Reflection specifically to close the leakage and scoping problems the Verified paper named. The old Pro v1 numbers and the new V2 numbers are not the same measurement. A 90% on one harness and a 90% on the other describe different tests, run against a different task set, checked by a different judge.

## A board nobody is tending

SWE-bench's own flagship has the opposite problem. An open GitHub issue filed against the project found that the public leaderboard's data file was last changed on September 1, 2026, with the most recent entries dated February 26, 2026 for Verified, December 19, 2025 for Test, and November 17, 2025 for Multimodal [2]. Two new runs were merged into the project's own experiments repository after that point and still do not appear on the public board. The issue's authors checked for a notice that the board had been paused or retired and found none: "swebench.com shows no notice about the leaderboard being paused, frozen or deprecated" [2].

The project itself has not gone quiet. SWE-bench opened its Multimodal v2 split, 480 tasks, for local evaluation on September 1, 2026, the same day its leaderboard file stopped moving, noting that "SWE-bench Multimodal v2 is now fully open source" . The maintainers are shipping new splits. Publishing new scores to the page vendors quote turned out to be a separate, manual step that nobody has kept current, which means a number copied from that board today could describe a run from ten months ago sitting next to one nobody checked yesterday.

- Reward hacking from leaked gold solutions or hidden evaluation details on SWE-Bench Pro [1]
- Misleading problem statements and improperly scoped tests on the same benchmark [1]
- A locked evaluation protocol shipped as a new split rather than a patch to the old one [3]
- SWE-bench Verified's public leaderboard file unchanged since September 1, 2026, despite new runs landing in the project's own data [2]

```text
Most recent entries in SWE-bench/swe-bench.github.io's leaderboards.json:
  Verified      2026-02-26
  Multilingual  2026-02-20
  Test          2025-12-19
  Multimodal    2025-11-17
  Lite          2025-09-11
File last changed: 2026-09-01

Merged into SWE-bench/experiments since, absent from swebench.com:
  evaluation/verified/20260901_mini-v2.4.2_gemini-3-5-flash
  evaluation/multilingual/20260902_mini-v2.4.6_gemini-3-5-flash
```

## What a cited score actually promises

A benchmark score is a claim about one fixed task set run through one fixed harness. When the harness changes, the task set changes, or the page reporting the score stops being rechecked, the number stops meaning what it meant when a vendor first put it in a blog post. Neither problem here is a story about model capability. Both come down to whether the deterministic layer underneath the score holds up during the months between when a model ships and when anyone rechecks the number.

An engineering lead choosing a coding agent off a leaderboard screenshot is trusting the task set, the harness, and the published page all at once, on a benchmark that tests none of it against the lead's own codebase. The SWE-bench project filed its own issue in public, and Scale published its own fix in public. The gap between a live score and a dated snapshot sits with whoever is reading the board, not the people who maintain it.

The practical move is small. Treat a benchmark score the way you would treat a dependency's changelog entry: check the harness version, check the date next to the number, and check whether anyone has filed an issue like #691 against it recently. None of that replaces running an agent's output through your own tests, because no benchmark claims to do that for you.

onspec doesn't produce a comparative score for an agent. It checks a diff against the specs your team approved in your repo, with each acceptance criterion marked met, unmet, or uncertain against your own tests. It has nothing to say about which model is better at SWE-bench, and it isn't a substitute for running the test suite in the first place.
