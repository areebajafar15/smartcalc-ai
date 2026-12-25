# SmartCalc AI

## Project Description
SmartCalc AI is a basic AI-powered calculator agent built using the DNotifier Python SDK. It understands mathematical questions in natural language and uses a custom Python tool (`math.add`) to perform addition.

The AI agent decides when to use the registered tool and returns the calculated result to the user.

## Features
- Understands natural-language mathematical questions.
- Uses a custom Python addition tool.
- Processes user queries through an AI model.
- Connects with the DNotifier platform.
- Supports execution tracing through DNotifier observability.

## Technologies Used
- **Programming Language:** Python
- **AI Model:** GPT-4o-mini
- **Platform:** DNotifier
- **SDK:** DNotifier Python SDK

## How It Works
1. The user enters a mathematical question.
2. The AI agent understands the request.
3. The agent calls the `math.add` tool when needed.
4. Python performs the calculation.
5. The agent returns the final answer.

## Example

**Input:**
What is 1250 + 4375?

**Output:**
1250 + 4375 equals 5625.

## Installation and Setup

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file using `.env.example` and add your DNotifier project credentials.

Run the agent:

```bash
python main.py "What is 1250 + 4375?"
```

## DNotifier

This project is built using the DNotifier AI agent platform.

Website: https://www.dnotifier.com/

## Project Type
Workshop 1 — Basic AI Agent Project

## Author
Workshop Participant
