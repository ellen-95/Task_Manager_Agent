# AI Agent for Todoist

This project demonstrates how to build an AI-powered agent for the Todoist app using Python. The agent interacts with Todoist via the command line, allowing users to add tasks and view their task list. The implementation uses LangChain and Gemini (Google Generative AI) for natural language understanding and response generation.

## Features

- **Add tasks**: Quickly add new tasks to your Todoist account.
- **Show tasks**: View your current tasks in a bullet list format.
- **Command line interface**: Interact with the agent directly from your terminal.

## Getting Started

### Prerequisites

- Python 3.8+
- [Todoist API key](https://developer.todoist.com/)
- [Google Gemini API key](https://ai.google.dev/)
- `pip` for installing dependencies

### Installation

1. Clone this repository.
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Create a `.env` file in the project root with your API keys:
   ```
   TODOIST_API_KEY=your_todoist_api_key
   GEMINI_API_KEY=your_gemini_api_key
   ```
   
### Usage

Run the agent from your terminal:
```
python main.py
```
Type your commands (e.g., "Add buy milk to my tasks" or "Show my tasks") and interact with the AI agent.

## Extending to Other Apps

While this project focuses on Todoist, the architecture can be adapted for other applications by:
- Replacing the Todoist API integration with another app's API.
- Updating or adding tools for new functionalities.

## Limitations

- Only supports command line interaction.
- Current functions: add tasks, show tasks.
- No GUI or advanced features yet.

