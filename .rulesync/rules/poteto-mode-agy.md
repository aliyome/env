---
targets: ["antigravity-cli"]
description: "When calling `/poteto-mode`, simulating poteto-mode for antigravity-cli"
antigravity:
  trigger: "always_on"
  description: "When calling `/poteto-mode`, simulating poteto-mode for antigravity-cli"
---

# pstack in Antigravity CLI

pstack skills use Cursor names. In Antigravity CLI (`agy`), read this file once per session, then map each Cursor name in a skill with the tables below. `<pstack>` means the folder that holds `skills/` and `docs/`. If a Cursor field has no row, drop it and say so. Never pass a field or value the tool schema rejects.

## Tools

| Cursor | Antigravity CLI (`agy`) |
| --- | --- |
| `Task` | `invoke_subagent` |
| `AskQuestion` | `ask_question`. Requires `questions: [{ question, options, is_multi_select? }]` with unnumbered `options`, no `"Other"` option (the UI adds both), and the recommended answer first prefixed with `(Recommended)`. Ask trivial yes/no questions in plain text. In `-p` / `--print` non-interactive mode (or if unavailable), ask in plain text. |
| Open a todolist, or copy steps into the todolist tool | `update_steps` (`steps: [{ title, status }]`, at most 12 items; replaces the previous list). Valid `status` values are `pending`, `in_progress`, `done`, `skipped`, `failed`. If the session does not offer it, keep the list in your reply and update it at each phase. |
| Run another pstack skill (`/name` or "the **name** skill") | `read_file` `<pstack>/skills/<name>/SKILL.md` and follow it. Antigravity CLI has no `Skill` tool; skills are activated progressively by reading `SKILL.md`. When you tell the user to type it, write `/<name>`. |
| `Grep`, `Glob` | `run_command` with `rg` or `find` / `fd`. Antigravity CLI has no dedicated `Grep` or `Glob` tool. |
| `Read`, `Write`, `Edit`, `Shell` / `Bash` | `read_file`, `write_file`, `edit_file`, `run_command`. |

## Subagent fields

`invoke_subagent` accepts only `TypeName` (required), `Role` (required, a 2–5 word job-title-like description such as `"Codebase Researcher"`), `Prompt` (required), `Model` (optional), and `Workspace` (optional). Always supply a clear `Role` even though Cursor has no equivalent field.

| Cursor | Antigravity CLI (`agy`) |
| --- | --- |
| `subagent_type: generalPurpose` | `TypeName: "self"` (inherits parent tools, system prompt, model, and MCP servers). |
| `poteto-agent`, `comment-sicko` | `TypeName: "poteto-agent"`, `TypeName: "comment-sicko"` (exact `name` from `~/.gemini/config/agents/<name>.md` or `.agents/agents/<name>.md`; check `<subagents>` or `agy agents`). If not installed on disk, define it for the session with `define_subagent` (`Name`, `Description`, `SystemPrompt`, plus optional `EnableWriteTools`, `EnableMCPTools`, `EnableSubagentTools`). |
| The `model:` line in `poteto-agent`'s file | It holds a Cursor slug. `invoke_subagent` only accepts `Model` values `"inherit"`, `"flash_lite"`, `"flash"`, or `"pro"`. Never pass a Cursor slug (or a raw `agy models` slug) to `Model`; map it with the Models table so no invalid slug reaches the tool schema. |
| `readonly: true` | `TypeName: "research"` (built-in read-only sandbox with no network access). If the worker needs network-enabled read-only commands (such as `gh`) or a custom persona, use `TypeName: "self"` (or `define_subagent` with `EnableWriteTools: false`), tell it in `Prompt` not to edit files, and check `git status` afterward. |
| `readonly: false` | `TypeName: "self"`. It inherits the session's write tools and MCP servers. |
| `environment: "cloud"` | `Workspace: "share"` (git worktree equivalent sharing the parent repository without duplicating storage) or `Workspace: "branch"` (fully isolated branched/cloned workspace). Name the branch or commit to check out in `Prompt`. |
| `environment: "local"` | Omit `Workspace` (defaults to `"inherit"`). |
| `cloud_base_branch: <b>` | Tell the worker in `Prompt` to check out `<b>` first. |
| `run_in_background: true` | Omit. `invoke_subagent` runs in the background by default and notifies you when it completes or needs guidance; do not poll. Use `manage_subagents` (`Action: "list" \| "kill" \| "kill_all"`) to inspect or terminate active direct subagents. |
| `resume` | If the subagent is still active (`manage_subagents` with `Action: "list"`), call `send_message` with its `conversationId` as `Recipient`. Otherwise (or if messaging a finished subagent fails), spawn a new subagent with `invoke_subagent` and paste the earlier result into `Prompt`. |
| `file_attachments` | List the paths in `Prompt`. |

## Models

`invoke_subagent` takes only a four-tier `Model` enum (`"inherit"`, `"flash_lite"`, `"flash"`, `"pro"`) and has **no `effort` parameter**. Full model slugs from `agy models` and `--effort` apply only to CLI session startup, not `invoke_subagent`.

