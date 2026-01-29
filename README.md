🌱 Aligned – Green Finance Intelligence Platform

From “Misplaced” to “Perfectly Placed” Investments

Aligned is an AI-powered green finance intelligence platform that evaluates projects against ESG (Environmental, Social, Governance) metrics, ROI, and risk, helping stakeholders make informed, sustainable investment decisions.

🚀 Problem Statement

The global green finance market is growing rapidly, yet over 55% of green projects fail to meet ESG standards, leading to inefficient investments and missed opportunities.
Financial institutions lack a unified, intelligent framework to evaluate sustainability, ESG alignment, and ROI together.

💡 Our Solution

Aligned bridges this gap using Generative AI, Agentic Systems, and Advanced RAG pipelines to:

Analyze project documents

Scrape real-time ESG data

Score and rank projects

Provide actionable recommendations

✨ Key Features

📄 Project Upload & Analysis
Upload project or product documents for ESG and ROI evaluation.

⚡ Real-Time Project Ranking
Custom scoring algorithm ranks projects based on ESG impact and financial viability.

📊 Detailed Insights & Visualization
ESG scores, ROI metrics, pros/cons, and improvement suggestions.

🤖 Multi-Agent AI System
Specialized agents analyze Environmental, Social, Governance, ROI, and Risk factors.

♻️ Sustainable AI Inference
Uses Groq API (LPU-based inference) for fast, energy-efficient reasoning.

🧠 AI & Technical Architecture
🔹 AI & ML Stack

LLM Inference:

✅ Groq API (Primary – LPU-based inference)

GPT-4o (optional / experimental)

Multi-Agent Framework: CrewAI, Phi-Data

Embeddings: BGE-Large (HuggingFace)

RAG Frameworks: LangChain, LlamaIndex

🔁 Note:
This project uses Groq API instead of Gemini API for all production-level LLM inference.

🔹 Data Pipeline

ESG data scraped from:

UNEP, OECD, MSCI, Sustainalytics

ScienceDirect, SpringerLink

Tools:

Serper, Tavily (Search)

ScrapeGraph.AI (Structured scraping)

Vector Store:

MongoDB Atlas Vector Search

Caching:

Redis (Prompt & inference caching)

🔹 Backend & Deployment

Backend: FastAPI (REST + WebSockets)

Frontend: Analytics Dashboard UI (Flutter planned)

Deployment: DigitalOcean

CI/CD: GitHub Actions

🏗️ System Workflow

User uploads project documentation

Real-time ESG data is scraped from trusted sources

Data is chunked, embedded, and stored in vector DB

Multi-agent system analyzes ESG, ROI, and risks

Custom algorithm scores and ranks projects

Results are visualized with actionable insights
