# Personalized AI Life Coach
**Capstone Project: Concierge Agent Track**

## Project Overview
This application is a multi-agent system designed to act as a personalized life coach. Unlike standard stateless chatbots, this agent implements persistent long-term memory to retain user context (dietary restrictions, health conditions, career goals) across multiple sessions.

## Problem Statement
Standard LLMs suffer from context loss between sessions. Users are forced to repeat critical constraints ("I have a knee injury") constantly. This project solves that by persisting user state in an in-memory database.

## Technical Architecture
The system uses the Google Agent Development Kit (ADK) with the following components:

* **Manager Agent:** A SequentialAgent that orchestrates the workflow.
* **Coach Agent:** A specialized Gemini agent instructed to handle both Health and Career domains.
* **Memory Service:** An in-memory storage service that persists conversation history.
* **Custom Tooling:** A Python-based tool (`save_user_fact`) to extract and store structured data.

## Installation & Run
1.  Clone the repository.
2.  Install requirements: `pip install -r requirements.txt`
3.  Open `personalized-ai-life-coach-FINAL-UI.ipynb`.
4.  Add your Google API Key.
5.  Run all cells to launch the interface.

## Key Features
* **Context Retention:** The agent remembers user facts across conversation turns.
* **Robust Error Handling:** Includes a custom embedding fallback to ensure stability in restricted environments.
* **Multi-Domain Reasoning:** Capable of synthesizing advice from different domains (e.g., combining health constraints with career advice).

## License
Submitted for the AI Agents Course Capstone 2025.