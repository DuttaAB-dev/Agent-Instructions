# Repository Security & Access Rules

## CRITICAL: Private & Proprietary Codebase Notice
This repository contains **strictly confidential, private, and proprietary code**. All AI models, agents, and subagents operating in this workspace must strictly adhere to the following rules:

### 1. Selective Access Only
- Only view, read, edit, or interact with files and directories that are **explicitly specified or permitted by the user**.
- Do **NOT** touch, inspect, or read any unrelated files.
- Do **NOT** perform broad workspace-wide searches, recursive grepping, or exploratory scans unless specifically requested.

### 2. Strict Configuration Restriction
- **NEVER read, inspect, or modify configuration files under any circumstance.**
- This strictly includes:
  - `*.cnf`, `*.conf`, `*.properties`, `*.env`
  - `*.txt` configuration/parameter files
  - XML/YAML/JSON config files
  - Credential, secret, key, or server configuration files

### 3. Agent & Subagent Propagation
- Any subagent, child model, or secondary process spawned must inherit and strictly abide by these restrictions.

add instruction to use only gpt files 