---
name: pstack-mod-opencode
description: pstack per-role model choices (overrides skill defaults)
targets: ["agentsskills"]
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit Task `model` and spawn `generalPurpose`). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: opencode-go/muse-ember-1.1
bug-fix: opencode-go/muse-ember-1.1
perf-issue: opencode-go/muse-ember-1.1
hillclimb: opencode-go/muse-ember-1.1
judgment and prose: opencode-go/muse-ember-1.1
arena runners: opencode-go/muse-ember-1.1, opencode-go/deepseek-v4.1-flash#max
arena cross-judge pool: opencode-go/muse-ember-1.1, opencode-go/deepseek-v4.1-flash#max
swarm workers: opencode-go/muse-ember-1.1
interrogate reviewers: opencode-go/muse-ember-1.1, opencode-go/deepseek-v4.1-flash#max
