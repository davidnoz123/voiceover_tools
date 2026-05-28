# VS Code Voice Workstation Plugin — Project Brief

## Purpose

Build a **mode-based VS Code plugin** for local voice capture, transcription, and future voice-processing workflows.

The plugin should be designed around a mode architecture, but the first implementation must stay deliberately narrow.

The only concrete mode to implement or name at this stage is:

> **Listen & Transcribe**

All other possibilities should be discussed only in abstract terms as **future modes** or **additional modes**. Do not define, document, stub, or name specific future modes yet.

---

## First Success Condition

From a clean checkout of the git repo:

1. Open the repo in VS Code.
2. Build or run the extension development setup.
3. Copy/install the current extension build into the test VS Code environment if that is the chosen workflow.
4. Reload the VS Code instance or Extension Development Host.
5. Run the command:

   ```text
   Voice Workstation: Open
   ```

6. A VS Code panel opens.
7. Click:

   ```text
   Start Engine
   ```

8. The extension starts a local Python engine process.
9. The Python engine returns a health/status message.
10. Click:

   ```text
   Start Listening
   ```

11. Speak into the microphone.
12. Live transcription appears in the VS Code panel.
13. Click:

   ```text
   Stop Listening
   ```

14. Click:

   ```text
   Insert Transcript
   ```

15. The confirmed transcript is inserted into the active editor.

This is the first working milestone. Do not expand beyond it until this loop is reliable.

---

## Development Workflow

The project should live in a git repo.

The expected development loop is:

```text
edit extension / Python engine
↓
build extension if needed
↓
copy or install into the VS Code test environment
↓
reload VS Code or the Extension Development Host
↓
test Listen & Transcribe
↓
commit small working increments
```

The workflow should support frequent iteration. Reloading and retesting the VS Code instance should be treated as a normal part of development.

The extension should be easy for a VS Code agent to modify and retest repeatedly.

---

## Architectural Direction

Use a split architecture:

```text
VS Code extension
    ↓ JSON messages
Local Python engine
    ↓
Microphone / audio / transcription tools
```

The VS Code extension should handle:

- Commands
- Panel UI
- Starting/stopping the Python engine
- Displaying status
- Displaying partial/final transcripts
- Inserting transcript text into the active editor
- Mode orchestration

The Python engine should handle:

- Microphone capture
- Audio buffering
- Transcription
- Emitting partial and final transcript events
- Health checks
- Tool availability checks

Do not put heavy speech/audio processing directly inside the TypeScript extension.

---

## Communication Between Extension and Engine

Use JSON messages between the VS Code extension and the Python engine.

The preferred transport is:

```text
localhost WebSocket
```

This is preferred because live transcription is naturally event-based.

A stdio bridge may be used if it is simpler for the first pass, but the design should not prevent moving to WebSocket later.

Example extension-to-engine message:

```json
{
  "type": "start_listen_transcribe",
  "language": "en"
}
```

Example partial transcript event:

```json
{
  "type": "partial_transcript",
  "text": "this is a test of the"
}
```

Example final transcript event:

```json
{
  "type": "final_transcript",
  "text": "This is a test of the local transcription engine."
}
```

Example stop message:

```json
{
  "type": "stop_listening"
}
```

Example health response:

```json
{
  "type": "health",
  "ok": true,
  "engine": "python",
  "microphone": "available",
  "transcriber": "vosk"
}
```

---

## Mode-Based Design Constraint

The plugin should be mode-based internally.

However, only this concrete mode should exist at first:

```text
Listen & Transcribe
```

The code may include a small abstraction for current and future modes, but it must not create named placeholder modes.

Acceptable language:

```text
future modes
additional modes
mode-based architecture
mode contract
mode registry
```

Avoid language like:

```text
Take Audition Mode
Translation Mode
Caption Mode
Voice Notes Mode
Dictation Mode
```

Those may be discussed later, but they should not appear in the initial project implementation or documentation.

---

## First Mode: Listen & Transcribe

### User Experience

The VS Code panel should provide a simple UI:

```text
Voice Workstation

Status: Engine stopped / Engine running / Listening

[Start Engine]
[Start Listening]
[Stop Listening]
[Insert Transcript]
[Clear Transcript]
```

The transcript display should distinguish between:

```text
Partial transcript:
temporary text still being recognized

Final transcript:
confirmed text ready to insert
```

A simple display is enough. Do not overbuild the UI.

---

## Recommended Initial Tool Stack

The project should be prepared to use the following tools over time:

| Tool | Purpose |
|---|---|
| Vosk | First real-time local transcription backend |
| Whisper / faster-whisper | Higher-quality transcription backend later |
| Silero VAD | Voice activity detection |
| pysox / SoX | Audio trimming, pacing, normalisation, conversion |
| sounddevice | Python microphone capture |
| soundfile | WAV read/write |
| numpy | Audio buffers and level calculations |
| websockets | VS Code extension ↔ Python engine communication |
| ffmpeg | Useful fallback for conversion and future audio/video workflows |

For the first success condition, prefer the simplest working path:

```text
microphone
↓
sounddevice
↓
Vosk
↓
partial/final transcript events
↓
VS Code panel
```

Do not require Whisper, Silero, pysox, or ffmpeg to be working before the first successful Listen & Transcribe implementation.

