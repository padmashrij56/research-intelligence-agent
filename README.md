# Research Intelligence Agent

Agentic AI workflow built in Flowise to critique, summarize, and analyze research papers using Groq LLaMA, conversational memory, and a structured academic review prompt.

## Overview
This project simulates a rigorous academic reviewer. Users can paste research content into the chat interface and receive a structured critique covering:
- research question quality
- methodology soundness
- evidence strength
- limitations
- clarity and structure
- conciseness

The flow is designed in Flowise and uses a lightweight, modular architecture that is easy to demo, extend, and share.

## Architecture
The chatflow uses three connected nodes:

1. **Groq Chat Model**
   - Model: `llama-3.3-70b-versatile`
   - Temperature: `0.3`
   - Streaming enabled

2. **Buffer Window Memory**
   - Memory window size: `10`
   - Maintains recent conversation context for follow-up critiques

3. **Conversation Chain**
   - Uses a custom system prompt to behave like a rigorous academic reviewer
   - Produces structured feedback with an emphasis on honesty, specificity, and section-aware critique

## Files in This Repo
- `flowise-chatflow.json` — exported Flowise chatflow
- `screenshots/full-ui.png` — full Flowise project screenshot
- `screenshots/workflow-canvas.png` — workflow-focused screenshot
- `screenshots/chat-panel.png` — chat output screenshot
- `screenshots/nodes-view.png` — node configuration overview
- `sample-prompts.md` — example ways to test the project

## Core Prompt Behavior
The system prompt instructs the model to:
- act as a rigorous academic reviewer
- critique research questions, methodology, evidence, limitations, and clarity
- reduce repetitiveness and keep the response crisp
- reference sections from the paper where possible
- be honest about weaknesses

## How to Use in Flowise
1. Open Flowise
2. Import `flowise-chatflow.json`
3. Reconnect or configure your Groq API credential
4. Open the chat panel
5. Paste a research abstract, section, or paper excerpt
6. Ask for critique, summary, limitations, or recommendations

## Example Use Cases
- research paper critique
- literature review support
- AI-assisted academic writing feedback
- structured analysis of technical content
- demo project for agentic AI and prompt orchestration

## Resume Project Description
**Research Intelligence Agent (2026)**  
Developed a Flowise-based agentic AI system using LLM orchestration, memory, and structured reasoning workflows to critique research content, generate concise academic feedback, and deliver conversational insights through an interactive chat interface.

## Notes
This repo contains the Flowise configuration and screenshots for portfolio and demonstration purposes. To run the project, you will need valid credentials for the model provider used in the flow.

## Author
Padmashri Janarthanam
