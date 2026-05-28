# AGENTS.project.md — voiceover_tools

## Project Overview

Mode-based VS Code plugin for local voice capture, transcription, and future voice-processing workflows.
First implementation: **Listen & Transcribe** mode only. All other modes are future work — do not define,
stub, or name them until explicitly requested.

See `subprojects/vscode_voice_workstation_project_brief.md` for the full brief and first success condition.

## Development Style

**Phased.** Implement one phase at a time. Each phase must produce a minimal runnable proof before
moving to the next. The first phase is the Listen & Transcribe loop as described in the project brief.

## Repo Structure

```
voiceover_tools/
  AGENTS.project.md       ← this file
  AGENTS.md               ← auto-generated, DO NOT EDIT
  AGENTS.project.json     ← profile list
  update_agents.py        ← thin shim
  locals.txt.example
  .gitignore
  subprojects/
    vscode_voice_workstation_project_brief.md
```

## Required locals.txt Variables

| Variable | Purpose |
|---|---|
| `AGENT_STANDARDS_DIR` | Path to the `nielsoln_agent_standards` sibling repo |

## Notes

- The VS Code extension (TypeScript) and the Python engine are the two primary components.
- The Python engine should be kept alive across edit cycles (REPL pattern) where startup cost is significant.
- Do not expand scope beyond the first success condition until the Listen & Transcribe loop is reliable.
