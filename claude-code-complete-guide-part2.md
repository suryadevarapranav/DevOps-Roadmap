# Claude Code & Claude Ecosystem - Complete Guide (Part 2 of 4)

## Slash Commands, Keyboard Shortcuts, and Configuration

---

## 7. Slash Commands - Complete Reference

Slash commands are typed directly in the Claude Code input prompt. They control session behavior, invoke skills, and manage configuration.

### Core Session Commands

| Command    | Description                                | Example                  |
|------------|--------------------------------------------|--------------------------|
| `/exit`    | End the current session                    | `/exit`                  |
| `/clear`   | Clear conversation context (fresh start)   | `/clear`                 |
| `/help`    | Display available commands and quick ref   | `/help`                  |
| `/resume`  | Resume a previous session                  | `/resume`                |
| `/new`     | Start a new conversation session           | `/new`                   |
| `/status`  | Show session status, settings, context     | `/status`                |

### Configuration Commands

| Command               | Description                                           | Example                   |
|-----------------------|-------------------------------------------------------|---------------------------|
| `/config`             | Interactive configuration menu                        | `/config`                 |
| `/effort [level]`     | Set effort level (minimal/low/medium/high/max)        | `/effort high`            |
| `/fast`               | Toggle fast mode (Opus 4.6 with faster output)        | `/fast`                   |
| `/model [name]`       | Switch active model                                   | `/model sonnet`           |

### Project & Documentation Commands

| Command    | Description                                                    | Example       |
|------------|----------------------------------------------------------------|---------------|
| `/init`    | Initialize CLAUDE.md with codebase documentation               | `/init`       |
| `/review`  | Review a pull request (analyzes diffs, quality, security)      | `/review`     |

### Advanced Commands

| Command                      | Description                                              | Example                     |
|------------------------------|----------------------------------------------------------|-----------------------------|
| `/loop [interval] [command]` | Run a command on recurring interval (default 10m)        | `/loop 5m npm test`         |
| `/plan`                      | Enter plan mode for complex multi-step tasks             | `/plan`                     |
| `/memory`                    | View or manage conversation memory                       | `/memory`                   |

### Custom Skills (Slash Commands via Skills)

These are project-specific skills configured in your environment. They are invoked like slash commands but execute specialized workflows:

| Skill                      | Purpose                                                     |
|----------------------------|-------------------------------------------------------------|
| `/update-config`           | Configure settings.json (hooks, permissions, env vars)      |
| `/keybindings-help`        | Customize keyboard shortcuts                                |
| `/simplify`                | Review changed code for reuse, quality, efficiency          |
| `/fewer-permission-prompts`| Scan usage and add allowlists to reduce permission prompts  |
| `/claude-api`              | Build, debug, optimize Claude API / Anthropic SDK apps      |
| `/init`                    | Initialize CLAUDE.md file                                   |
| `/review`                  | Review a pull request                                       |
| `/security-review`         | Complete security review of pending branch changes          |
| `/loop`                    | Run a prompt or command on recurring interval                |

### How Skills Work

Skills are markdown files that define specialized behavior. When you type `/skillname`, Claude loads the skill definition and follows its instructions.

**Example**: When you type `/review`, Claude:
1. Loads the review skill definition
2. Analyzes git diffs on the current branch
3. Checks code quality, security, test coverage
4. Returns structured feedback

**Creating custom skills**: Place markdown files in `.claude/skills/`:

```markdown
# .claude/skills/deploy-check.md

# /deploy-check

Before deploying, verify:
1. All tests pass: `npm test`
2. No lint errors: `npm run lint`
3. Bundle size under limit: `npm run build && du -sh dist/`
4. No uncommitted changes: `git status`
5. Branch is up to date with main: `git fetch && git diff main...HEAD`

Report results as a checklist.
```

---

## 8. Keyboard Shortcuts

### Default Keybindings

