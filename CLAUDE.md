# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A multi-agent AI system built with **CrewAI** that generates podcast scripts (and optionally audio) on any given topic. Three agents run sequentially: Researcher → Reporting Analyst → Scriptwriter. The scriptwriter produces a two-host dialogue (Joe & Jane) and can synthesize it into a WAV file via Google Gemini's TTS API.

## Commands

This project uses [UV](https://docs.astral.sh/uv/) for dependency management and [CrewAI CLI](https://docs.crewai.com/concepts/cli) as the runner.

```bash
# Install dependencies
crewai install

# Run the full pipeline (default topic: "AI LLMs")
crewai run

# Train the crew for N iterations and save state
crewai run train <n_iterations> <output_filename>

# Replay execution from a specific task checkpoint
crewai run replay <task_id>

# Test crew output over N iterations evaluated by a given LLM
crewai run test <n_iterations> <eval_llm>
```

There are no automated tests in this repository.

## Required Environment Variables

Create a `.env` file at the project root:

```
MODEL=gpt-4.1-mini-2025-04-14
OPENAI_API_KEY=...
GEMINI_API_KEY=...      # or GOOGLE_API_KEY — both are checked
SERPER_API_KEY=...
```

## Architecture

### Data Flow

```
main.py::run()
  └─ PodcasterCrew.crew().kickoff(inputs={topic, current_month, current_year})
       ├─ Task 1: research_task   (researcher agent + SerperDevTool)
       ├─ Task 2: reporting_task  (reporting_analyst agent + FileWriterTool)
       │    └─ writes outputs/report-YYYYMMDD-HHMMSS.md
       └─ Task 3: scripting_task  (scriptwriter agent + FileWriterTool + gemini_voice_tool)
            ├─ writes outputs/script-YYYYMMDD-HHMMSS.md
            └─ writes outputs/podcast-YYYYMMDD-HHMMSS.wav
```

### Key Files

| File | Role |
|------|------|
| `src/podcaster/crew.py` | Crew class with `@agent`, `@task`, `@crew` decorators; wires agents/tasks/tools together |
| `src/podcaster/config/agents.yaml` | Agent `role`, `goal`, and `backstory` — edit here to change agent behaviour |
| `src/podcaster/config/tasks.yaml` | Task `description` and `expected_output` — controls what each agent produces |
| `src/podcaster/tools/custom_tool.py` | Instantiates shared tools (`search_tool`, `file_writer_tool`, `file_read_tool`) and defines `gemini_voice_tool` |
| `src/podcaster/main.py` | CLI entry points (`run`, `train`, `replay`, `test`) and default inputs |

### CrewAI Patterns Used

- **`@CrewBase` + YAML configs**: Agent/task properties live in `config/agents.yaml` and `config/tasks.yaml`, referenced by the decorated methods in `crew.py`.
- **`@before_kickoff` hook**: `_ensure_outputs_dir()` creates the `outputs/` directory before any task runs.
- **`Process.sequential`**: Tasks execute strictly in order; each task's output is available to the next.
- **Template variables**: `{topic}`, `{current_month}`, `{current_year}` are interpolated into agent/task YAML at runtime via the `inputs` dict passed to `kickoff()`.

### Audio Generation

`gemini_voice_tool` calls `google.genai` with a multi-speaker TTS config:
- **Joe** → voice `Kore`
- **Jane** → voice `Puck`

The script **must** use exactly `"Joe"` and `"Jane"` as speaker labels for the voice tool to assign voices correctly. Audio is decoded from base64 PCM chunks and written as a 24 kHz mono WAV file.

## Changing Behaviour

- **Topic**: Pass a different `topic` string in `main.py::run()` inputs, or modify the default there.
- **Agent personalities**: Edit `config/agents.yaml` (no Python changes needed).
- **Task output format**: Edit `config/tasks.yaml` `expected_output` fields.
- **Add a tool to an agent**: Import/instantiate it in `tools/custom_tool.py`, then add it to the relevant agent's `tools=[]` list in `crew.py`.
- **Switch to hierarchical execution**: Change `Process.sequential` → `Process.hierarchical` in `crew.py` and add a `manager_llm`.
