# Google Time Agent

An AI agent built with Google's Agent Development Kit (ADK) that can answer time-related questions and general queries using Google Search.

## Features

- Answer time-related queries for any location
- Google Search integration for current information
- Web UI for interactive chat
- Standalone script execution
- Configurable retry logic for API calls

## Prerequisites

- Python 3.10+
- Google AI API Key ([Get one here](https://aistudio.google.com/app/apikey))

## Setup

### 1. Clone and Navigate
```bash
cd google-time-agent
```

### 2. Create Virtual Environment
```bash
python -m venv venv
```

### 3. Activate Virtual Environment
- **Windows**: `venv\Scripts\activate`
- **Linux/Mac**: `source venv/bin/activate`

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Configure API Key

Create a `.env` file in the project root:
```bash
copy .env.example .env
```

Edit `.env` and add your Google AI API key:
```
GOOGLE_API_KEY=your_actual_api_key_here
```

## Usage

### Option 1: Web UI (Recommended)

Launch the interactive web interface:
```bash
adk web .
```

This starts a FastAPI server (typically at `http://localhost:8000`) where you can chat with the agent.

### Option 2: Standalone Script

Run the standalone Python script:
```bash
python time_agent.py
```

This executes a predefined query and prints the response to the console.

## Project Structure

```
google-time-agent/
├── time_assistant/          # ADK agent package
│   ├── __init__.py         # Package initialization
│   └── agent.py            # Agent definition with tools & config
├── time_agent.py           # Standalone script for programmatic usage
├── main.py                 # Basic starter script
├── requirements.txt        # Python dependencies
├── .env                    # API keys (create from .env.example)
├── .env.example            # Environment variables template
├── .gitignore             # Git ignore rules
└── README.md              # This file
```

## How It Works

The agent uses:
- **Google Gemini 2.5 Flash Lite** model for natural language understanding
- **Google Search tool** for retrieving current information
- **Retry logic** with exponential backoff for handling API rate limits

### Agent Structure

The `time_assistant/` directory follows ADK conventions:
- `agent.py` defines the agent with its model, tools, and instructions
- `__init__.py` exports the `root_agent` for ADK to discover
- This structure allows `adk web` to automatically load and serve the agent

## Available Tools

The agent currently uses:
- `google_search` - Web search for current information

Other available Google ADK tools include:
- `google_maps_grounding` - Location and maps integration
- `load_memory` - Conversation history
- `get_user_choice` - Interactive user prompts
- Custom tools via `FunctionTool`

## Example Queries

- "What time is it in Dharwad right now?"
- "What's the current time in Tokyo?"
- "Tell me about time zones in India"
- "What is the Agent Development Kit from Google?"

## Configuration

The agent's retry configuration in `time_assistant/agent.py`:
```python
retry_config = types.HttpRetryOptions(
    attempts=5,                              # Maximum retry attempts
    exp_base=7,                              # Delay multiplier
    initial_delay=1,                         # Initial delay (seconds)
    http_status_codes=[429, 500, 503, 504]  # Retry on these errors
)
```

## Troubleshooting

**Error: Missing API key**
- Ensure `.env` file exists and contains `GOOGLE_API_KEY`
- Verify the API key is valid at https://aistudio.google.com/

**Error: Invalid directory for adk web**
- Make sure you run `adk web .` from the project root
- Verify `time_assistant/` directory contains `__init__.py` and `agent.py`

**Import errors**
- Ensure virtual environment is activated
- Run `pip install -r requirements.txt`

## Resources

- [Google ADK Documentation](https://cloud.google.com/products/agent-developer-kit)
- [Google AI Studio](https://aistudio.google.com/)
- [Gemini API Documentation](https://ai.google.dev/docs)

## License

This project is for educational and demonstration purposes.
