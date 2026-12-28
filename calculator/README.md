# AI Code Agent

A small command-line AI agent written in Python. You give it a task in plain English. It then inspects, edits, and runs code in a sandboxed working directory. It keeps going until it has a final answer or hits an iteration limit.

The project was built as part of the Boot.dev course [Build an AI Agent in Python](https://www.boot.dev/courses/build-ai-agent-python).

## How it works

The agent runs a feedback loop:

1. Your prompt and a system prompt are placed in a `messages` list.
2. The model is called with that list and a set of tool schemas.
3. The model's reply is appended to `messages`.
4. If the model requested tool calls, each one is executed. Each result is appended as a `tool` message.
5. The loop repeats, so the model can see everything it has done so far.
6. When the model replies with no tool calls, its text is printed as the final response.

The loop is capped at `MAX_ITERS` (20) iterations. If the cap is reached, the program prints an error and exits with code `1`.

## Available tools

| Function | Purpose |
| --- | --- |
| `get_files_info` | List files and directories |
| `get_file_content` | Read a file (truncated at `MAX_CHARS` characters) |
| `run_python_file` | Execute a Python file and capture its output |
| `write_file` | Create or overwrite a file |

The model never chooses the working directory. `call_function` always injects `WORKING_DIR` (`./calculator`), so the agent is confined to that folder.

## Project layout

```text
.
├── main.py             # CLI entry point and agent loop
├── call_function.py    # Tool schemas, dispatch map, and tool execution
├── config.py           # MAX_CHARS, WORKING_DIR, MAX_ITERS
├── prompts.py          # System prompt
├── functions/          # Tool implementations
├── calculator/         # Sample project the agent works on
└── test_*.py           # Manual tests for each tool
```

## Setup

Requirements: Python 3.13+ and [uv](https://docs.astral.sh/uv/).

1. Clone the repo and install dependencies:
   ```bash
   uv sync
   ```
2. Get an API key from [OpenRouter](https://openrouter.ai/) and put it in a `.env` file in the project root:
   ```text
   OPENROUTER_API_KEY=your_key_here
   ```

## Usage

```bash
uv run main.py "how does the calculator render results to the console?"
```

Add `--verbose` to see the user prompt, token counts, function arguments, and tool results:

```bash
uv run main.py "fix the bug in the calculator" --verbose
```

Example output:

```text
 - Calling function: get_files_info
 - Calling function: get_file_content
Final response:
The calculator evaluates the expression, formats the result into a JSON-like
string, and prints it to the console.
```

## Configuration

Edit `config.py`:

- `MAX_CHARS`: the maximum number of characters returned when reading a file
- `WORKING_DIR`: the directory the agent is allowed to operate in
- `MAX_ITERS`: the maximum number of model calls per run

## Safety notes

This agent can write files and execute Python code. It is a learning project and is not hardened for production use. Only run it against code you trust, and keep `WORKING_DIR` pointed at a disposable directory.
