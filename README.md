# MootCrew

Multi-agent AI debate crew powered by [CrewAI](https://crewai.com). Given a motion, one agent argues **for**, the same agent argues **against**, and a judge agent reviews both sides and declares a winner — based purely on the strength of the arguments.

## Features

- **Two-agent debate flow** — a debater proposes, then opposes the same motion
- **Impartial judge** — a separate agent evaluates both arguments and picks the more convincing side
- **YAML-driven configuration** — agents and tasks are defined in `debate/src/debate/config/`
- **Groq + Llama 3.3** — fast inference via Groq's hosted `llama-3.3-70b-versatile` model
- **Saved outputs** — each task writes its result to `debate/output/` as Markdown

## How It Works

```mermaid
flowchart LR
    A[Motion input] --> B[Propose task]
    B --> C[Oppose task]
    C --> D[Decide task]
    B --> E[output/propose.md]
    C --> F[output/oppose.md]
    D --> G[output/decide.md]
```

| Agent   | Role    | Tasks                          |
|---------|---------|--------------------------------|
| Debater | Argues for and against a motion | `propose`, `oppose` |
| Judge   | Evaluates both sides impartially | `decide`            |

Tasks run **sequentially**: the judge sees the full context from the propose and oppose steps before rendering a verdict.

## Tech Stack

- [CrewAI](https://docs.crewai.com) `1.14.7`
- [LiteLLM](https://docs.litellm.ai) (Groq provider routing)
- [uv](https://docs.astral.sh/uv/) for dependency management
- Python `>=3.10, <3.14`

## Project Structure

```
MootCrew/
├── debate/                          # CrewAI project root
│   ├── src/debate/
│   │   ├── main.py                  # Entry point & debate motion input
│   │   ├── crew.py                  # Agents, tasks, and crew assembly
│   │   └── config/
│   │       ├── agents.yaml          # Debater & judge definitions
│   │       └── tasks.yaml           # Propose, oppose, decide tasks
│   ├── output/                      # Generated debate outputs (created at runtime)
│   ├── .env                         # API keys (not committed)
│   └── pyproject.toml
├── LICENSE
└── README.md
```

## Prerequisites

1. **Python 3.10–3.13** — verify with `python --version`
2. **uv** — install with `pip install uv` or see [uv installation docs](https://docs.astral.sh/uv/getting-started/installation/)
3. **CrewAI CLI** — install with:
   ```bash
   uv tool install crewai
   ```
   If `crewai` is not found, run `uv tool update-shell` and restart your terminal.
4. **Groq API key** — create one at [console.groq.com](https://console.groq.com)

## Installation

Clone the repository and scaffold dependencies from the `debate` directory:

```bash
git clone https://github.com/ssarthak0/MootCrew.git
cd MootCrew/debate
```

Install project dependencies:

```bash
crewai install
```

Install LiteLLM separately (required for Groq; the `crewai[litellm]` extra has a known resolver conflict on CrewAI 1.14.7):

```bash
uv pip install "litellm>=1.84.0"
```

## Environment Setup

Create a `.env` file inside `debate/`:

```env
MODEL=groq/llama-3.3-70b-versatile
GROQ_API_KEY=gsk_your_groq_api_key_here
```

| Variable        | Description                                      |
|-----------------|--------------------------------------------------|
| `GROQ_API_KEY`  | Your Groq API key                                |
| `MODEL`         | LLM identifier (must match `agents.yaml`)        |

> **Note:** Do not commit `.env`. It is listed in `.gitignore`.

## Running the Project

From the `debate/` directory:

```bash
crewai run
```

This runs the default motion defined in `src/debate/main.py`:

> *"There needs to be strict laws to regulate LLMs"*

The final verdict is printed to the terminal. Task outputs are also saved to:

- `debate/output/propose.md` — argument in favor
- `debate/output/oppose.md` — argument against
- `debate/output/decide.md` — judge's decision and reasoning

### Change the Motion

Edit the `inputs` dict in `debate/src/debate/main.py`:

```python
inputs = {
    'motion': 'Your custom debate motion here',
}
```

Then run `crewai run` again.

## Customization

| File | What to change |
|------|----------------|
| `src/debate/config/agents.yaml` | Agent roles, goals, backstories, and LLM model |
| `src/debate/config/tasks.yaml` | Task descriptions, expected outputs, output files |
| `src/debate/crew.py` | Crew process, tools, or additional agents |
| `src/debate/main.py` | Runtime inputs (e.g. the motion) |

### Switch LLM Provider

Update the `llm` field in `agents.yaml` and the corresponding API key in `.env`. For non-Anthropic providers routed through LiteLLM, the workaround in `main.py` prevents unsupported `cache_breakpoint` fields from being sent to the API.

Supported native CrewAI providers (no LiteLLM required): OpenAI, Anthropic, Google Gemini, Azure, Bedrock, and others — see [CrewAI LLM connections](https://docs.crewai.com/en/learn/llm-connections).

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `crewai` command not found | Run `uv tool install crewai`, then `uv tool update-shell` |
| `LiteLLM fallback package is not installed` | Run `uv pip install "litellm>=1.84.0"` |
| `uv add "crewai[litellm]"` fails | Use the direct LiteLLM install above instead |
| `cache_breakpoint is unsupported` (Groq) | Already patched in `main.py`; ensure you run from the latest code |
| `model_decommissioned` | Use `groq/llama-3.3-70b-versatile` (not `llama-3.1-70b-versatile`) |
| `Invalid API Key` | Confirm `GROQ_API_KEY` in `.env` is a valid Groq key (`gsk_...`) |
| Emoji / `charmap` warnings on Windows | Harmless console encoding noise; execution is unaffected |

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for the full text.

```
MIT License

Copyright (c) 2026 ssarthak0

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
