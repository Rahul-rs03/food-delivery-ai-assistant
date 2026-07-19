# 🍔 AI-Powered Food Delivery Chatbot using Agentic AI & SQL Agents

## Overview

This project demonstrates an AI-powered conversational chatbot for food delivery platforms that combines Large Language Models (LLMs), SQL Agents, and Guardrails to automate customer support.

Unlike traditional chatbots, the system intelligently determines whether a user's query requires database access or can be answered directly using the LLM. By orchestrating multiple AI components, it provides accurate, secure, and context-aware responses for order tracking, cancellations, complaint handling, and delivery status inquiries.

The solution showcases how Agentic AI can automate repetitive customer service workflows while maintaining data security, response accuracy, and a high-quality user experience.

---

## Business Problem

Food delivery companies receive a high volume of customer support requests related to:

- Order tracking
- Delivery status
- Order cancellation
- Customer complaints

Handling these requests manually increases operational costs and response times.

This project demonstrates how an AI-powered conversational assistant can automate these interactions using natural language understanding, intelligent tool orchestration, and secure database retrieval.

---

## Key Features

- Agentic AI Workflow
- LLM-powered Intent Detection
- SQL Agent for Structured Data Retrieval
- LangChain Tool Calling
- Prompt Engineering
- Guardrails for Secure Query Execution
- Order Tracking & Status Lookup
- Complaint Handling
- Secure Read-Only Database Access

---

## Solution Architecture

```
                User Query
                     │
                     ▼
              Guardrail Layer
      (Validation & Security Checks)
                     │
                     ▼
              LLM Chat Agent
      (Intent Detection & Reasoning)
                     │
        ┌────────────┴────────────┐
        ▼                         ▼
 General Query              Database Query
        │                         │
        ▼                         ▼
  LLM Response              SQL Agent
                                  │
                                  ▼
                           Orders Database
                                  │
                                  ▼
                          Answer Generation
                                  │
                                  ▼
                          Final User Response
```

---

## Tech Stack

- Python
- LangChain
- OpenAI GPT
- SQLDatabaseToolkit
- SQLite
- Prompt Engineering
- Agentic AI
- Tool Calling

---

## Workflow

1. User submits a natural language query.
2. Guardrails validate the request and enforce security policies.
3. The LLM identifies user intent.
4. Database-related queries are routed to the SQL Agent.
5. The SQL Agent converts natural language into SQL queries.
6. Results are retrieved from the Orders database.
7. The Answer Tool generates a user-friendly response.
8. The chatbot returns the final response.

---

## Sample Use Cases

- Track my order
- What is the status of Order ID 012486?
- Cancel my order
- I have a complaint regarding my delivery.
- When will my food arrive?

---

## Key Highlights

- Built an Agentic AI workflow combining LLM reasoning with SQL-based data retrieval.
- Implemented guardrails to prevent unsafe or unauthorized database access.
- Used LangChain SQL Agents to translate natural language into structured SQL queries.
- Designed a modular architecture supporting intelligent tool orchestration.
- Delivered accurate and grounded responses for transactional customer support scenarios.

---

## Future Enhancements

- Multi-agent orchestration
- Customer authentication & authorization
- Multi-turn conversation memory
- FastAPI deployment
- Docker containerization
- Voice-enabled customer support
- Integration with live food delivery APIs

---

## Disclaimer

This project was developed for educational purposes to demonstrate Agentic AI, SQL Agents, and LLM orchestration. The sample database and customer data are fictional.

---

## Author

**Rahul Surendran**

- LinkedIn: https://www.linkedin.com/in/rahul-surendran-877a5777/
- GitHub: https://github.com/Rahul-rs03
