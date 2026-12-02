---
name: unity-cli-conventions
description: Use when driving Unity with the `unity` CLI
allowed-tools:
  - Bash
---

# Unity CLI conventions

Supplements the `unity-cli` skill with rules for every automated `unity`
invocation. Where the two differ, follow these. For waiting on the Editor
(`--until-ready`, exit codes) and how `--project-path` matches, see `unity-cli`.

## Pass `-automated` when opening Unity

When Unity is launched by an agent rather than a person, pass `-automated` to
the Editor:

```bash
unity open "$P" --args -automated --until-ready
```

## Always pass `--project-path`

`unity-cli` asks for `--project-path` only when more than one Editor may be
running. Pass it **every time**, with the project's full path, to
Editor-driving commands — `unity command`, `status`, `recompile`, `job`, `mcp`,
`pipeline`, `close` — so a call never reaches the wrong Editor, whatever the
shell's cwd or however many Editors are open. Prefer the flag over
`UNITY_PROJECT_PATH`: `close` ignores the variable, and `unity-cli` disagrees
with itself on whether `recompile` reads it.

`unity commands --grep` cannot be pinned to one Editor. To search a project's
Pipeline commands, use `unity command --query <term> --project-path "$P"`.

## Codex: require escalation and `--wait`

In Codex, run every `unity` invocation with
`sandbox_permissions: "require_escalated"`. When opening Unity, use `--wait`
and keep that CLI session running; otherwise the Editor may exit when the
CLI command finishes. Use `--wait` instead of `--until-ready` (they conflict),
then check readiness from a separate CLI call:

```bash
unity open "$P" --args -automated --wait
unity status --until-ready --project-path "$P"
```