#### Message Control
| Shortcut           | Action                              |
|--------------------|-------------------------------------|
| `Enter`            | Submit message (single line)        |
| `Ctrl+Enter`       | Submit message                      |
| `Shift+Enter`      | New line in message input           |
| `Ctrl+C`           | Cancel current Claude operation     |
| `Escape`           | Cancel input or close dialogs       |

#### Navigation
| Shortcut           | Action                              |
|--------------------|-------------------------------------|
| `Up/Down arrows`   | Navigate command history            |
| `Ctrl+L`           | Clear screen                        |
| `Ctrl+R`           | Resume previous session             |
| `Ctrl+N`           | New conversation                    |

#### Session Management
| Shortcut           | Action                              |
|--------------------|-------------------------------------|
| `Ctrl+D`           | Exit session (when input is empty)  |
| `Ctrl+Z`           | Undo last message                   |

### Custom Keybindings

You can customize keyboard shortcuts by editing `~/.claude/keybindings.json`:

```json
{
  "bindings": [
    {
      "key": "ctrl+shift+s",
      "command": "simplify",
      "description": "Run code simplification"
    },
    {
      "key": "ctrl+alt+r",
      "command": "review",
      "description": "Review current PR"
    },
    {
      "key": ["ctrl+k", "ctrl+i"],
      "command": "init",
      "description": "Initialize CLAUDE.md (chord binding)"
    }
  ]
}
```

**Chord bindings**: Multi-key sequences where you press one combo, release, then press another. Example: `Ctrl+K` then `Ctrl+I`.

Use `/keybindings-help` to get assistance customizing these.

---

## 9. Configuration System - Complete Reference

Claude Code uses a layered configuration system. Settings are loaded in order, with later sources overriding earlier ones.

### Configuration Hierarchy (lowest to highest priority)

```
1. Built-in defaults
   |
2. ~/.claude/settings.json          (Global/User settings)
   |
3. .claude/settings.json            (Project settings - committed to git)
   |
4. .claude/settings.local.json      (Local overrides - gitignored)
   |
5. Environment variables
   |
6. CLI flags
   |
7. Session overrides (/effort, /model, etc.)
```

### Global Settings: `~/.claude/settings.json`

Applies to ALL projects. Good for personal preferences, API keys, and default model choice.

```json
{
  "model": "claude-sonnet-4-6",
  "effortLevel": "high",
  "theme": "dark",

  "env": {
    "ANTHROPIC_API_KEY": "sk-ant-..."
  },

  "permissions": {
    "allow": [
      "Read(*)",
      "Glob(*)",
      "Grep(*)"
    ]
  }
}
```

### Project Settings: `.claude/settings.json`

Applies to the specific project. Committed to git so the team shares them.

```json
{
  "permissions": {
    "allow": [
      "Read(*)",
      "Write(src/**)",
      "Bash(npm test)",
      "Bash(npm run lint)",
      "Bash(git status)",
      "Bash(git diff)"
    ],
    "deny": [
      "Bash(sudo *)",
      "Write(.env)"
    ]
  },

  "hooks": {
    "postCommand": {
      "Write": ["prettier --write $CLAUDE_FILE_PATH"]
    }
  },

  "mcpServers": {
    "database": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sqlite", "--db", "./dev.db"]
    }
  }
}
```

### Local Overrides: `.claude/settings.local.json`

Personal overrides that are NOT committed to git. Same structure as settings.json.

```json
{
  "env": {
    "GITHUB_TOKEN": "ghp_your_personal_token",
    "DATABASE_URL": "postgres://localhost:5432/devdb"
  },

  "permissions": {
    "allow": [
      "Bash(docker *)"
    ]
  }
}
```

### Complete Settings Reference

