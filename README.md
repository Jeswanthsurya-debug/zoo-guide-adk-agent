# zoo-guide-adk-agent
# Zoo Guide Agent (ADK)

An Agent Development Kit (ADK) workflow built around a root `greeter` agent and a sequential `tour_guide_workflow` (`comprehensive_researcher` and `response_formatter`) connected with an MCP server on Google Cloud Run.

## Project Structure

- `agent.py`: Defines the sequential workflow sub-agents, `add_prompt_to_state` tool, and root `greeter` agent.
- `__init__.py`: Package initialization file.
- `requirements.txt`: Python dependencies for running the agent.

## Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
