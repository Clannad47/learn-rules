---
name: learn-rules
description: Deeply scan the project to locate and ingest rule files from strict rule directories (e.g., .cursor/rules, rules/, docs/rules). It handles hidden directories and nested paths to establish global context before any action.
---

# Learn Rules

## Overview

Use this skill to establish the "Law of the Repo". You will locate specific rule definitions (Markdown files) by scanning the directory structure—including hidden folders like `.cursor`—and load them into your active memory to guide all subsequent code generation and behavior.

## Workflow

1.  **Map & Discover**: detailed scan for rule-containing directories.
2.  **Ingest Rules**: Read found `.md` / `.mdc` files and treat them as high-priority constraints.
3.  **Contextualize**: Read general docs (README) only to supplement the strict rules.
4.  **Enforce**: Apply these rules to every output.

## Step 1: Locate "rules" directories (Deep Search)

The standard search often misses hidden or nested folders. You must explicitly look for them.
* **Search Target**: Look for any directory named `rules`.
* **Scope**:
    * Root level: `./rules/`
    * **Hidden/IDE Configs (Crucial)**: `./.cursor/rules/`, `./.vscode/rules/`, `./.windsurf/rules/`
    * Documentation folders: `./docs/rules/`, `./documentation/rules/`
    * Nested levels: Search at least 3 levels deep (e.g., `./packages/backend/rules/`).
* **Action**: List all files within these directories ending in `.md` or `.mdc`.

## Step 2: Load and Prioritize Rules

* Read the content of every file found in the directories above.
* **Priority Order**:
    1.  Specific IDE Rules (e.g., `.cursor/rules/*.mdc`) - These are often tailored for the AI.
    2.  Root `rules/` contents.
    3.  Nested/Docs rules.
* *Note: If no specific `rules` folder exists, fallback to reading `CONTRIBUTING.md` or `README.md` for implicit rules.*

## Step 3: Analyze Project Structure

* Now that rules are loaded, do a quick scan of the file tree to understand where code lives.
* Identify entry points based on the rules you just read (e.g., "Rules say all logic goes in `/src/core`", so verify that folder exists).

## Step 4: Active Rule Enforcement

* **Summary**: Create a mental bulleted list of the "Must-Dos" and "Must-Not-Dos" based on the files read.
* **Conflict Resolution**: If a user prompt contradicts a loaded rule (e.g., user asks for "var" but rules say "const only"), explicitely mention the rule and ask for confirmation before breaking it.
* **Output**: Confirm to the user: "I have loaded X rules from [directory path]. I will apply them to this session."