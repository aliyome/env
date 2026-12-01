---
name: pstack-mod-agy
description: pstack per-role model choices (overrides skill defaults)
targets: ["antigravity-cli"]
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit Task `model` and spawn `generalPurpose`). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: inherit
bug-fix: inherit
perf-issue: inherit
hillclimb: inherit
judgment and prose: inherit
arena runners: pro, inherit
arena cross-judge pool: pro, inherit
swarm workers: inherit
interrogate reviewers: pro, inherit

