---
name: self-improving-agent-memory-mistake-prevention-engine
description: A persistent, zero-dependency SQLite WAL-mode memory and mistake-prevention engine for AI agents. Recalls past errors, prevents repeated failures through deduplicated prevention rules, and enforces founder mandates.
version: 1.0.0
tags: [memory, self-improvement, sqlite, safety, agent-skills, prevention]
author: Mohammad Nazir / Vexora AI
---

# Self-Improving Agent Memory & Mistake-Prevention Engine

## Purpose & Overview
The Self-Improving Agent Memory & Mistake-Prevention Engine provides AI agents with persistent, zero-cost ($0.00) operational memory. By recording errors, analyzing root causes, promoting deduplicated prevention rules, and enforcing strict priority hierarchies, this skill ensures that agents never repeat the same mistake twice.

---

## Priority Hierarchy
When recalling memories or resolving conflicting directives, agents must strictly adhere to the following priority order:
1. `founder_mandate` (Priority 10): Absolute, unyielding operational rules set by leadership. Overrides all other considerations.
2. `critical` (Priority 8-9): Severe architectural or security mistakes that cause data loss, crashes, or severe hallucination.
3. `high` (Priority 6-7): Important workflow optimizations, syntax correctness rules, and formatting standards.
4. `medium` (Priority 4-5): Standard operational guidelines and style preferences.
5. `low` (Priority 1-3): Minor stylistic or optional efficiency suggestions.

---

## Pre-Task Recall Protocol
Before executing any user prompt or multi-step workflow, the agent MUST execute the recall protocol to pull relevant context:

1. Extract core keywords, domain terms, and task objectives from the incoming request.
2. Run the local SQLite recall command to fetch matching prevention rules and lessons:
   `python app.py recall --query "<task_description>" --limit 5`
3. Inspect returned records, paying special attention to any `founder_mandate` or `critical` severity rules.
4. Integrate recalled prevention rules into the execution plan to guarantee zero regression on past errors.

---

## Post-Failure Reflection Loop (Observe -> Root-Cause -> Prevention Rule -> Deduplicate -> Recall)
Whenever an error occurs, test assertions fail, or corrective feedback is received from a user, the agent MUST execute the 5-step reflection loop immediately:

1. **Observe**: Capture the exact error message, unexpected output, or user correction verbatim.
2. **Root-Cause**: Diagnose *why* the failure happened (e.g., missing parameter, incorrect schema assumption, tool misuse).
3. **Prevention Rule**: Formulate a concise, actionable, deterministic rule that blocks this specific failure pattern.
4. **Deduplicate & Persist**: Log the mistake and rule using the CLI engine. If an identical prevention rule already exists, the database automatically increments its occurrence counter.
   `python app.py record-mistake --category "<cat>" --mistake "<desc>" --root-cause "<cause>" --prevention-rule "<rule>" --severity <critical|high|medium|low> --tags "<t1,t2>"`
5. **Recall Integration**: Confirm persistence by running a quick recall query to verify the new rule surfaces correctly for future tasks.

---

## CLI Usage Instructions
The engine is driven by a 100% standard-library Python 3.10+ CLI tool (`app.py`). No external dependencies are required.

### 1. Record a Mistake
Logs an error, performs root-cause analysis, and deduplicates the prevention rule.
python app.py record-mistake --category "syntax" --mistake "Unclosed python string literal" --root-cause "Missing closing quotation mark in print statement" --prevention-rule "Always verify string termination before code output generation" --severity high --tags "python,syntax"

### 2. Record a Lesson or Founder Mandate
Stores reusable operational lessons or high-priority directives.
python app.py record-lesson --category "architecture" --topic "Zero-Dependency Policy" --lesson "Always use Python standard library modules (sqlite3, pathlib, json) to maintain zero installation overhead." --priority 10 --tags "mandate,architecture"

### 3. Recall Memories
Searches active memory for relevant prevention rules and lessons based on keyword overlap and priority boost.
python app.py recall --query "How do I handle sqlite databases safely in python?" --limit 3 --json

### 4. Export Playbook
Generates a comprehensive Markdown summary of all active mandates, prevention rules, and lessons.
python app.py export-playbook --output PLAYBOOK.md

### 5. Check System Stats
Displays total stored mistakes, occurrence counts prevented, and breakdowns by severity and category.
python app.py stats --json

### 6. Run Self-Test Suite
Executes 5 built-in verification tests in an isolated temporary directory to confirm database integrity, recall accuracy, and clean closing.
python app.py self-test

---

## Playbook Export Workflow
Agents can compile their entire operational memory into a shareable Markdown artifact (`PLAYBOOK.md`) for auditing, team sharing, or fine-tuning reference. To export, invoke:
`python app.py export-playbook --output PLAYBOOK.md`
The resulting playbook groups items by priority and severity, ensuring transparent oversight of all self-improvement milestones.