---

## Why Vosk First

Vosk is a practical first backend because it supports offline speech recognition and streaming-style recognition.

For the first mode, the goal is low-friction real-time transcription, not perfect transcription quality.

Whisper or faster-whisper can be added after the extension/engine bridge is stable.

---

## Python Engine Requirements

The Python engine should be runnable independently from the VS Code extension.

For example:

```bash
python engine/main.py --health
python engine/main.py --listen-console
python engine/main.py --server
```

The standalone console test should prove that microphone capture and transcription work before involving VS Code.

The engine should provide:

- Health check
- Microphone check
- Model availability check
- Start listening
- Stop listening
- Partial transcript event
- Final transcript event
- Error event

Example error event:

```json
{
  "type": "error",
  "message": "No microphone input device was found."
}
```

---

## VS Code Extension Requirements

The extension should provide a command:

```text
Voice Workstation: Open
```

The command should open a webview panel.

The panel should be able to:

- Start the Python engine
- Show engine status
- Start listening
- Stop listening
- Display partial transcript text
- Display final transcript text
- Insert final transcript into the active editor
- Clear the displayed transcript

The extension should handle the Python engine being missing or failing to start.

Do not silently fail.

---

## Suggested Internal Interfaces

Keep interfaces small.

Example TypeScript-side event shape:

```ts
type EngineEvent =
    | { type: "health"; ok: boolean; engine: string; microphone?: string; transcriber?: string }
    | { type: "partial_transcript"; text: string }
    | { type: "final_transcript"; text: string }
    | { type: "error"; message: string };
```

Example TypeScript-side command shape:

```ts
type EngineCommand =
    | { type: "health_check" }
    | { type: "start_listen_transcribe"; language: string }
    | { type: "stop_listening" };
```

Example mode shape:

```ts
interface VoiceMode {
    id: string;
    label: string;
    start(): Promise<void>;
    stop(): Promise<void>;
    handleEngineEvent(event: EngineEvent): void;
}
```

Only instantiate one concrete mode:

```text
Listen & Transcribe
```

---

## Suggested Git Commit Milestones

Use small commits.

Suggested milestones:

### Commit 1: Extension shell

- Basic VS Code extension loads
- Command exists: `Voice Workstation: Open`
- Webview panel opens
- Static UI appears

### Commit 2: Python engine health check

- Minimal Python engine exists
- Engine can be run manually
- Extension can start engine
- Panel displays health response

### Commit 3: Console transcription proof

- Python engine can capture microphone
- Vosk transcription works in console
- Partial/final text appears in terminal

### Commit 4: Live transcript bridge

- Extension sends start/stop listening commands
- Python engine streams transcript events
- Panel displays transcript updates

### Commit 5: Insert transcript

- Final transcript can be inserted into the active editor
- Clear transcript button works
- Errors are displayed visibly

### Commit 6: Reload/copy development workflow

- Add scripts or notes for the copy/reload workflow
- Document how to rebuild and retest quickly

Do not implement additional concrete modes during these commits.

---

## Reload / Copy Workflow Notes

The project should support one or both of these approaches:

### Option A: Extension Development Host

Use VS Code's standard extension development workflow.

This is usually the easiest first approach.

### Option B: Copy Into Test Extension Location

Create a script that:

1. Builds the extension.
2. Copies the extension files into a test VS Code extension location.
3. Prompts the developer to reload VS Code.

The exact script can be decided later, once the basic extension runs.

Do not let the copy/reload workflow delay the first working transcription loop.

---

## Non-Goals for the First Pass

Do not implement these yet:

- Audio enhancement
- Take scoring
- Automatic best-take selection
- Translation
- Captions
- Timeline editing
- Video generation
- Named future modes
- Complex settings UI
- Cloud transcription
- Account login
- Sync
- Packaging for Marketplace

The first pass is only:

```text
mode-based VS Code plugin
+
Listen & Transcribe
+
local Python engine
+
real-time transcript display
+
insert transcript into editor
```

---

## Important Implementation Preference

Keep the design boring and testable.

Prefer:

```text
small working pieces
clear JSON messages
manual health checks
visible errors
standalone Python tests
simple webview UI
small commits
```

Avoid:

```text
large speculative architecture
complex UI framework
premature named modes
hard-coded absolute paths
silent failures
unnecessary packaging work
```

---

## Instructions for Claude / VS Code Agent

When working on this project:

1. Preserve the constraint that only **Listen & Transcribe** is named as a concrete mode.
2. Keep the plugin mode-based internally.
3. Make the smallest change that advances the first success condition.
4. Test the Python engine separately where possible.
5. Test the VS Code extension after each meaningful change.
6. Keep commits small and describe what was proven.
7. Do not introduce extra named modes.
8. Do not overbuild the UI.
9. Do not require every planned audio tool to work before the first success condition.
10. Keep failures visible and easy to diagnose.

---

## Final Summary

This project is a local, mode-based VS Code voice plugin.

The first implementation is:

```text
Listen & Transcribe
```

The first backend is:

```text
Python engine + sounddevice + Vosk
```

The first proof is:

```text
speak into microphone
↓
see live transcript in VS Code
↓
insert transcript into active editor
```

Everything else is future extensibility and should remain abstract until the first loop works reliably.
