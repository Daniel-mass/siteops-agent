# SiteIntel — AI Construction Site Intelligence System

A multi-agent AI system that runs the daily 
intelligence cycle for a construction site.

Built for Google Cloud Gen AI Academy APAC Edition 
Cohort 1 Hackathon — Track 2: Multi-Agent Systems.

## Live Demo
https://siteops-agent-677387545588.us-central1.run.app

## The Problem
Construction site managers juggle 100+ open defects,
inspection deadlines, and subcontractor follow-ups 
across WhatsApp, Excel, and memory. Missed inspections 
cause regulatory fines. Unassigned critical defects 
cause project delays.

## The Solution
One conversational interface that runs three agents:

**IntakeAgent** — Log defects, schedule inspections,
record site observations in plain English.

**RiskAgent** — Surface overdue inspections, 
unassigned critical items, escalation needs.

**AuditAgent** — Generate compliance-ready end of 
day reports with RED/AMBER/GREEN site status.

## Try It
- "What is at risk on site today?"
- "Log cracked render Block A plastering high priority"
- "Generate end of day report"
- "Schedule structural inspection Block D April 10th"

## Architecture
- Google ADK (multi-agent orchestration)
- MCP Toolbox for Databases v0.23 (Cloud Run)
- Cloud SQL PostgreSQL (3 tables, 60+ records)
- Gemini 2.5 Flash via Vertex AI
- Google Cloud Run (2 services)
- Cloud Build + Artifact Registry
- IAM service-to-service auth

## Project Structure
siteops_app/
├── agent.py          # 4 agents: orchestrator + 3 specialists
├── tools.yaml        # 11 MCP tools across 3 toolsets
├── requirements.txt
└── .env

## Local Setup
pip install google-adk toolbox-core
./toolbox --tools-file tools.yaml --port 5000
adk run siteops_app