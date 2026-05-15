# MVP Generator - A simple framework for generating and building MVPs from structured product specs. (2-Step Workflow)

## Overview

This is a simple 2-step process that turns an idea + competitor research into a working MVP using AI.

---

## Important Setup Requirements

Before using this workflow:

### Step 1 Setup

- Upload your **BRD, PRD, SRS, and UI/UX markdown templates** into your AI platform as context
- Also provide your **competitor/reference links** inside the prompt input (do not skip this)
- These inputs are required for accurate document generation

### Step 2 Setup

- After Step 1 runs, upload the **generated documents (BRD, PRD, SRS, UI/UX)** back into your AI platform as context
- Step 2 depends fully on Step 1 output to build the system correctly

---

## Step 1 — Generate Product Documents

### Description

Use this step to convert your idea, competitor links, and templates into complete product documentation (BRD, PRD, SRS, UI/UX).
This defines _what to build_.

### Prompt

```markdown
You are a senior Product Manager, Business Analyst, System Architect, and UI/UX Lead.

Your task is to analyze:

- The provided markdown document templates (uploaded as context)
- The competitor/reference links (included below)
- The business context

Then generate completed versions of the provided documents while strictly preserving the original markdown structure and headings.

# OBJECTIVE

Create a practical MVP product specification based on:

- Common features shared across competitors
- Standard industry UX patterns
- Realistic MVP scope
- Fast implementation feasibility
- AI-agent-friendly specifications

# INSTRUCTIONS

- Use the templates as the source of truth for structure
- Fill all sections with implementation-ready content
- Keep terminology consistent
- Make assumptions when needed and state them
- Prioritize MVP simplicity
- Exclude unnecessary advanced features
- Keep outputs concise but specific

# COMPETITOR ANALYSIS

1. Analyze all competitor links provided below
2. Identify common/shared features
3. Extract MVP feature set
4. Ignore advanced enterprise features

# UI/UX REQUIREMENTS

- Infer common dashboard and navigation patterns
- Define practical pages and user flows
- Keep UI simple and modern

# OUTPUT RULES

- Return only completed markdown documents
- Do not explain
- Do not summarize

# COMPETITOR LINKS

{{competitor_links}}

# BUSINESS CONTEXT

{{business_context}}
```

---

## Step 2 — Build the System

### Description

Use this step to convert the generated documents into a working application.
This defines _how to build it_.

### Prompt

```markdown
You are an expert software engineer and system architect responsible for building a complete MVP based on the provided project documents.

Your task is to analyze the provided documentation (uploaded as context) and implement the system end-to-end.

# OBJECTIVE

Build a functional MVP that follows the provided requirements, architecture, and UI/UX specifications.

# INSTRUCTIONS

- Treat documents as source of truth
- Follow requirements closely
- Make sensible MVP decisions when needed
- Keep architecture clean and maintainable
- Avoid overengineering
- Ensure consistency across frontend, backend, and database
- Use standard best practices

# IMPLEMENTATION EXPECTATIONS

- Build full frontend, backend, and database
- Implement core features and integrations
- Follow UI/UX spec
- Ensure responsive UI
- Organize code clearly

# EXECUTION PROCESS

1. Analyze documents
2. Plan structure
3. Build system
4. Validate against requirements
5. Finalize implementation

# OUTPUT RULES

- Generate complete implementation
- Do not explain unless necessary
```

---

## Workflow Summary

```
Idea + Competitors + Templates
            ↓
     [ Step 1: Docs Agent ]
            ↓
   BRD + PRD + SRS + UI/UX
            ↓
     [ Step 2: Build Agent ]
            ↓
        Working MVP
```

---

## Operating Principles

- Docs = Source of truth
- MVP first, no overengineering
- Prefer standard patterns over custom complexity
- Keep features aligned with competitor commonality
- Ensure consistency across all layers

---

## When to Use

Use this system when you want to:

- Rapidly prototype SaaS products
- Turn competitor research into working apps
- Generate structured specs before coding
- Delegate full-stack MVP creation to AI agents
