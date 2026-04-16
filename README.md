# AI Agent Langflow Bug Triager

This Langflow project contains an agentic workflow for generating test cases and bug-triaging QA prompts.

## Project Files

- `AI_Agent_Langflow_TestCaseGenerator.json` – Langflow flow definition for the test-case generator/bug triager.
- `AI_Agent_Langflow_TestCaseGenerator_flowchart.jpg` – Workflow diagram showing the agent nodes and connections.
- `AI_Agent_Langflow_TestCaseGenerator_execution.jpg` – Screenshot of a sample execution result.

## Overview

The flow accepts a user prompt related to testing or bug triaging, sends it through a Groq model or other configured LLM node, and returns structured QA/test-case output.

## Setup

1. Open Langflow and import `AI_Agent_Langflow_TestCaseGenerator.json`.
2. Configure the model node with your API key.
3. Run the flow and enter a test-case generation or bug triage request.

## Usage

- Provide a target application or feature and describe the testing requirement.
- The agent generates test cases, bug triage suggestions, or QA-related structured output.

## Notes

- The flow is designed for QA automation and can be adapted for different test-case generation scenarios.
- The included images illustrate the flow structure and execution output.
