# Fork notes

Personal fork of [chaseai-yt/council](https://github.com/chaseai-yt/council). Sync with `git fetch upstream && git merge upstream/main`. Each change below is a separate commit so merges stay small.

## Changes from upstream

| Area | Change |
|---|---|
| Removed | `claudex-loop`, `codex-review`, `codex-build`, `claudex-route` and `jury` aliases, `legacy/` and `skills/council/formats/`. They duplicate other skills and the `/codex:*` plugin commands. |
| Automatic guest | Codex, then Gemini, then Claude (upstream: Gemini first). |
| Project Codex config | A project `.codex/config.toml` is refused only when it declares `mcp_servers`, `plugins`, `marketplaces`, `hooks` or `notify`, enables the hooks feature, or cannot be parsed. Subagent-only configs pass. |
| Saved models and effort | `runner.py setup --seat-model SEAT=MODEL` and `--review-effort high\|xhigh\|inherit`. Reviews and inspections use the saved effort; Antigravity effort is carried in the model id, so the suffix is swapped. |
| House style | `setup --guest-preamble GLOB` (default: the installed Ponytail skill) is prepended to a guest's first prompt, because guests run without plugins and hooks. |
| Rule files | Review and inspection prompts list the repository's root `AGENTS.md`, `CLAUDE.md` and `GEMINI.md`. The brief guidance in `SKILL.md` asks the host to do the same for Ask rounds. |
| Regional Codex endpoint | Isolated Codex rounds keep the user's `openai_base_url`; without it a regional account gets a 401. |
| Loop files | Documented default is `~/.council/plans/ROOM/`, outside the checkout. |
| Docs | Sensitive-data rule, `grilling` and `domain-modeling` deferrals, and a description that leaves `/codex:*` commands to the plugin. |

## Install

Symlink the skill folder into each host's skills directory instead of using the plugin, so one `git pull` updates every host:

```sh
git clone git@github.com:srivasv/council.git ~/src/council
ln -s ../../src/council/skills/council ~/.claude/skills/council
ln -s ../../../council/skills/council ~/src/codex-home/agents/skills/council   # also read by Antigravity
```

## Per-machine setup

```sh
R=~/src/council/skills/council/scripts
python3 $R/ask.py --check --host claude
python3 $R/runner.py setup --host claude --default-guest codex --review-effort high \
  --build-connectors off --seat-model gemini=gemini-4-neon-medium
python3 $R/runner.py setup --host gemini --default-guest codex --review-effort high \
  --build-connectors off --seat-model gemini=gemini-4-neon-medium
python3 $R/runner.py setup --host codex --default-guest claude --review-effort high \
  --build-connectors off --seat-model gemini=gemini-4-neon-medium
```
