
# 🎧 AI Documentation Validation using MCP

## 🚀 Overview

API documentation often drifts from actual system behaviour, leading to failed integrations and unreliable outputs.

This project builds an **AI-powered validation system using MCP (Model Context Protocol)** that ensures documentation always reflects reality.

---

## 💡 What It Does

- Reads API documentation (OpenAPI / Markdown)
- Generates test cases using AI
- Executes tests on real APIs
- Detects mismatches between docs and actual responses
- Produces actionable reports

---

## 🧠 Architecture

See: `docs/architecture.md`

---

## 🔄 How It Works

API Docs → Parser → AI Agent → Test Cases
→ Test Runner → Real API Calls
→ Comparison → Report

---

## 🛠️ Tech Stack

- Node.js / Python
- MCP (Model Context Protocol)
- OpenAI / Claude (via OpenRouter)
- Axios / Requests
- OpenAPI

---

## ▶️ Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/ai-doc-validation-mcp.git
cd ai-doc-validation-mcp
npm install
npm run dev
