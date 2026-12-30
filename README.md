# 🤖 Personal Assistant with Multi-MCP Integration

## Overview

An AI-powered personal assistant built using n8n, Multiple Model Context Protocol (MCP) servers, APIs, and Large Language Models (LLMs). The workflow integrates multiple external tools and services to provide an intelligent assistant capable of handling diverse tasks through a unified AI workflow.

---

## ✨ Features

- AI-powered personal assistant
- Multi-MCP server integration
- Large Language Model (LLM) support
- API integrations
- Intelligent workflow automation
- Context-aware task execution
- Multi-service orchestration
- Extensible modular architecture

---

## 🛠 Technologies Used

- n8n
- Model Context Protocol (MCP)
- Large Language Models (LLMs)
- AI Agents
- API Integration
- Workflow Automation
- Prompt Engineering

---

## 🔄 Workflow

The workflow performs the following steps:

1. Receive user requests
2. Process user intent using an AI model
3. Connect with multiple MCP servers
4. Retrieve contextual information
5. Execute appropriate tools and services
6. Generate intelligent responses
7. Return the final response to the user

---

## 📸 Workflow Overview

### n8n Workflow

![Workflow Overview](1.%20personal%20assistant.png)
![Workflow Overview](2.%20Calender%20MCP.png)
![Workflow Overview](3.%20Task%20MCP.png)
![Workflow Overview](4.%20Sheet%20MCP.png)

---

## 📁 Repository Contents

- Workflow 1 Personal Assistant.json
- Workflow 2 Google Calendar MCP.json
- Workflow 3 Google Task MCP.json
- Workflow 4 Google Sheets MCP.json
- 1.. personal assistant.png
- 2.. Calender MCP.png
- 3.. Task MCP.png
- 4.. Sheet MCP.png
- README.md

---

## 👨‍💻 Author

**Md. Towfikur Rahman**

Aspiring AI Automation Engineer


---

## How this was built

- **Built mostly with AI help**, around April to May 2026, during an AI automation course (Ostad Batch 5, December 2025 to May 2026). Uploaded to GitHub on 31 July to 1 August 2026.
- **What the files show:** a chat agent in n8n (OpenAI model with a simple memory) that can use four MCP connections: Google Calendar, Google Tasks, Google Sheets and Context7. The first three are small MCP servers, each in its own workflow file.
- **What I can explain today:** only the general idea. I have not yet reviewed it node by node, so please don't read it as proof of my MCP skills.
- **Status:** not re-run in n8n 3.x. I have been relearning n8n from zero since December 2026. I plan to explain this workflow part by part, then build a v2 myself.
