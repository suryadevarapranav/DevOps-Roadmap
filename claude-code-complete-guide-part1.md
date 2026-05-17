# Claude Code & Claude Ecosystem - Complete Guide (Part 1 of 4)

## Table of Contents - Full Guide

- **Part 1** (this file): Introduction, Architecture Overview, Models, Claude Code CLI Basics
- **Part 2**: Slash Commands, Keyboard Shortcuts, Session Management, Configuration
- **Part 3**: Hooks, MCP Servers, Permissions, IDE Integrations, Memory System
- **Part 4**: API & SDK, Prompt Caching, Security, Deployment, Best Practices, Troubleshooting

---

## 1. Introduction - What is Claude Code?

Claude Code is Anthropic's official CLI (Command Line Interface) tool that transforms Claude from a simple chat assistant into a full **agentic development environment**. It wraps the Claude API with a powerful tool execution layer, giving Claude direct access to your file system, shell, git, and extensible tooling.

Think of it this way:

- **Claude API** = the brain (raw intelligence)
- **Anthropic SDK** = the nervous system (programmatic access)
- **Claude Code** = the full body (brain + hands + eyes + memory)

Claude Code can read your files, write code, run commands, manage git, spawn sub-agents, remember context across sessions, and automate workflows through hooks and skills.

### Where Claude Code Runs

Claude Code is available in multiple form factors:

| Platform         | Description                              | Best For                                |
|------------------|------------------------------------------|-----------------------------------------|
| **CLI**          | Terminal-based (`claude` command)         | Command-line workflows, automation      |
| **Desktop App**  | Native GUI (Mac/Windows)                 | Visual workflows, drag-and-drop         |
| **Web App**      | Browser-based at `claude.ai/code`        | Quick access, no installation           |
| **VS Code**      | Extension in VS Code marketplace         | VS Code users, inline suggestions       |
| **JetBrains**    | Plugin for IntelliJ, PyCharm, etc.       | JetBrains IDE users                     |

---

## 2. The Claude Ecosystem - Architecture Overview

```
+=====================================================+
|               CLAUDE PLATFORM (Cloud)               |
|                                                     |
|  +-----------------------------------------------+  |
|  |            Claude Models (the AI)              |  |
|  |  Opus 4.7  |  Sonnet 4.6  |  Haiku 4.5       |  |
|  +-----------------------------------------------+  |
|                        |                            |
|  +-----------------------------------------------+  |
|  |             Claude API (REST)                  |  |
|  |  Messages | Batches | Files | Agents           |  |
|  |  Tool Use | Streaming | Caching | Citations    |  |
|  +-----------------------------------------------+  |
|                        |                            |
+========================|============================+
                         |
          +--------------+--------------+
          |              |              |
  +-------v------+ +----v-----+ +-----v--------+
  | Anthropic SDK| |Claude.ai | | AWS Bedrock  |
  | Python / TS  | |Web Chat  | | (Enterprise) |
  +--------------+ +----------+ +--------------+
          |                            |
  +-------v----------------------------v-----------+
  |              Claude Code CLI                    |
  |                                                 |
  |  Tools: Read, Write, Edit, Bash, Grep, Glob    |
  |  Features: Sessions, Memory, Hooks, Skills      |
  |  Agents: Subagents, Worktrees, Background Tasks |
  |  Integrations: MCP Servers, IDE Extensions       |
  +------------------+-------------------+----------+
                     |                   |
              +------v------+    +-------v--------+
              | VS Code Ext |    | JetBrains Ext  |
              +-------------+    +----------------+
```

### How the Pieces Fit Together

1. **Claude Models** (Opus, Sonnet, Haiku) are the AI models that power everything
2. **Claude API** is the REST interface to access those models programmatically
3. **Anthropic SDKs** (Python, TypeScript) are client libraries wrapping the API
4. **Claude.ai** is the consumer web chat interface
5. **AWS Bedrock** is the enterprise deployment option (your setup)
6. **Claude Code** is the agentic CLI that uses the API + adds tool execution, sessions, memory, hooks, MCP, and more
7. **IDE Extensions** bring Claude Code into your editor

---

