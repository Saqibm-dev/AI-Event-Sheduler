# Event Scheduler

A small Python script that uses the OpenAI API to interpret natural language requests and convert them into calendar event details.

## What it does

- Detects whether a user message describes a calendar event
- Extracts the event name, date/time, duration, and participants
- Generates a natural-language confirmation message

The script is built as a prompt chain with three stages:
1. `extract_event_info()` — identify if the input is a calendar event and estimate confidence
2. `parse_event_details()` — extract structured event details from the description
3. `generate_confirmation()` — produce a confirmation message and optional calendar link

## Requirements

- Python 3.10+
- `pydantic`
- `openai`

## Workflow Patterns

```mermaid
graph LR
    A[User Input] --> B[LLM 1: Extract]
    B --> C{Gate Check}
    C -->|Pass| D[LLM 2: Parse Details]
    C -->|Fail| E[Exit]
    D --> F[LLM 3: Generate Confirmation]
    F --> G[Final Output]
```
## Setup

1. Create a Python environment (recommended):
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install dependencies:
   ```bash
   pip install pydantic openai
   ```

3. Set your OpenAI API key:
   ```bash
   export OPENAI_API_KEY="your_api_key_here"
   ```

## Usage

Run the script directly:

```bash
python "Event_Scheduler.py"
```

The script includes two example requests:
- A valid calendar event request for scheduling a meeting
- A non-calendar request to show the gate check behavior

## Notes

- The script uses `OpenAI(api_key=os.getenv("OPENAI_API_KEY"))` to read credentials from the environment.
- It expects the OpenAI client to support `client.beta.chat.completions.parse()` with Pydantic `response_format` parsing.
- The script logs progress and gate checks using Python's `logging` module.

## Customization

To use your own input, update the `user_input` string at the bottom of `Event_Scheduler.py` or adapt the code to accept command-line arguments or external input.
