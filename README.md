# OpsPilot-AI-Agentic-IT-Operations-Assistant
An Agentic AI-powered IT Operations Assistant that automates incident investigation, retrieves historical troubleshooting knowledge, interacts with operational systems through MCP tools, and facilitates controlled ticket creation using human-in-the-loop approval.\

📌 Overview
Modern IT environments consist of multiple interconnected applications, microservices, databases and infrastructure components.

When an application experiences failures, IT operations engineers must investigate the issue by accessing multiple independent systems, 
including application logs, service health dashboards, deployment records, incident management systems and technical knowledge bases.

This fragmented investigation process increases manual effort and makes identifying the root cause time-consuming.

OpsPilot AI aims to simplify this process through an intelligent Agentic AI system that coordinates operational tools, retrieves relevant historical knowledge and assists engineers in incident investigation.

The system uses MCP (Model Context Protocol) for tool integration, RAG (Retrieval-Augmented Generation) for knowledge retrieval and LangGraph for multi-step agent orchestration.

🎯 Problem Statement

Traditional IT incident management involves several challenges:

Fragmented Information: Operational information is distributed across multiple systems, requiring engineers to access different platforms independently.

Manual Investigation: Engineers must manually correlate application logs, service health, deployment history and other operational information.

Limited Historical Knowledge Retrieval: Previous incident reports and troubleshooting solutions are difficult to discover when similar failures occur.

Lack of Intelligent Automation: Traditional chatbots primarily provide textual responses and cannot independently interact with operational tools.

Risk of Uncontrolled Automation: Executing operational actions without human validation can lead to incorrect or unintended changes.

💡 Proposed Solution

OpsPilot AI provides a unified AI-powered interface for IT incident investigation and management.

The system:

Accepts incident-related queries in natural language.

Identifies the appropriate investigation workflow.

Interacts with operational systems using MCP tools.

Retrieves historical incidents using RAG.

Performs hybrid search and reranking.

Generates evidence-based root cause analysis.

Prepares incident tickets.

Requests human approval before ticket creation.

Maintains persistent conversation and workflow state.
