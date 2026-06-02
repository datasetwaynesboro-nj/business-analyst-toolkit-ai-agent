# Business Analyst Toolkit AI Agent
AI agent that transforms structured business context into repeatable analysis and automated communication using Microsoft Copilot Studio and Power Platform.

## Overview
The Business Analyst Toolkit AI Agent is a structured, end-to-end solution that transforms guided business inputs into repeatable AI-generated analysis and automated communication workflows.

This project demonstrates how structured business context—such as company profile, strategic goals, and analyst notes—can be processed through a controlled AI workflow to produce consistent, business-ready outputs.

---

## Key Features

- Structured input-driven analysis (no free-form prompting)
- Controlled AI generation using Microsoft Copilot Studio
- Deterministic execution through validation and topic logic
- Persistent storage of analysis using Dataverse
- Automated delivery via Outlook email and Microsoft Teams
- End-to-end workflow orchestration using Power Automate

---

## Architecture Overview

**Structured Inputs → Agent Processing → Persist Generated Content → Outputs & Communications**

### Components:

- **Power Apps**  
  Provides the user interface for capturing structured business inputs including company data, strategic goals, and analyst notes.

- **Copilot Studio**  
  Processes structured inputs using topic-driven logic and controlled prompt patterns to generate consistent business analysis.

- **Dataverse**  
  Persists generated analysis as a durable and traceable record, enabling lifecycle tracking and reuse.

- **Power Automate**  
  Orchestrates workflows to process data and deliver outputs across systems.

- **Outlook & Microsoft Teams**  
  Deliver AI-generated analysis as formatted business communication artifacts.

---

## Demo

📺 Watch the demo video:  
https://youtu.be/nYdva-6EM6I

---

## How to Use

This project is demonstrated through the video above and does not require local installation.

To evaluate the solution:
1. Watch the demo video
2. Observe the workflow:
   - Structured input capture  
   - AI-driven analysis generation  
   - Data persistence in Dataverse  
   - Automated delivery via email and Teams  
3. Review the architecture overview

---

## Technologies Used

- Microsoft Copilot Studio  
- Microsoft Power Apps  
- Microsoft Dataverse  
- Microsoft Power Automate  
- Microsoft Outlook  
- Microsoft Teams  
- Microsoft 365 Copilot  

---

## Technical Highlights

- Designed a contract-driven agent architecture using structured JSON payloads
- Implemented strict validation and guard conditions for deterministic AI execution
- Built an end-to-end Power Platform workflow for generation, persistence, and delivery

---

## Author

Othneil B. James  
https://datasetapps.com

---

## Hackathon Submission

Agent Academy Live Hackathon  
Track: Operative (Intermediate)