## 3. Claude Models - Detailed Comparison

### Claude Opus 4.7 (Flagship)

- **Model ID**: `claude-opus-4-7`
- **Intelligence**: Highest - best for complex reasoning, multi-step analysis, architecture decisions
- **Context Window**: 200K tokens (~150K words, ~500 pages)
- **Speed**: Slowest of the three (deepest reasoning takes time)
- **Cost**: ~$15/MTok input, ~$75/MTok output
- **When to Use**:
  - Complex debugging that requires understanding entire systems
  - Architecture design and trade-off analysis
  - Security audits and code reviews of critical systems
  - Research tasks requiring synthesis across many sources
  - Tasks where correctness matters more than speed

### Claude Sonnet 4.6 (Balanced)

- **Model ID**: `claude-sonnet-4-6`
- **Intelligence**: High - excellent for most development tasks
- **Context Window**: 200K tokens
- **Speed**: Fast - good balance of intelligence and throughput
- **Cost**: ~$3/MTok input, ~$15/MTok output
- **When to Use**:
  - Day-to-day coding and feature development
  - Code reviews and pull request analysis
  - Documentation writing
  - Standard debugging
  - Most business logic implementation
  - Recommended as your default model

### Claude Haiku 4.5 (Fast)

- **Model ID**: `claude-haiku-4-5-20251001`
- **Intelligence**: Good - capable for simpler tasks
- **Context Window**: 200K tokens
- **Speed**: Fastest - high throughput, low latency
- **Cost**: ~$0.25/MTok input, ~$1.25/MTok output
- **When to Use**:
  - Simple code fixes and refactoring
  - Batch operations across many files
  - Documentation generation
  - Test writing for straightforward logic
  - Subagent tasks (delegated work)
  - Cost-sensitive workloads

### Model Selection Strategy

```
Task Complexity vs. Model Choice:

  High    |  Sonnet -----> Opus
  Medium  |  Haiku ------> Sonnet
  Low     |  Haiku
          +------------------------
            Speed needed --> Quality needed
```

**Practical example**:
```bash
# Start with Sonnet for most work
/model sonnet

# Switch to Opus for a complex architecture decision
/model opus
"Design the authentication system considering OAuth2, SAML, and our existing session store"

# Switch to Haiku for bulk operations
/model haiku
"Add JSDoc comments to all exported functions in src/utils/"
```

### Your Current Model Configuration (Bedrock)

Your setup uses AWS Bedrock ARNs instead of direct Anthropic model IDs:

| Model  | ARN |
|--------|-----|
| Opus   | `arn:aws:bedrock:eu-central-1:533267318157:inference-profile/global.anthropic.claude-opus-4-6-v1` |
| Sonnet | `arn:aws:bedrock:eu-central-1:533267318157:inference-profile/eu.anthropic.claude-sonnet-4-5-20250929-v1:0` |
| Haiku  | `arn:aws:bedrock:eu-central-1:533267318157:inference-profile/eu.anthropic.claude-haiku-4-5-20251001-v1:0` |

This means your Claude Code traffic routes through AWS Bedrock (enterprise deployment) rather than directly to Anthropic's API. The functionality is identical.

---

## 4. Claude Code CLI - Getting Started

### Installation

```bash
# Install globally via npm
npm install -g @anthropic-ai/claude-code

# Or via Homebrew (macOS)
brew install claude-code

# Verify installation
claude --version
```

### First Launch

```bash
# Start Claude Code in current directory
claude

# Start in a specific directory
claude --cwd /path/to/project

# Start with a specific prompt
claude "Explain this codebase"

# Resume a previous session
claude --resume <session-id>
```

### How Claude Code Works (The Agentic Loop)

When you send a message to Claude Code, here's what happens:

```
1. You type a message
        |
2. Message sent to Claude model (via API or Bedrock)
        |
3. Claude decides what to do:
   a) Respond with text --> displayed to you
   b) Use a tool (Read, Write, Bash, etc.) --> Step 4
        |
4. Tool executes locally on your machine
        |
5. Tool result sent back to Claude
        |
6. Claude decides next action (back to step 3)
        |
7. Loop continues until Claude has a final response
```