| Cursor | Antigravity CLI (`agy`) |
| --- | --- |
| High-tier reasoning slugs (such as `claude-opus-5-5-xhigh[-fast]`, `claude-opus-5-5-high[-fast]`, `gemini-4-neon-xhigh`) | `Model: "pro"` (or `"inherit"` when the parent session already runs a top-tier model and you want to preserve its exact model and effort). Drop `-fast` and effort tokens. |
| Mid-tier slugs (such as `claude-fable-5-2-high`, `claude-sonnet-*`, `gemini-4-carbon-*`) | `Model: "flash"`. |
| Lightweight or high-volume slugs (such as `claude-haiku-*`, `*-low`) | `Model: "flash_lite"`. |
| `auto` or `inherit-parent` | `Model: "inherit"` (or omit `Model`). |
| Any raw Cursor or `agy models` slug | Never pass raw to `invoke_subagent`. Map it to `"pro"`, `"flash"`, `"flash_lite"`, or `"inherit"`, and say so. |
| The `pstack-models.mdc` rule, `~/.cursor/rules/pstack-models.mdc` | `~/.gemini/antigravity-cli/skills/pstack-mod-agy/SKILL.md`. |
| A role value (`pro`, `flash`, `flash_lite`, `inherit`) | Pass directly as `Model` to `invoke_subagent`. If a role line holds a `<model> <effort>` pair from another harness, map it to one of the four tiers and drop the effort token. |

## setup-pstack

Antigravity CLI discovers global rule files under `~/.gemini/config/rules/`, so `setup-pstack` writes its rule there. Follow its steps with these changes:

- Detect. The detected subagent models are the `Model` enum values listed in `invoke_subagent`'s schema: `pro`, `flash`, `flash_lite`, and `inherit`. There is no per-subagent `effort` field. Do not write raw `agy models` slugs (such as `gemini-4-neon-xhigh` or `claude-opus-5-5-high`) into role lines, because `invoke_subagent` rejects them. (If the user asks which session-level models exist, run `agy models`.)
- Defaults. Map each default slug to a valid `invoke_subagent` tier: `claude-opus-5-5-xhigh-fast` is `pro` (or `inherit`), `claude-opus-5-5-high-fast` is `pro`, `claude-fable-5-2-high` is `flash`, and `gemini-4-neon-xhigh` is `inherit`. When adjusting for budget, step tiers down (`pro` → `flash` → `flash_lite`) rather than lowering an effort token.
- Write. Write `~/.gemini/antigravity-cli/skills/pstack-mod-agy/SKILL.md` with the comment lines, the `# budget` line, and one line per role from step 5. Overwrite the whole file and keep it concise (well within the 24 KB / 20,000-token rules budget). Never put the role lines in `AGENTS.md` or `GEMINI.md`.

## Paths

| Cursor | Antigravity CLI (`agy`) |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | Workspace: `.agents/skills/` (also `.agent/`, `_agents/`, `_agent/`, discovered walking up from CWD to repo root). Global: `~/.gemini/config/skills/` (also `~/.gemini/antigravity-cli/skills/` and `~/.agents/skills/`). Workspace overrides global. |
| `~/.cursor/plugins/`, `.cursor-plugin/plugin.json` | `~/.gemini/config/plugins/` (workspace: `.agents/plugins/`), manifest `plugin.json` (also `.antigravity-plugin/plugin.json` or `.gemini-plugin/plugin.json`; native plugins must place `hooks.json` at the plugin root). |
| `.cursor/agents/`, `~/.cursor/agents/` | `.agents/agents/`, `~/.gemini/config/agents/`. |
| `.cursor/rules/*.mdc`, always-applied rules | `AGENTS.md` or `GEMINI.md` (hierarchical from CWD to repo root; no frontmatter, always active), or `.agents/rules/*.md` / `~/.gemini/config/rules/*.md`. Antigravity CLI never reads `.mdc` files. The model rule is the exception; see Models. |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | `<pstack>/<path>` when that file exists. Read the local copy with `read_file` and never fetch it. Give the user the URL when they need a link. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | Conversation storage lives `~/.gemini/antigravity-cli/brain/<slug>/.system_generated/logs/transcript_full.jsonl` with metadata in `~/.gemini/antigravity-cli/conversation_summaries.db` and artifacts in `~/.gemini/antigravity-cli/brain/`. Inspect conversations via `agy conversations list` or the local `ConversationService` (`GetConversation` / `ListConversations` using `$ANTIGRAVITY_LS_ADDRESS`, `$ANTIGRAVITY_CSRF_TOKEN`, and `$ANTIGRAVITY_CONVERSATION_ID`; see `builtin/skills/conversations/SKILL.md`). |

## Cursor-only features

Antigravity CLI has no Cursor Automations, Bugbot, Cursor cloud agents, or built-in PR tool. When a step needs one, put one line in your reply, `Skipped in Antigravity CLI: <step>. <reason>.`, then go on to the next step. Do not stop, ask, or retry. When a later step needs what the skipped step made, such as a URL or a key, leave a placeholder and name it in the line.

| Cursor | Antigravity CLI (`agy`) |
| --- | --- |
| Cursor Automations: routines, `update_state` routine calls, `api2.cursor.sh/automations` webhooks, routine wakes, and `SendToUser` secret requests | Skip with the line. (`agy`'s local `schedule` and `run_workflow` tools are not Cursor Automations.) |
| Bugbot | Bugbot comments on a GitHub PR are ordinary review threads, so triage them with the forge command that the step gives. Skip a step that starts, waits for, or configures Bugbot when the PR has no Bugbot check or comment. |
| Cursor cloud agents | `environment: "cloud"` maps to `Workspace: "share"` (or `"branch"`), as in Subagent fields. Skip a step that needs Cursor's cloud agent itself, such as its dashboard status or cloud VM. (`--remote-agent` is a CLI startup flag, not a per-subagent parameter.) |
| A built-in PR tool | Use the forge command that the step gives, such as `gh pr create`. That is not a skip, so write no line. |
