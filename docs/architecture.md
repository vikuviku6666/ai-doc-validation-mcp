
# 🧠 Architecture

## Overview

This system validates API documentation by comparing it with real API behaviour using AI agents and MCP.

---

## Components

### 1. MCP Server

- Central orchestration layer
- Exposes tools to AI agents
- Handles secure API access

### 2. Parser

- Reads OpenAPI / Markdown docs
- Extracts endpoints and schemas

### 3. AI Agent

- Generates test cases
- Determines validation strategy

### 4. Test Runner

- Executes API calls
- Captures responses

### 5. Reporting Engine

- Compares expected vs actual
- Generates discrepancy reports

---

## Data Flow

API Docs → Parser → AI Agent
→ Test Cases → Test Runner
→ API Response → Comparator
→ Report

---

## Key Design Principles

- Modular architecture
- AI-driven automation
- Real-time validation
- Scalable for enterprise APIs