```json
{
  // === Model & Behavior ===
  "model": "claude-sonnet-4-6",
  "effortLevel": "high",          // minimal | low | medium | high | max
  "theme": "dark",                // dark | light

  // === Environment Variables ===
  "env": {
    "ANTHROPIC_API_KEY": "sk-ant-...",
    "ANTHROPIC_BEDROCK_BASE_URL": "https://...",
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "CLAUDE_CODE_SKIP_BEDROCK_AUTH": "1",
    "ANTHROPIC_AUTH_TOKEN": "base64token",
    "ANTHROPIC_DISABLE_STREAMING": "1",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "arn:...",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "arn:...",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "arn:...",
    "CLAUDE_CODE_SUBAGENT_MODEL": "arn:..."
  },

  // === Permissions ===
  "permissions": {
    "allow": [
      "Read(*)",
      "Write(*)",
      "Edit(*)",
      "Bash(git *)",
      "Bash(npm *)",
      "Glob(*)",
      "Grep(*)",
      "Skill(*)"
    ],
    "ask": [
      "Bash(rm *)",
      "Bash(docker *)"
    ],
    "deny": [
      "Bash(sudo *)",
      "Bash(curl *)",
      "Write(.env)"
    ]
  },

  // === Hooks ===
  "hooks": {
    "preMessage": ["echo 'Processing...'"],
    "postMessage": ["npm test -- --bail"],
    "preCommand": {
      "Write": ["echo 'Writing file...'"],
      "Bash": ["echo 'Running command...'"]
    },
    "postCommand": {
      "Write": [
        "prettier --write $CLAUDE_FILE_PATH",
        "git add $CLAUDE_FILE_PATH"
      ],
      "Edit": [
        "eslint --fix $CLAUDE_FILE_PATH"
      ]
    }
  },

  // === MCP Servers ===
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-name", "/path"],
      "env": {
        "API_KEY": "${ENV_VAR}"
      }
    }
  }
}
```

---

## 10. Environment Variables - Complete Reference

### Authentication

| Variable                      | Purpose                                      | Example                                  |
|-------------------------------|----------------------------------------------|------------------------------------------|
| `ANTHROPIC_API_KEY`           | Standard API key                             | `sk-ant-api03-...`                       |
| `ANTHROPIC_AUTH_TOKEN`        | Alternative auth (e.g., Bedrock proxy)       | `base64encodedtoken`                     |

### Model Configuration

| Variable                        | Purpose                                    | Example                                  |
|---------------------------------|--------------------------------------------|------------------------------------------|
| `ANTHROPIC_DEFAULT_OPUS_MODEL`  | Default Opus model ID or ARN               | `claude-opus-4-7` or `arn:aws:...`       |
| `ANTHROPIC_DEFAULT_SONNET_MODEL`| Default Sonnet model ID or ARN             | `claude-sonnet-4-6` or `arn:aws:...`     |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Default Haiku model ID or ARN              | `claude-haiku-4-5-20251001` or `arn:...` |
| `CLAUDE_CODE_SUBAGENT_MODEL`    | Model used for spawned sub-agents          | `claude-sonnet-4-6` or `arn:aws:...`     |

### AWS Bedrock Configuration

| Variable                       | Purpose                                     | Example                               |
|--------------------------------|---------------------------------------------|----------------------------------------|
| `CLAUDE_CODE_USE_BEDROCK`      | Enable Bedrock backend                      | `1`                                    |
| `CLAUDE_CODE_SKIP_BEDROCK_AUTH`| Skip default Bedrock auth (use token)       | `1`                                    |
| `ANTHROPIC_BEDROCK_BASE_URL`   | Bedrock endpoint URL                        | `https://apis.aitrium.app.atlas...`    |

### Behavior Control

| Variable                      | Purpose                                      | Example         |
|-------------------------------|----------------------------------------------|-----------------|
| `ANTHROPIC_DISABLE_STREAMING` | Disable streaming (wait for full response)   | `1`             |
| `CLAUDE_CODE_DEBUG`           | Enable debug logging                         | `1`             |
| `CLAUDE_CODE_NO_COLOR`        | Disable colored output                       | `1`             |

### Setting Environment Variables

**Method 1: In settings.json** (recommended):
```json
{
  "env": {
    "CLAUDE_CODE_DEBUG": "1",
    "CUSTOM_API_URL": "https://..."
  }
}
```