This is the **agentic loop** - Claude doesn't just generate text, it takes actions, observes results, and iterates.

### Example Interaction

```
You: "Find all TODO comments in the codebase and create a summary"

Claude thinks: I need to search for TODOs
  -> Uses Grep tool: pattern="TODO", path="."
  -> Gets results: 15 TODO comments found
  -> Uses Read tool on each file to get context
  -> Synthesizes findings
  -> Responds with organized summary
```

### Built-in Tools

Claude Code has these tools available out of the box:

| Tool       | Purpose                                    | Example                              |
|------------|--------------------------------------------|--------------------------------------|
| **Read**   | Read file contents                         | Read `src/main.ts`                   |
| **Write**  | Create or overwrite files                  | Create `config.json`                 |
| **Edit**   | Make targeted edits to existing files      | Replace function name in `utils.ts`  |
| **Bash**   | Execute shell commands                     | Run `npm test`, `git status`         |
| **Glob**   | Find files by pattern                      | Find all `*.tsx` files               |
| **Grep**   | Search file contents by regex              | Find all imports of `lodash`         |
| **Agent**  | Spawn sub-agents for parallel work         | Research + implement simultaneously  |
| **Skill**  | Invoke custom slash commands               | Run `/review`, `/simplify`           |
| **WebFetch** | Fetch web pages (when permitted)         | Read documentation pages             |

### The `!` Prefix - Running Your Own Commands

If you need to run a command yourself (not through Claude), prefix it with `!`:

```bash
# Inside Claude Code session:
! gcloud auth login          # Opens browser for Google auth
! npm install express        # Install a package yourself
! code .                     # Open VS Code
```

This runs the command in your shell and the output appears in the conversation, giving Claude context about what happened.

---

## 5. Effort Levels - Controlling Thoroughness

Effort levels control how deeply Claude reasons about your requests.

### Available Levels

| Level     | Command           | Description                                      |
|-----------|-------------------|--------------------------------------------------|
| `minimal` | `/effort minimal` | Quick, concise responses. Minimal validation.    |
| `low`     | `/effort low`     | Brief responses. Basic validation. Fast.         |
| `medium`  | `/effort medium`  | Balanced approach (default for most setups).     |
| `high`    | `/effort high`    | Thorough responses. Comprehensive validation.    |
| `max`     | `/effort max`     | Maximum capability with deepest reasoning.       |

### Quick Toggle

```bash
/fast    # Toggle fast mode (uses Opus 4.6 with faster output)
```

### When to Use Each Level

```
Writing a quick script       --> minimal or low
Standard feature development --> medium
Complex refactoring          --> high
Production-critical changes  --> max
```

### Setting Effort in Configuration

```json
// In settings.json
{
  "effortLevel": "high"
}
```

Or per-session:
```bash
/effort high    # This session only
```

---

## 6. Session Management - Resuming Conversations

Every Claude Code conversation is a **session** with a unique ID. Sessions persist and can be resumed later.

### Starting a New Session

```bash
claude                    # New session in current directory
claude --cwd /project     # New session in specific directory
```

### Resuming Sessions

```bash
# Interactive selection from recent sessions
claude --resume

# Resume specific session by ID
claude --resume e5f3e6aa-83b0-4e3d-9812-a98a5ccaa875

# Resume in a specific directory
cd 'C:\Users\you\project' && claude --resume <session-id>
```

### Important: Resume Must Run in Terminal

The `claude --resume` command must be run from your **regular terminal shell**, not from inside an active Claude Code session. If you're already in a session:

1. Exit with `/exit` or `Ctrl+C`
2. Run the resume command in your terminal:
   ```bash
   cd 'C:\Users\fbbqrko\OneDrive - Fiserv Corp\Desktop\KnowledgeBase' && claude --resume e5f3e6aa-83b0-4e3d-9812-a98a5ccaa875
   ```

### What Sessions Remember

- Full message history
- File states and changes made
- Permission decisions (what you allowed/denied)
- Active configuration overrides
- Memory entries created

---

*Continue to Part 2 for Slash Commands, Keyboard Shortcuts, and Configuration...*