**Method 2: Shell export** (current shell session):
```bash
export CLAUDE_CODE_DEBUG=1
claude
```

**Method 3: One-time** (single invocation):
```bash
CLAUDE_CODE_DEBUG=1 claude
```

---

## 11. The `.claude/` Directory Structure

```
your-project/
├── .claude/
│   ├── settings.json           # Project settings (committed to git)
│   ├── settings.local.json     # Local overrides (gitignored)
│   ├── skills/                 # Custom slash commands
│   │   ├── deploy-check.md
│   │   ├── test-setup.md
│   │   └── code-review.md
│   └── memory/                 # Project-specific memory entries
│       ├── MEMORY.md           # Memory index file
│       ├── user_role.md
│       ├── feedback_testing.md
│       └── project_goals.md
├── CLAUDE.md                   # Project documentation for Claude
└── ... (rest of project)
```

### CLAUDE.md - Project Documentation

`CLAUDE.md` sits at your project root and gives Claude context about your codebase. Generate it with `/init` or write it manually.

**Example CLAUDE.md**:

```markdown
# MyApp

## Overview
E-commerce platform built with React (frontend) and Express (backend).

## Architecture
- Frontend: React 18 + TypeScript + Vite
- Backend: Express + TypeScript
- Database: PostgreSQL 14 via Prisma ORM
- Auth: JWT tokens with refresh rotation
- Deployment: Docker + Kubernetes on AWS

## Key Directories
- `src/client/` - React frontend
- `src/server/` - Express backend
- `src/server/routes/` - API route handlers
- `src/server/services/` - Business logic
- `prisma/` - Database schema and migrations

## Commands
- `npm run dev` - Start dev server (frontend + backend)
- `npm test` - Run all tests
- `npm run test:unit` - Unit tests only
- `npm run lint` - ESLint + Prettier check
- `npm run build` - Production build
- `npm run db:migrate` - Run Prisma migrations

## Conventions
- All API routes use `asyncHandler` wrapper for error handling
- Use Zod schemas for request validation
- Never use `any` type in TypeScript
- Tests must achieve 80% coverage
- Commit messages follow Conventional Commits

## Important Context
- We're migrating from REST to GraphQL (in progress)
- The auth middleware is being rewritten for compliance
- PostgreSQL 14 only (don't use PG15+ features)
```

---

## 12. Plan Mode - Structured Task Execution

Plan mode helps break complex tasks into structured, trackable steps.

### Activating Plan Mode

```bash
/plan
```

Or Claude may activate it automatically for complex requests.

### How Plan Mode Works

1. You describe a complex task
2. Claude creates a step-by-step plan
3. You review and approve (or modify) the plan
4. Claude executes each step, tracking progress
5. You can redirect or skip steps as needed

### Example Plan

```
PLAN: Add user authentication to Express app

Phase 1: Database Setup
  1. [x] Create User model in Prisma schema
  2. [x] Create Session model for refresh tokens
  3. [x] Run migration

Phase 2: Auth Service
  4. [ ] Implement password hashing with bcrypt
  5. [ ] Create register() function
  6. [ ] Create login() function
  7. [ ] Create logout() function
  8. [ ] Create token refresh logic

Phase 3: API Routes
  9. [ ] POST /api/auth/register
  10. [ ] POST /api/auth/login
  11. [ ] POST /api/auth/logout
  12. [ ] POST /api/auth/refresh

Phase 4: Middleware
  13. [ ] Create auth middleware
  14. [ ] Protect existing routes

Phase 5: Testing
  15. [ ] Unit tests for auth service
  16. [ ] Integration tests for auth routes
  17. [ ] Update API documentation
```

### Plan Commands

```bash
"Skip to step 9"            # Jump ahead
"Let's add a password reset step"  # Modify plan
"Show current progress"     # See status
```

---

*Continue to Part 3 for Hooks, MCP Servers, Permissions, IDE Integrations, and Memory System...*
